Local Kubernetes + Argo CD Sandbox Setup
Overview
This project uses a local Kubernetes cluster (Minikube) with Argo CD connected to a GitHub repository containing Kubernetes application manifests.
Argo CD monitors the repository and synchronises the manifests with the local Kubernetes cluster to create and manage the required Kubernetes resources.

1. Kubectl Installation
Download and install kubectl:
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
2. Install Minikube
Download and install Minikube:
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube
Start Minikube:
minikube start --driver=docker
Other useful commands
kubectl version --client   # Verify kubectl installation
minikube version           # Verify Minikube installation
minikube status            # Check Minikube status
kubectl get nodes          # Verify the Kubernetes cluster

3. Install Argo CD
Create Argo CD namespace
kubectl create namespace argocd
Apply the official installation manifest
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
Port-forward the Argo CD API server
kubectl port-forward svc/argocd-server -n argocd 8080:443
Get login credentials
Username:
admin
Password:
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d && echo
Access the Argo CD UI
Open your browser and navigate to:
https://localhost:8080
Other useful commands
kubectl get pods -n argocd
kubectl describe pod <pod-name> -n argocd
Troubleshooting
During installation, the Argo CD pods took over 30 minutes to become ready.
Using kubectl describe showed that the respective containers were still pulling their images.

4. Deploy a Sample Application via GitOps
Use the official Argo CD Guestbook sample application:
Argo CD Example Applications - Guestbook
Create an Argo CD Application manifest pointing to the GitHub repository and enable automatic synchronisation.
Apply the manifest:
kubectl apply -f application.yaml
Argo CD will automatically detect the application and synchronise the Kubernetes manifests with the cluster.
Other useful commands
kubectl get nodes
kubectl top nodes
kubectl top pods
df -h
free -h

5. Troubleshooting: Port Forwarding Conflicts
While trying to port-forward both the Argo CD UI and the Guestbook application services to access them locally, a port conflict occurred because both services were using local port 8080.
Solution
Use different local ports for each service:
Argo CD UI:
kubectl port-forward svc/argocd-server -n argocd 8080:443
Access: https://localhost:8080
Guestbook application:
kubectl port-forward svc/<guestbook-service-name> -n guestbook 8081:<service-port>
Access: http://localhost:8081
Useful commands for managing port-forwarding processes
# Kill the most recently backgrounded job
kill %1

# Find running processes
ps aux | grep '[k]ubectl port-forward'

# Kill a specific process using its PID
kill <PID>
Note: To run port-forwarding in the background, append & to the command:
kubectl port-forward svc/argocd-server -n argocd 8080:443 &


