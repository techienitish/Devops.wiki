Pod disruption budgets
Pod anti-affinity rules

# Stateful and Stateless Applications:
Stateless applications **don’t “store” data**. On the other hand, stateful applications **require backing storage**

**StatefulSets** provides two stable unique identities to each pod. 
1 **The Network Identity** enables us to assign the same DNS name to the pod regardless of the number of restarts. The IP addresses might still be different.
2 the **Storage Identity** remains the same.

Every replica of a stateful set will have its own state, and each of the pods will be creating its own PVC(Persistent Volume Claim). So a StatefulSet with 3 replicas will create 3 pods, each having its own Volume, so a total 3 PVCs. 


kubectl apply -f service.yaml
kubectl apply -f deployment.yaml
kubectl describe deployment web-app-deployment
we observe that Deployment internally creates a ReplicaSet. Then, it internally creates Pods inside that ReplicaSet. 



# **Headless Service**
A stateful application requires pods with a unique identity (hostname). One pod should be able to reach other pods with well-defined names. A StatefulSet needs a Headless Service to work. A headless service is a service with a service IP. Thus, it directly returns the IPs of our associated pods. This allows us to interact directly with the pods instead of a proxy. It’s as simple as specifying None for .spec.clusterIP.

A Headless Service does not have an IP address. Internally, it creates the necessary endpoints to expose pods with DNS names. The StatefulSet definition includes a reference to the Headless Service, but we have to create it separately.

StatefulSets don’t create ReplicaSet, so we can’t rollback a StatefulSet to a previous version. We can only delete or scale up/down the Statefulset. If we update a StatefulSet, it also performs RollingUpdate, i.e., one replica pod will go down, and the updated pod will come up. Similarly, then the next replica pod will go down in the same manner.

Deleting and/or scaling a StatefulSet down will not delete the volumes associated with the StatefulSet.

StatefulSets enable us to deploy stateful applications and clustered applications. They save data to persistent storage, such as Compute Engine persistent disks. They are suitable for deploying Kafka, MySQL, Redis, ZooKeeper, and other applications (needing unique, persistent identities and stable hostnames).

**Deployments**
 Create a Deployment to Rollout ReplicaSet.
 
 Scale + Rollback + Update + Pause + Resume the Deployment.


# Create Deployment
kubectl create deployment <Deplyment-Name> --image=<Container-Image>
kubectl create deployment my-first-deployment --image=stacksimplify/kubenginx:1.0.0 

# Verify Deployment
kubectl get deployments
kubectl get deploy 

# Describe Deployment
kubectl describe deployment <deployment-name>
kubectl describe deployment my-first-deployment

# Verify ReplicaSet
kubectl get rs

# Verify Pod
kubectl get pod

# Scale Up the Deployment
kubectl scale --replicas=20 deployment/<Deployment-Name>
kubectl scale --replicas=20 deployment/my-first-deployment 

# Verify Deployment
kubectl get deploy





# Scale Down the Deployment
kubectl scale --replicas=10 deployment/my-first-deployment 
kubectl get deploy
