This page shows how to create a new LB from scratch that points to an external IP on Build.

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
  - name: http-port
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

Then create the LB following the examples in the screenshots:
- https://console.cloud.google.com/net-services/loadbalancing/list/loadBalancers?project=appsembler-tahoe-0&inv=1&invt=Abjz_A

After creating the LB, you can update the Cloud DNS entries to point to the new LB IP.

<img width="1090" alt="Screenshot 2024-12-11 at 17 57 01" src="https://github.com/user-attachments/assets/33c1baef-ee7a-4948-b4fd-3ac1abe0002a">

<img width="1363" alt="Screenshot 2024-12-11 at 17 57 30" src="https://github.com/user-attachments/assets/ceee27d1-1804-4436-9f05-1b73a6d14af2">

<img width="1575" alt="Screenshot 2024-12-11 at 17 58 12" src="https://github.com/user-attachments/assets/6367ce14-1ef5-42fc-a9a1-ac85af304bc3">

<img width="1331" alt="Screenshot 2024-12-11 at 17 58 29" src="https://github.com/user-attachments/assets/406a3615-d232-42be-970b-c382b0f99a58">

<img width="1949" alt="Screenshot 2024-12-11 at 17 58 43" src="https://github.com/user-attachments/assets/d7777482-4fa5-448d-89e6-f862c5331534">

# Certificates

Now that the LB has been created we can add the certificates to it:

List proxies:

```sh
gcloud compute target-https-proxies list
```

Add certificates:

```sh
gcloud compute target-https-proxies update prod-build-edx-target-proxy --ssl-certificates=tahoe-us-juniper-prod-wildcard,custom-domains-000,custom-domains-002,custom-domains-003,custom-domains-004,custom-domains-005,custom-domains-006,custom-domains-007,custom-domains-008,custom-domains-009
```

