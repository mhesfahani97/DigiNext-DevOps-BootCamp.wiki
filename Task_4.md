**Before starting any task, we should learn the definition of some keywords:**

**What is Kubernetes?** Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. Think of it as a tool that helps you manage and coordinate multiple containers that make up an application.
 - Imagine you have a complex web application with various components like a web server, a database, and a caching system. Kubernetes acts like a traffic cop, ensuring these containers are deployed on the right servers, scaling them up or down based on demand, and restarting any that fail. Just like a conductor guiding an orchestra, Kubernetes keeps everything in harmony, making sure your application runs reliably and efficiently in production.
 - Imagine you have a complex web application with various components like a web server, a database, and a caching system. Kubernetes acts like a traffic cop, ensuring these containers are deployed on the right servers, scaling them up or down based on demand, and restarting any that fail. Just like a conductor guiding an orchestra, Kubernetes keeps everything in harmony, making sure your application runs reliably and efficiently in production.

<p align="center">
  <img width="300" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/03561b54-feef-48ae-ba1f-a2246c908d7c">
</p>

**What is kubeadm?** Kubeadm is a tool in the Kubernetes ecosystem that simplifies the process of setting up and managing a Kubernetes cluster. It helps you bootstrap a cluster by handling tasks like initializing the control plane, joining nodes, and configuring cluster networking.

 - Think of it as the "wizard" that assists in creating a cluster of machines that will run your Kubernetes applications.

 - In a real production example, let's say you're setting up a Kubernetes cluster for a microservices-based e-commerce platform. You have multiple virtual machines or cloud instances that will act as nodes in your cluster. Instead of manually configuring each node and managing the cluster components individually, you can use Kubeadm. It automates the process of getting your nodes ready, establishing communication between them, and preparing the cluster for your containerized applications. This saves you time and reduces the chance of human error, making your production environment more reliable and easier to manage.

<p align="center">
  <img width="250" height="250" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/5b7b367c-6e88-443b-9d62-d02d12c3dd95">
</p>

**What is kubectl?** Kubectl is the command-line tool used to interact with Kubernetes clusters. It allows you to deploy and manage applications, inspect and manage cluster resources, and troubleshoot issues within the Kubernetes environment.

 - Think of kubectl as the "remote control" for your Kubernetes cluster.

 - In a real production example, let's say you have a Kubernetes cluster running a backend API for a mobile app. With kubectl, you can deploy a new version of the API by simply running a command, like updating the app on a smartphone. You can also check the status of pods, scale the application up or down, and roll back to a previous version if needed. This tool gives you the power to efficiently manage and monitor your application's components in the Kubernetes cluster, ensuring they're running smoothly and delivering a seamless experience to users.

<p align="center">
  <img width="500" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/5960354b-b1fa-4119-b744-daf75d45de8b">
</p>

**What is kubelet?** Kubelet is a crucial component of a Kubernetes node that manages and maintains individual containers within pods, ensuring they're running as intended.

 - Think of kubelet as the "caretaker" of containers on a specific node in your Kubernetes cluster.

 - In a real production example, let's consider a video streaming service deployed on Kubernetes. Each video stream is contained within its pod, and these pods are distributed across different nodes in the cluster. The kubelet on each node is responsible for making sure the pods are up and running. If a pod fails or becomes unhealthy due to a software issue, Kubelet takes action to restart the pod or even reschedule it to another node if necessary. This automatic management ensures that the video streams continue uninterrupted and users have a smooth experience, even if underlying hardware or software issues occur within the cluster.

<p align="center">
  <img width="470" height="250" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/928d51ae-ee6d-4d32-8b76-ba41278683f1">
</p>

**What is scheduling in this concept?** Scheduling in the context of Kubernetes refers to the process of assigning pods (which contain your application's containers) to specific nodes within the cluster for execution.

 - Think of scheduling as the "matchmaking" that decides which pods should run on which nodes.

 - In a real production example, imagine you have an e-commerce application running on Kubernetes. This application consists of different microservices, each in its pod. The scheduling process involves deciding which nodes in the cluster should host these pods. Factors like available resources (CPU, memory), node health, and any special requirements of the pods influence this decision. For instance, if a pod requires a lot of CPU power, the Kubernetes scheduler will aim to place it on a node with sufficient CPU resources. This intelligent allocation ensures efficient resource utilization and high availability, making your application responsive and resilient even during traffic spikes.

**What is a pod?** In Kubernetes, a pod is the smallest deployable unit that can hold one or more containers. Containers within the same pod share the same network namespace, IP address, and storage, making them tightly coupled.

 - Think of a pod as a "group" of containers that work closely together and share resources.

 - In a real production example, consider a content management system (CMS) deployed on Kubernetes. A pod in this context could consist of two containers: one for the CMS application code and another for the associated database. These containers need to communicate closely, and they can do so efficiently within the same pod due to the shared networking. This setup ensures that the application code can access the database without external networking, making communication faster and more secure. By grouping these related containers into a single pod, Kubernetes simplifies management and ensures they're scheduled together on the same node.

<p align="center">
  <img width="280" height="280" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/90a09fd4-7d1b-44e9-b4a1-cb2a204b82f4">
</p>

**attention 2** Imagine you have a pod hosting a container that provides a service to clients. As demand increases and the load on that container grows, instead of adding more containers to the same pod (which would essentially be like hiring more staff for a small office), you would create a new pod. This new pod would have the same type of container as the original one. it will done on the same node or another node.

**attention 2** It is better to use single-container and not multi-container in a pod.

**What is a helper container?** A helper container in a pod is an additional container that is included to provide support or auxiliary functionality to the main application container within the same pod.

 - Think of a helper container as a "sidekick" that assists the main container in specific tasks.

 - In a real production example, consider a microservices architecture where each microservice is deployed within its pod. One microservice might require periodic backup of its data to an external storage service. Instead of adding this backup functionality directly into the main microservice code, a helper container can be included in the same pod. This helper container is responsible for performing scheduled backups and transferring data to the storage service. By isolating backup-related tasks into a helper container, you maintain a cleaner separation of concerns and reduce complexity in the main microservice container. This approach also allows for easier updates or modifications to the backup process without affecting the main microservice's functionality.

**What is a pod network?** A pod network in Kubernetes is a virtual network that enables communication between pods, even if they are running on different nodes within the cluster. It provides a way for containers in different pods to exchange data securely and efficiently.

 - Think of a pod network as the "internet" that connects pods across your Kubernetes cluster.

 - In a real production example, let's say you have a Kubernetes cluster running a multi-tier web application. The frontend pods handle user requests, the backend pods manage business logic, and the database pods store data. These pods are distributed across various nodes. The pod network ensures that frontend pods can communicate with backend pods, which in turn can access the databases. Even if these pods are on different physical machines, the pod network ensures seamless communication, creating a cohesive application experience for users. This network abstraction shields developers from the complexities of actual network configurations and helps maintain the logical connectivity of the application's components.  
[This](https://opensource.com/article/22/6/kubernetes-networking-fundamentals) is the best site for understanding podnetwork.
<p align="center">
  <img width="600" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/94d06faf-07e8-43b3-a4fe-390ba449cfe1">
</p>

**what is manifest?** In Kubernetes, a manifest is a declarative configuration file written in YAML or JSON that describes the desired state of Kubernetes resources. Manifests define what resources should be created, their properties, and how they should be orchestrated within the cluster.

**three short example codes in YAML**  
key/value pair  
```yaml
name: Donald Trump
country: USA
```
array or list
```yaml
fruits:
 - apple
 - banana
```
Dictionary or map
```yaml
person:
  name: Donald Trump
  country: USA
```
This YAML code defines a list of users. Each user is a dictionary that contains the keys name, age, and address. The key address is a nested dictionary that contains the keys street, city, and state.
```yaml
users:
  - name: John Doe
    age: 30
    address:
      street: Main Street
      city: Anytown
      state: CA
  - name: Jane Doe
    age: 25
    address:
      street: Elm Street
      city: Nowhere
      state: NY
```
**what is replicaset?** 

 **what is deployment?**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: myapp
    type: front-end
```
`apiVersion:` Specifies the version of the Kubernetes API being used, in this case, apps/v1.
`kind:` Specifies the type of Kubernetes resource being created, which is a Deployment in this case.
`metadata:` Contains metadata about the Deployment, including its name and labels.

```yaml
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
```
`spec:` Describes the desired state of the Deployment.
`replicas:` Specifies the number of replicas (Pods) that should be created and maintained.
`selector:` Defines how the Deployment selects which Pods to manage.
`matchLabels:` Specifies that the Deployment will manage Pods with the label app: myapp.

```yaml
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
```
`template:` Defines the template for creating Pods controlled by this Deployment.
`metadata:` Contains metadata for the Pods created by the template.
`labels:` Labels to apply to the Pods. In this case, the label app: myapp is applied.
`spec:` Describes the specification of the Pods created by this template.
`containers:` Specifies the containers running in the Pod.
‍‍`name:` The name of the container within the Pod, which is "nginx-container" in this case.
`image:` Specifies the Docker image to use for this container, which is "nginx:latest" in this example.

```yaml
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"
        ports:
        - containerPort: 80
```
‍`resources:` Defines resource requests and limits for the container.
`requests:` The amount of CPU and memory requested by the container.
`limits:` The maximum amount of CPU and memory that the container can use.
ports: Specifies the ports that the container exposes.
containerPort: Indicates that the container listens on port 80.

