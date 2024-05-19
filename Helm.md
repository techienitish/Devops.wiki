Helm is a package manager for Kubernetes applications.

Helm 2 was primarily on a client-server architecture that comprises of a client and an in-cluster server:

![image](https://github.com/techienitish/Devops/assets/31744247/bb0e9931-f4c3-4e7c-9713-92e372c60290)

Tiller Server: Helm manages the Kubernetes application through Tiller Server installed within a Kubernetes cluster. Tiller interacts with the Kubernetes API server to install, upgrade, query, and remove Kubernetes resources.

Helm Client: Helm provides a command-line interface for users to work with Helm Charts. It is responsible for interacting with the Tiller server to perform various operations like install, upgrade and rollback charts.

Helm 3 has moved onto a completely client-only architecture, where the in-cluster server has been removed:

![image](https://github.com/techienitish/Devops/assets/31744247/5f5aaa89-eb71-4e9e-aa62-588dd00a34dc)

Helm 3 works the same but interacts directly with the Kubernetes API server instead of the Tiller server. This move has simplified the architecture of Helm and allowed it to leverage the Kubernetes user cluster security.

