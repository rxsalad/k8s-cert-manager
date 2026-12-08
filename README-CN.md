# Kubernetes HTTPS:cert-manager 与 Gateway API

[English Documentation](README.md)

## 目录

- [文档与资源](#文档与资源)
- [第 1 步:安装 cert-manager](#第-1-步安装-cert-manager)
- [第 2 步:配置 Cloudflare API Token](#第-2-步配置-cloudflare-api-token)
- [第 3 步:创建 Kubernetes Secret](#第-3-步创建-kubernetes-secret)
- [第 4 步:配置 Let's Encrypt ClusterIssuer](#第-4-步配置-lets-encrypt-clusterissuer)
- [第 5 步:创建 Certificate](#第-5-步创建-certificate)
- [第 6 步:使用该证书部署 Gateway](#第-6-步使用该证书部署-gateway)
  - [Ingress 与 Gateway API](#ingress-与-gateway-api)
  - [部署 Gateway](#部署-gateway)
- [第 7 步:在 Cloudflare 添加 DNS 记录](#第-7-步在-cloudflare-添加-dns-记录)
- [第 8 步:部署应用并配置 HTTPRoute](#第-8-步部署应用并配置-httproute)
  - [创建应用 Deployment 和 Service](#创建应用-deployment-和-service)
  - [创建 HTTPRoute](#创建-httproute)
  - [客户端测试](#客户端测试)

本文档演示如何在 Kubernetes 上部署生产级 HTTPS 入口架构,使用以下组件:

- cert-manager:自动化 TLS 证书生命周期管理
- Cloudflare DNS-01 验证集成
- Let's Encrypt ACME 证书
- Cilium 的 Gateway API 实现
- Kubernetes Gateway API:现代化 HTTP 流量管理

最终架构提供:

- 自动签发 TLS 证书
- 证书到期前自动续期
- 在 Kubernetes Gateway 处终止 HTTPS
- 使用 HTTPRoute 进行 L7 HTTP 路由
- 基于 Cilium eBPF 数据面的高性能网络


## 文档与资源

- [安装:cert-manager 官方安装指南](https://cert-manager.io/docs/installation/kubectl/#steps)
- [Cloudflare:Account API Tokens 文档](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)

## 第 1 步:安装 cert-manager

按照 [cert-manager 官方安装指南](https://cert-manager.io/docs/installation/kubectl/#steps)使用 Kubernetes manifest 部署 cert-manager。安装会创建所需的 Kubernetes 资源,包括:

- cert-manager 命名空间
- cert-manager 自定义资源定义(CRD),如 Certificate、Issuer、ClusterIssuer、Order、Challenge
- Service account、RBAC 角色和角色绑定
- cert-manager 各组件的 Service 和 Deployment
- 用于资源校验的 Webhook 配置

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

部署在 cert-manager 命名空间中创建以下组件:

- **cert-manager**:主控制器,负责证书生命周期管理。它监听 cert-manager CRD 并将其实际状态调和至期望状态。它与 Let's Encrypt 等 ACME 服务商通信,处理 DNS-01/HTTP-01 验证,并创建或更新包含证书和私钥的 Kubernetes TLS Secret。

- **cert-manager-webhook**:在 Kubernetes API server 接受 cert-manager 自定义资源之前对其进行校验。

- **cert-manager-cainjector**:向 webhook 和 API 资源注入 CA 证书,以启用安全的 TLS 通信。

这些组件共同在 Kubernetes 内提供自动化的 TLS 证书签发、管理和续期,使工作负载在整个生命周期内自动获取、使用并维护受信任的证书。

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

##  第 2 步:配置 Cloudflare API Token

cert-manager 使用 Cloudflare API 完成 DNS-01 ACME 验证。在证书签发期间,cert-manager 会创建临时的 DNS TXT 记录:

```
_acme-challenge.<domain>
```

Let's Encrypt 通过校验这些记录来确认域名所有权。

[进入 Cloudflare](https://dash.cloudflare.com/) → Manage Account → Account API Tokens,创建一个新的 API token,设置如下:

``` yaml
Domain: rshue.com
Permission policies: Zone Read, DNS Write
Token expiration: No expiration
```

## 第 3 步:创建 Kubernetes Secret

在 cert-manager 命名空间创建名为 **cloudflare-api-token** 的 Secret,并将 Cloudflare API token 存储在键 **api-token** 下。

cert-manager 在执行 DNS-01 ACME 验证时,使用此 Secret 向 Cloudflare API 进行认证。在证书签发期间,cert-manager 读取该 token 来创建和删除 Cloudflare 中所需的 _acme-challenge TXT DNS 记录,从而让 Let's Encrypt 验证域名所有权。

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

## 第 4 步:配置 Let's Encrypt ClusterIssuer

ClusterIssuer 定义证书的签发方式。与 Issuer 不同,ClusterIssuer 是集群级资源,可被任意命名空间中的 Certificate 资源引用。

创建 K8S manifest([cert-manager/clusterissuer.yaml](cert-manager/clusterissuer.yaml)):

``` yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer # 每当证书被签发或续期时,都会引用(使用)ClusterIssuer。
metadata:
  name: letsencrypt-dns
spec:
  acme: # 使用 ACME 协议进行自动化证书签发
    email: <your-email> # ACME 账户的联系邮箱。cert-manager 会自动创建该账户,无需手动向 Let's Encrypt 注册。

    # Let's Encrypt 生产环境 ACME 端点
    server: https://acme-v02.api.letsencrypt.org/directory # 每个注册域名每周限 50 张证书;测试时请切换到 staging 端点以避免触发限制

    # 测试时使用 staging 端点以避免速率限制
    # staging 环境签发的证书不受公共信任,会被浏览器拒绝。
    # server: https://acme-staging-v02.api.letsencrypt.org/directory

    # cert-manager 存储 ACME 账户私钥的 K8S Secret。
    # 该私钥标识用于与 Let's Encrypt 通信的 ACME 账户,由 cert-manager 管理,应用程序工作负载不使用它。
    privateKeySecretRef:
      name: letsencrypt-account-key # 代表你的账户

    solvers: # 通过 Cloudflare 完成 DNS-01 验证来证明域名所有权
    - dns01:
        cloudflare:
          apiTokenSecretRef:
            name: cloudflare-api-token
            key: api-token
```

此配置创建一个 Let's Encrypt ACME issuer,使用 Cloudflare 的 DNS-01 验证来确认域名所有权。在证书签发期间,cert-manager 使用存储在 cloudflare-api-token Secret 中的 Cloudflare API token 创建所需的 _acme-challenge TXT DNS 记录。Let's Encrypt 校验 DNS 记录后,cert-manager 将签发的证书和私钥存入 Kubernetes TLS Secret。

应用 ClusterIssuer:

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

ClusterIssuer letsencrypt-dns 已成功创建并注册到 Let's Encrypt ACME 服务器。cert-manager 生成并将 ACME 账户私钥存储在 letsencrypt-account-key Secret 中,并配置为通过 cloudflare-api-token Secret 使用 Cloudflare 的 DNS-01 验证。该 issuer 已准备好处理证书请求。

Cloudflare API 凭证将在 cert-manager 执行第一次 DNS-01 验证并尝试创建所需的 _acme-challenge TXT 记录时被校验。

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

## 第 5 步:创建 Certificate

创建 K8S manifest([cert-manager/certificate.yaml](cert-manager/certificate.yaml)):

``` yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: rshue-com-cert
  namespace: default
spec:
  secretName: rshue-com-tls # tls.crt 和 tls.key 将存储在此 Secret 中
  issuerRef:
    name: letsencrypt-dns # 一个 ClusterIssuer
    kind: ClusterIssuer
  dnsNames:
  - rshue.com
  - "*.rshue.com"
```

该 Certificate 资源为 rshue.com 及其所有子域名请求并管理 TLS 证书。它使用 letsencrypt-dns ClusterIssuer,后者通过 Let's Encrypt 使用 Cloudflare 的 DNS-01 验证签发证书。

应用 Certificate:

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
NAME                         STATE     AGE
rshue-com-cert-1-888841223   valid   3m55s

# kubectl get challenge
No resources found in default namespace.

# kubectl get certificate rshue-com-cert
NAME             READY   SECRET          AGE
rshue-com-cert   True    rshue-com-tls   2m55s

# kubectl describe certificate rshue-com-cert
```

证书签发流程已成功完成。创建 Certificate 资源后,cert-manager 生成了一个 ACME Order 和两个 DNS-01 Challenge 资源,用于验证所请求的域名:rshue.com 和 *.rshue.com。

验证完成后,cert-manager 从 Let's Encrypt 获取 TLS 证书,并将证书链和私钥存储到 Kubernetes Secret rshue-com-tls 中。该 Secret 包含 tls.crt(证书链)和 tls.key(私钥),可被 Gateway 或 Ingress 控制器等 Kubernetes 工作负载使用以启用 HTTPS。

cert-manager 持续监控证书到期时间,并在证书过期前自动续期。rshue-com-tls Secret 存储已签发的证书和私钥,当前证书有效期自 2026 年 8 月 2 日至 2026 年 10 月 31 日。

在证书到期之前,cert-manager 会启动新的续期流程:创建 ACME Order、通过 Cloudflare 完成 DNS-01 验证、从 Let's Encrypt 获取续期证书,并就地更新现有的 rshue-com-tls Secret 中的 tls.crt 和 tls.key 数据。

Gateway 和 Ingress 控制器等 Kubernetes 组件通常会监听所引用的 TLS Secret 并自动加载更新后的证书。但是,直接使用 TLS Secret 的应用程序需要自行检测证书变更并重新加载其 TLS 配置。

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

至此,已创建三个 Secret:

- **cert-manager/cloudflare-api-token**:存储 cert-manager 用于向 Cloudflare 认证并创建 DNS-01 验证 TXT 记录的 Cloudflare API token,用于域名所有权验证。

- **cert-manager/letsencrypt-account-key**:存储 cert-manager 向 Let's Encrypt 注册时自动生成的 ACME 账户私钥。它由 cert-manager 内部管理,用于对证书签发和续期请求进行认证。

- **default/rshue-com-tls**:存储 rshue.com 和 *.rshue.com 的已签发 TLS 证书和私钥。它包含 tls.crt(证书链)和 tls.key(私钥),供 Gateway 或 Ingress 控制器等 Kubernetes 工作负载使用以启用 HTTPS。


## 第 6 步:使用该证书部署 Gateway

### Ingress 与 Gateway API

**Ingress** 是 Kubernetes 传统的对外暴露 HTTP/HTTPS 服务的 API。它定义将外部请求(如主机名和 URL 路径)映射到 Kubernetes Service 的路由规则,由 Ingress 控制器(如 NGINX 或 Traefik)实现路由逻辑并转发流量。

典型的流量路径为:

```
外部客户端 → 负载均衡器 → NodePort → Ingress 控制器 Pod → Service → Pod
```

在传统部署中,负载均衡器通过 NodePort 将流量转发到 Kubernetes 节点,再由节点路由到 Ingress 控制器。在现代云环境中,某些负载均衡器支持 VPC 原生路由,可以直接 targeting Pod IP,从而绕过 NodePort 层。

Kubernetes Service 提供服务发现、稳定的虚拟地址和到后端 Pod 的负载均衡。根据 Ingress 控制器的配置,流量也可能直接路由到 Pod endpoint。但 Ingress 仅提供基础路由能力,高级特性往往依赖控制器特定的 annotation。

**Gateway API** 是下一代 Kubernetes 网络 API,旨在以更灵活、面向角色的模型扩展并改进 Ingress。它将基础设施职责(Gateway)与应用路由配置(HTTPRoute)分离,并原生支持流量切分、基于 header 的路由、TCP/UDP 路由、多团队管理等高级能力。

**Gateway API 与它的实现**

Gateway API 本身只是一套 Kubernetes 官方 API 规范(资源定义和行为约定),并不包含具体实现。哪个控制器来实现由 `spec.gatewayClassName` 引用的 **GatewayClass** 决定——这与 Ingress 依赖 Ingress Controller(如 NGINX、Traefik)的模式类似,但把"规范与实现分离"做得更彻底:Gateway、HTTPRoute 等资源定义与实现无关,切换实现只需改 `gatewayClassName`,应用侧的路由配置(HTTPRoute)可以原样保留。

常见实现包括:Cilium(eBPF + Envoy)、Istio、Envoy Gateway、NGINX、Traefik,以及各云厂商(GKE、AWS 等)。

本文使用 Cilium 实现:`cilium` GatewayClass(controller 为 `io.cilium/gateway-controller`)随 Cilium(启用 Gateway API)一起安装。其特点是 L3/L4 转发在内核中由 eBPF 完成,仅在需要 TLS 终止、HTTP 路由等 L7 处理时才使用 Envoy。

借助 Cilium 等 eBPF 方案,Gateway API 可以使用优化的数据路径:

```
外部流量 → 负载均衡器 → (NodePort 或 VPC 原生路由) → eBPF 数据面(节点)→ Envoy(需要 L7 特性时)→ Pod
```

这种方式通过 eBPF 实现高性能报文处理,仅在需要七层能力(HTTP 路由、TLS 终止、高级流量策略)时才使用 Envoy。它在保持高级路由和流量管理能力的同时,减少了不必要的代理开销。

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

### 部署 Gateway

创建 K8S manifest([cert-manager/gateway.yaml](cert-manager/gateway.yaml)):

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

该 Gateway 资源定义了一个由 Cilium 管理的 HTTPS 入口,用于外部流量进入 Kubernetes 集群。它在 443 端口为主机名 test.rshue.com 创建 HTTPS 监听器,并使用存储在 Kubernetes Secret rshue-com-tls 中的 TLS 证书进行 TLS 终止。

gatewayClassName: cilium 字段指示 Kubernetes 使用 Cilium Gateway API 控制器来供给并管理此 Gateway。Cilium 会配置所需的网络数据路径以及(在需要七层处理时的)Envoy 代理,来处理进入的 HTTPS 流量。

Gateway 仅定义网络入口和监听器配置。应用特定的路由规则通过 HTTPRoute 等资源单独配置,这些资源附加到该 Gateway 并将请求转发到后端 Service。

应用 Gateway:

```
# kubectl apply -f cert-manager/gateway.yaml
gateway.gateway.networking.k8s.io/tls-gateway created

# PROGRAMMED=True 状态表明 Cilium Gateway 控制器已成功配置该 Gateway,并已分配外部地址。
# kubectl get gateway
NAME          CLASS    ADDRESS         PROGRAMMED   AGE
tls-gateway   cilium   168.144.52.24   True         157m

# kubectl describe gateway tls-gateway

# GatewayClass 决定由哪个控制器实现来管理 Gateway。此处 io.cilium/gateway-controller 表示 Cilium 负责供给该 Gateway。
# kubectl get gatewayclass
NAME     CONTROLLER                     ACCEPTED   AGE
cilium   io.cilium/gateway-controller   True       4d2h

# kubectl get all
NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)         AGE
service/cilium-gateway-tls-gateway   LoadBalancer   10.134.46.229   168.144.52.24   443:30852/TCP   12s
service/kubernetes                   ClusterIP       10.134.32.1     <none>        443/TCP         3d23h
```

当创建 gatewayClassName 为 cilium 的 Gateway 时,Cilium Gateway 控制器会调和该 Gateway 资源并自动创建一个 Kubernetes LoadBalancer Service(cilium-gateway-tls-gateway)。随后 Kubernetes Cloud Controller Manager(CCM)与底层云服务商通信,供给外部负载均衡器,并将外部 IP 地址(168.144.52.24)分配给该 Service。

## 第 7 步:在 Cloudflare 添加 DNS 记录

在 Cloudflare 中配置一条 DNS 记录,将应用主机名指向分配给 LoadBalancer Service 的外部 IP 地址。

DNS 记录生效后,验证主机名解析:

``` bash
# nslookup test.rshue.com
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	test.rshue.com
Address: 168.144.52.24
```

## 第 8 步:部署应用并配置 HTTPRoute

Gateway 提供外部 HTTPS 入口,而 HTTPRoute 定义进入的 HTTP 请求如何被匹配并转发到后端 Service。

本例中,我们部署一个应用,通过 ClusterIP Service 暴露它,并配置 HTTPRoute 将路径前缀为 /hc 的请求转发到该应用。

### 创建应用 Deployment 和 Service

创建 K8S manifest([cert-manager/myapp.yaml](cert-manager/myapp.yaml)):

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
      port: 80         # Service 端口
      targetPort: 8888 # 容器端口
```

部署应用:

``` bash
# kubectl apply -f cert-manager/myapp.yaml
deployment.apps/myapp created
service/myapp-svc created

# kubectl delete -f cert-manager/myapp.yaml

# kubectl get all
NAME                     READY   STATUS    RESTARTS   AGE    IP             NODE                 NOMINATED NODE   READINESS GATES
myapp-64c8ff8664-2ldmx   1/1     Running   0          133m   10.135.1.204   rs-cpu-pool-37zxhl   <none>           <none>
myapp-64c8ff8664-pzs7c   1/1     Running   0          133m   10.135.0.99    rs-cpu-pool-37i198   <none>           <none>

NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
service/myapp-svc                    ClusterIP      10.134.36.77    <none>        80/TCP          29s

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/myapp   2/2     2            2            29s

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/myapp-64c8ff8664   2         2         2       29s

# kubectl get nodes -o wide
NAME                        STATUS   ROLES    AGE     VERSION   INTERNAL-IP   EXTERNAL-IP      OS-IMAGE                       KERNEL-VERSION                CONTAINER-RUNTIME
rs-cpu-pool-37i198          Ready    <none>   4d4h    v1.36.0   10.134.0.3    168.144.58.174   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-cpu-pool-37zxhl          Ready    <none>   9h      v1.36.0   10.134.0.6    168.144.61.174   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-mn-mi355x8-pool-3708jg   Ready    <none>   2d12h   v1.36.0   10.134.0.5    168.144.61.118   Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
rs-mn-mi355x8-pool-37i19u   Ready    <none>   4d4h    v1.36.0   10.134.0.4    168.144.58.88    Debian GNU/Linux 13 (trixie)   6.12.95+deb13-amd64 (amd64)   containerd://2.2.3
```

### 创建 HTTPRoute

创建 K8S manifest([cert-manager/http_route.yaml](cert-manager/http_route.yaml)):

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

该 HTTPRoute 资源为 Gateway API 定义七层路由规则。它附加到 `tls-gateway`,将路径前缀为 `/hc` 的进入 HTTPS 请求路由到后端 Kubernetes Service。

应用 HTTPRoute:

``` bash
# kubectl apply -f cert-manager/http_route.yaml
httproute.gateway.networking.k8s.io/myapp-hc-route configured

# kubectl delete -f cert-manager/http_route.yaml

# kubectl get httproute
NAME             HOSTNAMES   AGE
myapp-hc-route               72s
```


### 客户端测试

验证经 Gateway、HTTPRoute、Service 和应用 Pod 的端到端连通性:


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

当客户端发送请求到 https://test.rshue.com/hc 时,请求首先被导向为 Gateway 创建的外部负载均衡器。负载均衡器将请求转发到运行在某个集群节点上的 Cilium Gateway,由 eBPF 数据面处理报文,Envoy 执行七层处理(如 TLS 终止和 HTTP 路由)。

HTTPRoute 资源定义的路由规则指示 Gateway 将匹配 /hc 路径的请求转发到 myapp-svc Kubernetes Service。随后 Cilium 使用其基于 eBPF 的 Service 负载均衡选择一个可用的后端 Pod(该 Pod 可能位于本节点或集群中的其他节点)。最终,请求被送达所选应用 Pod 的 8888 端口。

**请求流程:**

``` yaml
https://test.rshue.com/hc
        |
        v
云端负载均衡器
        |
        v
Cilium Gateway
(eBPF + Envoy)
        |
        |  来自 HTTPRoute 的路由规则
        v
Kubernetes Service (myapp-svc:80)
        |
        v
eBPF Service 负载均衡
        |
        v
myapp Pod:8888
```
