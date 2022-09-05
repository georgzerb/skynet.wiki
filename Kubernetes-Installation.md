# Kubernetes Cluster Setup

***
Reference: https://phoenixnap.com/kb/how-to-install-kubernetes-on-centos
***

# Steps for Installing Kubernetes on CentOS 7

### Configure Kubernetes Repository
Kubernetes packages are not available from official CentOS 7 repositories. This step needs to be performed on the Master Node, and each Worker Node you plan on utilizing for your container setup. Enter the following command to retrieve the Kubernetes repositories.
```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```

### Install kubelet, kubeadm, and kubectl
```
sudo yum install -y kubelet-1.19.7 kubectl-1.19.7 kubeadm-1.19.7
```

### Set Hostname on Nodes
On master node 
```
sudo hostnamectl set-hostname master-node
```

On each worker node 
```
sudo hostnamectl set-hostname worker-node<node_number> # Where <node_number> the number of each node (worker-node1, worker-node2, worker-node3 ...)
```

In this example, the master node is now named master-node, while the worker nodes are 
named "worker-node<node_number>" (worker-node1, worker-node2, worker-node3 ...).

### Make a host entry or DNS record to resolve the hostname for all nodes

On each node run: 
```
sudo vi /etc/hosts
```

With the entry:
```
192.168.x.xxx master-node
192.168.x.xxx worker-node1
192.168.x.xxx worker-node2
192.168.x.xxx worker-node3
192.168.x.xxx worker-node4
```
Where we map each Node Name to the Node's IP

### Disable Firewall
On each Node run
```
sudo systemctl stop firewalld.service
```

### Update Iptables Settings
```
sudo su
sudo cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sudo sysctl --system
```

### Disable SELinux
The containers need to access the host filesystem. SELinux needs to be set to permissive mode, which effectively disables its security functions.

Run:
```
sudo setenforce 0
sudo sed -i ‘s/^SELINUX=enforcing$/SELINUX=permissive/’ /etc/selinux/config
```

### Disable SWAP
Lastly, we need to disable SWAP to enable the kubelet to work properly:

Run:
```
sudo sed -i '/swap/d' /etc/fstab
sudo swapoff -a
```

# How to Deploy a Kubernetes Cluster

### Create Cluster with kubeadm

Run:
```
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

### Manage Cluster as Regular User

Run:
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Set Up Pod Network

Run:
```
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```

### Check Status of Cluster

```
kubectl get nodes
```

Once a pod network has been installed, you can confirm that it is working by checking that the CoreDNS pod is running by typing:

```
kubectl get pods --all-namespaces
```

### Join Worker Node to Cluster
Use the kubeadm join command on each worker node to connect it to the cluster.

```
kubeadm join --discovery-token cfgrty.1234567890jyrfgd --discovery-token-ca-cert-hash sha256:1234..cdef 1.2.3.4:6443
```

Replace the codes with the ones from your master server. Repeat this action for each worker node on your cluster.