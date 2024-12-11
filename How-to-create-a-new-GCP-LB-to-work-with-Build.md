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

<img width="1055" alt="Screenshot 2024-12-11 at 18 04 43" src="https://github.com/user-attachments/assets/784590de-f524-40c1-b8f9-93f14cae4e6d">

<img width="1352" alt="Screenshot 2024-12-11 at 18 05 13" src="https://github.com/user-attachments/assets/96bf83fe-79ea-4618-a0b3-2c341979c68a">

<img width="1562" alt="Screenshot 2024-12-11 at 18 05 40" src="https://github.com/user-attachments/assets/bdd2e282-0c0e-4271-a39c-9a34af12bee1">

<img width="1552" alt="Screenshot 2024-12-11 at 18 06 00" src="https://github.com/user-attachments/assets/9f3c5de0-c34f-4e28-ab82-897543718996">

<img width="1706" alt="Screenshot 2024-12-11 at 18 06 12" src="https://github.com/user-attachments/assets/b94ee272-cd31-4bbd-b152-bea92e65fea6">

# Certificates

Now that the LB has been created we can add the certificates to it:

List certs:

```sh
gcloud compute ssl-certificates list
```

List proxies:

```sh
gcloud compute target-https-proxies list
```

Add certificates:

```sh
gcloud compute target-https-proxies update prod-build-edx-target-proxy --ssl-certificates=tahoe-us-juniper-prod-wildcard,custom-domains-000,custom-domains-002,custom-domains-003,custom-domains-004,custom-domains-005,custom-domains-006,custom-domains-007,custom-domains-008,custom-domains-009
```

