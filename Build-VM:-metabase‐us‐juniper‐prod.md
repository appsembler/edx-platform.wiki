This document outlines how to create the metabase VM from scratch using the Build managed VMs.

Create VM on Build in the `appsembler` team.
The default settings are fine:

- `o1.arge`
- `100GB`
- `ubuntu:24:04`

Update packages and install Docker:

```sh
sudo su
apt update

# From Docker docs: https://docs.docker.com/engine/install/ubuntu/

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Pull images:

```sh
docker pull metabase/metabase:v0.47.7
docker pull gcr.io/cloudsql-docker/gce-proxy:1.19.1
```

Add this to `/etc/hosts`:

```sh
# Taken from https://console.cloud.google.com/sql/instances?referrer=search&inv=1&invt=AbjXSQ&project=appsembler-tahoe-0
34.74.105.14 metabase-us-juniper-prod
34.74.15.231 prod-tahoe-us-juniper-mysql-replica
35.231.198.184 prod-tahoe-us-juniper-postgresql-replica
```

Create `/usr/local/bin/get_postgres_password.sh` (password on 1P "Appsembler PostgreSQL prod password"):

```sh
vi /usr/local/bin/get_postgres_password.sh
```

```sh
#!/bin/bash

# Original command to get the password:
# echo "POSTGRES_PASSWORD=\"$(gcloud secrets versions access latest --secret=metabase-postgres-password-us-juniper-prod)\"" > /run/postgres_password
echo "POSTGRES_PASSWORD=\"xxx\"" > /run/postgres_password
```

Add exec permissions:

```sh
chmod +x /usr/local/bin/get_postgres_password.sh
```

Create metabase service:

```sh
vi /etc/systemd/system/metabase.service
```

```sh
[Unit]
Description=metabase container
Requires=docker.service
After=docker.service

[Service]
EnvironmentFile=/run/postgres_password
Restart=always
ExecStartPre=-/usr/bin/docker stop metabase
ExecStartPre=-/usr/bin/docker rm metabase
ExecStartPre=/usr/local/bin/get_postgres_password.sh
ExecStartPre=/usr/bin/docker pull metabase/metabase:v0.47.7
ExecStart=/usr/bin/docker run \
    --name metabase \
    -e "MB_DB_TYPE=postgres" \
    -e "MB_DB_DBNAME=metabase" \
    -e "MB_DB_PORT=5433" \
    -e "MB_DB_USER=metabase" \
    -e "MB_DB_PASS=${POSTGRES_PASSWORD}" \
    -e "MB_DB_HOST=172.17.0.2" \
    -e "MB_JETTY_HOST=0.0.0.0" \
    -p 3000:3000 \
    metabase/metabase:v0.47.7

[Install]
WantedBy=multi-user.target
```

Create the `service_account_key.json` file and paste json. The secret is on 1P or you can get it with the command below:

```sh
# To get the service_account_key.json
# gcloud secrets versions access 1 --secret=metabase-tahoe-sa-private-key-us-juniper-prod | base64 -d > /etc/service_account_key.json
vi /etc/service_account_key.json
```

Create cloud_sql_proxy service:

```sh
vi /etc/systemd/system/cloud_sql_proxy.service
```

```sh
[Unit]
Description=cloud_sql_proxy container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStartPre=-/usr/bin/docker stop cloud_sql_proxy
ExecStartPre=-/usr/bin/docker rm cloud_sql_proxy
ExecStartPre=/usr/bin/docker pull gcr.io/cloudsql-docker/gce-proxy:1.19.1
ExecStart=/usr/bin/docker run \
    --name cloud_sql_proxy \
    -v /etc/service_account_key.json:/service_account_key.json \
    -p 127.0.0.1:3306:3306 \
    -p 127.0.0.1:5432:5432 \
    -p 127.0.0.1:5433:5433 \
    gcr.io/cloudsql-docker/gce-proxy:1.19.1 \
    /cloud_sql_proxy \
    -instances=appsembler-tahoe-0:us-east1:prod-tahoe-us-juniper-mysql-replica=tcp:0.0.0.0:3306,appsembler-tahoe-0:us-east1:prod-tahoe-us-juniper-postgresql-replica=tcp:0.0.0.0:5432,appsembler-tahoe-0:us-east1:metabase-us-juniper-prod=tcp:0.0.0.0:5433 -credential_file=/service_account_key.json
[Install]
WantedBy=multi-user.target
```

Reload systemctl daemons:

```sh
systemctl daemon-reload
systemctl enable metabase
systemctl start metabase
systemctl enable cloud_sql_proxy
systemctl start cloud_sql_proxy
```

Check that services are up and running:

```sh
systemctl list-units
```

Update Cloud DNS here:

- https://console.cloud.google.com/net-services/dns/zones/metabase-us-juniper-prod/details?inv=1&invt=AbjXLA&project=appsembler-tahoe-0

Change the A record to point to the Build cluster:

```sh
34.117.209.185 -> 66.151.49.1
```

Create the service and the ingress:

```yaml
kubectl create -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  namespace: build-appsembler
  name: metabase-us-juniper-prod-service
spec:
  selector:
    app: metabase-us-juniper-prod
  ports:
    - name: http-port
      protocol: TCP
      port: 80
      targetPort: 3000
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    ingress.kubernetes.io/force-ssl-redirect: "true"
    kubernetes.io/tls-acme: "true"
  name: metabase-us-juniper-prod
  namespace: build-appsembler
spec:
  ingressClassName: contour
  rules:
  - host: metabase-us-juniper-prod.appsembler.com
    http:
      paths:
      - backend:
          service:
            name: metabase-us-juniper-prod-service
            port:
              number: 80
        pathType: ImplementationSpecific
  tls:
  - hosts:
    - metabase-us-juniper-prod.appsembler.com
    secretName: metabase-us-juniper-prod.appsembler.com-cert
EOF
```

Edit the VM `networkpolicy` on the `build-appsembler` namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: metabase-us-juniper-staging-vm-np
  namespace: build-appsembler
spec:
  ingress:
    - from:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - port: 22
          protocol: TCP
    - from:
        - namespaceSelector: {}
      ports:
        - port: 22
          protocol: TCP
        - port: 3000 # add this line
          protocol: TCP # add this line
  podSelector:
    matchLabels:
      app: metabase-us-juniper-staging
  policyTypes:
    - Ingress
```

Curl or open the browsere here to check it works:

```sh
curl https://metabase-us-juniper-staging.appsembler.com -vvv
```
