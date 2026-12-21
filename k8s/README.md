## Team Edition Helm chart for Kubernetes

- [Minimum requirements](#minimum-requirements)
  - [Supported Ingress Controllers](#supported-ingress-controllers)
- [User and permissions changes](#user-and-permissions-changes)
- [Deployment](#deployment)
  - [How to run services](#how-to-run-services)
  - [Version update](#version-update-procedure)
- [Additional configuration](#additional-configuration)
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

Install one controller and set `ingressController` in `values.yaml` to match it:

* **nginx** (default) - [F5 NGINX Ingress Controller OSS](https://docs.nginx.com/nginx-ingress-controller/install/helm/) with NGINX 1.29.6 or later. Set its class in `nginxIngressClass`.
* **haproxy** - [HAProxy Ingress](https://haproxy-ingress.github.io/docs/getting-started/), or the built-in router on [OpenShift](#openshift-deployment).
* **envoy** - [Envoy Gateway](https://gateway.envoyproxy.io/docs/tasks/quickstart/) with the experimental Gateway API CRDs. Set its class in `envoyGatewayClass`. `ingressAnnotations` do not apply.
* **aws-alb** - [AWS Load Balancer Controller](../AWS/aws-eks/README.md#aws-alb-configuration-for-kubernetes-deployment).

To install the default controller:

```sh
helm install f5-nginx oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 --namespace nginx-ingress --create-namespace \
  --set-string controller.config.entries.http2=true
```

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
  - Point `cloudbeaverBaseDomain` to the load balancer. For Envoy, use the Gateway address after deployment.
  - Generate internal services certificates:  
     On Linux or macOS, run the script to prepare services certificates:   
       `./services-certs-generator.sh`
  - If you set the *HTTPS* endpoint scheme, then create a valid TLS certificate for the domain endpoint `cloudbeaverBaseDomain` and place it into `k8s/cbte/ingressSsl`:  
    - Certificate: `ingressSsl/fullchain.pem`  
    - Private Key: `ingressSsl/privkey.pem`
6. Deploy Team Edition with Helm: `helm install cloudbeaver-te ./ --values ./values.yaml`

#### Version update procedure

**If you use community `ingress-nginx`:** [migrate to F5](https://docs.nginx.com/nginx-ingress-controller/install/migrate-ingress-nginx/) or another controller first. For F5, replace `nginx.ingress.kubernetes.io/*` keys in `ingressAnnotations` with [`nginx.org/*` keys](https://docs.nginx.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-annotations/). F5 rejects the whole Ingress if one value is invalid.

Keep your existing `values.yaml` and database PVC. Do not copy the new `values.yaml.example` over it. The example selects PostgreSQL 18 for new installations; a chart without `postgres.image` keeps PostgreSQL 13. Changing the image does not migrate an existing database.

1. Change directory to `team-edition-deploy/k8s/cbte`.
2. Update your deployment files:
   - Fetch the latest changes: `git fetch`.
   - Switch to the deployment branch or exact Git tag, for example `git checkout 26.3.0`.
3. Set `cloudbeaver.imageTag` in `values.yaml` to `"26.3"` for the newest image in that release line, or to a full tag such as `"26.3.0.1"` to pin an exact release. `26.3` is an image tag, not a Git ref. Set `cloudbeaver.pullPolicy` to `Always` when using a rolling tag.
4. Upgrade the cluster: `helm upgrade cloudbeaver-te ./ --values ./values.yaml`.

Run the Helm upgrade even if the rolling tag hasn’t changed. The chart refreshes the Team Edition pods so they pull the current images.

### Additional configuration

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

The chart detects OpenShift automatically. If you run `helm template` without a cluster, add `--api-versions route.openshift.io/v1`.

#### Digital Ocean proxy configuration

For a managed DigitalOcean load balancer, enable PROXY protocol on both the load balancer and ingress controller. These settings do not apply to k3s ServiceLB (Klipper).

In the ingress controller Service annotations:

- `service.beta.kubernetes.io/do-loadbalancer-enable-proxy-protocol: "true"`
- `service.beta.kubernetes.io/do-loadbalancer-hostname: "cloudbeaverBaseDomain"`

In the F5 controller ConfigMap, set `proxy-protocol: "true"`, `real-ip-header: "proxy_protocol"` and `set-real-ip-from` to the load balancer ranges.

#### Real client IP

Set `forwardProxy: true` to read the client IP from forwarded headers. The example values disable it. If you omit it, the image default applies.

**Enable it only if** clients cannot bypass your trusted proxies, and the first proxy overwrites client-supplied `Forwarded` and `X-Forwarded-*` headers. Otherwise, clients can forge their IP.

| Controller | Client-supplied headers |
| --- | --- |
| `nginx` | Not removed by default. Apply the settings below. |
| `haproxy` | Replaced. On OpenShift behind a trusted HTTP proxy, set `haproxy.router.openshift.io/set-forwarded-headers: "append"`. |
| `envoy` | Replaced. Behind another HTTP proxy, the client IP is lost. |
| `aws-alb` | ALB appends to `X-Forwarded-For`. Remove forged values before ALB. |

For F5 as the first proxy, set `controller.enableSnippets=true` and the ConfigMap key `disable-forwarded-headers: "true"` in the F5 chart. Both affect every Ingress of the controller. Then set in `values.yaml`:

```yaml
forwardProxy: true
ingressAnnotations:
  nginx.org/proxy-set-headers: "X-Forwarded-For: ${remote_addr},X-Forwarded-Host: ${host},X-Forwarded-Port: ${server_port},X-Forwarded-Proto: ${scheme},Forwarded:"
```

If a load balancer or proxy is in front of the controller:

- **Network load balancer:** preserve the source IP (`externalTrafficPolicy: Local` on the controller Service), or enable PROXY protocol on both sides.
- **HTTP proxy before F5:** in the F5 ConfigMap, set `real-ip-header: "X-Forwarded-For"`, `real-ip-recursive: "true"` and `set-real-ip-from` to the proxy ranges.
- **TLS ends at that proxy:** also set `nginx.org/ssl-redirect: "false"` and `nginx.org/redirect-to-https: "true"` in `ingressAnnotations` to avoid a redirect loop.

`ingressAnnotations` adds or overrides annotations on the chart's Ingress resources. After deployment, send a request with a forged `X-Forwarded-For` and check the IP the application records.

#### AWS ALB configuration

If you want to use AWS Application Load Balancer as ingress controller, [follow this instruction](../AWS/aws-eks/README.md#aws-alb-configuration-for-kubernetes-deployment).

#### Clouds volumes configuration

- [AWS](../AWS/aws-eks/README.md#aws-volumes-configuration-for-kubernetes-deployment)
- [Google Cloud](../GCP/gke/README.md)
- [Azure](../Azure/aks/README.md)

### Backup and Restore

Backup and restore procedures are outlined in [a separate document](Backup-and-Restore.md).
