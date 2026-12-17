## Team Edition Helm chart for Kubernetes

- [Minimum requirements](#minimum-requirements)
- [User and permissions changes](#user-and-permissions-changes)
- [Deployment](#deployment)
  - [How to run services](#how-to-run-services)
  - [Version update](#version-update-procedure)
- [Additional configuration](#additional-configuration)
  - [F5 NGINX Ingress Controller](#f5-nginx-ingress-controller)
  - [Envoy Gateway](#envoy-gateway)
  - [OpenShift deployment](#openshift-deployment)
  - [Digital Ocean proxy configuration](#digital-ocean-proxy-configuration)
  - [Real client IP](#real-client-ip)
  - [AWS ALB configuration](#aws-alb-configuration)
  - [Clouds volumes configuration](#clouds-volumes-configuration)
    - [AWS](../AWS/aws-eks/README.md#aws-volumes-configuration-for-kubernetes-deployment)
    - [Google Cloud](../GCP/gke/README.md)
    - [Azure](../Azure/aks/README.md)
- [Backup and Restore](#backup-and-restore)


### Minimum requirements

* Kubernetes >= 1.23
* 2 CPUs
* 16Gb RAM
* Linux or macOS as deploy host
* `git` and `kubectl` installed
* Helm and the controller you select below

#### Supported Ingress Controllers

The chart uses `nginx` by default. To select another controller, set `ingressController` in `values.yaml`.

* **nginx** - [F5 NGINX Ingress Controller OSS](#f5-nginx-ingress-controller) (default)
* **envoy** - [Envoy Gateway](#envoy-gateway)
* **haproxy** - [HAProxy Ingress Controller](#openshift-deployment)
* **aws-alb** - [AWS Application Load Balancer](#aws-alb-configuration)

### User and permissions changes

Starting from DBeaver Team Edition v25.0 process inside the container now runs as the ‘dbeaver’ user (‘UID=8978’), instead of ‘root’.  
If a user with ‘UID=8978’ already exists in your environment, permission conflicts may occur.  
Additionally, the default Docker volumes directory’s ownership has changed.  
Previously, the volumes were owned by the ‘root’ user, but now they are owned by the ‘dbeaver’ user (‘UID=8978’).  

### Deployment

#### How to run services

**Note:** If you want to store Team Edition data in cloud storage, make sure to [configure cloud volumes](#clouds-volumes-configuration) first.

1. Clone this repository from GitHub: `git clone https://github.com/dbeaver/team-edition-deploy`
2. `cd team-edition-deploy/k8s/cbte`
3. `cp ./values.yaml.example ./values.yaml`
4. Edit chart values in `values.yaml` (use any text editor).
   - You must set the `cloudbeaver_db_password` variable before deploying the cluster. The database password is empty by default and the deployment will fail without it.
5. Configure domain and SSL certificate:
  - Add an A record in your DNS hosting for a value of `cloudbeaverBaseDomain` variable with load balancer IP address.
  - Generate internal services certificates:  
     On Linux or macOS, run the script to prepare services certificates:   
       `./services-certs-generator.sh`
  - If you set the *HTTPS* endpoint scheme, then create a valid TLS certificate for the domain endpoint `cloudbeaverBaseDomain` and place it into `k8s/cbte/ingressSsl`:  
    - Certificate: `ingressSsl/fullchain.pem`  
    - Private Key: `ingressSsl/privkey.pem`
6. Deploy Team Edition with Helm: `helm install cloudbeaver-te ./ --values ./values.yaml`

#### Version update procedure

**Before you upgrade:** If you use community `ingress-nginx`, [migrate to F5](#f5-nginx-ingress-controller) or select another controller first.

Keep your existing `values.yaml` and database PVC. Do not copy the new `values.yaml.example` over it. The example selects PostgreSQL 18 for new installations; a chart without `postgres.image` keeps PostgreSQL 13. Changing the image does not migrate an existing database.

1. Change directory to `team-edition-deploy/k8s/cbte`.
2. Update your deployment files:
   - Fetch the latest changes: `git fetch`.
   - Switch to the deployment branch or exact Git tag, for example `git checkout 26.3.0`.
3. Set `cloudbeaver.imageTag` in `values.yaml` to `"26.3"` for the newest image in that release line, or to a full tag such as `"26.3.0.1"` to pin an exact release. `26.3` is an image tag, not a Git ref. Set `cloudbeaver.pullPolicy` to `Always` when using a rolling tag.
4. Upgrade the cluster: `helm upgrade cloudbeaver-te ./ --values ./values.yaml`.

Run the Helm upgrade even if the rolling tag hasn’t changed. The chart refreshes the Team Edition pods so they pull the current images.

### Additional configuration

#### F5 NGINX Ingress Controller

Keep `ingressController: nginx` in `values.yaml`. On a new cluster, install [F5 NGINX Ingress Controller OSS](https://docs.nginx.com/nginx-ingress-controller/install/helm/):

```sh
helm install f5-nginx oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 --namespace nginx-ingress --create-namespace
```

This version requires Kubernetes 1.25 or later. Sticky sessions require NGINX 1.29.6 or later.

To migrate from community `ingress-nginx`, schedule a maintenance window. The application chart does not replace the controller.

1. Add `--set controller.ingressClass.name=f5-nginx` to the command above. Use a separate namespace if `nginx-ingress` is in use.
2. Set `nginxIngressClass: f5-nginx` in `values.yaml`.
3. [Convert custom annotations and controller settings](https://docs.nginx.com/nginx-ingress-controller/install/migrate-ingress-nginx/).
4. Upgrade the application chart. The old controller stops serving the routes at this step.
5. Test `/`, `/dc`, `/rm`, `/qm` and `/tm` on the new load balancer with the application hostname.
6. Check TLS, WebSockets and the `cb-node-id` cookie.
7. Point DNS to the new load balancer. Keep the old controller until all workloads have moved.

To roll back, restore the previous Helm release and DNS record.

#### Envoy Gateway

1. Install [Envoy Gateway](https://gateway.envoyproxy.io/docs/tasks/quickstart/) with the experimental Gateway API CRDs. Sticky sessions require `HTTPRoute.spec.rules[].sessionPersistence`.
2. Run `kubectl get gatewayclass` to find the accepted Envoy class.
3. Set these values in `values.yaml`. Replace `eg` with your class name.

   ```yaml
   ingressController: envoy
   envoyGatewayClass: eg
   ```

4. After deployment, point `cloudbeaverBaseDomain` to the Gateway address.

**Note:** Envoy uses Gateway API instead of Ingress. It ignores `ingressAnnotations`. Envoy Gateway v1.8.0 does not set `Secure` on the `cb-node-id` cookie.

#### OpenShift deployment

You need additional configuration changes to deploy Team Edition in OpenShift.

1. In `values.yaml` change the `ingressController` value to `haproxy`
2. Add security context:
  Uncomment the following lines in `cloudbeaver-*.yaml` files in [templates/deployment](cbte/templates/deployment):
    ```yaml
          # securityContext:
          #     runAsUser: 1000
          #     runAsGroup: 1000
          #     fsGroup: 1000
          #     fsGroupChangePolicy: "Always"
    ```

#### Digital Ocean proxy configuration

For a managed DigitalOcean load balancer, enable PROXY protocol on both the load balancer and ingress controller. These settings do not apply to k3s ServiceLB (Klipper).

In the ingress controller Service annotations:

- `service.beta.kubernetes.io/do-loadbalancer-enable-proxy-protocol: "true"`
- `service.beta.kubernetes.io/do-loadbalancer-hostname: "cloudbeaverBaseDomain"`

In the F5 controller ConfigMap, set `proxy-protocol: "true"` and `real-ip-header: "proxy_protocol"`. Restrict `set-real-ip-from` to trusted load balancer source ranges. Coordinate both changes to avoid interrupting traffic.

#### Real client IP

The example values disable forwarded-header processing (`forwardProxy: false`). After restricting backend access to trusted proxies and sanitizing incoming headers as described below, opt in through chart values:

```yaml
forwardProxy: true
ingressAnnotations: {}
```

`forwardProxy` sets `CLOUDBEAVER_APP_FORWARD_PROXY` on the Team Edition web application. Set it to `false` to disable forwarded-header processing. Omitting it preserves the image/configuration default; old values files keep their previous behavior. It does not change the configuration of the separate DC/RM/QM/TM services.

`ingressAnnotations` adds or overrides annotations for the selected controller without duplicate keys. It applies to both the web and backend Ingress resources. For example:

```yaml
ingressController: aws-alb
ingressAnnotations:
  alb.ingress.kubernetes.io/load-balancer-attributes: "routing.http.xff_header_processing.mode=append"
```

The chart configures the application and its Ingress resources, not an external ingress controller or its Service. Configure that upstream separately:

| Traffic path | Required upstream configuration |
| --- | --- |
| k3s ServiceLB or source-preserving L4 LB → ingress | Preserve source IP; use `externalTrafficPolicy: Local` on the ingress controller's external Service where needed. Send traffic only to nodes with ready local ingress endpoints. |
| ALB → application | Forward `X-Forwarded-For` (ALB defaults to append mode). `externalTrafficPolicy: Local` does not recover the client IP from ALB connections. |
| ALB / trusted HTTP proxy → ingress | In the F5 controller ConfigMap, set `real-ip-header: "X-Forwarded-For"` and `real-ip-recursive: "true"`. Restrict `set-real-ip-from` to trusted upstream ranges. |
| NLB → ingress | For instance targets, preserve source IP and avoid Service SNAT (usually `Local`). For IP targets, check `preserve_client_ip.enabled` and network support. Alternatively, enable PROXY protocol v2 on both NLB and ingress. |

**Trust boundary:** enable `forwardProxy` only when backend access is restricted to trusted proxies (network policy/firewall/security groups). The chart does not enforce this restriction. The first trusted HTTP proxy must remove client-supplied `Forwarded` and `X-Forwarded-*` headers and construct authoritative values; subsequent proxies must trust only known upstreams. ALB append mode alone does not sanitize a forged leading `X-Forwarded-For` entry: use a sanitizing trusted edge if clients can supply these headers. Never trust arbitrary source CIDRs. If the upstream has already lost the IP without forwarding it, the chart cannot recover it.

After deployment, make a fresh request/session and compare the expected public client IP with ingress access logs and QM audit records. A node/pod address indicates source-IP loss upstream. Also verify that forged forwarded headers do not change the recorded IP and that direct backend access is blocked.

#### AWS ALB configuration

If you want to use AWS Application Load Balancer as ingress controller, [follow this instruction](../AWS/aws-eks/README.md#aws-alb-configuration-for-kubernetes-deployment).

#### Clouds volumes configuration

- [AWS](../AWS/aws-eks/README.md#aws-volumes-configuration-for-kubernetes-deployment)
- [Google Cloud](../GCP/gke/README.md)
- [Azure](../Azure/aks/README.md)

### Backup and Restore

Backup and restore procedures are outlined in [a separate document](Backup-and-Restore.md).
