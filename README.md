Local Kubernetes + ArgoCD Sandbox Setup

This kubernetes project uses a local kubernetes cluster (minikube) with argoCD pointed to the application manifest in github to create the needed kubernetes objects.



1.KUBECTL INSTALLATION
 
Download  and install kubectl:

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

2.INSTALL MINIKUBE

Download and install Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

Start minikube:
Minikube start --driver=docker


Other useful commands
kubectl version --client	(verify kubectl is installed)
Minikube 				(verify minikube is installed)
Kubectl get nodes		(verify your cluster)


-------------------------------------------------------------------

3.INSTALL ARGOCD
 
Create ArgoCD namespace:
Kubectl create namespace argocd

apply the official installation manifest:
kubectl apply -n argocd  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


Port-farward the ArfoCd API server:
kubectl port-forward svc/argocd-server -n argocd 8080:443

get username and password:

Username: admin

Password (witih command): kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d && echo

login to argocd ui:
Localhost:8080

Other useful commands
Kubectl get pods -n argocd 	(get all the pods in the argocd namespace)

Kubectl desribe pods -n  argocd<podname> (get more details about a pod)

TROUBLESHOOTING
The pods took over 30mins to be ready, kubectl describe shows that respective containers are getting pulled

-------------------------------------------------------------------


4.Deploy a sample App via Gitops:

Use ArgoCD sample guest app:
argocd-example-apps/guestbook at master · argoproj/argocd-example-apps

Create an argocd application manifest pointing to the repo and enable automatic sync


Other useful command

Kubectl get nodes
Kubectl top nodes
Kubectl top pods
df -h
Free


