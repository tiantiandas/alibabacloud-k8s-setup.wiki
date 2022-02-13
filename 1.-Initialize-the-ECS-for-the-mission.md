All of the ECSs working for the cluster should be initialized, no matter it is a control plane or work node.
<br>

## Version
- OS: debian buster
- Kubernetes: 1.23.3 (kubeadm, kubelet, kubectl)
- Docker: latest-stable
<br><br>


## Install packages

```sh
$ wget -qO- https://raw.githubusercontent.com/tiantiandas/alibabacloud-k8s-setup/master/scripts/initialize.sh | sudo sh -x
```
<br>


## Preflight customization

1. Letting iptables see bridged traffic ( See [WHY](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#letting-iptables-see-bridged-traffic))

```sh
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sudo sysctl --system
sudo modprobe br_netfilter
```
<br>

2. Enable A/D (Attach/Detach) controller for kubelet (See [WHY](https://partners-intl.aliyun.com/help/en/doc-detail/134722.htm#title-xbp-pa6-181))

```sh
cat <<EOF | sudo tee /etc/default/kubelet
KUBELET_EXTRA_ARGS="--enable-controller-attach-detach=true"
EOF
```
<br>

3. Customize Control group driver for Docker

```sh
cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": [
    "native.cgroupdriver=systemd"
  ]
}
EOF

sudo systemctl restart docker
```
<br>


## Troubleshooting

1. Run `apt` error

```
W: GPG error: http://mirrors.cloud.aliyuncs.com/debian stretch-backports InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 648ACFD622F3D138 NO_PUBKEY 0E98404D386FA1D9
```
<br>

solution:

```sh
sudo apt update
sudo apt install -y dirmngr

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 648ACFD622F3D138 0E98404D386FA1D9
```
<br><br>

Tips: You can [Create a custom image from an instance](https://www.alibabacloud.com/help/en/doc-detail/35109.htm) so that we don't need to repeat it next time, just create an instance from it.