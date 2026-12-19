# Deploy RKE2 with BGP VIPs

Configure **one router** in step 1, deploy the cluster in step 2, then check the routes in step 3.

| Setting | Value |
| --- | --- |
| Router / ASN | `192.168.2.1` / `65000` |
| Kubernetes peers / ASN | `192.168.2.21`–`192.168.2.25` / `65010` |
| Kubernetes API / registration | `192.168.3.20:6443` / `:9345` |
| Service VIP range | `192.168.3.1`–`192.168.3.254`, with `.20` reserved for the API |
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
ip prefix-list K8S-IN seq 5 deny 192.168.3.0/32
ip prefix-list K8S-IN seq 6 deny 192.168.3.255/32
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
 neighbor 192.168.2.24 peer-group K8S
 neighbor 192.168.2.25 peer-group K8S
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
ip prefix-list K8S-IN seq 5 deny 192.168.3.0/32
ip prefix-list K8S-IN seq 6 deny 192.168.3.255/32
ip prefix-list K8S-IN seq 20 permit 192.168.3.0/24 ge 32
ip prefix-list K8S-OUT seq 10 deny 0.0.0.0/0 le 32
router bgp 65000
 neighbor K8S peer-group
 neighbor K8S remote-as 65010
 neighbor K8S timers 3 9
 neighbor 192.168.2.21 peer-group K8S
 neighbor 192.168.2.22 peer-group K8S
 neighbor 192.168.2.23 peer-group K8S
 neighbor 192.168.2.24 peer-group K8S
 neighbor 192.168.2.25 peer-group K8S
 neighbor 192.168.2.21 fall-over bfd
 neighbor 192.168.2.22 fall-over bfd
 neighbor 192.168.2.23 fall-over bfd
 neighbor 192.168.2.24 fall-over bfd
 neighbor 192.168.2.25 fall-over bfd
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

From the root of this repository, with the five inventory hosts reachable over SSH, run:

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

The install deploys one BGP speaker per control-plane node for the API VIP and Service VIPs. Verify it with `kubectl -n kube-system rollout status ds/kube-vip-ds`. Rerun `03-rke2-install.yml` to update the DaemonSet.

Startup and liveness probe kube-vip’s HTTP listener on node port 20273. Pod readiness checks the local API’s HTTPS `/readyz`. kube-vip also checks that endpoint with the RKE2 CA and withdraws this node’s API VIP route after two consecutive failures. [kube-vip health check settings](https://kube-vip.io/docs/installation/flags/)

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

Expect `/readyz` to return `ok`, all five nodes to be Ready, five BFD peers up, and five next hops for the API VIP.

To add Istio, PostgreSQL, or a UDP game VIP, see [Service VIPs](ha-services.md).

## Optional Flux handoff

When you want Flux to manage kube-vip, run from the repository root.

```sh
ansible-playbook 05-kube-vip-flux-handoff.yml
```

The playbook checks the rollout, exports `build/flux/kube-vip.yml`, and creates `kube-vip.yml.skip` on the bootstrap server. Add the export to your Flux Kustomization as `kube-system/kube-vip-ds`. RKE2 leaves the running DaemonSet in place and continues to manage its RBAC. The skip marker persists across install reruns. [RKE2 skip files](https://docs.rke2.io/install/packaged_components/#using-skip-files)

To return ownership to RKE2, remove kube-vip from Flux while preserving the live DaemonSet. Then remove `/var/lib/rancher/rke2/server/manifests/kube-vip.yml.skip` and rerun `03-rke2-install.yml`.
