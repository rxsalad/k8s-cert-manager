# Kubernetes HTTPS with cert-manager and Gateway API

[中文文档 (Chinese)](README-CN.md)

## Table of Contents

- [Documentation and Resources](#documentation-and-resources)
- [Step 1: Install cert-manager](#step-1-install-cert-manager)
- [Step 2: Configure Cloudflare API Token](#step-2-configure-cloudflare-api-token)
- [Step 3: Create Kubernetes Secret](#step-3-create-kubernetes-secret)
- [Step 4: Configure Let's Encrypt ClusterIssuer](#step-4-configure-lets-encrypt-clusterissuer)
- [Step 5: Create a Certificate](#step-5-create-a-certificate)
- [Step 6: Deploy a Gateway Using the Certificate](#step-6-deploy-a-gateway-using-the-certificate)
  - [Ingress and Gateway API](#ingress-and-gateway-api)
  - [Deploy a Gateway](#deploy-a-gateway)
- [Step 7: Add a DNS Record in Cloudflare](#step-7-add-a-dns-record-in-cloudflare)
- [Step 8: Deploy an Application with an HTTPRoute](#step-8-deploy-an-application-with-an-httproute)
  - [Create the Application Deployment and Service](#create-the-application-deployment-and-service)
  - [Create an HTTPRoute](#create-an-httproute)
  - [Client Test](#client-test)

This document demonstrates how to deploy a production-style HTTPS ingress architecture on Kubernetes using:

- cert-manager for automated TLS certificate lifecycle management
- Cloudflare DNS-01 challenge integration
- Let's Encrypt ACME certificates
- Cilium Gateway API implementation
- Kubernetes Gateway API for modern HTTP traffic management

The final architecture provides:

- Automatic TLS certificate issuance
- Automatic certificate renewal before expiration
- HTTPS termination at the Kubernetes Gateway
- L7 HTTP routing using HTTPRoute
- High-performance networking using Cilium eBPF datapath


## Documentation and Resources

- [Installation: cert-manager official installation guide](https://cert-manager.io/docs/installation/kubectl/#steps)
- [Cloudflare: Account API Tokens documentation](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)

## Step 1: Install cert-manager

Follow [the official cert-manager installation guide](https://cert-manager.io/docs/installation/kubectl/#steps) and deploy cert-manager using the Kubernetes manifest. The installation creates the required Kubernetes resources, including:

- The cert-manager namespace
- cert-manager Custom Resource Definitions (CRDs), such as Certificate, Issuer, ClusterIssuer, Order, and Challenge
- Service accounts, RBAC roles, and role bindings
- Services and deployments for cert-manager components
- Webhook configurations for resource validation

```
# kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.1/cert-manager.yaml

namespace/cert-manager created
customresourcedefinition.apiextensions.k8s.io/challenges.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/orders.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificaterequests.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/issuers.cert-manager.io created
serviceaccount/cert-manager-cainjector created
serviceaccount/cert-manager created
serviceaccount/cert-manager-webhook created
clusterrole.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrole.rbac.authorization.k8s.io/cert-manager-cluster-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-edit created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrole.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
role.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
role.rbac.authorization.k8s.io/cert-manager:leaderelection created
role.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
rolebinding.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
service/cert-manager-cainjector created
service/cert-manager created
service/cert-manager-webhook created
deployment.apps/cert-manager-cainjector created
deployment.apps/cert-manager created
deployment.apps/cert-manager-webhook created
mutatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created

# kubectl delete -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.1/cert-manager.yaml
```

The deployment creates the following components in the cert-manager namespace:

- **cert-manager**: The main controller responsible for certificate lifecycle management. It watches cert-manager CRDs, and reconciles their desired state. It communicates with ACME providers such as Let's Encrypt, handles DNS-01/HTTP-01 challenges, and creates or renews Kubernetes TLS Secrets containing certificates and private keys.

- **cert-manager-webhook**: Validates cert-manager custom resources before they are accepted by the Kubernetes API server.

- **cert-manager-cainjector**: Injects CA certificates into webhook and API resources to enable secure TLS communication.

Together, these components provide automated TLS certificate provisioning, management, and renewal within Kubernetes, allowing workloads to automatically obtain, use, and maintain trusted certificates throughout their lifecycle.

``` bash
# kubectl -n cert-manager get all
NAME                                      READY   STATUS    RESTARTS   AGE     IP            NODE                 NOMINATED NODE   READINESS GATES
cert-manager-75b96c9588-z2tfn             1/1     Running   0          8m46s   10.135.0.53   rs-cpu-pool-37i198   <none>           <none>
cert-manager-cainjector-b644b66f7-pq2m2   1/1     Running   0          8m47s   10.135.0.62   rs-cpu-pool-37i198   <none>           <none>
cert-manager-webhook-76d97df888-8l5bf     1/1     Running   0          8m46s   10.135.0.67   rs-cpu-pool-37i198   <none>           <none>

NAME                              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)            AGE
service/cert-manager              ClusterIP   10.134.50.253   <none>        9402/TCP           8m15s
service/cert-manager-cainjector   ClusterIP   10.134.47.18    <none>        9402/TCP           8m15s
service/cert-manager-webhook      ClusterIP   10.134.56.18    <none>        443/TCP,9402/TCP   8m15s

NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cert-manager              1/1     1            1           8m14s
deployment.apps/cert-manager-cainjector   1/1     1            1           8m15s
deployment.apps/cert-manager-webhook      1/1     1            1           8m14s

NAME                                                DESIRED   CURRENT   READY   AGE
replicaset.apps/cert-manager-75b96c9588             1         1         1       8m14s
replicaset.apps/cert-manager-cainjector-b644b66f7   1         1         1       8m15s
replicaset.apps/cert-manager-webhook-76d97df888     1         1         1       8m14s
```

##  Step 2: Configure Cloudflare API Token

cert-manager uses the Cloudflare API to complete DNS-01 ACME challenges. During certificate issuance, cert-manager creates temporary DNS TXT records:

```
_acme-challenge.<domain>
```

Let's Encrypt validates these records to prove domain ownership.

[Navigate to Cloudflare](https://dash.cloudflare.com/) → Manage Account → Account API Tokens and create a new API token with the following settings:

``` yaml
Domain: rshue.com
Permission policies: Zone Read, DNS Write
Token expiration: No expiration
```

## Step 3: Create Kubernetes Secret 

Create a Secret named **cloudflare-api-token** in the cert-manager namespace and store the Cloudflare API token under the key **api-token**.

This Secret is used by cert-manager to authenticate with the Cloudflare API when performing DNS-01 ACME challenges. During certificate issuance, cert-manager reads this token to create and remove the required _acme-challenge TXT DNS records in Cloudflare, allowing Let's Encrypt to verify domain ownership.

``` bash
# kubectl create secret generic cloudflare-api-token --namespace cert-manager --from-literal=api-token='cfat_***********'
secret/cloudflare-api-token created

# kubectl delete secret cloudflare-api-token

# kubectl -n cert-manager get secret
NAME                   TYPE     DATA   AGE
cloudflare-api-token   Opaque   1      8m

# kubectl -n cert-manager describe secret cloudflare-api-token
Name:         cloudflare-api-token
Namespace:    cert-manager
Labels:       <none>
Annotations:  <none>
Type:  Opaque
Data
====
api-token:  53 bytes

# kubectl -n cert-manager get secret cloudflare-api-token -o jsonpath='{.data.api-token}' | base64 -d
```

## Step 4: Configure Let's Encrypt ClusterIssuer

A ClusterIssuer defines how certificates are issued. Unlike an Issuer, a ClusterIssuer is cluster-scoped and can be referenced by Certificate resources in any namespace.

Create the K8S manifest ([cert-manager/clusterissuer.yaml](cert-manager/clusterissuer.yaml)):

``` yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer # A ClusterIssuer is referenced (used) whenever a certificate is issued or renewed.
metadata:
  name: letsencrypt-dns
spec:
  acme: # ACME protocol is used for automated certificate issuance
    email: <your-email> # Contact email for the ACME account. cert-manager automatically creates the account; no manual registration with Let's Encrypt is required.

    # Let's Encrypt production ACME endpoint 
    server: https://acme-v02.api.letsencrypt.org/directory # limits of 50 certs per registered domain per week, switch to staging server for testing to avoid hitting this limit

    # Use the staging endpoint for testing to avoid rate limits
    # Certificates issued by the staging environment are not publicly trusted and will be rejected by browsers.
    # server: https://acme-staging-v02.api.letsencrypt.org/directory 

    # K8S Secret where cert-manager stores the ACME account private key.
    # This key identifies the ACME account used to communicate with Let's Encrypt, it is managed by cert-manager and is not used by application workloads.
    privateKeySecretRef:
      name: letsencrypt-account-key # Represents your account

    solvers: # Verify domain ownership by solving a DNS-01 challenge using Cloudflare
    - dns01:
        cloudflare:
          apiTokenSecretRef:
            name: cloudflare-api-token
            key: api-token
```

This configuration creates a Let's Encrypt ACME issuer that uses the DNS-01 challenge with Cloudflare to verify domain ownership. During certificate issuance, cert-manager uses the Cloudflare API token stored in the cloudflare-api-token Secret to create the required _acme-challenge TXT DNS records. After Let's Encrypt validates the DNS record, cert-manager stores the issued certificate and private key in a Kubernetes TLS Secret.

Apply the ClusterIssuer:

``` bash
# kubectl apply -f cert-manager/clusterissuer.yaml 
clusterissuer.cert-manager.io/letsencrypt-dns created

# kubectl delete -f cert-manager/clusterissuer.yaml 

# kubectl get clusterissuer 
NAME              READY   AGE
letsencrypt-dns   True    19s

# kubectl -n cert-manager get secret
NAME                      TYPE     DATA   AGE
cert-manager-webhook-ca   Opaque   3      3h3m
cloudflare-api-token      Opaque   1      3h4m
letsencrypt-account-key   Opaque   1      11m
```

The ClusterIssuer letsencrypt-dns has been successfully created and registered with the Let's Encrypt ACME server. cert-manager generated and stored the ACME account private key in the letsencrypt-account-key Secret and is configured to use the DNS-01 challenge with Cloudflare through the cloudflare-api-token Secret. The issuer is ready to process certificate requests. 

The Cloudflare API credentials will be validated when cert-manager performs the first DNS-01 challenge and attempts to create the required _acme-challenge TXT record.

``` bash
# kubectl describe clusterissuer letsencrypt-dns
Name:         letsencrypt-dns
Namespace:    
Labels:       <none>
Annotations:  <none>
API Version:  cert-manager.io/v1
Kind:         ClusterIssuer
Metadata:
  Creation Timestamp:  2026-08-02T21:21:21Z
  Generation:          1
  Resource Version:    1919911
  UID:                 9a3df56c-490f-4467-81e2-a15bd6cc808b
Spec:
  Acme:
    Email:  <your-email>
    Private Key Secret Ref:
      Name:  letsencrypt-account-key
    Server:  https://acme-v02.api.letsencrypt.org/directory
    Solvers:
      dns01:
        Cloudflare:
          API Token Secret Ref:
            Key:   api-token
            Name:  cloudflare-api-token
Status:
  Acme:
    Last Private Key Hash:  ****************
    Last Registered Email:  <your-email>
  Conditions:
    Last Transition Time:  2026-08-02T21:21:21Z
    Message:               The ACME account was registered with the ACME server
    Observed Generation:   1
    Reason:                ACMEAccountRegistered
    Status:                True
    Type:                  Ready
Events:                    <none>
```

## Step 5: Create a Certificate

Create the K8S manifest ([cert-manager/certificate.yaml](cert-manager/certificate.yaml)):

``` yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: rshue-com-cert
  namespace: default
spec:
  secretName: rshue-com-tls # tls.crt and tls.key will be stored in this secret
  issuerRef:
    name: letsencrypt-dns # A ClusterIssuer
    kind: ClusterIssuer
  dnsNames:
  - rshue.com
  - "*.rshue.com"
```

The Certificate resource requests and manages a TLS certificate for rshue.com and all its subdomains. It uses the letsencrypt-dns ClusterIssuer, which issues certificates through Let's Encrypt using the DNS-01 challenge with Cloudflare.

Apply the Certificate:

``` bash
# kubectl apply -f cert-manager/certificate.yaml
certificate.cert-manager.io/rshue-com-cert created

# kubectl get order
NAME                         STATE     AGE
rshue-com-cert-1-888841223   pending   22s

# kubectl get challenge
NAME                                    STATE     DOMAIN      AGE
rshue-com-cert-1-888841223-1344505179   pending   rshue.com   28s
rshue-com-cert-1-888841223-3475974888             rshue.com   28s

# kubectl get certificate rshue-com-cert
NAME             READY   SECRET          AGE
rshue-com-cert   False   rshue-com-tls   45s

# kubectl get challenge
NAME                                    STATE     DOMAIN      AGE
rshue-com-cert-1-888841223-1344505179   valid     rshue.com   118s
rshue-com-cert-1-888841223-3475974888   pending   rshue.com   118s

# kubectl get order
NAME                         STATE   AGE
rshue-com-cert-1-888841223   valid   3m55s

# kubectl get challenge
No resources found in default namespace.

# kubectl get certificate rshue-com-cert
NAME             READY   SECRET          AGE
rshue-com-cert   True    rshue-com-tls   2m55s

# kubectl describe certificate rshue-com-cert
```

The certificate issuance workflow completed successfully. After the Certificate resource was created, cert-manager generated an ACME Order and two DNS-01 Challenge resources to validate the requested domains: rshue.com and *.rshue.com.

Once validation completed, cert-manager obtained the TLS certificate from Let's Encrypt and stored the certificate chain and private key in the Kubernetes Secret rshue-com-tls. This Secret contains tls.crt (certificate chain) and tls.key (private key), which can be consumed by Kubernetes workloads such as Gateway or Ingress controllers to enable HTTPS.

cert-manager continuously monitors certificate expiration and automatically renews certificates before they expire. The rshue-com-tls Secret stores the issued certificate and private key, and the current certificate is valid from August 2, 2026 to October 31, 2026.

Before the certificate expires, cert-manager starts a new renewal workflow by creating an ACME Order, completing the DNS-01 challenge through Cloudflare, obtaining a renewed certificate from Let's Encrypt, and updating the existing rshue-com-tls Secret in place with the new tls.crt and tls.key data.

Kubernetes components such as Gateway and Ingress controllers typically watch referenced TLS Secrets and automatically reload updated certificates. However, applications that consume the TLS Secret directly are responsible for detecting certificate changes and reloading their TLS configuration. 

``` bash
# kubectl get secret rshue-com-tls
NAME            TYPE                DATA   AGE
rshue-com-tls   kubernetes.io/tls   2      8m38s

# kubectl describe secret rshue-com-tls

# kubectl get secret rshue-com-tls -o jsonpath='{.data.tls\.crt}' \
| base64 -d \
| openssl x509 -noout -text \
| grep -E "Subject:|DNS:|Not After|Not Before"

Not Before: Aug  2 20:52:54 2026 GMT
Not After : Oct 31 20:52:53 2026 GMT
Subject: CN = rshue.com
DNS: *.rshue.com, DNS:rshue.com
```

So far, three Secrets have been created:

- **cert-manager/cloudflare-api-token**: Stores the Cloudflare API token used by cert-manager to authenticate with Cloudflare and create DNS-01 challenge TXT records for domain ownership validation.

- **cert-manager/letsencrypt-account-key**: Stores the ACME account private key automatically generated by cert-manager when registering with Let's Encrypt. It is managed internally by cert-manager and used to authenticate certificate issuance and renewal requests.

- **default/rshue-com-tls**: Stores the issued TLS certificate and private key for rshue.com and *.rshue.com. It contains tls.crt (certificate chain) and tls.key (private key), which are consumed by Kubernetes workloads such as Gateway or Ingress controllers to enable HTTPS.


## Step 6: Deploy a Gateway Using the Certificate

### Ingress and Gateway API 

**Ingress** is the traditional Kubernetes API for exposing HTTP/HTTPS services outside the cluster. It defines routing rules that map external requests, such as hostnames and URL paths, to Kubernetes Services, while an Ingress Controller (such as NGINX or Traefik) implements the routing logic and forwards traffic.

A typical traffic flow is:

```
External Client → Load Balancer → NodePort → Ingress Controller Pod → Service → Pods
```

In traditional deployments, the Load Balancer forwards traffic to Kubernetes nodes through a NodePort, which then routes traffic to the Ingress Controller. In modern cloud environments, some Load Balancers support VPC-native routing and can directly target Pod IPs, bypassing the NodePort layer.

The Kubernetes Service provides service discovery, stable virtual addressing, and load balancing to backend Pods. Depending on the Ingress Controller configuration, traffic may also be routed directly to Pod endpoints. However, Ingress provides only basic routing capabilities and often relies on controller-specific annotations to support advanced features.

**Gateway API** is the next-generation Kubernetes networking API designed to extend and improve upon Ingress with a more flexible, role-oriented model. It separates infrastructure responsibilities (Gateway) from application routing configuration (HTTPRoute) and provides native support for advanced capabilities such as traffic splitting, header-based routing, TCP/UDP routing, and multi-team management.

**Gateway API and its implementations**

Gateway API itself is only an official Kubernetes API specification (resource definitions and behavior contracts); it does not include a concrete implementation. Which controller implements it is determined by the **GatewayClass** referenced in `spec.gatewayClassName`. This is similar to how Ingress relies on an Ingress Controller (such as NGINX or Traefik), but the separation of specification and implementation is more thorough: resources such as Gateway and HTTPRoute are implementation-agnostic, and switching implementations only requires changing `gatewayClassName`, while application-side routing configuration (HTTPRoute) can be kept as is.

Common implementations include Cilium (eBPF + Envoy), Istio, Envoy Gateway, NGINX, Traefik, and cloud providers (GKE, AWS, etc.).

This document uses the Cilium implementation: the `cilium` GatewayClass (controller `io.cilium/gateway-controller`) is installed together with Cilium (with Gateway API enabled). Its distinguishing feature is that L3/L4 forwarding is handled in the kernel by eBPF, and Envoy is only used when L7 processing such as TLS termination or HTTP routing is required.

With eBPF-based solutions such as Cilium, Gateway API can leverage an optimized data path:

```
External Traffic → Load Balancer → (NodePort or VPC-native Routing) → eBPF Datapath (Node) → Envoy (for L7 features when required) → Podss
```

This approach enables high-performance packet processing through eBPF while using Envoy only when Layer 7 capabilities, such as HTTP routing, TLS termination, or advanced traffic policies, are required. It reduces unnecessary proxy overhead while maintaining advanced routing and traffic management capabilities.

``` bash
# kubectl get crds | grep gateway
ciliumgatewayclassconfigs.cilium.io                                 2026-07-29T22:57:44Z
gatewayclasses.gateway.networking.k8s.io                            2026-07-29T22:57:21Z
gateways.gateway.networking.k8s.io                                  2026-07-29T22:57:21Z
grpcroutes.gateway.networking.k8s.io                                2026-07-29T22:57:21Z
httproutes.gateway.networking.k8s.io                                2026-07-29T22:57:21Z
referencegrants.gateway.networking.k8s.io                           2026-07-29T22:57:21Z
tlsroutes.gateway.networking.k8s.io                                 2026-07-29T22:57:21Z
```

### Deploy a Gateway

Create the K8S manifest ([cert-manager/gateway.yaml](cert-manager/gateway.yaml)):

``` yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: tls-gateway
spec:
  gatewayClassName: cilium
  listeners:
  
  - name: https-listener
    protocol: HTTPS
    port: 443
    hostname: "test.rshue.com"
    tls:
      certificateRefs:
       - kind: Secret
         name: rshue-com-tls
```

This Gateway resource defines a Cilium-managed HTTPS entry point for external traffic into the Kubernetes cluster. It creates an HTTPS listener on port 443 for the hostname test.rshue.com and uses the TLS certificate stored in the Kubernetes Secret rshue-com-tls for TLS termination.

The gatewayClassName: cilium field instructs Kubernetes to use the Cilium Gateway API controller to provision and manage this Gateway. Cilium configures the required networking datapath and Envoy proxy (when Layer 7 processing is required) to handle incoming HTTPS traffic.

The Gateway only defines the network entry point and listener configuration. Application-specific routing rules are configured separately through resources such as HTTPRoute, which attach to this Gateway and forward requests to backend Services.

Apply the Gateway:

```
# kubectl apply -f cert-manager/gateway.yaml
gateway.gateway.networking.k8s.io/tls-gateway created

# The PROGRAMMED=True status indicates that the Cilium Gateway controller successfully configured the Gateway and that an external address has been assigned.
# kubectl get gateway
NAME          CLASS    ADDRESS         PROGRAMMED   AGE
tls-gateway   cilium   168.144.52.24   True         157m

# kubectl describe gateway tls-gateway

# The GatewayClass determines which controller implementation manages the Gateway. Here, io.cilium/gateway-controller indicates that Cilium is responsible for provisioning the Gateway.
# kubectl get gatewayclass
NAME     CONTROLLER                     ACCEPTED   AGE
cilium   io.cilium/gateway-controller   True       4d2h

# kubectl get all
NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)         AGE
service/cilium-gateway-tls-gateway   LoadBalancer   10.134.46.229   168.144.52.24   443:30852/TCP   12s
service/kubernetes                   ClusterIP      10.134.32.1     <none>          443/TCP         3d23h
```

When a Gateway with gatewayClassName - cilium is created, the Cilium Gateway controller reconciles the Gateway resource and automatically creates a Kubernetes LoadBalancer Service (cilium-gateway-tls-gateway). The Kubernetes Cloud Controller Manager (CCM) then communicates with the underlying cloud provider to provision an external load balancer and assigns the external IP address (168.144.52.24) to the Service.

## Step 7: Add a DNS Record in Cloudflare

Configure a DNS record in Cloudflare to point the application hostname to the external IP address assigned to the LoadBalancer Service.

After the DNS record propagates, verify the hostname resolution:

``` bash
# nslookup test.rshue.com
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	test.rshue.com
Address: 168.144.52.24
```

## Step 8: Deploy an Application with an HTTPRoute

The Gateway provides the external HTTPS entry point, while the HTTPRoute defines how incoming HTTP requests are matched and forwarded to backend Services. 

In this example, we deploy an application, expose it through a ClusterIP Service, and configure an HTTPRoute to forward requests with the /hc path prefix to the application.

### Create the Application Deployment and Service

Create the K8S manifest ([cert-manager/myapp.yaml](cert-manager/myapp.yaml)):

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: myapp
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: misc
        image: docker.io/saladtechnologies/misc:0.0.2-k8s
        imagePullPolicy: Always 
        # command: ["sleep", "infinity"]
        ports:
        - containerPort: 8888
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
    - protocol: TCP    # SVC:80 -> Pod IP:8888
      port: 80         # Service port 
      targetPort: 8888 # Container port
```

Deploy the application:

``` bash
# kubectl apply -f cert-manager/myapp.yaml 
deployment.apps/myapp created
service/myapp-svc created

# kubectl delete -f cert-manager/myapp.yaml 

# kubectl get all
NAME                     READY   STATUS    RESTARTS   AGE    IP             NODE                 NOMINATED NODE   READINESS GATES
myapp-64c8ff8664-2ldmx   1/1     Running   0          133m   10.135.1.204   rs-cpu-pool-37zxhl   <none>           <none>
myapp-64c8ff8664-pzs7c   1/1     Running   0          133m   10.135.0.99    rs-cpu-pool-37i198   <none>           <none>

NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)         AGE
service/myapp-svc                    ClusterIP      10.134.36.77    <none>          80/TCP          29s

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/myapp   2/2     2            2           29s

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/myapp-64c8ff8664   2         2         2       29s

# kubectl get nodes -o wide
NAME                        STATUS   ROLES    AGE     VERSION   INTERNAL-IP   EXTERNAL-IP      OS-IMAGE                       KERNEL-VERSION                CONTAINER-RUNTIME
rs-cpu-pool-37i198          Ready    <none>   4d4h    v1.36.0   10.134.0.3    168.144.58.174   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-cpu-pool-37zxhl          Ready    <none>   9h      v1.36.0   10.134.0.6    168.144.61.174   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-mn-mi355x8-pool-3708jg   Ready    <none>   2d12h   v1.36.0   10.134.0.5    168.144.61.118   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-mn-mi355x8-pool-37i19u   Ready    <none>   4d4h    v1.36.0   10.134.0.4    168.144.58.88    Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
```

### Create an HTTPRoute

Create the K8S manifest ([cert-manager/http_route.yaml](cert-manager/http_route.yaml)):

``` yaml
---
apiVersion: gateway.networking.k8s.io/v1beta1
kind: HTTPRoute
metadata:
  name: myapp-hc-route
  namespace: default
spec:
  parentRefs:
    - name: tls-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: "/hc"
      backendRefs:
        - name: myapp-svc
          port: 80
```

The HTTPRoute resource defines Layer 7 routing rules for the Gateway API. It attaches to the `tls-gateway` and routes incoming HTTPS requests with the `/hc` path prefix to the backend Kubernetes Service.

Apply the HTTPRoute:

``` bash
# kubectl apply -f cert-manager/http_route.yaml 
httproute.gateway.networking.k8s.io/myapp-hc-route configured

# kubectl delete -f cert-manager/http_route.yaml 

# kubectl get httproute
NAME             HOSTNAMES   AGE
myapp-hc-route               72s
```


### Client Test

Verify end-to-end connectivity through the Gateway, HTTPRoute, Service, and application Pods:


``` bash
# curl https://test.rshue.com/hc
{"STATUS":"machine_id:047c399f-a9f4-46e7-a921-88cf659fa1a1, hc:7, prediction:0"}

# curl https://test.rshue.com/hc
{"STATUS":"machine_id:26058f4e-53f7-40f0-abad-59a07d5ccd98, hc:7, prediction:0"}

# curl https://test.rshue.com/hc
{"STATUS":"machine_id:26058f4e-53f7-40f0-abad-59a07d5ccd98, hc:8, prediction:0"}

# curl https://test.rshue.com/hc
{"STATUS":"machine_id:047c399f-a9f4-46e7-a921-88cf659fa1a1, hc:8, prediction:0"}
```

When a client sends a request to https://test.rshue.com/hc, the request is first directed to the external load balancer created for the Gateway. The load balancer forwards the request to the Cilium Gateway running on one of the cluster nodes, where the eBPF datapath handles packet processing and Envoy performs Layer 7 processing, such as TLS termination and HTTP routing.

The routing rules defined by the HTTPRoute resource instruct the Gateway to forward requests matching the /hc path to the myapp-svc Kubernetes Service. Cilium then uses its eBPF-based service load balancer to select one of the available backend Pods, which may reside on the local node or on another node in the cluster. Finally, the request is delivered to the selected application Pod on port 8888.

**Request Flow:**

``` yaml
https://test.rshue.com/hc
        |
        v
Cloud Load Balancer
        |
        v
Cilium Gateway
(eBPF + Envoy)
        |
        |  Routing rules from HTTPRoute
        v
Kubernetes Service (myapp-svc:80)
        |
        v
eBPF Service Load Balancer
        |
        v
myapp Pods:8888
```



