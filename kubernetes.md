Do not deploy Databases with kubernetes

## cheatsheet
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

#### permanently save the namespace for all subsequent kubectl commands in that context.
kubectl config set-context --current --namespace=otus

#### connect to pod
kubectl exec -it myapp-pod -- sh


#### minikube build images with docker from cluster
minikube docker-env
eval $(minikube -p minikube docker-env)

#### port forward
kubectl port-forward service/otus-hw-service 80

#### Getting a shell to a container
kubectl exec --stdin --tty otus-hw-deployment-7c685d5d77-d5jn2 -- /bin/bash