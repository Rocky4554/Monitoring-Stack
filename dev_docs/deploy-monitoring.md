# Deploying the Centralized Monitoring Stack to AWS EC2

This guide provides step-by-step instructions for deploying the Prometheus, Loki, and Grafana monitoring stack to an AWS EC2 instance.

---

## Step 1: Provision the EC2 Instance

1. **Launch an instance** in the AWS Console.
   * **AMI:** Ubuntu 22.04 LTS (or similar Linux distribution).
   * **Instance Type:** `t3.medium` (4GB RAM) or `t3.large` (8GB RAM) is recommended. (`t2.micro` is too small for running all three databases + operating system).
   * **Storage:** At least 20-30 GB of gp3 storage (metrics and logs take up space over time).
2. **Configure Security Group Rules:**
   * **Inbound Rules:**
     * `Port 22` (SSH) — Allow from **My IP** (for you to access the server).
     * `Port 3000` (Grafana UI) — Allow from **My IP** (or VPN) to securely view dashboards.
     * `Port 3100` (Loki Push API) — Allow from **Custom IP/CIDR** (only allow the IP addresses of the servers where your apps are running to prevent unauthorized log injection).
     * `Port 9090` (Prometheus) — **DO NOT EXPOSE** to the internet. Keep this internal.

---

## Step 2: Install Docker and Docker Compose

SSH into your new EC2 instance and run the following commands to install Docker and Docker Compose v2.

```bash
# Update package lists
sudo apt-get update && sudo apt-get upgrade -y

# Install prerequisites
sudo apt-get install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up the stable repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine and Compose
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add your ubuntu user to the docker group so you don't need 'sudo' for docker commands
sudo usermod -aG docker $USER

# Log out and log back in (or run this command to apply group changes immediately)
newgrp docker

# Verify installation
docker compose version
```

---

## Step 3: Copy Configuration Files to the Server

Create a directory on your EC2 instance to hold the monitoring configuration files.

```bash
mkdir -p ~/monitoring/grafana/provisioning/datasources
cd ~/monitoring
```

You need to copy the following files from your local `Monitoring-Stack` project to the `~/monitoring` folder on the server:
1. `docker-compose.yml`
2. `prometheus.yml`
3. `loki-config.yaml`
4. `grafana/provisioning/datasources/datasources.yaml`

**Option A: Using Git (Recommended)**
If your repository is on GitHub, clone it directly onto the server.

**Option B: Using `scp` from your local machine**
Run this on your *local* computer:
```bash
scp -i /path/to/your-key.pem -r ./* ubuntu@<EC2-PUBLIC-IP>:~/monitoring/
```

---

## Step 4: Fix Directory Permissions

Grafana and Prometheus run as specific internal users inside their containers. To ensure they can write data to the Docker volumes, it's best to create the named volumes first or let Docker handle them automatically.

Because we are using Docker Named Volumes (e.g., `prometheus-data`, `loki-data`), Docker will automatically handle the permissions in `/var/lib/docker/volumes/` when the containers start.

---

## Step 5: Start the Monitoring Stack

Navigate to the directory containing your `docker-compose.yml` and start the stack in detached mode (`-d`).

```bash
cd ~/monitoring

# Start all monitoring containers
docker compose up -d

# Verify all containers are "Up"
docker ps
```

You should see three containers running: `grafana`, `prometheus`, and `loki`.

---

## Step 6: Verify and Connect

1. **Access Grafana:**
   * Open your web browser and navigate to `http://<EC2-PUBLIC-IP>:3000`.
   * Log in with the default username (`admin`) and the password you set in the `.env` file (or `changeme` if you didn't set one).
   * Grafana will prompt you to change the password on first login.

2. **Verify Data Sources:**
   * Because you included `grafana/provisioning/datasources/datasources.yaml`, Prometheus and Loki should already be connected automatically.
   * Go to **Connections > Data sources** in Grafana to confirm they exist and test the connection.

3. **Configure Your Applications:**
   * Update the applications running on your other servers to send logs to `http://<EC2-PRIVATE-IP>:3100/loki/api/v1/push`.
   * Add those application endpoints to the `prometheus.yml` file on this monitoring server, then reload Prometheus:
     ```bash
     curl -X POST http://localhost:9090/-/reload
     ```
