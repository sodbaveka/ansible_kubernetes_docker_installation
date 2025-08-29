# Kubernetes Cluster Deployment with Ansible (Docker Runtime)

This project provides Ansible roles to deploy and configure a Kubernetes cluster with master and worker nodes on Debian 12, RHEL 8, and RHEL 9, using Docker as the container runtime.

## Roles

- common: Installs common dependencies and prepares the system.
- runtime: Ensures Docker service is started.
- master: Initializes and configures Kubernetes master nodes, and configured Docker as the container runtime..
- worker: Joins worker nodes to the Kubernetes cluster.

## Inventory

The inventory is defined in YAML format, grouping hosts into masters and workers.

## Usage

Run the main playbook to deploy the cluster.

## Requirements

- Ansible 2.9 or higher
- SSH access to all nodes with privilege escalation (sudo)
- Supported OS: Debian 12, RHEL 8, RHEL 9
- Docker installed and running on all nodes

## Notes

- Swap is disabled for Kubernetes compatibility.
- Docker is used as the container runtime.
- Docker is configured to use the systemd cgroup driver.
- Network plugin used is Flannel by default (can be customized).

## How to verify that your Kubernetes cluster is functional

Assuming you have access to the master node with the kubeconfig file (usually /etc/kubernetes/admin.conf or ~/.kube/config), run the following commands:

### Check that nodes are ready

```bash
sudo kubectl get nodes
```
You should see all your nodes (masters and workers) with the status Ready.


### Check pods in the kube-system namespace

```bash
sudo kubectl get pods -n kube-system
```
All system pods (DNS, network plugin, scheduler, controller-manager, etc.) should be in Running or Completed status.

### Check cluster components

```bash
sudo kubectl get componentstatuses
```
This command shows the status of essential components (scheduler, controller-manager, etcd). All should be Healthy.

### Check pods in all namespaces

```bash
sudo kubectl get pods --all-namespaces
```
This helps identify any pods with errors or in CrashLoopBackOff state.

### Test deployment of a simple application

For example, deploy an NGINX pod:

```bash
sudo kubectl run nginx --image=nginx --restart=Never
sudo kubectl get pods
sudo kubectl logs nginx
```
If the pod starts correctly and you can view its logs, it’s a good sign.

### Check networking (optional)

If you use Flannel or another CNI plugin, verify that the network pods are deployed and functional.