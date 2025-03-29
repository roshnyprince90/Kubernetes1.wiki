Welcome to the Kubernetes1 wiki!

**Setting up Kubernetes in local**

![Screenshot_2025-03-23_at_1.25.02_PM](uploads/f7618d69c3f39e80bc7e7de81da0c83a/Screenshot_2025-03-23_at_1.25.02_PM.png)

![Screenshot_2025-03-23_at_1.28.51_PM](uploads/c1b1fa74292cb6c73fc773e516dc61d0/Screenshot_2025-03-23_at_1.28.51_PM.png)
1. Install Docker 

Download Docker Desktop for Mac (Apple Silicon version) from docker.com/products/docker-desktop/.


Open the .dmg file, drag Docker to the Applications folder, and launch it.


Follow the setup prompts (grant permissions, log in if you want, but it’s optional for basic use).

2. Install Minikube
https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Farm64%2Fstable%2Fbinary+download

Then run the command 

minikube start

**Kubectl is a command-line-tool to interct with Kubernetes**
![Screenshot_2025-03-23_at_1.30.40_PM](uploads/2690e3b355d197b0615a739dc8e92f92/Screenshot_2025-03-23_at_1.30.40_PM.png)

**Nodes**
kubectl get nodes

**Pods**

kubectl run my-pod-name --image=nginx

kubectl get pods

**Deployment**

kubectl create deployment my-deployment --image=nginx --replicas=3

kubectl get deployments

// Create service to access the container to the public

kubectl expose deployment nginx-app --type=NodePort --port=80

kubectl services list 




![Screenshot_2025-03-23_at_12.49.59_PM](uploads/6da7c2552e470c4a509186c1f8804939/Screenshot_2025-03-23_at_12.49.59_PM.png)

Created Replicas
![Screenshot_2025-03-23_at_12.50.42_PM](uploads/3d1e167b0996256c6f3408838a8914ba/Screenshot_2025-03-23_at_12.50.42_PM.png)

![Screenshot_2025-03-23_at_12.51.28_PM](uploads/5d788a28cb514bb80bd77559cf0a5b7d/Screenshot_2025-03-23_at_12.51.28_PM.png)

![Screenshot_2025-03-23_at_12.52.19_PM](uploads/1a1197fd96ebbc18261e75a41c048bf2/Screenshot_2025-03-23_at_12.52.19_PM.png)
3. Install terraform

brew install terraform


