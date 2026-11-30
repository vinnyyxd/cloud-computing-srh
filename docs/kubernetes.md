# Session 4 — Docker and Kubernetes on GKE

## 1. Environment

- Google Cloud project: cc-varun-515116
- Region: europe-west3
- GKE cluster: freight
- Zone: europe-west3-a
- Node pool: main
- Worker machine: e2-standard-4
- Kubernetes Deployment: generator
- Container image: europe-west3-docker.pkg.dev/cc-varun-515116/freight/generator:v1

## 2. Docker and Artifact Registry

Built the freight event generator using Docker.

Verified:
- Container runs successfully.
- Generator produces structured JSON shipment events.
- MODE=air generates AIR-only shipments.
- RATE=5 generates approximately five events per second.
- Image successfully pushed to Google Artifact Registry.

## 3. Kubernetes Deployment

Applied the generator Deployment using:

kubectl apply -f k8s/generator.yaml

Verified:
- One generator pod running.
- Container readiness: 1/1.
- Restart count: 0.
- Image successfully pulled from Artifact Registry.
- AIR and OCEAN shipment events generated.

Initial configuration:
- SINK=stdout
- MODE=both
- RATE=1
- Replicas=1

## 4. Kubernetes Self-Healing

Deleted the original pod:

generator-5589cf7d69-pqp4t

Kubernetes automatically created a replacement:

generator-5589cf7d69-h2vlh

The replacement reached Running status with readiness 1/1
and zero restarts.

Conclusion:
The ReplicaSet controller reconciled the actual pod count
with the Deployment's desired replica count.

## 5. Horizontal Scaling

Scaled the Deployment from one replica to three:

kubectl scale deployment/generator --replicas=3

Observed three healthy pods:

- generator-5589cf7d69-54q4z
- generator-5589cf7d69-h2vlh
- generator-5589cf7d69-xq2n5

All three pods ran on the same GKE worker node.

Then scaled back to one replica:

kubectl scale deployment/generator --replicas=1

Verified that only one healthy generator pod remained.

Conclusion:
Kubernetes supports horizontal application scaling without
requiring manual container creation or deletion.

## 6. Rolling Update

Updated the Deployment environment variables:

- MODE: both -> air
- RATE: 1 -> 5

Applied the updated manifest:

kubectl apply -f k8s/generator.yaml

Verified successful rollout:

kubectl rollout status deployment/generator

Application logs confirmed:
- All 15 inspected events used AIR mode.
- Events were generated approximately every 200 milliseconds.
- Effective generation rate was approximately five events per second.

Conclusion:
Kubernetes successfully updated the application's configuration
without requiring a new Docker image.

## 7. Rollback

Executed:

kubectl rollout undo deployment/generator

Verified the restored Deployment configuration:

- SINK=stdout
- MODE=both
- RATE=1

Restored the local YAML configuration and reapplied it.

Final rollout status:

deployment "generator" successfully rolled out

Conclusion:
Kubernetes successfully restored the previous Deployment
configuration after the rolling update.

## 8. Key Learnings

- Docker packages applications into portable container images.
- Artifact Registry stores container images for deployment.
- GKE provides managed Kubernetes infrastructure.
- Deployments define the desired application state.
- ReplicaSets maintain the desired number of pods.
- Kubernetes automatically replaces deleted pods.
- Horizontal scaling adjusts application capacity.
- Rolling updates change application configurations.
- Rollbacks restore earlier Deployment revisions.

## 9. Cost Management

The GKE worker node can be scaled to zero after the workshop
using Terraform with node_count=0.

The cluster infrastructure is preserved for subsequent sessions.
