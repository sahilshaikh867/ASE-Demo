# **Docker Practical 01 – From Zero to Multi-Container Deployment**

**Level:** Beginner to Intermediate\
**Platform:** AWS EC2\
**Operating system:** Amazon Linux 2023\
**Project:** CloudStack – A static DevOps website\
**Tools:** Linux, Docker, Nginx, Docker Compose

In this practical, we will develop a basic website, deploy it using Docker, perform container management operations and gradually move towards volumes, networking and multi-container deployment using Docker Compose.

We will not simply execute commands. We will understand what happens behind every command.

## **1. Complete practical roadmap**

| Stage | Practical                                      |
| ----- | ---------------------------------------------- |
| 01    | Understand Docker architecture                 |
| 02    | Install and configure Docker                   |
| 03    | Pull and inspect Docker images                 |
| 04    | Create your first Docker container             |
| 05    | Develop an attractive HTML, CSS and JS project |
| 06    | Create a Dockerfile                            |
| 07    | Build a custom Docker image                    |
| 08    | Deploy the website using Docker                |
| 09    | Perform container management operations        |
| 10    | Modify the application and rebuild the image   |
| 11    | Create and attach Docker volumes               |
| 12    | Understand bind mounts                         |
| 13    | Create a Docker network                        |
| 14    | Run and connect multiple containers            |
| 15    | Install Docker Compose                         |
| 16    | Deploy a multi-container application           |
| 17    | Troubleshooting and cleanup                    |

## **2. Understand Docker architecture**

| Component        | Purpose                              |
| ---------------- | ------------------------------------ |
| Docker Engine    | Runs and manages containers          |
| Docker Client    | Accepts Docker CLI commands          |
| Docker Daemon    | Performs Docker operations           |
| Docker Hub       | Online repository for Docker images  |
| Dockerfile       | Instructions for building an image   |
| Docker Image     | Read-only application template       |
| Docker Container | Runnable instance of an image        |
| Docker Volume    | Persistent data storage              |
| Docker Network   | Communication between containers     |
| Docker Compose   | Manages multi-container applications |

# **Stage 01 – Prepare the AWS EC2 server**

## **Step 1: Connect to your EC2 instance**

Connect using your existing SSH connection or EC2 Instance Connect.

Check your operating system:

```
cat /etc/os-release
```

Expected operating system:

```
Amazon Linux 2023
```

Check available resources:

```
whoami
free -h
df -h
```

For this practical, 2 GB RAM is recommended, although the basic containers can run with less.

## **Step 2: Update Linux packages**

```
sudo dnf update -y
```

Install basic utilities:

```
sudo dnf install -y git curl nano
```

## **Step 3: Configure the EC2 security group**

Navigate to:

**AWS Console → EC2 → Instances → Select Instance → Security → Security Group → Edit inbound rules**

Add the following rules:

| Type       | Port | Source |
| ---------- | ---- | ------ |
| SSH        | 22   | My IP  |
| HTTP       | 80   | My IP  |
| Custom TCP | 8080 | My IP  |
| Custom TCP | 8081 | My IP  |
| Custom TCP | 8082 | My IP  |

Click **Save rules**.

These ports will be used throughout the practical. Restrict access to your IP for this training environment.

# **Stage 02 – Install Docker**

## **Step 4: Install Docker Engine**

```
sudo dnf install docker -y
```

## **Step 5: Start Docker service**

```
sudo systemctl start docker
```

Enable Docker to start automatically after a server reboot:

```
sudo systemctl enable docker
```

Check service status:

```
sudo systemctl status docker --no-pager
```

Expected output:

```
Active: active (running)
```

## **Step 6: Verify Docker installation**

```
docker --version
```

Check detailed information:

```
sudo docker info
```

## **Step 7: Configure Docker permissions**

By default, Docker requires root privileges or appropriate socket permissions.

Add your current user to the Docker group:

```
sudo usermod -aG docker "$USER"
```

Apply the group membership:

```
newgrp docker
```

Verify:

```
groups
```

You should see `docker` in the output.

Now execute:

```
docker ps
```

You should be able to execute Docker commands without `sudo`.

**Security note:** Membership in the Docker group effectively grants root-level privileges on the server. Only trusted users should be added.

# **Stage 03 – Docker images and Docker Hub**

## **Step 8: Test Docker using Hello World**

```
docker run hello-world
```

Expected output:

```
Hello from Docker!
This message shows that your installation
appears to be working correctly.
```

What happened internally?

1. Docker CLI sends a request to Docker Engine.
2. Docker checks whether the image exists locally.
3. Docker downloads the image from Docker Hub if required.
4. Docker creates a new container from the image.
5. The container executes its program.
6. The program prints its message and exits.

## **Step 9: Pull Docker images manually**

Pull an Nginx image:

```
docker pull nginx:alpine
```

Pull a lightweight Alpine Linux image:

```
docker pull alpine:3
```

Pull a BusyBox image:

```
docker pull busybox:1
```

## **Step 10: List downloaded images**

```
docker images
```

Example output:

```
REPOSITORY    TAG       IMAGE ID       SIZE
nginx         alpine    xxxxxxxxxxxx   ...
alpine        3         xxxxxxxxxxxx   ...
busybox       1         xxxxxxxxxxxx   ...
hello-world   latest    xxxxxxxxxxxx   ...
```

Image IDs and sizes will vary.

## **Step 11: Inspect an image**

```
docker image inspect nginx:alpine
```

Check image history and layers:

```
docker history nginx:alpine
```

Check Docker disk usage:

```
docker system df
```

# **Stage 04 – Create your first web container**

## **Step 12: Run an Nginx container**

```
docker run -d --name nginx-demo -p 80:80 nginx:alpine
```

Command explanation:

| Argument            | Meaning                                |
| ------------------- | -------------------------------------- |
| `docker run`        | Creates and starts a container         |
| `-d`                | Runs in the background                 |
| `--name nginx-demo` | Assigns a container name               |
| `-p 80:80`          | Maps host port 80 to container port 80 |
| `nginx:alpine`      | Image used to create the container     |

## **Step 13: Verify the container**

```
docker ps
```

Test locally:

```
curl http://localhost
```

Copy the public IPv4 address from your EC2 console and open:

```
http://YOUR-EC2-PUBLIC-IP
```

[Installing a Web Server on Linux](https://images.openai.com/static-rsc-4/B_3jz01F3rqVqhqfaBLu9kWIeXZljet99ARInh4nUITIikgYUt9XlY8fxZsfFiVW72aIxVJ3L4gUySidbFyyYiuSq5oyIvYIi2G01E2IVyDV1vuf6cGYfJmCbGW33PI20ByZInXQ87fr61mB0lvKpIRwK1Yzh0LkUAskc9aq-go?purpose=inline)

[noob2poweruser.com](https://www.noob2poweruser.com/installing-a-web-server-on-linux/?utm_source=chatgpt.com)

You should see the default Nginx welcome page.

## **Step 14: Understand port mapping**

The first port belongs to the EC2 server. The second port belongs to the container.

```
-p HOST_PORT:CONTAINER_PORT
```

## **Step 15: Stop and remove the demo container**

```
docker stop nginx-demo
```

```
docker rm nginx-demo
```

This removes the container but does not remove the Nginx image.

# **Stage 05 – Develop our HTML project**

Now we will create our own attractive website named **CloudStack – Cloud & DevOps Platform**.

## **Step 16: Create the project directory**

```
mkdir -p ~/docker-practicals/cloudstack
```

```
cd ~/docker-practicals/cloudstack
```

Create the required files:

```
touch index.html style.css script.js Dockerfile .dockerignore
```

Check the files:

```
ls -la
```

Project structure:

```
cloudstack/
├── index.html
├── style.css
├── script.js
├── Dockerfile
└── .dockerignore
```

## **Step 17: Create the HTML file**

```
nano index.html
```

Paste the following code:

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>CloudStack | DevOps Platform</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav>
        <div class="logo">CloudStack.</div>
        <div class="status">● System Online</div>
    </nav>

    <main>
        <section class="hero">
            <span class="tag">CLOUD & DEVOPS PLATFORM</span>

            <h1>Build. Deploy.<br>Scale.</h1>

            <p>
                A modern cloud-native application
                deployed using Docker, Nginx and AWS.
            </p>

            <button onclick="checkStatus()">
                Check Deployment
            </button>

            <p id="result"></p>
        </section>

        <section class="services">

            <div class="card">
                <span>01 / CLOUD</span>
                <h2>Amazon AWS</h2>
                <p>Reliable cloud infrastructure
                   powered by Amazon EC2.</p>
            </div>

            <div class="card">
                <span>02 / CONTAINERS</span>
                <h2>Docker</h2>
                <p>Portable and consistent
                   application deployments.</p>
            </div>

            <div class="card">
                <span>03 / WEB SERVER</span>
                <h2>Nginx</h2>
                <p>Lightweight and efficient
                   web application delivery.</p>
            </div>

        </section>
    </main>

    <footer>
        CloudStack | DevOps Practical 01
        <br>
        Application Version: 1.0
    </footer>

    <script src="script.js"></script>
</body>
</html>

```

Save the file:

- Press `Ctrl + O`
- Press `Enter`
- Press `Ctrl + X`

## **Step 18: Create the CSS file**

```
nano style.css
```

Paste:

```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080f1e;
    color: #f8fafc;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 24px 8%;
    border-bottom: 1px solid #263449;
}

.logo {
    font-size: 26px;
    font-weight: bold;
    color: #38bdf8;
}

.status {
    color: #4ade80;
    font-size: 14px;
}

.hero {
    padding: 85px 8%;
    background: radial-gradient(
        ellipse at top right,
        #16345a,
        #080f1e 70%
    );
}

.tag {
    color: #38bdf8;
    font-size: 13px;
    letter-spacing: 3px;
}

h1 {
    font-size: clamp(48px, 8vw, 90px);
    line-height: 1.1;
    margin: 22px 0;
}

.hero p {
    color: #94a3b8;
    max-width: 550px;
    margin-bottom: 25px;
}

button {
    background: #38bdf8;
    color: #080f1e;
    border: none;
    padding: 14px 24px;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: #7dd3fc;
}

.services {
    display: grid;
    grid-template-columns: repeat(
        auto-fit, minmax(220px, 1fr)
    );
    gap: 20px;
    padding: 35px 8% 70px;
}

.card {
    background: #111c30;
    border: 1px solid #263449;
    padding: 28px;
    border-radius: 14px;
}

.card:hover {
    border-color: #38bdf8;
}

.card span {
    font-size: 11px;
    color: #38bdf8;
    letter-spacing: 2px;
}

.card h2 {
    margin: 12px 0;
}

.card p {
    color: #94a3b8;
}

#result {
    margin-top: 18px;
    color: #4ade80;
}

footer {
    text-align: center;
    padding: 25px;
    color: #94a3b8;
    border-top: 1px solid #263449;
}

```

Save and exit.

## **Step 19: Create the JavaScript file**

```
nano script.js
```

Paste:

```

async function checkStatus() {
    const result = document.getElementById("result");

    result.textContent = "Checking deployment...";

    try {
        const response = await fetch(
            "/index.html",
            { cache: "no-store" }
        );

        if (!response.ok) {
            throw new Error("Server unavailable");
        }

        result.textContent =
            "Deployment successful! Web server is responding.";

    } catch (error) {
        result.textContent =
            "Deployment check failed.";
    }
}

```

Save and exit.

## **Website preview**

This is approximately how our application will look. You can also test the preview button below.

iframe

# **Stage 06 – Dockerize the application**

## **Step 20: Create a Dockerfile**

A Dockerfile contains instructions that Docker uses to build an application image.

```
nano Dockerfile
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

### **Dockerfile explanation**

| Instruction | Purpose                             |
| ----------- | ----------------------------------- |
| `FROM`      | Defines the base image              |
| `LABEL`     | Adds image metadata                 |
| `WORKDIR`   | Sets the working directory          |
| `COPY`      | Copies project files into the image |
| `EXPOSE`    | Documents the application port      |
| `CMD`       | Defines the default startup command |

`EXPOSE 80` does not automatically open the EC2 port. We still need port mapping when running the container.

## **Step 21: Create .dockerignore**

```
nano .dockerignore
```

Paste:

```
.git
.gitignore
README.md
*.log
.env
*.pem
```

This prevents unnecessary or sensitive files from being included in the Docker build context.

## **Step 22: Verify project files**

```
ls -la
```

```
cat Dockerfile
```

# **Stage 07 – Build a custom Docker image**

## **Step 23: Build the image**

Make sure you are inside the project directory:

```
cd ~/docker-practicals/cloudstack
```

Build the image:

```
docker build -t cloudstack:v1 .
```

Explanation:

```
docker build    Build an image
-t              Assign a name and tag
cloudstack      Image name
v1              Image version
.               Current directory as build context
```

## **Step 24: Verify the custom image**

```
docker images
```

Expected result includes:

```
REPOSITORY    TAG
cloudstack    v1
nginx         alpine
```

Inspect the custom image:

```
docker image inspect cloudstack:v1
```

Check image layers:

```
docker history cloudstack:v1
```

# **Stage 08 – Deploy the Dockerized website**

## **Step 25: Create the application container**

```
docker run -d \
  --name cloudstack-app \
  --restart unless-stopped \
  -p 8080:80 \
  cloudstack:v1
```

The restart policy allows the container to restart automatically after failures or Docker daemon restarts, unless it was explicitly stopped.

## **Step 26: Verify deployment**

```
docker ps
```

Expected output:

```
IMAGE           STATUS       PORTS
cloudstack:v1   Up ...       0.0.0.0:8080->80/tcp
```

Test from the server:

```
curl -I http://localhost:8080
```

Expected output:

```
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
```

Open the website in your browser:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

**Congratulations! You have successfully built and deployed your first Dockerized application on AWS.**

# **Stage 09 – Docker container management operations**

## **Step 27: Understand container lifecycle**

Perform each operation in sequence.

### **List running containers**

```
docker ps
```

### **List all containers**

```
docker ps -a
```

### **Stop the container**

```
docker stop cloudstack-app
```

### **Start the existing container**

```
docker start cloudstack-app
```

### **Restart the container**

```
docker restart cloudstack-app
```

### **Pause the container**

```
docker pause cloudstack-app
```

Verify:

```
docker ps
```

### **Unpause the container**

```
docker unpause cloudstack-app
```

### **Rename the container**

```
docker rename cloudstack-app cloudstack-web
```

Rename it back so subsequent commands work:

```
docker rename cloudstack-web cloudstack-app
```

### **View container logs**

```
docker logs cloudstack-app
```

View live logs:

```
docker logs -f cloudstack-app
```

Press `Ctrl + C` to exit log viewing.

### **Check container resource utilization**

```
docker stats cloudstack-app
```

Press `Ctrl + C` to exit.

### **Check processes inside the container**

```
docker top cloudstack-app
```

### **Inspect the container**

```
docker inspect cloudstack-app
```

### **Check port mapping**

```
docker port cloudstack-app
```

### **Check container IP address**

```
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  cloudstack-app
```

### **Enter the running container**

```
docker exec -it cloudstack-app sh
```

Now you are inside the container.

Execute:

```
pwd
```

```
ls -la /usr/share/nginx/html
```

```
cat /etc/os-release
```

```
cat /usr/share/nginx/html/index.html
```

Exit:

```
exit
```

Notice that the container uses Alpine Linux while your AWS host uses Amazon Linux 2023.

Containers share the host kernel but can have a different Linux userspace.

## **Step 28: Create a container without starting it**

```
docker create --name practice-container nginx:alpine
```

Check:

```
docker ps -a
```

The status will be `Created`.

Start it:

```
docker start practice-container
```

Stop and remove it:

```
docker stop practice-container
docker rm practice-container
```

# **Stage 10 – Modify the application**

There are two ways to modify an application running inside Docker. We will practice both.

## **Step 29: Modify a running container temporarily**

Enter the container:

```
docker exec -it cloudstack-app sh
```

Create a new HTML page:

```
echo '<h1>Docker Container Modification Successful</h1>' \
  > /usr/share/nginx/html/test.html
```

Exit:

```
exit
```

Test:

```
curl http://localhost:8080/test.html
```

You can also open:

```
http://YOUR-EC2-PUBLIC-IP:8080/test.html
```

Check changes made to the container filesystem:

```
docker diff cloudstack-app
```

The new file exists in the container's writable layer.

It survives a normal container stop or restart, but it will be lost when the container is removed unless it is stored externally.

## **Step 30: Modify the actual project – recommended method**

Return to the project:

```
cd ~/docker-practicals/cloudstack
```

Modify the application version:

```
sed -i 's/Application Version: 1.0/Application Version: 2.0/g' index.html
```

Modify the website heading:

```
sed -i 's/Build. Deploy./Develop. Deploy./g' index.html
```

Verify:

```
grep 'Application Version' index.html
```

## **Step 31: Build a new image version**

```
docker build -t cloudstack:v2 .
```

Check both images:

```
docker images cloudstack
```

Expected output:

```
REPOSITORY    TAG
cloudstack    v2
cloudstack    v1
```

## **Step 32: Replace the old container**

```
docker stop cloudstack-app
```

```
docker rm cloudstack-app
```

Create a new container using version 2:

```
docker run -d \
  --name cloudstack-app \
  --restart unless-stopped \
  -p 8080:80 \
  cloudstack:v2
```

Verify:

```
curl -s http://localhost:8080 | grep 'Application Version'
```

Expected output:

```
Application Version: 2.0
```

Check the temporary page:

```
curl -I http://localhost:8080/test.html
```

Expected output:

```
HTTP/1.1 404 Not Found
```

This demonstrates why manually changing running containers is not a reliable deployment strategy.

## **Step 33: Understand application rollback**

If version 2 has an issue, you can redeploy version 1.

```
docker stop cloudstack-app
docker rm cloudstack-app
```

```
docker run -d \
  --name cloudstack-app \
  -p 8080:80 \
  cloudstack:v1
```

Verify version 1:

```
curl -s http://localhost:8080 | grep 'Application Version'
```

Restore version 2 before proceeding:

```
docker stop cloudstack-app
docker rm cloudstack-app
```

```
docker run -d \
  --name cloudstack-app \
  --restart unless-stopped \
  -p 8080:80 \
  cloudstack:v2
```

This is a basic example of version-controlled deployment and rollback.

# **Stage 11 – Docker volumes**

## **Step 34: Understand persistent storage**

By default, files written inside a container's writable layer are removed when the container is deleted.

Docker volumes allow data to exist independently of containers.

## **Step 35: Create a named volume**

```
docker volume create cloudstack-data
```

List volumes:

```
docker volume ls
```

Inspect the volume:

```
docker volume inspect cloudstack-data
```

Docker manages the volume's storage location on the host.

## **Step 36: Attach the volume to a container**

Create an Alpine container:

```
docker run -dit \
  --name storage-demo \
  -v cloudstack-data:/data \
  alpine:3 sh
```

Explanation:

```
-d   Detached mode
-i   Keep standard input open
-t   Allocate a terminal
-v   Attach a volume

cloudstack-data   Volume name
/data             Container mount path
```

## **Step 37: Store data inside the volume**

```
docker exec -it storage-demo sh
```

Inside the container:

```
cd /data
```

```
echo "This is persistent Docker data" > message.txt
```

```
cat message.txt
```

Exit:

```
exit
```

## **Step 38: Delete the container**

```
docker stop storage-demo
docker rm storage-demo
```

Check:

```
docker volume ls
```

The volume still exists.

## **Step 39: Attach the same volume to another container**

```
docker run -dit \
  --name storage-demo-new \
  -v cloudstack-data:/data \
  alpine:3 sh
```

Read the existing data:

```
docker exec storage-demo-new cat /data/message.txt
```

Expected output:

```
This is persistent Docker data
```

You have successfully demonstrated persistent storage.

## **Step 40: Attach a volume to our website**

We will use a separate volume for website documents.

```
docker volume create cloudstack-documents
```

Create a new application container:

```
docker run -d \
  --name cloudstack-volume-web \
  -p 8081:80 \
  -v cloudstack-documents:/usr/share/nginx/html/documents \
  cloudstack:v2
```

Write a document:

```
docker exec cloudstack-volume-web sh -c \
  'echo "Persistent website document" > /usr/share/nginx/html/documents/info.txt'
```

Test:

```
curl http://localhost:8081/documents/info.txt
```

Expected output:

```
Persistent website document
```

Remove the container:

```
docker stop cloudstack-volume-web
docker rm cloudstack-volume-web
```

Recreate it:

```
docker run -d \
  --name cloudstack-volume-web \
  -p 8081:80 \
  -v cloudstack-documents:/usr/share/nginx/html/documents \
  cloudstack:v2
```

Test again:

```
curl http://localhost:8081/documents/info.txt
```

The document still exists.

# **Stage 12 – Docker bind mounts**

A bind mount connects an existing host directory or file directly to a container.

This is especially useful during development.

| Named volume                           | Bind mount                               |
| -------------------------------------- | ---------------------------------------- |
| Managed by Docker                      | Managed by the host user                 |
| Uses a volume name                     | Uses a host filesystem path              |
| Useful for persistent application data | Useful for development and configuration |
| Independent of project directory       | Depends on the host path                 |

## **Step 41: Create a live development container**

Go to your project directory:

```
cd ~/docker-practicals/cloudstack
```

Execute:

```
docker run -d \
  --name cloudstack-live \
  -p 8082:80 \
  -v "$(pwd)/index.html:/usr/share/nginx/html/index.html:ro" \
  -v "$(pwd)/style.css:/usr/share/nginx/html/style.css:ro" \
  -v "$(pwd)/script.js:/usr/share/nginx/html/script.js:ro" \
  nginx:alpine
```

The `:ro` option makes the mounted files read-only from inside the container.

Open:

```
http://YOUR-EC2-PUBLIC-IP:8082
```

## **Step 42: Modify the host project**

```
nano index.html
```

Change:

```
<div class="logo">CloudStack.</div>
```

To:

```
<div class="logo">CloudStack Live Development.</div>
```

Save the file and refresh the browser.

The changes should appear without rebuilding the Docker image.

Verify:

```
curl -s http://localhost:8082 | grep 'Live Development'
```

This demonstrates live application development using bind mounts.

**Important:** The original `cloudstack:v2` image has not changed. Only the bind-mounted application reflects these host file changes.

# **Stage 13 – Docker networking**

## **Step 43: Understand Docker network types**

| Network type | Purpose                                                   |
| ------------ | --------------------------------------------------------- |
| Bridge       | Communication between containers on one host              |
| Host         | Uses the host's network namespace                         |
| None         | Disables normal container networking                      |
| Overlay      | Multi-host container networking, commonly with Swarm      |
| Macvlan      | Gives containers network identities on a physical network |

For this practical, we will use a **user-defined bridge network**.

## **Step 44: List existing networks**

```
docker network ls
```

Expected default networks:

```
NAME       DRIVER
bridge     bridge
host       host
none       null
```

## **Step 45: Create a custom network**

```
docker network create cloudstack-network
```

Verify:

```
docker network ls
```

Inspect:

```
docker network inspect cloudstack-network
```

# **Stage 14 – Create multiple connected containers**

We will now build a basic multi-container architecture using:

- Frontend container: Nginx website
- Backend container: Python HTTP server
- Testing container: BusyBox
- Custom Docker bridge network

The Python server is a simple educational backend serving JSON, not a production API server.

## **Step 46: Remove earlier web containers**

We need to release ports for our next deployment.

```
docker stop cloudstack-app cloudstack-volume-web cloudstack-live
```

```
docker rm cloudstack-app cloudstack-volume-web cloudstack-live
```

Our images, project files and named volumes remain available.

## **Step 47: Create the frontend container**

```
docker run -d \
  --name frontend \
  --network cloudstack-network \
  -p 8080:80 \
  cloudstack:v2
```

## **Step 48: Create backend project files**

```
cd ~/docker-practicals/cloudstack
```

```
mkdir -p backend
```

```
nano backend/status.json
```

Paste:

```
{
    "application": "CloudStack",
    "service": "Backend",
    "status": "Running",
    "environment": "Docker"
}
```

Save and exit.

## **Step 49: Pull the Python image**

```
docker pull python:3.12-alpine
```

## **Step 50: Create the backend container**

```
docker run -d \
  --name backend \
  --network cloudstack-network \
  -v "$(pwd)/backend:/app:ro" \
  -w /app \
  python:3.12-alpine \
  python -m http.server 8000 --bind 0.0.0.0
```

Notice that we did not use `-p` for the backend.

It can communicate with other containers on the same network without publishing port 8000 on the EC2 host.

## **Step 51: Verify both containers**

```
docker ps
```

```
docker network inspect cloudstack-network
```

## **Step 52: Test container-to-container communication**

Use BusyBox as a temporary network testing container.

```
docker run --rm \
  --network cloudstack-network \
  busybox:1 \
  wget -qO- http://backend:8000/status.json
```

Expected output:

```
{
    "application": "CloudStack",
    "service": "Backend",
    "status": "Running",
    "environment": "Docker"
}
```

Test frontend connectivity:

```
docker run --rm \
  --network cloudstack-network \
  busybox:1 \
  wget -qO- http://frontend:80
```

Test DNS resolution:

```
docker run --rm \
  --network cloudstack-network \
  busybox:1 \
  nslookup backend
```

Docker provides internal DNS resolution on user-defined bridge networks.

Containers can communicate using container names rather than hardcoded IP addresses.

## **Step 53: Practice connecting and disconnecting networks**

Create another container:

```
docker run -dit \
  --name network-demo \
  alpine:3 sh
```

Connect it:

```
docker network connect cloudstack-network network-demo
```

Test connectivity:

```
docker exec network-demo \
  wget -qO- http://backend:8000/status.json
```

Disconnect:

```
docker network disconnect cloudstack-network network-demo
```

Test again:

```
docker exec network-demo \
  wget -T 5 -qO- http://backend:8000/status.json
```

The request should now fail because the container no longer belongs to the custom network.

Remove the testing container:

```
docker stop network-demo
docker rm network-demo
```

# **Stage 15 – Install Docker Compose**

So far, we have manually created images, containers, networks and volumes.

Docker Compose allows us to define all these resources in a single YAML configuration file.

## **Step 54: Check whether Docker Compose is installed**

```
docker compose version
```

If a version appears, skip the installation step.

## **Step 55: Install the Docker Compose plugin**

The following method downloads the official Compose release matching your server's CPU architecture.

```
mkdir -p ~/.docker/cli-plugins
```

```
ARCH=$(uname -m)
```

Check architecture:

```
echo "$ARCH"
```

Download:

```
curl -fL \
  "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-${ARCH}" \
  -o ~/.docker/cli-plugins/docker-compose
```

Give execution permission:

```
chmod +x ~/.docker/cli-plugins/docker-compose
```

Verify:

```
docker compose version
```

For production environments, pin and verify a specific Compose release instead of automatically downloading the latest version.

# **Stage 16 – Complete multi-container deployment using Docker Compose**

Now we will create a proper frontend-to-backend connection using an Nginx reverse proxy.

Our browser will communicate only with the frontend. Nginx will forward API requests internally to the backend container.

## **Final application architecture**

## **Step 56: Stop the manually created containers**

```
docker stop frontend backend
```

```
docker rm frontend backend
```

Remove the manually created network:

```
docker network rm cloudstack-network
```

Docker Compose will manage its own network.

## **Step 57: Create Nginx configuration**

```
cd ~/docker-practicals/cloudstack
```

```
nano nginx.conf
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
        proxy_pass http://backend:8000/status.json;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Explanation:

When the browser requests `/api/status`, Nginx forwards the request to the backend service using Docker's internal DNS.

## **Step 58: Update JavaScript**

```
nano script.js
```

Replace the entire file with:

```
async function checkStatus() {

    const result = document.getElementById("result");

    result.textContent = "Connecting to backend...";

    try {

        const response = await fetch("/api/status");

        if (!response.ok) {
            throw new Error("Backend unavailable");
        }

        const data = await response.json();

        result.textContent =
            data.application + " | " +
            data.service + " | " +
            data.status;

    } catch (error) {

        result.textContent =
            "Unable to connect to backend.";

    }
}
```

## **Step 59: Update the Dockerfile**

```
nano Dockerfile
```

Replace the entire file:

```
FROM nginx:alpine

LABEL maintainer="CloudStack DevOps Team"

WORKDIR /usr/share/nginx/html

COPY index.html .
COPY style.css .
COPY script.js .

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Update the application version:

```
sed -i 's/Application Version: 2.0/Application Version: 3.0/g' index.html
```

## **Step 60: Create Docker Compose configuration**

```
nano compose.yaml
```

Paste:

```
services:

  frontend:
    build:
      context: .
      dockerfile: Dockerfile

    image: cloudstack:v3

    container_name: cloudstack-frontend

    ports:
      - "8080:80"

    depends_on:
      backend:
        condition: service_healthy

    volumes:
      - website-documents:/usr/share/nginx/html/documents

    networks:
      - app-network

    restart: unless-stopped

  backend:
    image: python:3.12-alpine

    container_name: cloudstack-backend

    working_dir: /app

    command:
      - python
      - -m
      - http.server
      - "8000"
      - --bind
      - 0.0.0.0

    volumes:
      - ./backend:/app:ro

    expose:
      - "8000"

    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/status.json', timeout=3)"
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 5s

    networks:
      - app-network

    restart: unless-stopped

volumes:
  website-documents:

networks:
  app-network:
    driver: bridge
```

**YAML is indentation-sensitive.** Use spaces, not tabs.

## **Step 61: Understand the Compose file**

| Keyword          | Purpose                                   |
| ---------------- | ----------------------------------------- |
| `services`       | Defines application containers            |
| `build`          | Builds a custom Docker image              |
| `image`          | Specifies the image name                  |
| `container_name` | Assigns a container name                  |
| `ports`          | Publishes ports on the host               |
| `expose`         | Documents internal service ports          |
| `depends_on`     | Controls startup dependencies             |
| `healthcheck`    | Checks whether the backend is responding  |
| `volumes`        | Defines persistent storage or bind mounts |
| `networks`       | Defines container communication           |
| `restart`        | Defines restart behavior                  |
| `command`        | Overrides the default container command   |

## **Step 62: Verify final project structure**

```
ls -la
```

Your final structure:

```
cloudstack/
├── index.html
├── style.css
├── script.js
├── Dockerfile
├── .dockerignore
├── nginx.conf
├── compose.yaml
└── backend/
    └── status.json
```

Validate the Compose configuration:

```
docker compose config
```

If there are no errors, proceed.

## **Step 63: Deploy the complete application**

```
docker compose up -d --build
```

Docker Compose will build the frontend image, prepare the backend image, create the network, create the named volume, start the backend, wait for its health check and start the frontend.

## **Step 64: Verify deployment**

```
docker compose ps
```

Expected result:

```
NAME                  STATUS
cloudstack-backend    Up (healthy)
cloudstack-frontend   Up
```

Check images:

```
docker compose images
```

Check network:

```
docker network ls
```

Check volumes:

```
docker volume ls
```

Compose normally prefixes network and volume names with the project name.

## **Step 65: Test the frontend**

```
curl -I http://localhost:8080
```

Expected:

```
HTTP/1.1 200 OK
```

## **Step 66: Test the backend through Nginx**

```
curl http://localhost:8080/api/status
```

Expected:

```
{
    "application": "CloudStack",
    "service": "Backend",
    "status": "Running",
    "environment": "Docker"
}
```

## **Step 67: Test using the browser**

Open:

```
http://YOUR-EC2-PUBLIC-IP:8080
```

Click **Check Deployment**.

The website should display:

```
CloudStack | Backend | Running
```

The complete application request flow is now:

1. Browser sends an HTTP request to EC2 port 8080.
2. Docker forwards the request to Nginx port 80.
3. Nginx serves the HTML, CSS and JavaScript files.
4. User clicks the Check Deployment button.
5. JavaScript sends a request to /api/status.
6. Nginx forwards it to backend:8000/status.json.
7. Python returns JSON data over the Docker network.
8. Nginx returns the response to the browser.

## **Step 68: Test the Compose volume**

Write a document:

```
docker compose exec frontend sh -c \
  'echo "Docker Compose persistent data" > /usr/share/nginx/html/documents/report.txt'
```

Test:

```
curl http://localhost:8080/documents/report.txt
```

Stop and remove the Compose containers:

```
docker compose down
```

Redeploy:

```
docker compose up -d
```

Test again:

```
curl http://localhost:8080/documents/report.txt
```

The document remains available because `docker compose down` does not remove named volumes by default.

# **Stage 17 – Docker Compose management operations**

| Command                           | Purpose                               |
| --------------------------------- | ------------------------------------- |
| `docker compose up -d`            | Start the application                 |
| `docker compose up -d --build`    | Build and deploy                      |
| `docker compose ps`               | List application containers           |
| `docker compose logs`             | View application logs                 |
| `docker compose logs -f`          | View live logs                        |
| `docker compose logs backend`     | View backend logs                     |
| `docker compose stop`             | Stop application containers           |
| `docker compose start`            | Start existing containers             |
| `docker compose restart`          | Restart containers                    |
| `docker compose restart backend`  | Restart only the backend              |
| `docker compose exec frontend sh` | Enter frontend container              |
| `docker compose exec backend sh`  | Enter backend container               |
| `docker compose config`           | Validate YAML configuration           |
| `docker compose top`              | List running processes                |
| `docker compose down`             | Remove containers and Compose network |
| `docker compose down -v`          | Also delete Compose-managed volumes   |

## **Step 69: Practice application failure**

Stop the backend:

```
docker compose stop backend
```

Test the frontend:

```
curl -I http://localhost:8080
```

The frontend should still return `200 OK`.

Test the API:

```
curl -i http://localhost:8080/api/status
```

You will typically receive:

```
HTTP/1.1 502 Bad Gateway
```

This means Nginx is running, but the backend service is unavailable.

Check:

```
docker compose ps -a
```

```
docker compose logs frontend
```

Restart the backend:

```
docker compose start backend
```

Restart Nginx so it resolves the backend address again:

```
docker compose restart frontend
```

Verify:

```
curl http://localhost:8080/api/status
```

This is your first basic **application support and incident troubleshooting scenario**.

# **Stage 18 – Common Docker errors and solutions**

| Error                              | Possible cause                             | Solution                                 |
| ---------------------------------- | ------------------------------------------ | ---------------------------------------- |
| Permission denied on Docker socket | User lacks permissions                     | Check Docker group membership            |
| Cannot connect to Docker daemon    | Docker service stopped                     | Start Docker service                     |
| Port is already allocated          | Another container or process uses the port | Check port usage                         |
| Container name already in use      | Existing container has the same name       | Rename or remove old container           |
| Container exited                   | Main process stopped or failed             | Inspect container logs                   |
| Website not accessible             | Security group or port mapping issue       | Check AWS inbound rules and Docker ports |
| 404 Not Found                      | File or URL does not exist                 | Verify application files                 |
| 502 Bad Gateway                    | Backend unavailable                        | Check backend logs and networking        |
| No space left on device            | Disk storage exhausted                     | Check Docker disk usage                  |
| YAML parsing error                 | Incorrect indentation                      | Run `docker compose config`              |

Useful troubleshooting commands:

```
sudo systemctl status docker
```

```
docker ps -a
```

```
docker logs CONTAINER_NAME
```

```
sudo ss -tulpn
```

```
docker system df
```

```
df -h
```

```
free -h
```

```
sudo journalctl -u docker -n 50 --no-pager
```

# **Stage 19 – Cleanup Docker resources**

Perform this stage only after completing all the practicals.

## **Step 70: Remove the Compose deployment**

```
cd ~/docker-practicals/cloudstack
```

```
docker compose down
```

## **Step 71: Remove remaining practical containers**

```
docker stop storage-demo-new
docker rm storage-demo-new
```

Remove the exited Hello World test container if you no longer need it. Find its name using:

```
docker ps -a
```

Then:

```
docker rm CONTAINER_NAME
```

## **Step 72: Remove custom Docker images**

```
docker rmi cloudstack:v1 cloudstack:v2 cloudstack:v3
```

## **Step 73: Remove practical volumes**

**Warning:** These commands permanently delete the stored volume data.

```
docker volume rm cloudstack-data
```

```
docker volume rm cloudstack-documents
```

Remove the Compose-managed volume:

```
docker compose down -v
```

## **Step 74: Check remaining resources**

```
docker ps -a
docker images
docker volume ls
docker network ls
docker system df
```

Avoid indiscriminately running `docker system prune -a --volumes` on shared or production servers because it can remove unrelated unused resources.

If you are not using the EC2 instance anymore, stop it from the AWS console. EBS storage and some other AWS resources may continue generating charges even when EC2 is stopped.

# **Docker practical completion checklist**

# **0%**

0 of 23 tasks completed

Install Docker on AWS EC2

Run Hello World container

Pull Docker Hub images

Deploy default Nginx container

Create HTML, CSS and JavaScript project

Write Dockerfile and .dockerignore

Build custom Docker image

Deploy custom website

Perform container lifecycle operations

Inspect logs, processes and resources

Modify running container

Build version 2 and perform rollback

Create and attach named volumes

Verify persistent data

Configure bind mounts

Create custom Docker network

Connect multiple containers

Test internal DNS and communication

Install Docker Compose

Configure Nginx reverse proxy

Deploy frontend and backend together

Test backend failure and recovery

Understand resource cleanup

Reset progress

# **Practical assignment for students**

After completing this practical, students should independently perform the following tasks.

| Assignment                             | Expected result                    |
| -------------------------------------- | ---------------------------------- |
| Create a personal portfolio website    | HTML, CSS and JS project           |
| Dockerize the portfolio                | Custom Dockerfile                  |
| Build image with version `v1`          | Image available locally            |
| Run two containers from the same image | Accessible on ports 8080 and 8081  |
| Modify the website and build `v2`      | Updated application                |
| Create a named volume                  | Data survives container deletion   |
| Create a custom network                | Containers communicate using names |
| Create a Docker Compose file           | Multi-container deployment         |
| Stop the backend and troubleshoot      | Identify and resolve API failure   |

# **Interview questions based on this practical**

1. What is Docker and why do we use it?
2. What is the difference between an image and a container?
3. What is the difference between Docker and a virtual machine?
4. What is a Dockerfile?
5. What is the difference between `docker run` and `docker start`?
6. What is the difference between `COPY` and `ADD`?
7. What is port mapping?
8. What is the difference between `EXPOSE` and `-p`?
9. What is the difference between `docker exec` and `docker attach`?
10. What happens to data when a container is deleted?
11. What is a Docker volume?
12. What is the difference between a volume and a bind mount?
13. How do two containers communicate?
14. What is Docker internal DNS?
15. What is Docker Compose?
16. What is the purpose of a health check?
17. How do you troubleshoot an exited container?
18. How do you roll back an application deployment?
19. What causes a 502 Bad Gateway error?
20. What is the difference between `docker compose down` and `docker compose down -v`?

**Practical summary:** 19 stages, 74 implementation steps, one custom website, three application image versions, persistent storage, container networking and a complete frontend-backend deployment.
