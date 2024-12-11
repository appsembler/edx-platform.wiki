This document explains how to EDIT an existing LB on GCP so that it points to an external IP on the Build k8s cluster.

When doing this procedure there is no need to reassign the certificates to a new LB proxy and the rest of the configuration can remain the same.

I will skip the VM creation step since this is strictly related to the LB network setup.
Assume that the below service points to an existing VM.

First create the service on k8s:

```yaml
k create -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: staging-tahoe-us-juniper-edxapp-0
  namespace: bld-appsembler-vms
spec:
  ports:
  - name: ssh-port
    port: 22
    protocol: TCP
    targetPort: 22
  - name: htts-port
    port: 443
    protocol: TCP
    targetPort: 443
  selector:
    app: staging-tahoe-us-juniper-edxapp-0
  type: LoadBalancer
EOF
```

After the service has been created, a new external IP will be assigned. This will be used in the NEG.

<img width="1106" alt="Screenshot 2024-12-11 at 15 19 05" src="https://github.com/user-attachments/assets/c06a219c-7050-4529-a004-872d645be392">

Then create the NEG if not done (already did for staging and prod - it might be worth checking that IPs match):
- https://console.cloud.google.com/compute/networkendpointgroups/list?inv=1&invt=Abjz2g&project=appsembler-tahoe-0

# Check resources

```sh
# get all backend services 
gcloud compute backend-services list

# get all neg
gcloud compute network-endpoint-groups list

# get backend service
gcloud compute backend-services describe lb-backend-edxapp-us-juniper-staging --global
```

# Replace existing backend

```sh
# remove instance group from backend service
gcloud compute backend-services remove-backend lb-backend-edxapp-us-juniper-staging \
    --instance-group=ig-edxapp-us-juniper-staging \
    --instance-group-zone=us-east1-b \
    --global

# remove health checks (not supported with NEG)
gcloud compute backend-services update lb-backend-edxapp-us-juniper-staging \
    --no-health-checks \
    --global

# add neg to backend service (select 1, global when asked)
gcloud compute backend-services add-backend lb-backend-edxapp-us-juniper-staging \
    --network-endpoint-group=staging-build-edx \
    --global
```

# To revert changes

```sh
# remove newly added NEG
gcloud compute backend-services remove-backend lb-backend-edxapp-us-juniper-staging \
    --network-endpoint-group=staging-build-edx \
    --global

# add back original instance group
gcloud compute backend-services add-backend lb-backend-edxapp-us-juniper-staging \
    --instance-group=ig-edxapp-us-juniper-staging \
    --instance-group-zone=us-east1-b \
    --global

# add back original health check
gcloud compute backend-services update lb-backend-edxapp-us-juniper-staging \
    --health-checks=https-edxapp-us-juniper-staging \
    --global
```

Useful commands:

```
# set port to https 
gcloud compute backend-services update lb-backend-edxapp-us-juniper-staging \
    --protocol=HTTPS \
    --port-name=https \
    --global

# set port to http
 gcloud compute backend-services update lb-backend-edxapp-us-juniper-staging \
    --protocol=HTTP \
    --port-name=http \
    --global
```