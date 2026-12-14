# **Kubernetes Practical 01 – From Zero to Application Orchestration**

**Level:** Beginner to Intermediate\
**Platform:** AWS EC2\
**Operating system:** Amazon Linux 2023\
**Project:** CloudStack – Cloud & DevOps Platform\
**Tools:** Docker, Kubernetes, kubectl, Minikube, Nginx, Git

In our previous Docker practical, we manually created containers, configured networks, attached volumes and deployed a multi-container application using Docker Compose.

Now we will learn how Kubernetes manages these operations automatically, including container recovery, application scaling, networking, persistent storage and rolling updates.

We will use a single AWS EC2 instance to build our Kubernetes learning environment without creating a paid Amazon EKS cluster.

## **1. Complete practical roadmap**

| Stage | Practical                                     |
| ----- | --------------------------------------------- |
| 01    | Understand Kubernetes architecture            |
| 02    | Prepare AWS EC2 infrastructure                |
| 03    | Install and configure Docker                  |
| 04    | Install kubectl                               |
| 05    | Install Minikube                              |
| 06    | Create and verify Kubernetes cluster          |
| 07    | Create your first Pod                         |
| 08    | Perform Pod management operations             |
| 09    | Develop an HTML, CSS and JavaScript project   |
| 10    | Dockerize the application                     |
| 11    | Load Docker images into Kubernetes            |
| 12    | Create Pods using YAML                        |
| 13    | Create Kubernetes Deployments                 |
| 14    | Create Kubernetes Services                    |
| 15    | Access the application from the internet      |
| 16    | Scale application replicas                    |
| 17    | Test Kubernetes self-healing                  |
| 18    | Perform rolling updates and rollback          |
| 19    | Create and manage Namespaces                  |
| 20    | Create ConfigMaps                             |
| 21    | Create Secrets                                |
| 22    | Configure persistent storage using PV and PVC |
| 23    | Deploy a frontend and backend application     |
| 24    | Configure readiness and liveness probes       |
| 25    | Configure resource requests and limits        |
| 26    | Configure Horizontal Pod Autoscaling          |
| 27    | Configure Kubernetes Ingress                  |
| 28    | Troubleshoot application failures             |
| 29    | Kubernetes command cheat sheet                |
| 30    | Cleanup, assignments and interview questions  |

# **Stage 01 – Understand Kubernetes**

## **What is Kubernetes?**

Kubernetes, commonly known as K8s, is an open-source container orchestration platform.

It manages containerized applications by automating deployment, scaling, networking, service discovery, recovery and application updates.

Imagine you have 100 Docker containers running an application. Manually monitoring and restarting each container would be difficult. Kubernetes manages these containers according to the desired configuration you provide.

## **Docker vs Kubernetes**

| Docker                                              | Kubernetes                                        |
| --------------------------------------------------- | ------------------------------------------------- |
| Builds container images                             | Orchestrates containerized applications           |
| Runs individual containers                          | Manages Pods and workloads                        |
| Provides container networking                       | Provides cluster networking                       |
| Supports volumes                                    | Manages persistent storage resources              |
| Supports container restart policies                 | Provides workload-level self-healing              |
| Docker Compose manages multi-container applications | Kubernetes manages workloads across cluster nodes |

Docker and Kubernetes are complementary technologies, not direct replacements for one another.

## **Kubernetes architecture**

Conceptual multi-node Kubernetes architecture. Our Minikube practical will run the control plane and workloads on a single node.

## **Important Kubernetes components**

| Component          | Responsibility                                            |
| ------------------ | --------------------------------------------------------- |
| Cluster            | Complete Kubernetes environment                           |
| Control Plane      | Manages the cluster                                       |
| API Server         | Accepts Kubernetes API requests                           |
| etcd               | Stores cluster state                                      |
| Scheduler          | Selects nodes for Pods                                    |
| Controller Manager | Reconciles actual and desired state                       |
| Worker Node        | Runs application workloads                                |
| Kubelet            | Manages Pods on a node                                    |
| kube-proxy         | Supports Service networking                               |
| Container Runtime  | Runs containers                                           |
| Pod                | Smallest deployable Kubernetes unit                       |
| ReplicaSet         | Maintains the desired number of Pods                      |
| Deployment         | Manages ReplicaSets and application updates               |
| Service            | Provides stable network access to Pods                    |
| Namespace          | Logically separates resources                             |
| ConfigMap          | Stores non-sensitive configuration                        |
| Secret             | Stores sensitive configuration                            |
| PV                 | Represents persistent storage                             |
| PVC                | Requests persistent storage                               |
| Ingress            | Provides HTTP/HTTPS routing through an Ingress controller |

# **Stage 02 – Prepare AWS EC2 infrastructure**

## **Step 1: Verify your existing EC2 instance**

For Kubernetes, the server needs more resources than our basic Git or Docker practicals.

| Resource         | Minimum for this lab | Recommended       |
| ---------------- | -------------------- | ----------------- |
| Operating system | Amazon Linux 2023    | Amazon Linux 2023 |
| CPU              | 2 vCPU               | 2–4 vCPU          |
| RAM              | 4 GiB                | 8 GiB             |
| Storage          | 20 GiB               | 30 GiB            |
| Instance type    | t3.medium            | t3.large          |
| Architecture     | x86-64 or ARM64      | x86-64            |
| Internet         | Required             | Required          |

A small `t2.micro` or `t3.micro` instance is not suitable for this complete practical.

Larger EC2 instances may generate AWS charges. Stop the instance when you finish the lab.

## **Step 2: Connect to EC2**

Connect through SSH or EC2 Instance Connect.

Verify your OS:

```
cat /etc/os-release
```

Check CPU:

```
nproc
```

Check memory:

```
free -h
```

Check storage:

```
df -h
```

Check architecture:

```
uname -m
```

Check internet connectivity:

```
curl -I https://github.com
```

## **Step 3: Update the server**

```
sudo dnf update -y
```

Install supporting packages:

```
sudo dnf install -y git curl nano conntrack-tools
```

## **Step 4: Configure AWS security group**

Navigate to:

**AWS Console → EC2 → Instances → Security → Security Group → Edit inbound rules**

| Type       | Port | Source |
| ---------- | ---- | ------ |
| SSH        | 22   | My IP  |
| Custom TCP | 8080 | My IP  |
| Custom TCP | 8081 | My IP  |
| Custom TCP | 8082 | My IP  |

We will use these ports to access Kubernetes applications through port forwarding.

Do not expose the Kubernetes API server, etcd or the entire NodePort range to the public internet.

# **Stage 03 – Install Docker**

If Docker is already installed from our previous practical, verify it instead of reinstalling it.

## **Step 5: Install Docker**

```
sudo dnf install docker -y
```

## **Step 6: Start and enable Docker**

```
sudo systemctl enable --now docker
```

Check service status:

```
sudo systemctl status docker --no-pager
```

## **Step 7: Configure user permissions**

```
sudo usermod -aG docker "$USER"
```

```
newgrp docker
```

Verify:

```
groups
docker version
docker info
```

## **Step 8: Test Docker**

```
docker run --rm hello-world
```

Expected:

```
Hello from Docker!
```

Docker must work without `sudo` before proceeding.

Membership in the Docker group provides root-equivalent access. Use a trusted, individual training account.

# **Stage 04 – Install kubectl**

`kubectl` is the command-line tool used to communicate with the Kubernetes API server.

## **Step 9: Identify CPU architecture**

```
uname -m
```

Configure the architecture variable automatically:

```
case "$(uname -m)" in
  x86_64) ARCH=amd64 ;;
  aarch64) ARCH=arm64 ;;
  *) echo "Unsupported architecture" ;;
esac
```

```
echo "$ARCH"
```

## **Step 10: Download kubectl**

```
cd /tmp
```

Get the stable Kubernetes version:

```
K8S_VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
```

```
echo "$K8S_VERSION"
```

Download kubectl:

```
curl -fLO "https://dl.k8s.io/release/${K8S_VERSION}/bin/linux/${ARCH}/kubectl"
```

Download its checksum:

```
curl -fLO "https://dl.k8s.io/release/${K8S_VERSION}/bin/linux/${ARCH}/kubectl.sha256"
```

Validate the downloaded binary:

```
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Expected:

```
kubectl: OK
```

Proceed only if the checksum validation succeeds.

## **Step 11: Install kubectl**

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

## **Step 12: Verify installation**

```
kubectl version --client
```

```
which kubectl
```

Expected location:

```
/usr/local/bin/kubectl
```

The installation follows the official Kubernetes Linux binary installation method. The kubectl client should be within one minor version of the Kubernetes API server.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io\&sz=32)

Kubernetes



Remember, installing kubectl does not create a Kubernetes cluster. It only installs the client used to manage one.

# **Stage 05 – Install Minikube**

Minikube creates a small Kubernetes cluster suitable for development, testing and learning.

## **Step 13: Download Minikube**

```
cd /tmp
```

```
curl -fLO "https://storage.googleapis.com/minikube/releases/latest/minikube-linux-${ARCH}"
```

## **Step 14: Install Minikube**

```
sudo install "minikube-linux-${ARCH}" /usr/local/bin/minikube
```

## **Step 15: Verify installation**

```
minikube version
```

```
which minikube
```

Expected:

```
/usr/local/bin/minikube
```

# **Stage 06 – Create your Kubernetes cluster**

## **Step 16: Start Minikube**

Execute as your normal `ec2-user`, not as root.

```
minikube start \
  --driver=docker \
  --container-runtime=containerd \
  --cpus=2 \
  --memory=2200mb \
  --disk-size=20g
```

This configuration is intended for an EC2 instance with at least 4 GiB RAM.

For an 8 GiB instance, you can allocate more memory to Minikube, such as `4096mb`.

| Argument                         | Purpose                                                            |
| -------------------------------- | ------------------------------------------------------------------ |
| `--driver=docker`                | Uses Docker to host the Minikube node                              |
| `--container-runtime=containerd` | Uses containerd to run Kubernetes workloads                        |
| `--cpus=2`                       | Allocates two CPUs                                                 |
| `--memory=2200mb`                | Allocates cluster memory                                           |
| `--disk-size=20g`                | Requests node disk capacity; actual handling depends on the driver |

The first startup may take several minutes because Kubernetes needs to download its components.

## **Step 17: Verify Minikube status**

```
minikube status
```

Expected:

```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

## **Step 18: Verify the Kubernetes cluster**

```
kubectl cluster-info
```

```
kubectl get nodes
```

Expected:

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   v1.x.x
```

Check client and server versions:

```
kubectl version
```

If the client version is more than one minor version away from the server, repeat the kubectl installation using the server's version.

## **Step 19: Inspect the node**

```
kubectl get nodes -o wide
```

```
kubectl describe node minikube
```

Check all system Pods:

```
kubectl get pods -A
```

You should see Kubernetes system components such as CoreDNS, API server, scheduler, controller manager and etcd.

## **Step 20: Verify Docker and Kubernetes integration**

```
docker ps
```

You should see the Minikube node container.

```
minikube ip
```

Check Kubernetes contexts:

```
kubectl config get-contexts
```

```
kubectl config current-context
```

Expected:

```
minikube
```

Always verify the current context before applying or deleting Kubernetes resources.

## **Our actual lab architecture**

# **Stage 07 – Create your first Kubernetes Pod**

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage.

## **Step 21: Create an Nginx Pod**

```
kubectl run nginx-demo \
  --image=nginx:alpine \
  --port=80 \
  --restart=Never
```

## **Step 22: Verify the Pod**

```
kubectl get pods
```

Expected:

```
NAME         READY   STATUS    RESTARTS
nginx-demo   1/1     Running   0
```

Initially, the Pod may display `ContainerCreating`.

Wait until it becomes ready:

```
kubectl wait --for=condition=Ready pod/nginx-demo --timeout=180s
```

## **Step 23: Check Pod details**

```
kubectl get pods -o wide
```

This displays the Pod IP address and node information.

```
kubectl describe pod nginx-demo
```

Inspect the complete Pod configuration:

```
kubectl get pod nginx-demo -o yaml
```

## **Step 24: Access the Pod**

```
kubectl port-forward pod/nginx-demo 8080:80 --address=0.0.0.0
```

Expected:

```
Forwarding from 0.0.0.0:8080 -> 80
```

Open your browser:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

You should see the default Nginx welcome page.

Keep the terminal running while accessing the application. Press `Ctrl + C` when finished.

**Important:** Port forwarding is a temporary development and troubleshooting mechanism, not a production application exposure method. Restrict the EC2 security group to your IP.

# **Stage 08 – Kubernetes Pod management operations**

## **Step 25: Check Pod logs**

```
kubectl logs nginx-demo
```

View live logs:

```
kubectl logs -f nginx-demo
```

Press `Ctrl + C` to stop viewing.

## **Step 26: Enter the Pod container**

```
kubectl exec -it nginx-demo -- sh
```

Inside the container:

```
hostname
```

```
cat /etc/os-release
```

```
ls -la /usr/share/nginx/html
```

```
cat /usr/share/nginx/html/index.html
```

Exit:

```
exit
```

## **Step 27: Modify a file inside the Pod**

```
kubectl exec nginx-demo -- sh -c \
  'echo "<h1>My First Kubernetes Pod</h1>" > /usr/share/nginx/html/demo.html'
```

Verify:

```
kubectl exec nginx-demo -- cat /usr/share/nginx/html/demo.html
```

These changes are temporary because they are stored in the container's writable filesystem.

## **Step 28: Check Kubernetes events**

```
kubectl get events --sort-by=.metadata.creationTimestamp
```

Events help identify scheduling problems, failed image downloads, container startup errors and other issues.

## **Step 29: Delete the Pod**

```
kubectl delete pod nginx-demo
```

Verify:

```
kubectl get pods
```

Expected:

```
No resources found in default namespace.
```

Because this was a standalone Pod, Kubernetes does not automatically recreate it after deletion. Later, we will use Deployments to achieve self-healing.

# **Stage 09 – Create an attractive application project**

We will develop a Kubernetes edition of our CloudStack website.

This application will eventually communicate with a backend service and display its deployment status.

## **Step 30: Create the project structure**

```
mkdir -p ~/kubernetes-practicals/cloudstack-k8s
```

```
cd ~/kubernetes-practicals/cloudstack-k8s
```

Create directories:

```
mkdir -p frontend backend k8s
```

Create files:

```
touch frontend/index.html
touch frontend/style.css
touch frontend/script.js
touch frontend/Dockerfile
touch frontend/.dockerignore
```

Initial project structure:

```
cloudstack-k8s/
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── Dockerfile
│   └── .dockerignore
├── backend/
└── k8s/
```

## **Step 31: Create the HTML file**

```
nano frontend/index.html
```

Paste:

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>CloudStack | Kubernetes Platform</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav>
        <div class="logo">CloudStack.</div>
        <span class="status">KUBERNETES EDITION</span>
    </nav>

    <main>

        <section class="hero">

            <span class="tag">CONTAINER ORCHESTRATION</span>

            <h1>Deploy.<br>Scale. Automate.</h1>

            <p>
                A cloud-native application running on
                Kubernetes, Docker and Amazon EC2.
            </p>

            <button onclick="checkStatus()">
                Check Application
            </button>

            <p id="result"></p>

        </section>

        <section class="dashboard">

            <article class="card">
                <span>01 / ORCHESTRATION</span>
                <h2>Kubernetes</h2>
                <p>Automated application management.</p>
            </article>

            <article class="card">
                <span>02 / CONTAINERS</span>
                <h2>Docker</h2>
                <p>Portable application packaging.</p>
            </article>

            <article class="card">
                <span>03 / INFRASTRUCTURE</span>
                <h2>Amazon EC2</h2>
                <p>Cloud infrastructure and hosting.</p>
            </article>

            <article class="card">
                <span>04 / AVAILABILITY</span>
                <h2>Self-Healing</h2>
                <p>Automatic workload recovery.</p>
            </article>

        </section>

    </main>

    <footer>
        CloudStack Kubernetes Practical
        <br>
        Application Version: 1.0
    </footer>

    <script src="script.js"></script>

</body>
</html>

```

Save using `Ctrl + O`, press `Enter`, then `Ctrl + X`.

## **Step 32: Create CSS**

```
nano frontend/style.css
```

Paste:

```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080e1c;
    color: #f8fafc;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 24px 8%;
    border-bottom: 1px solid #25334b;
}

.logo {
    color: #60a5fa;
    font-size: 27px;
    font-weight: bold;
}

.status {
    color: #4ade80;
    font-size: 12px;
    letter-spacing: 1px;
}

.hero {
    padding: 85px 8%;
    background: radial-gradient(
        ellipse at top right,
        #183e80,
        #080e1c 70%
    );
}

.tag {
    color: #60a5fa;
    letter-spacing: 3px;
    font-size: 12px;
}

h1 {
    font-size: clamp(45px, 8vw, 90px);
    line-height: 1.1;
    margin: 25px 0;
}

.hero p {
    color: #94a3b8;
    max-width: 550px;
    margin-bottom: 25px;
}

button {
    background: #2563eb;
    color: white;
    padding: 15px 25px;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: #3b82f6;
}

.dashboard {
    display: grid;
    grid-template-columns: repeat(
        auto-fit, minmax(220px, 1fr)
    );
    gap: 20px;
    padding: 40px 8% 70px;
}

.card {
    background: #121d31;
    border: 1px solid #25334b;
    border-radius: 12px;
    padding: 25px;
}

.card span {
    font-size: 10px;
    color: #60a5fa;
    letter-spacing: 2px;
}

.card h2 {
    margin: 15px 0;
}

.card p {
    color: #94a3b8;
}

.card:hover {
    border-color: #60a5fa;
}

#result {
    margin-top: 20px;
    color: #4ade80;
}

footer {
    text-align: center;
    padding: 25px;
    color: #94a3b8;
    border-top: 1px solid #25334b;
}

```

Save and exit.

## **Step 33: Create JavaScript**

```
nano frontend/script.js
```

Paste:

```
async function checkStatus() {

    const result = document.getElementById("result");

    result.textContent = "Checking application...";

    try {

        const response = await fetch(
            "/index.html",
            { cache: "no-store" }
        );

        if (!response.ok) {
            throw new Error("Application unavailable");
        }

        result.textContent =
            "Application is responding successfully!";

    } catch (error) {

        result.textContent =
            "Application check failed.";
    }
}
```

Save and exit.

## **Application preview**

iframe

# **Stage 10 – Dockerize the application**

Kubernetes needs a container image to deploy our application. Therefore, we must package the website using Docker first.

## **Step 34: Create Dockerfile**

```
nano frontend/Dockerfile
```

Paste:

```
FROM nginx:alpine

LABEL maintainer="CloudStack DevOps Team"

WORKDIR /usr/share/nginx/html

COPY index.html .
COPY style.css .
COPY script.js .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## **Step 35: Configure .dockerignore**

```
nano frontend/.dockerignore
```

Paste:

```
.git
.env
.env.*
*.pem
*.key
*.log
```

## **Step 36: Build the Docker image**

From the main project directory:

```
cd ~/kubernetes-practicals/cloudstack-k8s
```

```
docker build -t cloudstack-k8s:v1 ./frontend
```

Verify:

```
docker images cloudstack-k8s
```

Expected:

```
REPOSITORY       TAG
cloudstack-k8s   v1
```

## **Step 37: Test the image using Docker**

```
docker run -d \
  --name cloudstack-docker-test \
  -p 8082:80 \
  cloudstack-k8s:v1
```

Verify:

```
docker ps
```

```
curl -I http://localhost:8082
```

Expected:

```
HTTP/1.1 200 OK
```

Open:

```
http://YOUR-EC2-PUBLIC-IP:8082
```

Once tested, remove the Docker test container:

```
docker stop cloudstack-docker-test
docker rm cloudstack-docker-test
```

We have successfully tested the application before deploying it into Kubernetes.

# **Stage 11 – Load Docker images into Kubernetes**

Our Docker image exists on the EC2 host, but Minikube uses its own container runtime.

We need to make the image available inside the Minikube node.

## **Step 38: Load the custom image**

```
minikube image load cloudstack-k8s:v1
```

## **Step 39: Verify the image**

```
minikube image ls | grep cloudstack
```

Expected output includes:

```
docker.io/library/cloudstack-k8s:v1
```

Minikube supports importing locally built images without requiring Docker Hub or another container registry.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://minikube.sigs.k8s.io\&sz=32)

minikube



# **Stage 12 – Create Kubernetes Pods using YAML**

So far, we have created Pods using CLI commands. In professional environments, Kubernetes resources are normally defined using YAML manifests.

## **Step 40: Create a Pod manifest**

```
nano k8s/pod.yaml
```

Paste:

```
apiVersion: v1
kind: Pod

metadata:
  name: cloudstack-pod
  labels:
    app: cloudstack-demo

spec:
  containers:
    - name: cloudstack
      image: cloudstack-k8s:v1
      imagePullPolicy: Never

      ports:
        - containerPort: 80
```

### **YAML explanation**

| Field                    | Purpose                                           |
| ------------------------ | ------------------------------------------------- |
| `apiVersion`             | Kubernetes API version                            |
| `kind`                   | Type of resource                                  |
| `metadata`               | Resource identification                           |
| `name`                   | Resource name                                     |
| `labels`                 | Identifiers used to organize and select resources |
| `spec`                   | Desired resource configuration                    |
| `containers`             | Container definitions                             |
| `image`                  | Container image                                   |
| `imagePullPolicy: Never` | Uses an already available local image             |
| `containerPort`          | Documents the container's listening port          |

## **Step 41: Validate the manifest**

```
kubectl apply --dry-run=client -f k8s/pod.yaml
```

## **Step 42: Deploy the Pod**

```
kubectl apply -f k8s/pod.yaml
```

Verify:

```
kubectl get pods
```

```
kubectl wait --for=condition=Ready \
  pod/cloudstack-pod --timeout=120s
```

## **Step 43: Access the application**

```
kubectl port-forward pod/cloudstack-pod \
  8080:80 --address=0.0.0.0
```

Open:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

Press `Ctrl + C` after testing.

## **Step 44: Delete the Pod using its YAML file**

```
kubectl delete -f k8s/pod.yaml
```

# **Stage 13 – Kubernetes Deployments**

A Deployment manages application replicas and updates through ReplicaSets.

Unlike a standalone Pod, a Deployment automatically replaces deleted or failed Pods.

## **Step 45: Create Deployment YAML**

```
nano k8s/deployment.yaml
```

Paste:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: cloudstack-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: cloudstack

  template:
    metadata:
      labels:
        app: cloudstack

    spec:
      containers:
        - name: cloudstack
          image: cloudstack-k8s:v1
          imagePullPolicy: Never

          ports:
            - containerPort: 80
```

## **Step 46: Deploy the application**

```
kubectl apply -f k8s/deployment.yaml
```

Wait for deployment:

```
kubectl rollout status deployment/cloudstack-deployment
```

## **Step 47: Verify Deployment, ReplicaSet and Pods**

```
kubectl get deployments
```

Expected:

```
NAME                    READY   UP-TO-DATE   AVAILABLE
cloudstack-deployment   2/2     2            2
```

Check ReplicaSets:

```
kubectl get replicasets
```

Check Pods:

```
kubectl get pods -o wide
```

Check all common workload resources:

```
kubectl get all
```

## **Deployment architecture**

The Deployment defines the desired state. The ReplicaSet ensures the required number of Pods are available.

# **Stage 14 – Kubernetes Services**

Pods can be deleted and recreated, and their IP addresses can change.

A Kubernetes Service provides a stable network endpoint for accessing a group of Pods.

## **Service types**

| Service type | Purpose                                            |
| ------------ | -------------------------------------------------- |
| ClusterIP    | Internal cluster communication                     |
| NodePort     | Exposes a Service on a node port                   |
| LoadBalancer | Integrates with a supported external load balancer |
| ExternalName | Maps a Service name to an external DNS name        |

## **Step 48: Create Service YAML**

```
nano k8s/service.yaml
```

Paste:

```
apiVersion: v1
kind: Service

metadata:
  name: cloudstack-service

spec:
  type: NodePort

  selector:
    app: cloudstack

  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
```

| Field        | Meaning                             |
| ------------ | ----------------------------------- |
| `port`       | Service port                        |
| `targetPort` | Application container port          |
| `nodePort`   | Port exposed on the Kubernetes node |
| `selector`   | Selects matching Pods               |

## **Step 49: Create the Service**

```
kubectl apply -f k8s/service.yaml
```

Verify:

```
kubectl get services
```

Expected:

```
NAME                 TYPE       PORT(S)
cloudstack-service   NodePort   80:30080/TCP
```

Check Service details:

```
kubectl describe service cloudstack-service
```

Check the selected endpoints:

```
kubectl get endpointslices \
  -l kubernetes.io/service-name=cloudstack-service
```

## **Service architecture**

# **Stage 15 – Access the application from EC2**

## **Step 50: Test the NodePort Service**

Get the Minikube node IP:

```
minikube ip
```

Test from the EC2 server:

```
curl http://$(minikube ip):30080
```

You should receive the website HTML.

## **Step 51: Expose the application to your browser**

Because Minikube uses the Docker driver, its node IP is generally internal to the EC2 host.

Simply opening EC2 port 30080 may not make the Minikube application publicly accessible.

For this lab, use:

```
kubectl port-forward service/cloudstack-service \
  8080:80 --address=0.0.0.0
```

Open:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

Expected: CloudStack website version 1.0.

After testing, press `Ctrl + C`.

Note that `kubectl port-forward service/...` selects a backing Pod for forwarding. It is not a demonstration of normal Service load balancing.

# **Stage 16 – Scale application replicas**

Scaling means increasing or decreasing the number of application instances.

## **Step 52: Check current replicas**

```
kubectl get deployments
```

Currently, two replicas should be running.

## **Step 53: Scale up to four replicas**

```
kubectl scale deployment cloudstack-deployment \
  --replicas=4
```

Verify:

```
kubectl get pods
```

```
kubectl get deployments
```

Wait until all four replicas become ready.

## **Interactive scaling demonstration**

Desired replicas

# **4**

0

4

8

**cloudstack-deployment**

Desired state: 4 Pods

Pod 1

Running

Pod 2

Running

Pod 3

Running

Pod 4

Running

Pod 5

Inactive

Pod 6

Inactive

Pod 7

Inactive

Pod 8

Inactive

docker is not required for this scaling command.

&#x20;Copy command

Simulation only. Execute the generated command on your EC2 server to change actual replicas.

## **Step 54: Scale down**

```
kubectl scale deployment cloudstack-deployment \
  --replicas=2
```

Verify:

```
kubectl get pods
```

## **Step 55: Understand declarative scaling**

Open the Deployment file:

```
nano k8s/deployment.yaml
```

Change:

```
replicas: 2
```

To:

```
replicas: 3
```

Apply:

```
kubectl apply -f k8s/deployment.yaml
```

Verify:

```
kubectl get deployments
```

Restore `replicas: 2` in the YAML file and apply it again before continuing.

In professional environments, updating the YAML file keeps the desired configuration documented and version-controlled.

# **Stage 17 – Kubernetes self-healing**

This is one of the most important Kubernetes features.

## **Step 56: List running Pods**

```
kubectl get pods -l app=cloudstack
```

## **Step 57: Delete one running Pod**

Automatically select one Pod:

```
POD_NAME=$(kubectl get pods \
  -l app=cloudstack \
  -o jsonpath='{.items[0].metadata.name}')
```

Check its name:

```
echo "$POD_NAME"
```

Delete it:

```
kubectl delete pod "$POD_NAME"
```

## **Step 58: Observe automatic recovery**

```
kubectl get pods -w
```

You should see a new Pod created automatically to maintain the desired replica count.

Press `Ctrl + C` after observing the recovery.

Kubernetes continuously reconciles the actual state with the desired state.

However, our single-node cluster cannot recover workloads onto another node if the entire EC2 instance fails.

# **Stage 18 – Rolling updates and rollback**

We will modify the application, create a new Docker image and deploy it without deliberately stopping every existing Pod.

## **Step 59: Modify application files**

```
cd ~/kubernetes-practicals/cloudstack-k8s
```

Update the version:

```
sed -i 's/Application Version: 1.0/Application Version: 2.0/g' frontend/index.html
```

Update the heading:

```
sed -i 's/Scale. Automate./Scale. Innovate./g' frontend/index.html
```

Verify:

```
grep 'Application Version' frontend/index.html
```

## **Step 60: Build version 2**

```
docker build -t cloudstack-k8s:v2 ./frontend
```

## **Step 61: Load version 2 into Minikube**

```
minikube image load cloudstack-k8s:v2
```

```
minikube image ls | grep cloudstack
```

## **Step 62: Update the Deployment**

```
kubectl set image \
  deployment/cloudstack-deployment \
  cloudstack=cloudstack-k8s:v2
```

Monitor the rollout:

```
kubectl rollout status deployment/cloudstack-deployment
```

Check Pods:

```
kubectl get pods
```

Check ReplicaSets:

```
kubectl get rs
```

## **Rolling update process**

Illustrative rolling update. The exact intermediate replica count depends on the rollout strategy.

## **Step 63: Verify the updated application**

```
curl -s http://$(minikube ip):30080 | grep 'Application Version'
```

Expected:

```
Application Version: 2.0
```

## **Step 64: Check rollout history**

```
kubectl rollout history deployment/cloudstack-deployment
```

Inspect the current image:

```
kubectl get deployment cloudstack-deployment \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

## **Step 65: Roll back to version 1**

Assume version 2 contains an application bug.

```
kubectl rollout undo deployment/cloudstack-deployment
```

Wait:

```
kubectl rollout status deployment/cloudstack-deployment
```

Verify:

```
curl -s http://$(minikube ip):30080 | grep 'Application Version'
```

Expected:

```
Application Version: 1.0
```

## **Step 66: Restore version 2**

```
kubectl set image \
  deployment/cloudstack-deployment \
  cloudstack=cloudstack-k8s:v2
```

```
kubectl rollout status deployment/cloudstack-deployment
```

Update the YAML file to match:

```
sed -i 's/cloudstack-k8s:v1/cloudstack-k8s:v2/g' k8s/deployment.yaml
```

This prevents a future YAML apply from unintentionally restoring the old image.

# **Stage 19 – Kubernetes Namespaces**

Namespaces logically separate Kubernetes resources within a cluster.

Examples include development, testing, staging and production environments.

## **Step 67: List existing Namespaces**

```
kubectl get namespaces
```

Expected default Namespaces include:

```
default
kube-system
kube-public
kube-node-lease
```

## **Step 68: Create custom Namespaces**

```
kubectl create namespace development
```

```
kubectl create namespace testing
```

```
kubectl create namespace production
```

Verify:

```
kubectl get ns
```

## **Step 69: Deploy an application into development**

```
kubectl create deployment namespace-demo \
  --image=nginx:alpine \
  -n development
```

Check:

```
kubectl get pods -n development
```

## **Step 70: Create the same application in testing**

```
kubectl create deployment namespace-demo \
  --image=nginx:alpine \
  -n testing
```

Check:

```
kubectl get deployments -A
```

The same Deployment name can exist in different Namespaces.

## **Step 71: Change the default Namespace**

```
kubectl config set-context --current \
  --namespace=development
```

Now:

```
kubectl get pods
```

Displays development Pods.

Restore the default Namespace before continuing:

```
kubectl config set-context --current \
  --namespace=default
```

## **Step 72: Remove the demonstration Namespaces**

```
kubectl delete namespace development testing production
```

This deletes the resources inside those Namespaces.

Namespaces provide logical separation, but do not automatically provide strong network or security isolation.

# **Stage 20 – Kubernetes ConfigMaps**

ConfigMaps store non-sensitive application configuration separately from the container image.

Examples include environment names, application settings, feature flags and configuration files.

## **Step 73: Create a ConfigMap**

```
nano k8s/configmap.yaml
```

Paste:

```
apiVersion: v1
kind: ConfigMap

metadata:
  name: cloudstack-config

data:
  APP_NAME: "CloudStack"
  APP_ENV: "development"
  APP_VERSION: "2.0"
  LOG_LEVEL: "INFO"
```

Apply:

```
kubectl apply -f k8s/configmap.yaml
```

Verify:

```
kubectl get configmaps
```

```
kubectl describe configmap cloudstack-config
```

## **Step 74: Attach the ConfigMap to the Deployment**

```
kubectl set env \
  deployment/cloudstack-deployment \
  --from=configmap/cloudstack-config
```

Wait for rollout:

```
kubectl rollout status deployment/cloudstack-deployment
```

## **Step 75: Verify environment variables**

```
kubectl exec deployment/cloudstack-deployment -- printenv APP_NAME
```

Expected:

```
CloudStack
```

```
kubectl exec deployment/cloudstack-deployment -- printenv APP_ENV
```

Expected:

```
development
```

## **Step 76: Modify ConfigMap values**

```
nano k8s/configmap.yaml
```

Change:

```
APP_ENV: "development"
```

To:

```
APP_ENV: "production"
```

Apply:

```
kubectl apply -f k8s/configmap.yaml
```

Environment variables in existing containers do not automatically update when a ConfigMap changes.

Restart the Deployment:

```
kubectl rollout restart deployment/cloudstack-deployment
```

```
kubectl rollout status deployment/cloudstack-deployment
```

Verify:

```
kubectl exec deployment/cloudstack-deployment -- printenv APP_ENV
```

Expected:

```
production
```

These environment variables are available inside the container, but our static HTML website does not automatically display them.

# **Stage 21 – Kubernetes Secrets**

Secrets are intended to store sensitive configuration, such as database credentials and API tokens.

For this practical, we will use dummy credentials only.

## **Step 77: Create a Secret**

```
kubectl create secret generic cloudstack-secret \
  --from-literal=DB_USERNAME=demo_user \
  --from-literal=DB_PASSWORD=demo_password_only
```

Verify:

```
kubectl get secrets
```

```
kubectl describe secret cloudstack-secret
```

The describe command shows the keys and their sizes rather than displaying the plaintext values.

## **Step 78: Attach Secret to Deployment**

```
kubectl set env \
  deployment/cloudstack-deployment \
  --from=secret/cloudstack-secret
```

Wait:

```
kubectl rollout status deployment/cloudstack-deployment
```

Verify the demo username:

```
kubectl exec deployment/cloudstack-deployment -- printenv DB_USERNAME
```

Check that the password exists without displaying it:

```
kubectl exec deployment/cloudstack-deployment -- \
  sh -c 'test -n "$DB_PASSWORD" && echo "Password configured"'
```

## **ConfigMap vs Secret**

| ConfigMap                   | Secret                     |
| --------------------------- | -------------------------- |
| Non-sensitive configuration | Sensitive configuration    |
| Application environment     | Database passwords         |
| Log levels                  | API tokens                 |
| Feature flags               | Authentication credentials |

**Security warning:** Kubernetes Secret values are generally represented using Base64 encoding, which is not encryption. Production clusters require appropriate RBAC, encryption at rest and secure secret management.

Do not commit actual credentials into GitHub or expose them in terminal logs.

# **Stage 22 – Kubernetes persistent storage**

Containers and Pods are temporary. Persistent storage allows application data to survive Pod replacement.

## **Understand PV and PVC**

| Component    | Purpose                                   |
| ------------ | ----------------------------------------- |
| PV           | Represents available persistent storage   |
| PVC          | Requests storage for an application       |
| StorageClass | Defines how storage can be provisioned    |
| Volume mount | Connects storage to a container directory |

## **Step 79: Check StorageClasses**

```
kubectl get storageclass
```

Minikube normally provides a default StorageClass named `standard`.

If it is missing, enable the storage addons:

```
minikube addons enable storage-provisioner
```

```
minikube addons enable default-storageclass
```

Verify again:

```
kubectl get storageclass
```

## **Step 80: Create a PersistentVolumeClaim**

```
nano k8s/pvc.yaml
```

Paste:

```
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: cloudstack-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: standard

  resources:
    requests:
      storage: 1Gi
```

Apply:

```
kubectl apply -f k8s/pvc.yaml
```

Verify:

```
kubectl get pvc
```

```
kubectl get pv
```

The storage provisioner should automatically create a matching PV. Depending on the StorageClass binding mode, the PVC may remain pending until a Pod uses it.

## **Step 81: Create a storage demonstration Pod**

```
nano k8s/storage-pod.yaml
```

Paste:

```
apiVersion: v1
kind: Pod

metadata:
  name: storage-demo

spec:
  containers:
    - name: storage-container
      image: busybox:1

      command:
        - sh
        - -c
        - sleep 360000

      volumeMounts:
        - name: persistent-data
          mountPath: /data

  volumes:
    - name: persistent-data

      persistentVolumeClaim:
        claimName: cloudstack-pvc
```

Apply:

```
kubectl apply -f k8s/storage-pod.yaml
```

Wait:

```
kubectl wait --for=condition=Ready \
  pod/storage-demo --timeout=180s
```

Check storage:

```
kubectl get pvc,pv
```

The PVC should now be `Bound`.

## **Step 82: Store persistent data**

```
kubectl exec -it storage-demo -- sh
```

Inside the Pod:

```
cd /data
```

```
echo "Kubernetes persistent storage practical" > message.txt
```

```
cat message.txt
```

Exit:

```
exit
```

## **Step 83: Delete the Pod**

```
kubectl delete pod storage-demo
```

Check:

```
kubectl get pvc
```

The PVC remains available.

## **Step 84: Recreate the Pod**

```
kubectl apply -f k8s/storage-pod.yaml
```

Wait:

```
kubectl wait --for=condition=Ready \
  pod/storage-demo --timeout=180s
```

Read the file:

```
kubectl exec storage-demo -- cat /data/message.txt
```

Expected:

```
Kubernetes persistent storage practical
```

You have successfully demonstrated persistent storage across Pod replacement.

Minikube storage is local to the learning environment. It is not equivalent to production-grade AWS EBS storage and may be lost if the Minikube cluster is deleted.

# **Stage 23 – Deploy a complete frontend and backend application**

Now we will convert our static website into a multi-service Kubernetes application.

The frontend will use Nginx, and the backend will use Python to return JSON application information.

## **Final application architecture**

## **Step 85: Remove the storage demonstration Pod**

We will reuse the PVC in our backend application.

```
kubectl delete pod storage-demo
```

Do not delete the PVC.

## **Step 86: Create the Python backend**

```
cd ~/kubernetes-practicals/cloudstack-k8s
```

```
nano backend/app.py
```

Paste:

```
from http.server import BaseHTTPRequestHandler, HTTPServerimport jsonimport osimport socketclass Handler(BaseHTTPRequestHandler):    def send_json(self, data, status=200):        response = json.dumps(data).encode()        self.send_response(status)        self.send_header(            "Content-Type", "application/json"        )        self.send_header(            "Content-Length", str(len(response))        )        self.end_headers()        self.wfile.write(response)    def do_GET(self):        if self.path == "/health":            self.send_json({                "status": "healthy"            })        elif self.path == "/status":
```

The backend provides two endpoints:

| Endpoint  | Purpose                         |
| --------- | ------------------------------- |
| `/health` | Backend health check            |
| `/status` | Returns application information |

## **Step 87: Create backend Dockerfile**

```
nano backend/Dockerfile
```

Paste:

```
FROM python:3.12-alpine

WORKDIR /app

COPY app.py .

EXPOSE 8000

CMD ["python", "-u", "app.py"]
```

## **Step 88: Build and load the backend image**

```
docker build -t cloudstack-backend:v1 ./backend
```

```
minikube image load cloudstack-backend:v1
```

Verify:

```
minikube image ls | grep cloudstack-backend
```

## **Step 89: Create backend Deployment**

```
nano k8s/backend-deployment.yaml
```

Paste:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: cloudstack-backend

spec:
  replicas: 1

  selector:
    matchLabels:
      app: cloudstack-backend

  template:
    metadata:
      labels:
        app: cloudstack-backend

    spec:
      containers:
        - name: backend

          image: cloudstack-backend:v1

          imagePullPolicy: Never

          ports:
            - containerPort: 8000

          envFrom:
            - configMapRef:
                name: cloudstack-config

            - secretRef:
                name: cloudstack-secret

          volumeMounts:
            - name: backend-data
              mountPath: /data

      volumes:
        - name: backend-data

          persistentVolumeClaim:
            claimName: cloudstack-pvc
```

Apply:

```
kubectl apply -f k8s/backend-deployment.yaml
```

Verify:

```
kubectl rollout status deployment/cloudstack-backend
```

```
kubectl get pods
```

## **Step 90: Create backend ClusterIP Service**

```
nano k8s/backend-service.yaml
```

Paste:

```
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  type: ClusterIP

  selector:
    app: cloudstack-backend

  ports:
    - port: 8000
      targetPort: 8000
```

Apply:

```
kubectl apply -f k8s/backend-service.yaml
```

Verify:

```
kubectl get svc
```

The backend Service is internal to the Kubernetes cluster. We do not need to expose backend port 8000 through the AWS security group.

## **Step 91: Test internal Kubernetes networking**

Create a temporary testing Pod:

```
kubectl run network-test \
  --image=busybox:1 \
  --restart=Never \
  --command -- sleep 3600
```

Wait:

```
kubectl wait --for=condition=Ready \
  pod/network-test --timeout=120s
```

Test DNS:

```
kubectl exec network-test -- nslookup backend-service
```

Test backend communication:

```
kubectl exec network-test -- \
  wget -qO- http://backend-service:8000/status
```

Expected output:

```
{
  "application": "CloudStack",
  "environment": "production",
  "status": "Running",
  "service": "Python Backend",
  "hostname": "cloudstack-backend-..."
}
```

This demonstrates Kubernetes service discovery using DNS.

## **Step 92: Configure Nginx reverse proxy**

```
nano frontend/nginx.conf
```

Paste:

```
server {

    listen 80;

    server_name _;

    root /usr/share/nginx/html;

    index index.html;

    location / {

        try_files $uri $uri/ =404;

    }

    location = /api/status {

        proxy_pass http://backend-service:8000/status;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

    }

}
```

The frontend forwards API requests to the internal backend Service.

## **Step 93: Update frontend JavaScript**

```
nano frontend/script.js
```

Replace the entire file:

```
async function checkStatus() {

    const result = document.getElementById("result");

    result.textContent = "Connecting to Kubernetes backend...";

    try {

        const response = await fetch("/api/status");

        if (!response.ok) {
            throw new Error("Backend unavailable");
        }

        const data = await response.json();

        result.textContent =
            data.application + " | " +
            data.environment + " | " +
            data.status + " | Pod: " +
            data.hostname;

    } catch (error) {

        result.textContent =
            "Backend connection failed.";
    }
}
```

## **Step 94: Update frontend Dockerfile**

```
nano frontend/Dockerfile
```

Replace:

```
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY index.html .
COPY style.css .
COPY script.js .

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## **Step 95: Build frontend version 3**

```
sed -i 's/Application Version: 2.0/Application Version: 3.0/g' frontend/index.html
```

```
docker build -t cloudstack-k8s:v3 ./frontend
```

```
minikube image load cloudstack-k8s:v3
```

## **Step 96: Update the frontend Deployment**

```
kubectl set image \
  deployment/cloudstack-deployment \
  cloudstack=cloudstack-k8s:v3
```

```
kubectl rollout status deployment/cloudstack-deployment
```

Update the YAML:

```
sed -i 's/cloudstack-k8s:v2/cloudstack-k8s:v3/g' k8s/deployment.yaml
```

## **Step 97: Verify the complete application**

```
kubectl get deployments
```

Expected:

```
NAME                    READY
cloudstack-backend      1/1
cloudstack-deployment   2/2
```

```
kubectl get pods
```

```
kubectl get services
```

Test the backend through the frontend:

```
curl http://$(minikube ip):30080/api/status
```

## **Step 98: Access the application in the browser**

```
kubectl port-forward service/cloudstack-service \
  8080:80 --address=0.0.0.0
```

Open:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

Click **Check Application**.

Expected output:

```
CloudStack | production | Running | Pod: cloudstack-backend-...
```

Press `Ctrl + C` after testing.

You have now deployed a complete frontend-backend application using Kubernetes Deployments, Services, ConfigMaps, Secrets and persistent storage.

# **Stage 24 – Kubernetes health checks**

Kubernetes supports three important types of probes.

| Probe           | Purpose                                                 |
| --------------- | ------------------------------------------------------- |
| Liveness probe  | Determines whether a container should be restarted      |
| Readiness probe | Determines whether a Pod should receive Service traffic |
| Startup probe   | Allows slow-starting applications time to initialize    |

## **Step 99: Update backend Deployment**

```
nano k8s/backend-deployment.yaml
```

Replace the entire file with:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: cloudstack-backend

spec:
  replicas: 1

  selector:
    matchLabels:
      app: cloudstack-backend

  template:
    metadata:
      labels:
        app: cloudstack-backend

    spec:
      containers:
        - name: backend

          image: cloudstack-backend:v1

          imagePullPolicy: Never

          ports:
            - containerPort: 8000

          envFrom:
            - configMapRef:
                name: cloudstack-config

            - secretRef:
                name: cloudstack-secret

          startupProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 5
            failureThreshold: 12

          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 5
            failureThreshold: 3

          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 10
            failureThreshold: 3

          volumeMounts:
            - name: backend-data
              mountPath: /data

      volumes:
        - name: backend-data

          persistentVolumeClaim:
            claimName: cloudstack-pvc
```

Apply:

```
kubectl apply -f k8s/backend-deployment.yaml
```

Verify:

```
kubectl rollout status deployment/cloudstack-backend
```

```
kubectl describe pods -l app=cloudstack-backend
```

Look for the Startup, Liveness and Readiness probe configuration.

## **Step 100: Simulate a readiness probe failure**

Patch the readiness endpoint to an incorrect path:

```
kubectl patch deployment cloudstack-backend \
  --type=strategic \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"backend","readinessProbe":{"httpGet":{"path":"/invalid","port":8000}}}]}}}}'
```

Wait approximately 30 seconds, then check:

```
kubectl get pods -l app=cloudstack-backend
```

A new Pod should fail its readiness check.

```
kubectl describe pods -l app=cloudstack-backend
```

Look for:

```
Readiness probe failed
HTTP probe failed with statuscode: 404
```

The Deployment may retain the previous healthy Pod during the failed rollout.

Restore the correct configuration:

```
kubectl apply -f k8s/backend-deployment.yaml
```

```
kubectl rollout status deployment/cloudstack-backend
```

# **Stage 25 – CPU and memory management**

Kubernetes resource requests and limits help manage available cluster capacity.

| Configuration  | Purpose                                                |
| -------------- | ------------------------------------------------------ |
| CPU request    | CPU capacity used for scheduling decisions             |
| CPU limit      | Maximum CPU usage before throttling                    |
| Memory request | Memory capacity used for scheduling decisions          |
| Memory limit   | Memory boundary that can trigger container termination |

## **Step 101: Configure frontend resources**

Replace the frontend Deployment file with the final configuration:

```
nano k8s/deployment.yaml
```

Paste:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: cloudstack-deployment

spec:
  replicas: 2

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: cloudstack

  template:
    metadata:
      labels:
        app: cloudstack

    spec:
      containers:
        - name: cloudstack

          image: cloudstack-k8s:v3

          imagePullPolicy: Never

          ports:
            - containerPort: 80

          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5

          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10

          resources:

            requests:
              cpu: "50m"
              memory: "64Mi"

            limits:
              cpu: "200m"
              memory: "128Mi"
```

Apply:

```
kubectl apply -f k8s/deployment.yaml
```

```
kubectl rollout status deployment/cloudstack-deployment
```

## **Step 102: Configure backend resources**

```
kubectl set resources deployment cloudstack-backend \
  --requests=cpu=50m,memory=64Mi \
  --limits=cpu=200m,memory=128Mi
```

Wait:

```
kubectl rollout status deployment/cloudstack-backend
```

For configuration consistency, add the same `resources` section to the backend YAML under its container definition.

## **Step 103: Inspect resource configuration**

```
kubectl describe deployment cloudstack-deployment
```

CPU measurement:

```
1000m = 1 CPU
500m  = 0.5 CPU
100m  = 0.1 CPU
50m   = 0.05 CPU
```

Memory measurement:

```
1024Mi = 1Gi
```

# **Stage 26 – Horizontal Pod Autoscaler (HPA)**

HPA automatically adjusts the number of Pod replicas based on observed metrics.

## **Step 104: Enable Metrics Server**

```
minikube addons enable metrics-server
```

Verify:

```
kubectl get pods -n kube-system
```

Wait for Metrics Server:

```
kubectl rollout status deployment/metrics-server \
  -n kube-system --timeout=180s
```

Metrics may take additional time to become available.

## **Step 105: Check resource utilization**

```
kubectl top nodes
```

```
kubectl top pods
```

Expected output format:

```
NAME                    CPU(cores)   MEMORY(bytes)
cloudstack-backend-...  ...          ...
cloudstack-deployment-... ...        ...
```

If metrics are unavailable, wait approximately one minute and retry.

## **Step 106: Create HPA YAML**

```
nano k8s/hpa.yaml
```

Paste:

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: cloudstack-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: cloudstack-deployment

  minReplicas: 2

  maxReplicas: 5

  metrics:
    - type: Resource

      resource:
        name: cpu

        target:
          type: Utilization
          averageUtilization: 50
```

Apply:

```
kubectl apply -f k8s/hpa.yaml
```

Verify:

```
kubectl get hpa
```

```
kubectl describe hpa cloudstack-hpa
```

## **Step 107: Understand autoscaling**

### **HPA autoscaling simulator**

Average CPU utilization

# **85%**

0%

50% target

100%

150%

Current replicas

# **2**

Desired replicas

# **4**

Maximum replicas

# **5**

Pod 1

Pod 2

Pod 3

Pod 4

Pod 5

\\[ \left\lceil 2 \times \frac{85}{50}\right\rceil = 4 \\]

Illustrative calculation constrained to 2–5 replicas. Actual HPA decisions also consider tolerance, missing metrics, readiness and stabilization policies.

## **Step 108: Generate application load**

Open a second EC2 SSH session.

Execute:

```
kubectl run load-generator \
  --image=busybox:1 \
  --restart=Never \
  --command -- sh -c \
  'for i in 1 2 3 4; do while true; do wget -qO- http://cloudstack-service > /dev/null; done & done; wait'
```

In your original terminal:

```
kubectl get hpa -w
```

In another terminal, check:

```
kubectl top pods
```

```
kubectl get deployments
```

If the load is sufficient, HPA should increase the replica count.

Nginx serves static content efficiently, so this workload may not generate enough CPU utilization to trigger scaling. Do not assume that HPA has failed merely because the replica count remains unchanged.

## **Step 109: Stop the load generator**

```
kubectl delete pod load-generator
```

Monitor:

```
kubectl get hpa
```

The replica count should eventually return towards the minimum if it previously increased. Scale-down stabilization may take several minutes.

# **Stage 27 – Kubernetes Ingress**

Ingress provides HTTP routing to Kubernetes Services, commonly using domain names and URL paths.

For this learning environment, we will use Minikube's Ingress addon if supported by the installed release and CPU architecture.

Ingress requires a compatible controller; creating an Ingress resource alone is not sufficient.

## **Step 110: Enable Ingress**

```
minikube addons enable ingress
```

Verify:

```
kubectl get pods -n ingress-nginx
```

Wait for the controller:

```
kubectl rollout status deployment/ingress-nginx-controller \
  -n ingress-nginx --timeout=300s
```

Check IngressClass:

```
kubectl get ingressclass
```

If the addon is unavailable or unsupported, retain the NodePort Service and complete the remaining practicals. Do not install an arbitrary controller on a shared cluster.

## **Step 111: Create Ingress YAML**

```
nano k8s/ingress.yaml
```

Paste:

```
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: cloudstack-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: cloudstack.local

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: cloudstack-service

                port:
                  number: 80
```

Apply:

```
kubectl apply -f k8s/ingress.yaml
```

Verify:

```
kubectl get ingress
```

```
kubectl describe ingress cloudstack-ingress
```

## **Step 112: Test domain-based routing**

From the EC2 terminal:

```
curl -H "Host: cloudstack.local" \
  http://$(minikube ip)/
```

Test API routing:

```
curl -H "Host: cloudstack.local" \
  http://$(minikube ip)/api/status
```

Expected: website HTML and backend JSON respectively.

## **Ingress architecture**

The domain `cloudstack.local` is only a demonstration hostname. It is not a registered public domain.

For a new production deployment, evaluate a maintained Ingress or Gateway API controller rather than relying on the legacy ingress-nginx learning addon.

# **Stage 28 – Kubernetes troubleshooting practicals**

As an Application Support Engineer or DevOps Engineer, troubleshooting is as important as deployment.

## **Scenario 01 – ImagePullBackOff**

Create a Pod with a nonexistent image:

```
kubectl run broken-image \
  --image=nginx:invalid-demo-tag \
  --restart=Never
```

Check:

```
kubectl get pods
```

```
kubectl describe pod broken-image
```

Expected error:

```
ErrImagePull
```

Eventually:

```
ImagePullBackOff
```

Solution:

```
kubectl delete pod broken-image
```

```
kubectl run fixed-image \
  --image=nginx:alpine \
  --restart=Never
```

Verify:

```
kubectl wait --for=condition=Ready \
  pod/fixed-image --timeout=120s
```

Cleanup:

```
kubectl delete pod fixed-image
```

## **Scenario 02 – CrashLoopBackOff**

Create a container that exits with an error:

```
kubectl run crash-demo \
  --image=busybox:1 \
  --restart=Always \
  --command -- sh -c 'echo "Application startup failed"; exit 1'
```

Check:

```
kubectl get pods
```

```
kubectl logs crash-demo
```

Check previous container logs:

```
kubectl logs crash-demo --previous
```

```
kubectl describe pod crash-demo
```

Expected status after repeated failures:

```
CrashLoopBackOff
```

Solution: identify and correct the application startup command or underlying error.

Cleanup:

```
kubectl delete pod crash-demo
```

## **Scenario 03 – Backend unavailable**

Scale the backend to zero:

```
kubectl scale deployment cloudstack-backend --replicas=0
```

Verify:

```
kubectl get pods
```

Check frontend:

```
curl -I http://$(minikube ip):30080/
```

The frontend should still respond.

Check API:

```
curl -i http://$(minikube ip):30080/api/status
```

Expected:

```
502 Bad Gateway
```

Depending on networking and timeout behavior, another gateway error may appear.

Check Service endpoints:

```
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

Restore the backend:

```
kubectl scale deployment cloudstack-backend --replicas=1
```

```
kubectl rollout status deployment/cloudstack-backend
```

Test again:

```
curl http://$(minikube ip):30080/api/status
```

## **Scenario 04 – Incorrect Service selector**

Modify the frontend Service selector temporarily:

```
kubectl patch service cloudstack-service \
  -p '{"spec":{"selector":{"app":"wrong-application"}}}'
```

Check:

```
kubectl describe service cloudstack-service
```

```
kubectl get endpointslices \
  -l kubernetes.io/service-name=cloudstack-service
```

There should be no usable application endpoints.

Restore the Service:

```
kubectl apply -f k8s/service.yaml
```

Verify:

```
curl -I http://$(minikube ip):30080
```

## **Scenario 05 – Pod stuck in Pending**

Create a Pod requesting more CPU than our cluster has:

```
nano k8s/pending-demo.yaml
```

Paste:

```
apiVersion: v1
kind: Pod

metadata:
  name: pending-demo

spec:
  containers:
    - name: nginx
      image: nginx:alpine

      resources:
        requests:
          cpu: "10"
          memory: "1Gi"
```

Apply:

```
kubectl apply -f k8s/pending-demo.yaml
```

Check:

```
kubectl get pods
```

```
kubectl describe pod pending-demo
```

Expected scheduling error includes:

```
Insufficient cpu
```

Solution: reduce the resource request or provide additional node capacity.

Cleanup:

```
kubectl delete -f k8s/pending-demo.yaml
```

## **Kubernetes troubleshooting flow**

# **Stage 29 – Kubernetes command cheat sheet**

## **Cluster management**

| Command                          | Purpose              |
| -------------------------------- | -------------------- |
| `minikube start`                 | Start cluster        |
| `minikube status`                | Check cluster status |
| `minikube stop`                  | Stop cluster         |
| `minikube delete`                | Delete cluster       |
| `minikube ip`                    | Get node IP          |
| `minikube image load IMAGE`      | Import image         |
| `kubectl cluster-info`           | Cluster information  |
| `kubectl get nodes`              | List nodes           |
| `kubectl describe node minikube` | Inspect node         |

## **Pod management**

| Command                        | Purpose                    |
| ------------------------------ | -------------------------- |
| `kubectl get pods`             | List Pods                  |
| `kubectl get pods -A`          | Pods across all Namespaces |
| `kubectl get pods -o wide`     | Detailed Pod listing       |
| `kubectl describe pod NAME`    | Inspect Pod                |
| `kubectl logs NAME`            | View logs                  |
| `kubectl logs NAME --previous` | Previous container logs    |
| `kubectl logs -f NAME`         | Live logs                  |
| `kubectl exec -it NAME -- sh`  | Enter container            |
| `kubectl delete pod NAME`      | Delete Pod                 |
| `kubectl top pods`             | Resource utilization       |

## **Deployment management**

| Command                                             | Purpose                    |
| --------------------------------------------------- | -------------------------- |
| `kubectl get deployments`                           | List Deployments           |
| `kubectl get rs`                                    | List ReplicaSets           |
| `kubectl apply -f FILE`                             | Create or update resources |
| `kubectl delete -f FILE`                            | Delete defined resources   |
| `kubectl scale deployment NAME --replicas=3`        | Scale workload             |
| `kubectl set image deployment/NAME CONTAINER=IMAGE` | Update image               |
| `kubectl rollout status deployment/NAME`            | Monitor update             |
| `kubectl rollout history deployment/NAME`           | Revision history           |
| `kubectl rollout undo deployment/NAME`              | Rollback                   |
| `kubectl rollout restart deployment/NAME`           | Restart workload           |

## **Networking and storage**

| Command                      | Purpose                   |
| ---------------------------- | ------------------------- |
| `kubectl get svc`            | List Services             |
| `kubectl get endpointslices` | Inspect Service endpoints |
| `kubectl get ingress`        | List Ingress resources    |
| `kubectl get pv`             | List PersistentVolumes    |
| `kubectl get pvc`            | List claims               |
| `kubectl get storageclass`   | List storage classes      |
| `kubectl get configmaps`     | List ConfigMaps           |
| `kubectl get secrets`        | List Secrets              |
| `kubectl get hpa`            | List autoscalers          |
| `kubectl get events`         | View cluster events       |

# **Stage 30 – Final project verification and cleanup**

## **Step 113: Verify all application resources**

```
kubectl get all
```

```
kubectl get configmap,secret,pvc,pv,hpa
```

```
kubectl get ingress
```

```
kubectl top nodes
```

```
kubectl top pods
```

Test the application one final time:

```
curl -I http://$(minikube ip):30080
```

```
curl http://$(minikube ip):30080/api/status
```

## **Step 114: Verify persistent backend storage**

The backend has mounted the PVC at `/data`.

Check the file created in our previous storage practical:

```
kubectl exec deployment/cloudstack-backend -- \
  cat /data/message.txt
```

Expected:

```
Kubernetes persistent storage practical
```

This proves that the PVC can be reused by a different workload.

## **Final project structure**

```
cloudstack-k8s/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── nginx.conf
│   ├── Dockerfile
│   └── .dockerignore
│
├── backend/
│   ├── app.py
│   └── Dockerfile
│
└── k8s/
    ├── pod.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── pvc.yaml
    ├── storage-pod.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── hpa.yaml
    ├── ingress.yaml
    └── pending-demo.yaml
```

The Secret was created using a CLI command, so there is no Secret YAML containing credentials in the project.

## **Step 115: Stop the application safely**

If you want to continue the practical later, simply stop Minikube:

```
minikube stop
```

When you return:

```
minikube start
```

This is the recommended approach if you want to preserve your learning environment.

## **Step 116: Delete application resources permanently**

Only perform these commands if you have completed the practical and no longer need the deployment.

```
kubectl delete -f k8s/hpa.yaml --ignore-not-found
```

```
kubectl delete -f k8s/ingress.yaml --ignore-not-found
```

```
kubectl delete -f k8s/service.yaml
```

```
kubectl delete -f k8s/deployment.yaml
```

```
kubectl delete -f k8s/backend-service.yaml
```

```
kubectl delete -f k8s/backend-deployment.yaml
```

```
kubectl delete pod network-test --ignore-not-found
```

```
kubectl delete configmap cloudstack-config
```

```
kubectl delete secret cloudstack-secret
```

Delete persistent storage only if the stored data is no longer required:

```
kubectl delete pvc cloudstack-pvc
```

Depending on the reclaim policy, deleting the PVC may permanently delete its underlying storage.

## **Step 117: Delete the Kubernetes cluster**

```
minikube delete
```

This removes the Minikube cluster and its Kubernetes resources.

## **Step 118: Remove custom Docker images**

```
docker rmi cloudstack-k8s:v1
docker rmi cloudstack-k8s:v2
docker rmi cloudstack-k8s:v3
docker rmi cloudstack-backend:v1
```

Check remaining resources:

```
docker ps -a
docker images
docker system df
```

Keep the source code for future Jenkins, GitHub Actions and AWS EKS practicals.

Remove temporary security group rules for ports 8080, 8081 and 8082 if they are no longer required by other applications.

# **Kubernetes practical completion checklist**

# **0%**

0 of 40 tasks completed

Prepare AWS EC2 server

Install Docker

Install kubectl

Install Minikube

Create Kubernetes cluster

Inspect nodes and system Pods

Create first Nginx Pod

Practice Pod logs and exec

Develop HTML/CSS/JS application

Create Dockerfile and build image

Load image into Minikube

Create Pod using YAML

Create Deployment and ReplicaSet

Create NodePort Service

Access application from browser

Scale application replicas

Test automatic Pod recovery

Build and deploy version 2

Perform rolling update and rollback

Create Namespaces

Configure ConfigMaps

Configure Secrets

Create PVC and verify persistent storage

Develop Python backend

Create backend ClusterIP Service

Test internal DNS

Configure Nginx reverse proxy

Deploy frontend and backend together

Configure health probes

Configure CPU and memory limits

Install Metrics Server

Configure HPA

Practice application load testing

Configure Ingress

Troubleshoot ImagePullBackOff

Troubleshoot CrashLoopBackOff

Troubleshoot backend and Service failures

Troubleshoot Pending Pods

Verify final application

Perform safe cleanup

Reset progress

# **Practical assignments for students**

| Assignment                        | Expected result                   |
| --------------------------------- | --------------------------------- |
| Install Kubernetes using Minikube | Running single-node cluster       |
| Deploy an Apache Pod              | Working default web page          |
| Create a personal portfolio       | HTML, CSS and JS project          |
| Dockerize the portfolio           | Custom Docker image               |
| Create a Deployment               | Three running replicas            |
| Create a NodePort Service         | Application accessibility         |
| Delete one managed Pod            | Automatic replacement             |
| Deploy application version 2      | Successful rolling update         |
| Roll back to version 1            | Previous application restored     |
| Create two Namespaces             | Separate workloads                |
| Configure a ConfigMap             | Environment variables available   |
| Create a Secret                   | Dummy credentials configured      |
| Create a PVC                      | Data survives Pod deletion        |
| Deploy frontend and backend       | Internal service communication    |
| Configure health probes           | Application health monitoring     |
| Configure HPA                     | Autoscaling configuration         |
| Create a broken Pod               | Identify and resolve errors       |
| Upload manifests to GitHub        | Version-controlled infrastructure |

# **Kubernetes interview questions**

| No. | Interview question                                                       |
| --- | ------------------------------------------------------------------------ |
| 1   | What is Kubernetes?                                                      |
| 2   | What is container orchestration?                                         |
| 3   | What is the difference between Docker and Kubernetes?                    |
| 4   | What is a Kubernetes cluster?                                            |
| 5   | What is the difference between a control plane and worker node?          |
| 6   | What is the Kubernetes API server?                                       |
| 7   | What is etcd?                                                            |
| 8   | What is the role of the scheduler?                                       |
| 9   | What is kubelet?                                                         |
| 10  | What is a Pod?                                                           |
| 11  | Can a Pod contain multiple containers?                                   |
| 12  | What is a ReplicaSet?                                                    |
| 13  | What is a Deployment?                                                    |
| 14  | What is the difference between a Pod and Deployment?                     |
| 15  | What happens when a Deployment-managed Pod is deleted?                   |
| 16  | What is a Kubernetes Service?                                            |
| 17  | What is the difference between ClusterIP and NodePort?                   |
| 18  | What is a LoadBalancer Service?                                          |
| 19  | What are labels and selectors?                                           |
| 20  | What is a Namespace?                                                     |
| 21  | What is a ConfigMap?                                                     |
| 22  | What is a Kubernetes Secret?                                             |
| 23  | What is the difference between PV and PVC?                               |
| 24  | What is a StorageClass?                                                  |
| 25  | What is a rolling update?                                                |
| 26  | How do you perform a rollback?                                           |
| 27  | What is Kubernetes self-healing?                                         |
| 28  | What is a liveness probe?                                                |
| 29  | What is a readiness probe?                                               |
| 30  | What is a startup probe?                                                 |
| 31  | What are resource requests and limits?                                   |
| 32  | What is HPA?                                                             |
| 33  | What is Kubernetes Ingress?                                              |
| 34  | What causes ImagePullBackOff?                                            |
| 35  | What causes CrashLoopBackOff?                                            |
| 36  | Why does a Pod remain in Pending state?                                  |
| 37  | How do you check Kubernetes application logs?                            |
| 38  | How do Kubernetes Pods communicate?                                      |
| 39  | What is the difference between Minikube and Amazon EKS?                  |
| 40  | How do you troubleshoot a Kubernetes application that is not accessible? |

# **Recommended class-wise teaching schedule**

Since these practicals are intended for beginner-level DevOps and Application Support students, I recommend splitting Kubernetes into six sessions rather than teaching everything in one class.

| Day    | Topics                                           | Duration |
| ------ | ------------------------------------------------ | -------- |
| Day 01 | Architecture, installation, cluster, Pods        | 2 hours  |
| Day 02 | Docker image, YAML, Deployment, Services         | 2 hours  |
| Day 03 | Scaling, self-healing, rolling updates, rollback | 2 hours  |
| Day 04 | Namespaces, ConfigMaps, Secrets, PV and PVC      | 2 hours  |
| Day 05 | Frontend-backend deployment, networking, probes  | 3 hours  |
| Day 06 | HPA, Ingress, troubleshooting and assessment     | 3 hours  |

Total recommended hands-on training: **14 hours.**

# **Complete DevOps learning flow**

Green checkmarks indicate topics for which practical guides have been covered, not verified student completion.

## **Final practical summary**

Practical stages

# **30**

Implementation steps

# **118**

Student assignments

# **18**

Interview questions

# **40**

Troubleshooting scenarios

# **5**

Recommended training

# **14 hrs**

**Implementation notes:** I selected Minikube with the Docker driver and containerd runtime rather than kubeadm or Amazon EKS to keep the practical accessible for beginners. The commands and application have not been executed on your actual EC2 server. Available RAM, installed Kubernetes versions, addon compatibility and network settings must be verified during implementation. This is a single-node training environment, not a production high-availability Kubernetes cluster.

Official references: [Kubernetes documentation](https://kubernetes.io/docs/?utm_source=chatgpt.com) and [Minikube installation guide](https://minikube.sigs.k8s.io/docs/start/?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://minikube.sigs.k8s.io\&sz=32)

minikube
