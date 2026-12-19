# Service VIPs

The [RKE2 install playbook](../03-rke2-install.yml) installs kube-vip for the API and Services on control-plane nodes and for Services alone on dedicated workers. Apply a Service to add a VIP.

## Expose an existing workload

From the repository root, pick the Service you need and check its namespace, selector and target port against your workload.

If an old Service already owns the same VIP, release the address before applying its replacement. Kubernetes requires recreating a Service to change its load balancer class.

```sh
export KUBECONFIG="$PWD/keys/rke2.yml"
kubectl -n kube-system rollout status ds/kube-vip-ds
```

| Workload | VIP | Apply |
| --- | --- | --- |
| Istio edge | `192.168.3.80:80/TCP` | `kubectl apply -f docs/ha-services/istio-vip.yaml` |
| CloudNativePG pooler | `192.168.3.81:5432/TCP` | `kubectl apply -f docs/ha-services/postgres-vip.yaml` |
| Game server | `192.168.3.82:7777/UDP` | `kubectl apply -f docs/ha-services/game-server.yaml` |

For another Service, copy one of these examples and set `kube-vip.io/loadbalancerIPs` to an unused address from `192.168.3.1` through `192.168.3.254`. Reserve `192.168.3.20` for the API. Keep `loadBalancerClass: kube-vip.io/kube-vip-class`. The router accepts each VIP as an individual `/32` when kube-vip announces it.

## Choose where traffic enters

With `externalTrafficPolicy: Local`, kube-vip advertises the VIP from each speaker node with a ready local pod selected by the Service. Place those pods with a node selector or affinity. Dual-role nodes use only the control-plane speaker. Dedicated workers must have a Kubernetes hostname matching their Ansible inventory name and a BGP peer on the router.

```text
OpenWrt ── .20 API  ──► machine-01, machine-02, machine-03
        ├─ .80 HTTP ──► machine-02, machine-03 ──► local Istio edge
        ├─ .81 TCP  ──► machine-03             ──► local PostgreSQL pooler
        └─ .82 UDP  ──► machine-04             ──► local game server
```

The example shows the routes when all backends are ready. If only machine-02’s local API fails, kube-vip withdraws its path for `.20`. Its healthy Istio paths can stay up. The speaker watches EndpointSlices through the cluster’s API Service and can reconnect to a surviving API server.

Use `externalTrafficPolicy: Cluster` if the receiving node can forward the traffic to a pod on any node. To restrict entry to specific speakers in that mode, filter the VIP’s BGP route by peer on the router. For Istio, `Local` on the public Service still lets the edge proxies route to application pods anywhere in the cluster.

## Backend readiness

- **Istio** has a built-in Envoy readiness probe at `:15021/healthz/ready`. The optional [Gateway manifest](ha-services/istio-gateway.yaml) creates two edge pods on distinct labeled nodes. With Istio and Gateway API installed, label the nodes with `kubectl label node machine-02 machine-03 istio.vip.knotty.pw=true --overwrite` before applying the Gateway. Attach an `HTTPRoute` to `edge` to serve an app.
- **PostgreSQL** uses CloudNativePG’s TCP readiness probe on the pooler listener. For the optional [Pooler manifest](ha-services/postgres-pooler.yaml), set `spec.cluster.name` to your database and label the target node with `kubectl label node machine-03 postgres.vip.knotty.pw=true --overwrite`.
- **UDP game** needs a game-aware readiness probe on its pod. For example, with Node.js and `gamedig` installed in the container, set `GAME_QUERY_TYPE` to the GameDig ID and `GAME_QUERY_PORT` to the game’s query port, and use this container probe.

```yaml
readinessProbe:
  exec:
    command:
      - node
      - -e
      - >-
        import('gamedig').then(({GameDig}) => GameDig.query({
        type: process.env.GAME_QUERY_TYPE, host: '127.0.0.1',
        port: Number(process.env.GAME_QUERY_PORT), givenPortOnly: true
        })).catch(() => process.exit(1))
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 2
```

Check a Service’s local endpoints and its route on OpenWrt.

```sh
kubectl -n istio-ingress get endpointslices -l kubernetes.io/service-name=istio-vip -o wide
# On OpenWrt
vtysh -c 'show ip route 192.168.3.80/32'
```
