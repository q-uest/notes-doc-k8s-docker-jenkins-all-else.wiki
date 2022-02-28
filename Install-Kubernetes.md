**1) Install Docker on both Master & Nodes**


Reference:
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

```
sudo apt update;sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"



apt-cache policy docker-ce

sudo apt install docker-ce -y

sudo systemctl status docker 
```



* Execute docker without prefixing sudo for a non-root user

-- Login to the _USERNAME_

```
sudo usermod -aG docker ${USER}
```

* Verify the user is part of Docker group
(Logout & Login back)

groups

* Add other users if any from which you would access Docker

```sudo usermod -aG docker <username>```

### 2) kubernetes installation on ubuntu 16.04 ( kubeadm - single master multi nodes )

**Make sure docker installed in master and nodes, make sure master has 2 cpu's**

* Execute the below commands on both master and node(s)

```
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```

```
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
```

```
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl 
```

for more details https://kubernetes.io/docs/setup/independent/install-kubeadm/

* Execute below commands only on MASTER node:

after executing this command you will get node's joining command, copy and paste it somewhere

```
kubeadm init --pod-network-cidr=10.244.0.0/16 

( if you have forgot to do then use kubeadm token create --print-join-command )


```

THE ABOVE STEP FAILED....The below one fixed it:


```
* first find Docker cgroup:

docker info | grep Cgroup

-- The result of the above command would be something like this:

Cgroup Driver: cgroupfs
Cgroup Version: 1
Then, update kubelet args (KUBELET_KUBECONFIG_ARGS) in /etc/systemd/system/kubelet.service.d/10-kubeadm.conf and add a --cgroup-driver flag corresponsing to docker cgroup (in this case cgroupfs).

My config file looks like this after the modification:


Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/e`tc/kubernetes/kubelet.conf --cgroup-driver=cgroupfs"

Finally, run kubeadm reset and then kubeadm init (as above)


```


Only on Master:
```
kubectl apply -f  https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml 
```

```

Only on Master:
* Execute the below as a non-root user (ubuntu):
```
export KUBECONFIG=/etc/kubernetes/admin.conf
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config;mkdir -p $HOME/.kube
```


```

Only on Node(s)
* Execute join command on NODE(s), which may look like as mentioned below:

   kubeadm join 10.128.0.8:6443 --token q915fe.do2ty6a8ow6qjixt \
   --discovery-token-ca-cert-hash sha256:acd137106e6b763d1ca6b5a4f7c1b1538c2ee8af81e47f9ea3f385c66cd710b3 


```

* Then to verify use below commands

```
kubectl get nodes
kubectl get pods
Kubectl get service
```
