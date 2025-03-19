Control plane failure:

Worker Node failure:
k get nodes
k describe node node-name
check for cpu memory & disk 
service kubectl status
sudo journalctl -u kubelet
check kubelet certificate, ensure they are issued by right CA.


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

 Create Deployment
kubectl create deployment <Deplyment-Name> --image=<Container-Image>
kubectl create deployment my-first-deployment --image=stacksimplify/kubenginx:1.0.0 

Verify Deployment
kubectl get deployments
kubectl get deploy 

Describe Deployment
kubectl describe deployment <deployment-name>
kubectl describe deployment my-first-deployment

Verify ReplicaSet
kubectl get rs

Verify Pod
kubectl get pod

Scale Up the Deployment
kubectl scale --replicas=20 deployment/<Deployment-Name>
kubectl scale --replicas=20 deployment/my-first-deployment 

Verify Deployment
kubectl get deploy


Scale Down the Deployment
kubectl scale --replicas=10 deployment/my-first-deployment 
kubectl get deploy



In Kubernetes, there are several **deployment strategies** you can employ to manage the rollout and updates of your applications:

1. Rolling Update: This is the default deployment strategy in Kubernetes. In a rolling update, Kubernetes gradually replaces instances of the old version with instances of the new version, ensuring that a certain number of instances are available at all times. This strategy minimizes downtime and allows for a smooth transition between versions. 

2. Recreate: In this strategy, Kubernetes terminates all instances of the old version of your application and creates new instances with the updated version. This approach leads to downtime during the deployment process because the old version is taken down before the new version is brought up.

3. Blue/Green Deployment: This strategy involves maintaining two identical environments, one referred to as "blue" (the production environment) and the other as "green" (the new version of the application). A load balancer in the form of the service selector object is used to direct the traffic to the new application (green) instead of the old one when it has been tested and verified. This approach also allows for zero-downtime deployments and easy rollback if issues arise.

4. Canary Deployment: It is similar to blue-green deployment but involves gradually shifting traffic from the old version to the new version instead of switching all traffic at once. A small subset of users, often referred to as "canaries," are directed to the new version while the majority of users remain on the old version. This allows you to test the new version in production with a limited audience before rolling it out to everyone.

5. A/B Testing: A/B Testing involves deploying multiple versions of an application and directing different subsets of users or traffic to each version. This strategy allows for a direct comparison of the performance and user experience between different versions. A/B testing is beneficial for making data-driven decisions about which version performs better based on user feedback and metrics.

6. Ramped Slow Rollout: The Ramped Slow Rollout strategy gradually ramps up the new version of an application by gradually increasing the percentage of traffic it receives. This approach allows for early detection of issues and provides a controlled way to monitor the performance of the new version. Ramped slow rollouts are beneficial for applications that require careful monitoring and verification before fully rolling out the update.





### **The Kubernetes Node Eviction**

Incident:
A Kubernetes node in the cluster was evicted due to memory pressure, causing disruption in running applications.

What Happened Next:
Several critical pods were disrupted when the node was evicted, and since the Horizontal Pod Autoscaler (HPA) was misconfigured, the application couldn’t recover quickly enough, causing degradation.

Root Cause:
 1. Insufficient Node Memory Allocation: The node had been allocated insufficient memory to handle the workloads running, leading to memory pressure.
 2. Misconfigured HPA: The HPA was not set up to scale efficiently under load, and it didn’t react quickly enough to relieve resource pressure.
 3. No Pod Disruption Budgets (PDB): There were no Pod Disruption Budgets (PDBs) defined for critical pods, which meant that the eviction process did not respect the desired number of available replicas.

Fix:
 1. Resize Nodes: Increased the memory capacity of the affected Kubernetes node and added additional nodes to the cluster for better resource allocation.
 2. Tune HPA Parameters: Recalibrated the HPA settings to respond quicker to increased loads, ensuring pods scale automatically based on demand.
 3. Implement PDBs: Defined PDBs for critical services to ensure that evictions don’t disrupt production workloads beyond acceptable limits.

Takeaway:
Proper resource allocation, fine-tuned HPA settings, and PDBs are necessary to prevent disruption in Kubernetes-based systems under heavy load.






![image](https://github.com/user-attachments/assets/602f2271-8b54-493c-b722-89824499b182)




🚀 Understanding Ingress Controllers and Traffic Flow in Kubernetes 

1️⃣ Client Requests: Users send HTTP(S) requests (e.g., https://myapp.example.com/).
2️⃣ Load Balancer: The request hits the external load balancer (often provided by your cloud provider).
3️⃣ Ingress Controller: The load balancer forwards the request to the Ingress Controller, which interprets the rules defined in the Ingress resource.
4️⃣ Service Discovery: The controller routes the request to the appropriate service based on the path or hostname.
5️⃣ Pod Access: Finally, the service sends the request to the right pod where your application is running.
Why You Need an Ingress Controller:
✅ Centralized Traffic Management
✅ SSL Termination
✅ Path- and Host-Based Routing
✅ Load Balancing Across Pods
🔑 Popular Ingress Controllers:
NGINX Ingress Controller (most widely used)
Traefik (dynamic and simple to set up)
AWS ALB and Azure Application Gateway for cloud-native solutions






![image](https://github.com/user-attachments/assets/d78e9cd1-f92d-4adf-8b8a-49497fe8bb54)




🚀 Optimizing Resource Allocation in Kubernetes with Requests and Limits! 🚀
In Kubernetes, managing CPU and memory allocation is crucial for keeping applications performant and costs under control. This is where resource requests and limits in Pod specs come in! 

🎛️What Are Resource Requests and Limits?

Requests: The minimum amount of CPU and memory a container requires to run smoothly. By setting requests, you ensure that the Kubernetes scheduler allocates enough resources for your container to start and run reliably.

Limits: The maximum CPU and memory a container can use. Limits prevent a single container from monopolizing resources on a node, ensuring fair usage across all workloads.

NOTE: 
if a container requires more CPU or memory than its limit, it will run into issues, potentially crashing or getting throttled.
Here’s what happens:

1. CPU Limit
If a container needs more CPU than its specified limit, it won't crash; instead, it will be throttled.
Kubernetes restricts it from using more CPU than the limit, so the application might slow down, but it won’t be terminated.

2. Memory Limit

If a container exceeds its memory limit, Kubernetes terminates the container with an "Out of Memory" (OOM) error.
Unlike CPU, memory can’t be throttled, so the container has to be killed if it tries to use more memory than allowed. The container may restart based on the Pod's restart policy, but repeated restarts can lead to downtime and performance issues.

How to Avoid Crashes Due to Resource Limits
Monitor Usage: Use tools like Prometheus and Grafana to monitor CPU and memory usage.
Right-Sizing: Set realistic requests and limits based on actual usage data to avoid unnecessary throttling or OOM kills.
Adjust Limits Dynamically: Use tools like the Kubernetes Vertical Pod Autoscaler (VPA) to adjust resource limits based on load.




Kubernetes Blind Spots I Missed the First Time



- Zombie pods caused resource leaks
- Stale CRDs caused operator failures
- Dangling volumes caused hidden storage costs
- Namespace collision caused deployment conflicts
- Helm chart drifts caused unpredictable deployments
- Unbound PVCs caused hidden resource consumption
- Expired node certificates caused sudden node isolation
- Cluster role bindings excessive caused permission issues
- Job completions unattended caused orphaned resources
- Etcd defragmentation ignored caused performance degradation