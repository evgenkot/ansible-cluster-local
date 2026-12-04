# Deploy RKE2 with a highly available API

Configure **one router** in step 1, deploy the cluster in step 2, then check the routes in step 3.

| Setting | Value |
| --- | --- |
| Router / ASN | `192.168.2.1` / `65000` |
| Kubernetes peers / ASN | `192.168.2.21`, `.22`, `.23` / `65010` |
| Kubernetes API / registration | `192.168.3.20:6443` / `:9345` |
| BFD | 100 ms, multiplier 3 |

## 1A. OpenWrt

Run as root on an OpenWrt 25.12 router with `192.168.2.1` on the node network. The node-facing firewall zone must allow BGP (TCP 179) and single-hop BFD (UDP 3784). These commands assume a fresh FRR setup. [FRR configuration reference](https://docs.frrouting.org/en/latest/vtysh.html)

```sh
apk update
apk add frr frr-bgpd frr-bfdd frr-staticd
sed -i -E 's/^(bgpd|bfdd|staticd|zebra|vtysh_enable)=.*/\1=yes/' /etc/frr/daemons
/etc/init.d/frr enable
/etc/init.d/frr restart
vtysh <<'FRR'
configure terminal
ip route 192.168.3.0/24 Null0
ip prefix-list K8S-IN seq 10 permit 192.168.3.0/24 ge 32
ip prefix-list K8S-OUT seq 10 deny 0.0.0.0/0 le 32
bfd
 profile K8S
  transmit-interval 100
  receive-interval 100
  detect-multiplier 3
 exit
exit
router bgp 65000
 bgp router-id 192.168.2.1
 neighbor K8S peer-group
 neighbor K8S remote-as 65010
 neighbor K8S bfd profile K8S
 neighbor K8S timers 3 9
 neighbor 192.168.2.21 peer-group K8S
 neighbor 192.168.2.22 peer-group K8S
 neighbor 192.168.2.23 peer-group K8S
 address-family ipv4 unicast
  neighbor K8S activate
  neighbor K8S prefix-list K8S-IN in
  neighbor K8S prefix-list K8S-OUT out
  maximum-paths 3
 exit-address-family
end
write memory
FRR
```

## 1B. Cisco IOS XE

On the router, find the routed interface that already owns `192.168.2.1`. Substitute its name for `<interface>` below. These commands assume IOS XE with IPv4 routing, BGP and single-hop BFD support. [Cisco BGP/BFD guide](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_irg-sup-for-bfd.html)

```text
enable
show ip interface brief | include 192.168.2.1
configure terminal
interface <interface>
 no ip redirects
 bfd interval 100 min_rx 100 multiplier 3
 exit
ip route 192.168.3.0 255.255.255.0 Null0 254
ip prefix-list K8S-IN seq 10 permit 192.168.3.0/24 ge 32
ip prefix-list K8S-OUT seq 10 deny 0.0.0.0/0 le 32
router bgp 65000
 neighbor K8S peer-group
 neighbor K8S remote-as 65010
 neighbor K8S timers 3 9
 neighbor 192.168.2.21 peer-group K8S
 neighbor 192.168.2.22 peer-group K8S
 neighbor 192.168.2.23 peer-group K8S
 neighbor 192.168.2.21 fall-over bfd
 neighbor 192.168.2.22 fall-over bfd
 neighbor 192.168.2.23 fall-over bfd
 address-family ipv4 unicast
  neighbor K8S activate
  neighbor K8S prefix-list K8S-IN in
  neighbor K8S prefix-list K8S-OUT out
  maximum-paths 3
 exit-address-family
end
copy running-config startup-config
```

## 2. Install RKE2

From the root of this repository, with the three inventory hosts reachable over SSH, run:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy install -r ansible-requirements.yml
ansible-playbook 01-create-user.yml -e ansible_user=root --ask-pass
ansible-playbook 02-host-init.yml
ansible-playbook 03-rke2-install.yml
export KUBECONFIG="$PWD/keys/rke2.yml"
kubectl get --raw=/readyz
kubectl get nodes
```

## 3. Verify routing

**OpenWrt** — run on the router.

```sh
vtysh -c 'show bgp ipv4 unicast summary'
vtysh -c 'show bfd peers'
vtysh -c 'show ip route 192.168.3.20/32'
```

**Cisco** — run on the router.

```text
show ip bgp summary
show bfd neighbors
show ip route 192.168.3.20
```

Expect `/readyz` to return `ok`, all three nodes to be Ready, three BFD peers up, and three next hops for the API VIP.

## 4. Add Istio ingress (optional)

From the repository root, use Helm and kubectl after the API check passes. The controller needs access to the public charts and CRDs, and the nodes need the Istio images. Istio 1.32 supports this cluster’s Kubernetes 1.37. [Istio release matrix](https://istio.io/latest/docs/releases/supported-releases/) · [Helm installation guide](https://istio.io/latest/docs/setup/install/helm/)

```sh
export KUBECONFIG="$PWD/keys/rke2.yml"
helm repo add istio https://istio-release.storage.googleapis.com/charts --force-update
helm repo update istio
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml
kubectl wait --for=condition=Established --timeout=120s crd/gateways.gateway.networking.k8s.io
helm upgrade --install istio-base istio/base -n istio-system --create-namespace \
  --version 1.32.1 --set defaultRevision=default --wait
helm upgrade --install istiod istio/istiod -n istio-system --version 1.32.1 \
  --set global.proxy.clusterDomain=cluster.knotty.srv --set autoscaleMin=2 --wait
kubectl apply -f docs/istio-gateway.yaml
kubectl -n istio-ingress wait --for=condition=Programmed gateway/edge --timeout=5m
kubectl -n istio-ingress rollout status deployment/edge-istio --timeout=5m
kubectl -n istio-ingress get pods -o wide
kubectl -n istio-ingress get svc edge-istio
```

**BGP:** Reuse the peers and filters from step 1. Both routers already accept `/32` routes inside `192.168.3.0/24`. Once the gateway pods are ready, kube-vip advertises `192.168.3.80/32` from the two nodes with local gateway endpoints.

| Router | Verify the gateway route |
| --- | --- |
| OpenWrt | `vtysh -c 'show ip route 192.168.3.80/32'` |
| Cisco IOS XE | `show ip route 192.168.3.80` |

Expect a BGP `/32` with next hops `192.168.2.22` and `192.168.2.23`. A match for the covering `192.168.3.0/24` discard route alone means the gateway route is missing.

To serve an application, create an `HTTPRoute` in `istio-ingress` with `parentRefs` pointing to `edge` and `backendRefs` pointing to your Service.

## 5. Expose CloudNativePG over TCP (optional)

For an existing CloudNativePG cluster, reserve an unused VIP in `192.168.3.0/24`. This example uses `192.168.3.81` for PostgreSQL on TCP 5432. The BGP filters from step 1 already cover it.

Add this entry to `spec.managed.services.additional` in your existing CloudNativePG `Cluster` manifest. Keep any existing entries. [CloudNativePG managed Services](https://cloudnative-pg.io/docs/1.27/cloudnative-pg.v1/#managedservice)

```yaml
spec:
  managed:
    services:
      additional:
        - selectorType: rw
          serviceTemplate:
            metadata:
              name: postgres-external
              annotations:
                kube-vip.io/loadbalancerIPs: "192.168.3.81"
            spec:
              type: LoadBalancer
              externalTrafficPolicy: Cluster
              ports:
                - name: postgres
                  protocol: TCP
                  port: 5432
                  targetPort: 5432
```

Reapply your full Cluster manifest. From a client with a route to the VIP, use your database credentials to check the connection:

```sh
kubectl -n <namespace> get svc postgres-external
psql "host=192.168.3.81 port=5432 dbname=<database> user=<role> sslmode=require" -c 'SELECT pg_is_in_recovery();'
```

Expect external IP `192.168.3.81` and result `f` (primary). With `externalTrafficPolicy: Cluster`, any advertising node can forward the connection to the primary. After a failover, reconnect to the same VIP. For certificate verification, use a DNS name on the server certificate, the cluster CA, and `sslmode=verify-full`. Limit TCP 5432 to the client networks that need database access.
