We require three cli for eks. 
AWS CLI
Kubectl
eksctl


EKS Control Plane:

Worker Nodes & Node groups


## EKS Cluster Architecture
An EKS cluster consists of two VPCs: one VPC managed by AWS that hosts the Kubernetes control plane and a second VPC managed by customers that hosts the Kubernetes worker nodes (EC2 instances) where containers run, as well as other AWS infrastructure (like load balancers) used by the cluster. All worker nodes need the ability to connect to the managed API server endpoint. This connection allows the worker node to register itself with the Kubernetes control plane and to receive requests to run application pods.

***

![image](https://github.com/user-attachments/assets/9f800176-86ad-40ab-a115-bc278ea81ba8)


***

