# Frigate on Kubernetes

Deploy [Frigate](https://frigate.video/), an open-source network video recorder
with local object detection, on Kubernetes using plain YAML manifests.

This repository provides a single-instance deployment with persistent storage,
camera credentials supplied through a Kubernetes Secret, and a ConfigMap-managed
Frigate configuration. It does not require Helm or Kustomize.

The camera settings included in the repository are examples from an existing
installation. **Customize them before deploying to your own environment.**

## Contents

- [Deployment overview](#deployment-overview)
- [Prerequisites](#prerequisites)
- [Repository layout](#repository-layout)
- [Installation](#installation)
- [Access and networking](#access-and-networking)
- [Configuration changes](#configuration-changes)
- [Performance and storage](#performance-and-storage)
- [Upgrades](#upgrades)
- [Backup and recovery](#backup-and-recovery)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [References](#references)

## Deployment overview

The manifests create:

- A dedicated `frigate` namespace.
- One Frigate replica with the `Recreate` strategy.
- A 1 GiB configuration PVC mounted at `/config`.
- A 400 GiB media PVC mounted at `/media`.
- Memory-backed volumes for `/dev/shm` and `/tmp/cache`.
- An internal ClusterIP Service for the authenticated UI/API and RTSP restreaming.
- HTTP startup, readiness, and liveness probes.

An init container copies `config.yaml` from the ConfigMap into the writable
configuration PVC whenever a new pod starts. Configuration, application state,
recordings, and snapshots survive pod replacement while their PVCs are retained.
Temporary memory-backed files do not.

Keep one replica: this setup is not an active-active deployment. `Recreate`
stops the old pod before starting its replacement, so updates cause downtime.

## Prerequisites

- A working Kubernetes cluster and `kubectl` access to create the required resources.
- A node architecture supported by your chosen Frigate image.
- A default StorageClass, an explicitly selected StorageClass, or matching
  pre-provisioned PersistentVolumes.
- Network access from the pods to camera RTSP endpoints and the container registry.
- Enough CPU, memory, and disk capacity for your camera count and retention policy.
- An MQTT broker if you enable MQTT; it is optional for a standalone installation.
- An ingress controller, DNS, and a TLS certificate if you want HTTPS access
  through an Ingress.

GPU and TPU devices are optional. If you use hardware acceleration, install the
necessary node drivers and configure device access and scheduling separately.
The supplied manifests do not pass accelerator devices into the container.

## Repository layout

| File | Purpose |
| --- | --- |
| `frigate-namespace.yaml` | Dedicated namespace. |
| `frigate-configmap.yaml` | Embedded Frigate `config.yaml`. |
| `frigate-pvc.yaml` | Persistent configuration and media claims. |
| `frigate-deployment.yaml` | Init container, Frigate container, volumes, resources, and probes. |
| `frigate-service.yaml` | Internal UI/API and RTSP Service. |

The installation commands below name the Kubernetes manifests explicitly. Other
examples in the repository are not part of the base deployment.

## Installation

### 1. Clone the repository and check your cluster

```sh
git clone https://github.com/hfolguera/kubernetes-frigate.git
cd kubernetes-frigate

kubectl config current-context
kubectl get nodes
kubectl get storageclass
```

### 2. Customize the manifests

Review these settings before applying anything:

| File | Settings to customize |
| --- | --- |
| `frigate-configmap.yaml` | Camera names, RTSP URLs, usernames, web UI address, stream resolution, MQTT broker, objects, zones, masks, retention, and authentication/TLS options. |
| `frigate-pvc.yaml` | StorageClass, access modes, and requested capacities. Both claims currently use `ReadWriteOnce` and the default StorageClass. |
| `frigate-deployment.yaml` | Image version and architecture variant, time zone, CPU/memory resources, cache sizes, and optional hardware access. |
| `frigate-service.yaml` | Network exposure and any additional ports you need. |

The repository currently pins Frigate to `0.18.0`; this is a reproducible example,
not a declaration of the latest release. Select an appropriate supported version
and follow its configuration documentation.

The example camera uses a main stream for recording and a 1280x720 substream for
detection at 5 fps. Replace both URLs with paths supported by your camera. If you
rename a camera, also update its go2rtc stream name and local restream URL.

Redraw zones and masks for your own view. Update `review.alerts.required_zones`
when renaming or removing zones. Object types must be enabled in `objects.track`;
listing them only under `review` does not enable tracking.

Replace the MQTT host with your broker address, or disable MQTT:

```yaml
mqtt:
  enabled: false
```

Edit this inside the ConfigMap's `data.config.yaml` block, preserving its
indentation. For an authenticated broker, supply credentials through Secrets and
`FRIGATE_` environment variables referenced by the MQTT configuration.

For initial access using the HTTP port-forward below, set:

```yaml
tls:
  enabled: false
auth:
  enabled: true
  cookie_secure: false
```

Use this HTTP configuration only through the local port-forward or a trusted
private connection. When publishing through an HTTPS reverse proxy, set
`auth.cookie_secure: true` and keep the backend protocol consistent with
`tls.enabled`. The repository's existing configuration assumes an HTTPS frontend.

### 3. Create the namespace and camera Secret

```sh
kubectl apply -f frigate-namespace.yaml
```

Create a local file outside the repository containing only the camera password,
without a trailing newline, and restrict its permissions. Replace the path below:

```sh
kubectl create secret generic frigate-camera-secret \
  --namespace frigate \
  --from-file=password=/secure/path/camera-password \
  --dry-run=client -o yaml | kubectl apply -f -
```

The Deployment exposes its `password` key as `FRIGATE_RTSP_PASSWORD`. The camera
URLs reference it using `{FRIGATE_RTSP_PASSWORD}`. URL-encode reserved characters
when required by the RTSP URL. Do not commit credentials or generated Secret YAML.
For cameras with different credentials, add separate Secret keys and environment
variables and reference them in the corresponding URLs.

### 4. Validate and deploy

```sh
kubectl apply --dry-run=client \
  -f frigate-pvc.yaml \
  -f frigate-configmap.yaml \
  -f frigate-deployment.yaml \
  -f frigate-service.yaml
```

This checks Kubernetes manifests; it does not validate the embedded Frigate
configuration or test camera connectivity.

```sh
kubectl apply -f frigate-pvc.yaml
kubectl apply -f frigate-configmap.yaml
kubectl apply -f frigate-deployment.yaml
kubectl apply -f frigate-service.yaml

kubectl -n frigate rollout status deployment/frigate --timeout=10m
kubectl -n frigate get pods,pvc,service
kubectl -n frigate logs deployment/frigate -c frigate --tail=100
```

A PVC using `WaitForFirstConsumer` may remain pending until the Deployment exists
and Kubernetes can select a node.

### 5. Complete initial setup

```sh
kubectl -n frigate port-forward service/frigate 8971:8971
```

Keep the command running and open [http://localhost:8971](http://localhost:8971).
On a fresh installation, Frigate prints the initial administrator credentials in
its startup logs. Log in and change the password under **Settings → Users**.
See the [authentication guide](https://docs.frigate.video/configuration/authentication/).

Verify live video, object tracking, zones, snapshots, and recording playback.
Check **System → Metrics** during activity, and test both daytime and nighttime
scenes before relying on the deployment.

## Access and networking

The Service is internal to the cluster. With the supplied HTTP backend settings,
other workloads can reach the UI/API at `http://frigate.frigate:8971`.

| Port | Purpose | Included in Service? |
| --- | --- | --- |
| TCP `8971` | Authenticated UI and API. HTTP or HTTPS depends on Frigate TLS settings. | Yes |
| TCP `8554` | go2rtc RTSP restreams, when configured. | Yes |
| TCP `5000` | Internal unauthenticated API, also used by the pod probes. | No |
| TCP/UDP `8555` | WebRTC connectivity. | No |

To publish the UI through an Ingress, route your hostname to Service `frigate`,
port `8971`, in namespace `frigate`. Configure TLS, WebSocket support, and the
correct backend protocol in your ingress controller. Use an HTTPS frontend and
secure cookies for browser access outside the local setup workflow.

RTSP and WebRTC need their own network configuration; a regular HTTP Ingress does
not expose them. RTSP restreams are unauthenticated by default unless you configure
go2rtc authentication. Keep port `5000` restricted to trusted internal traffic.
See the [Frigate installation and port reference](https://docs.frigate.video/frigate/installation/).

## Configuration changes

Keep `frigate-configmap.yaml` as the source of truth. The init container overwrites
`/config/config.yaml` from that ConfigMap when a pod is created. Copy accepted UI
configuration edits back into the repository before recreating the pod.

To deploy a configuration-only change:

```sh
kubectl apply -f frigate-configmap.yaml
kubectl -n frigate rollout restart deployment/frigate
kubectl -n frigate rollout status deployment/frigate --timeout=10m
kubectl -n frigate logs deployment/frigate -c frigate --tail=100
```

A ConfigMap update alone does not restart the pod or rerun the init container.
After rotating a camera Secret, recreate the pod as well: environment variables
do not update inside an existing container.

## Performance and storage

Start with a lower-resolution detection stream and a separate high-resolution
recording stream. Match the detection dimensions to the chosen stream and reduce
its frame rate in the camera itself where possible. Select a detector and model
appropriate for your hardware; measure inference time, skipped frames, and CPU
use before and after changes.

The Deployment requests 500m CPU and 2 GiB memory, with a 6 GiB memory limit and
no CPU limit. These are starting values, not sizing guarantees. `/dev/shm` is
limited to 1 GiB and `/tmp/cache` to 512 MiB; both use RAM and count toward the
container's memory consumption. Adjust all of these together for your workload.

The example retains motion recordings for 10 days, alert/detection recordings
for 30 days, and snapshots for 10 days. Continuous recording is disabled. Tune
retention and capacities to your bitrate and activity levels. A continuous
4 Mbps stream uses approximately 43 GB per day before overhead.

Confirm whether your storage provisioner enforces requested PVC capacities as
quotas. Hardware-specific volumes also require scheduling the pod onto a node
that can access the device; persistent storage must be available there as well.

## Upgrades

1. Review the [release notes](https://github.com/blakeblackshear/frigate/releases)
   and [upgrade guide](https://docs.frigate.video/frigate/updating/), including
   configuration and hardware compatibility changes.
2. Back up `/config` and any media you need to retain, using a consistent backup
   process. Keep the previous image reference and manifests.
3. Update the Frigate image tag or digest in `frigate-deployment.yaml`. Adjust the
   ConfigMap if required by the target release.
4. Deploy and verify:

```sh
kubectl apply -f frigate-configmap.yaml
kubectl apply -f frigate-deployment.yaml
kubectl -n frigate rollout status deployment/frigate --timeout=10m
kubectl -n frigate logs deployment/frigate -c frigate --tail=100
```

Changing the image updates the pod template and starts a rollout. If only the
ConfigMap changed, use the restart procedure above. Prefer versioned release tags
or immutable digests over `stable` or `latest` for controlled updates.

Confirm the running version in the UI, then test cameras, detection, recording,
and playback. Expect downtime during a `Recreate` rollout. Reverting only the
container image may not undo application-state or configuration changes made by
an upgrade; follow the release's recovery instructions and restore the matching
backup if necessary.

## Backup and recovery

Back up the repository manifests, credentials through your secret-management
process, and the complete `/config` volume. Back up `/media/frigate` according to
your recording and snapshot recovery requirements. Use storage snapshots or
another method that produces consistent application data; stop Frigate when
required by the backup method.

Test restoration in a separate environment. Restoring only manifests creates the
Kubernetes resources but does not recover the contents of lost volumes.

## Troubleshooting

```sh
kubectl -n frigate get pods,pvc,service
kubectl -n frigate describe pods -l app=frigate
kubectl -n frigate logs deployment/frigate -c copy-configmap
kubectl -n frigate logs deployment/frigate -c frigate --tail=200
kubectl -n frigate get events --sort-by=.metadata.creationTimestamp
```

For a restarted container, get its pod name with `kubectl -n frigate get pods`,
then use `kubectl -n frigate logs POD_NAME -c frigate --previous`.

| Symptom | Checks |
| --- | --- |
| Pod remains pending | PVC binding, StorageClass, free node resources, and scheduling constraints. |
| Init container fails | ConfigMap key, PVC availability, mount permissions, and init-container logs. |
| Frigate fails to start or has no cameras | Embedded configuration validation errors, Secret references, and container logs. |
| Camera is offline | RTSP path, credentials, pod-to-camera routing, firewall rules, and camera connection limits. |
| Login does not persist | Browser-facing HTTP/HTTPS scheme and `auth.cookie_secure` setting. |
| Configuration changes disappear | The init container copied the ConfigMap over UI-only edits. |
| Recordings are missing | Record role, retention settings, writable media storage, and available space. |
| High CPU or skipped frames | Stream resolution/frame rate, detector inference time, and hardware access. |
| Container is OOMKilled | Memory limit, detection resolution, and memory-backed volume usage. |

The probes check that the internal API responds; a ready pod does not guarantee
that every camera is connected or recording successfully. Check the UI metrics
and logs as part of routine operation.

## Uninstall

Remove the workload and Service while keeping configuration and recordings:

```sh
kubectl delete -f frigate-deployment.yaml -f frigate-service.yaml
```

Retain the namespace, ConfigMap, Secret, and PVCs for redeployment. Delete PVCs or
the namespace only when you intend to discard their data and have verified your
backups; storage deletion depends on the provisioner's reclaim policy.

## References

- [Frigate documentation](https://docs.frigate.video/)
- [Camera setup](https://docs.frigate.video/frigate/camera_setup/)
- [Object detectors](https://docs.frigate.video/configuration/object_detectors/)
- [Recording configuration](https://docs.frigate.video/configuration/record/)
- [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
