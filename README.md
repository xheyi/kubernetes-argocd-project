# Local Kubernetes + Argo CD Sandbox Setup

## Overview

This project uses a local Kubernetes cluster (Minikube) with Argo CD connected to a GitHub repository containing Kubernetes application manifests.
Argo CD monitors the repository and synchronises the manifests with the local Kubernetes cluster to create and manage the required Kubernetes resources.

## 1. Kubectl Installation
Download and install kubectl:<br>

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
## 2. Install Minikube
Download and install Minikube:<br>
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

Start Minikube:<br>
minikube start --driver=docker

![Minikube Status](screenshots/minkube-start&status.png)

## Other useful commands
kubectl version --client        (Verify kubectl installation)<br>
minikube version            (Verify Minikube installation)<br>
minikube status             (Check Minikube status)<br>
kubectl get nodes           (Verify the Kubernetes cluster)
![Minikube & kubectl version ](screenshots/minikube&kubectl-version-nodes.png)

## 3. Install Argo CD
### Create Argo CD namespace

#### COMMANDS
kubectl create namespace argocd<br>

Apply the official installation manifest:<br>
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml<br>

![ArgoCD pods, services and namespace](screenshots/ArgoCD-namespace-pods&svc.png)

Port-forward the Argo CD API server:<br>
kubectl port-forward svc/argocd-server -n argocd 8080:443<br>

Get login credentials<br>
Username: admin<br>
Password: kubectl -n argocd get secret argocd-initial-admin-secret
-o jsonpath="{.data.password}" | base64 -d && echo

Access the Argo CD UI<br>
Open your browser and navigate to:<br>
https://localhost:8080<br>

![ArgoCD UI](screenshots/ArgoCD-ui.png)

## Other useful commands
kubectl get pods -n argocd <br>
kubectl describe pod pod-name -n argocd<br>

### Troubleshooting
During installation, the Argo CD pods took over 30 minutes to become ready.
Using kubectl describe showed that the respective containers were still pulling their images.

## 4. Deploy a Sample Application via GitOps
Use the official Argo CD Guestbook sample application:<br>
Argo CD Example Applications - Guestbook<br>
Create an Argo CD Application manifest pointing to the GitHub repository and enable automatic synchronisation.

Apply the manifest:<br>
kubectl apply -f application.yaml<br>

Guestbook application: kubectl port-forward svc/guestbook-ui 8081:80
Access: http://localhost:8081

![Guestbook app UI port-forwarding](screenshots/guestbook-ui-port-forwarding.png)

![Guestbook app UI](screenshots/guestbook-ui.png)

Argo CD will automatically detect the application and synchronise the Kubernetes manifests with the cluster.

Change the replica to 3 in the github manifest to see argodCd autoSync at work.
### Other useful commands
kubectl get nodes<br>
kubectl top nodes<br>
kubectl top pods<br>
df -h<br>
free -h

## 5. Troubleshooting: Port Forwarding Conflicts
While trying to port-forward both the Argo CD UI and the Guestbook application services to access them locally, a port conflict occurred because both services were using local port 8080.

### Solution
Use different local ports for each service:

Argo CD UI:
kubectl port-forward svc/argocd-server -n argocd 8080:443 <br>
Access: https://localhost:8080

Guestbook application:
kubectl port-forward svc/<guestbook-service-name> -n guestbook 8081:service-port <br>
Access: http://localhost:8081


## Useful commands for managing port-forwarding processes

Kill the most recently backgrounded job: <br>
kill %1

Find running processes: <br>
ps aux | grep '[k]ubectl port-forward'

Kill a specific process using its PID: <br>
kill PID 

Note: To run port-forwarding in the background, append & to the command: <br>
kubectl port-forward svc/argocd-server -n argocd 8080:443 &


