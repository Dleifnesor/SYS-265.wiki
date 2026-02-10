# Docker Lab

## New VM: docker01

**IP Address:** 10.0.5.12

**Hostname:** docker01-DanielR

**Domain:** DanielR.local

### Setup Notes

use:

- **netplan** to configure a static IP address using `/etc/netplan/50-cloud-init.yaml` (or similar)
  - Modern netplan uses `routes:` syntax instead of deprecated `gateway4:`
  - Disable cloud-init network management: Create `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` with content: `network: {config: disabled}`
- update hostname: `sudo hostnamectl set-hostname docker01-DanielR`
- update `/etc/hosts` file to include your hostname
- configure domain suffix in netplan nameservers section

Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH ... just via Ubuntu and not CentOS.

**Note:** Ubuntu has a different group for admins than RockyOS. 
- RockyOS/CentOS uses the `wheel` group for sudo access
- Ubuntu uses the `sudo` group for sudo access
- Use `id <username>` to check group membership
- Add user to sudo group: `sudo usermod -aG sudo <username>`

#### Example Netplan Configuration

Edit `/etc/netplan/50-cloud-init.yaml` (your filename may vary):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:  # Replace with your interface name (use 'ip a' to find it)
      dhcp4: false
      addresses:
        - 10.0.5.12/24
      routes:
        - to: default
          via: 10.0.5.2  # Your gateway IP
      nameservers:
        search: [DanielR.local]
        addresses: [10.0.5.5, 8.8.8.8]  # Your DNS servers
```

**Important:** YAML is indentation-sensitive. Use spaces, never tabs. After editing:
```bash
sudo netplan try    # Test changes with 120-second timeout
sudo netplan apply  # Apply permanently
```

#### SSH Configuration

Disable root SSH login for security:

1. Edit SSH configuration:
```bash
sudo nano /etc/ssh/sshd_config
```

2. Find and change/add these lines:
```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes  # Set to 'no' after setting up key auth
```

3. Restart SSH service:
```bash
sudo systemctl restart sshd
```

4. Verify SSH is working before logging out:
```bash
# Open a new terminal and test SSH connection
ssh your_username@docker01-DanielR.DanielR.local
```

### Deliverable 1

Screenshot showing PuTTY or PowerShell SSH session from mgmt01 (use hostname, not IP address). Elevate to root using `sudo -i` and within the session, ping champlain.edu.

---

## Install Docker

Follow the official Docker installation method for Ubuntu. The steps below are current as of 2025:

### Step 1: Update system and install prerequisites
```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

### Step 2: Add Docker's official GPG key
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Step 3: Add Docker repository
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 4: Install Docker Engine and components
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Note:** This installs Docker Compose as a plugin. Use `docker compose` (without hyphen) instead of the legacy `docker-compose` command.

### Step 5: Add your user to the docker group
```bash
sudo usermod -aG docker $USER
newgrp docker  # Activate group membership (or log out and back in)
```

### Step 6: Enable Docker to start on boot
```bash
sudo systemctl enable docker
sudo systemctl enable containerd
```

### Deliverable 2

Confirm the Docker Service is running and provide a screenshot:

```bash
sudo systemctl status docker
```

You should see "active (running)" in the output.

### Deliverable 3

Confirm that your sudo user can access Docker and print out version information:

```bash
# Run as your named user (not root)
docker --version
docker version
```

This confirms you're in the docker group and can run commands without sudo.

---

## Docker Hello-World

### Deliverable 4

Run the Docker hello-world application as your named user:

```bash
docker run hello-world
```

**What happened?**
1. Docker checked locally for the `hello-world` image
2. Not finding it locally, Docker pulled the image from Docker Hub
3. Docker created a new container from the image
4. Docker ran the container, which executed its program (printing a message)
5. The container exited after completing its task

This demonstrates Docker's ability to automatically pull images from registries and run them as containers.

---

## Docker Compose (Plugin)

Docker Compose is now installed as a plugin during the Docker installation. The modern syntax uses `docker compose` (two words) instead of `docker-compose` (hyphenated).

### Deliverable 5

Verify Docker Compose is installed and check the version:

```bash
docker compose version
```

You should see output similar to:
```
Docker Compose version v2.30.0
```

---

## Hello SYS-265

The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs `/bin/echo "HELLO SYS-265 SNOWY DAYS"` before deleting the container.

### Deliverable 6

Run the Arch Linux container with a custom message:

```bash
docker run --rm archlinux /bin/echo "HELLO SYS-265 from DanielR"
```

The `--rm` flag automatically removes the container after it exits.

You can list the downloaded images on docker01:

```bash
docker images
```

---

## Docker Arch Linux Container

The following commands will:

1. Print out the current version of Ubuntu on docker01
2. Print out the current version of docker01's linux kernel
3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt
4. Print out the kernel being used by the Ubuntu container

### Deliverable 7

Run the following commands:

```bash
# Show Ubuntu version on the host
cat /etc/os-release

# Show kernel version on the host
uname -r

# Start an interactive Ubuntu container
docker run -it ubuntu bash

# Inside the container, check the kernel version
uname -r

# Exit the container
exit
```

**Answer the question:** Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

**Expected observation:** The kernel version is the **same** both inside and outside the container. This is because containers share the host's kernel - they don't have their own kernel like virtual machines do. Docker containers provide process and filesystem isolation, but they run on the host's kernel. This is what makes containers lightweight compared to VMs.

---

## Docker Web Application

The following command will pull down the image, application and dependencies associated with a simple python web application:

```bash
docker run -d -P training/webapp python app.py
```

### Deliverable 8

Research the docker run command. What does the `-d` and `-P` mean?

**Answer:**
- `-d` : **Detached mode** - Runs the container in the background and returns you to the command prompt. Without this, the container would run in the foreground and you'd see its output.
- `-P` : **Publish all exposed ports** - Maps all of the container's exposed ports to random high ports (typically 32768-65535) on the host. You can see the actual mappings with `docker ps`.

Check which port was assigned:
```bash
docker ps
```

Look for the "PORTS" column - you'll see something like `0.0.0.0:32770->5000/tcp`, meaning host port 32770 maps to container port 5000.

---

## Docker Networking

Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

We will call this "PortX" since we are rather creative. <eye_roll>

Docker has configured **packet forwarding** on your base OS. Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp. 

**Important:** Ubuntu typically uses `ufw` (Uncomplicated Firewall) instead of firewalld. You will need to allow the port shown in `docker ps` through your firewall:

```bash
# Check if ufw is active
sudo ufw status

# Allow the specific port (replace 32770 with your actual port)
sudo ufw allow 32770/tcp

# Or disable ufw temporarily for testing
sudo ufw disable
```

**Note:** Docker bypasses ufw rules by default. Docker ports are exposed through iptables rules that take precedence over ufw.

### Deliverable 9

Access the web application from mgmt01. Use the hostname, not the IP address:

```
http://docker01-DanielR.DanielR.local:32770
```

(Replace 32770 with the actual port shown in your `docker ps` output)

You should see the "Hello world!" message from the Python web application.

Stop the testapp:

```bash
# List running containers to get the name or ID
docker ps

# Stop the container (use the name or container ID from docker ps)
docker stop <container_name_or_id>

# Verify it stopped
docker ps
```

---

## Dockerized WordPress

In this example, we will use a docker compose file (`docker-compose.yml`) to identify the attributes of a WordPress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new WordPress image. 

**Tip:** There are plenty of related sites to achieve this.

### Important Warning

💣 Typing a docker-compose.yml file by hand can be an exercise in frustration, if this is the first time you've attempted it. The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong. **Absolutely never use a tab.** Figure out how you can copy/paste into a file.

### Example docker-compose.yml for WordPress

Create a directory for your WordPress project:
```bash
mkdir ~/wordpress
cd ~/wordpress
```

Create a `docker-compose.yml` file with the following content (spaces only, no tabs):

```yaml
services:
  db:
    image: mysql:8.0
    container_name: wordpress_db
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress_password
      MYSQL_ROOT_PASSWORD: root_password
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    container_name: wordpress_site
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress_password
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```

Start the WordPress application:
```bash
docker compose up -d
```

**Important:** Use `docker compose` (two words) not `docker-compose` (hyphenated).

### Deliverable 10

Access your WordPress installation from mgmt01 using the hostname:

```
http://docker01-DanielR.DanielR.local
```

Complete the WordPress installation wizard and create a post that contains:
- Reference to SYS-265
- Your name (Daniel R)

Provide a screenshot showing the completed WordPress site accessed by hostname (not IP address).

**Useful WordPress management commands:**
```bash
# View WordPress logs
docker compose logs wordpress

# View all services
docker compose ps

# Stop WordPress
docker compose down

# Start WordPress
docker compose up -d

# Restart WordPress
docker compose restart
```

### Deliverable 11

Provide a link to your tech journal entry for this lab. Your entry should include:

#### Required Topics

1. **Network Configuration on Ubuntu**
   - How to configure netplan for static IP addresses
   - Modern syntax using `routes:` instead of deprecated `gateway4:`
   - How to disable cloud-init network management
   - Testing and applying netplan configurations

2. **User Administration Differences**
   - Difference between Ubuntu's `sudo` group and CentOS/Rocky's `wheel` group
   - How to add users to the sudo group
   - How to verify group membership

3. **Essential Docker Commands**
   - `docker run` with various flags (`-d`, `-P`, `-p`, `-it`, `--rm`, `--name`)
   - `docker ps` and `docker ps -a`
   - `docker images`
   - `docker stop/start/restart`
   - `docker compose up/down/ps/logs` (modern plugin syntax)
   - Image and container management

4. **Reflection**
   - What challenges did you encounter?
   - What did you learn about containers vs VMs?
   - How does Docker networking work?

**Quality Standards:** We are raising the bar on tech journal entries. They should be:
- Useful as a reference for future labs
- Well-formatted with proper markdown
- Include code blocks with syntax highlighting
- Contain actual commands you used (not just theory)
- Include any troubleshooting steps you discovered

---

## Troubleshooting Common Issues

### Netplan Issues
```bash
# Test netplan configuration before applying
sudo netplan try

# Apply with debug output
sudo netplan --debug apply

# Check network interface status
ip a
ip route show

# Restart networking service
sudo systemctl restart systemd-networkd
```

### Docker Permission Errors
If you get "permission denied" when running Docker commands:
```bash
# Verify docker group exists
getent group docker

# Add your user to docker group
sudo usermod -aG docker $USER

# Apply group changes without logout
newgrp docker

# Or log out and back in
```

### Docker Service Not Running
```bash
# Check Docker service status
sudo systemctl status docker

# Start Docker service
sudo systemctl start docker

# View Docker logs
sudo journalctl -u docker.service

# Restart Docker daemon
sudo systemctl restart docker
```

### Firewall Issues
```bash
# Check if ufw is blocking ports
sudo ufw status verbose

# Allow Docker ports (adjust as needed)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Check iptables rules (Docker uses these)
sudo iptables -L -n
```

### DNS Resolution Issues in Containers
```bash
# Check DNS configuration
resolvectl status

# Test DNS from container
docker run --rm alpine nslookup google.com

# Check systemd-resolved
sudo systemctl status systemd-resolved
```

---

## Quick Reference Commands

### Docker Service Management
```bash
# Check Docker service status
sudo systemctl status docker

# Start Docker service
sudo systemctl start docker

# Stop Docker service
sudo systemctl stop docker

# Enable Docker to start on boot
sudo systemctl enable docker
```

### Docker Version and Info
```bash
# View Docker version
docker --version
docker version  # Detailed version info

# View system-wide information
docker info
```

### Docker Images
```bash
# List images
docker images

# Pull an image
docker pull ubuntu:latest

# Remove an image
docker rmi <image_id>

# Remove unused images
docker image prune
```

### Docker Containers
```bash
# Run hello-world
docker run hello-world

# Run container interactively
docker run -it ubuntu bash

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a container
docker stop <container_name_or_id>

# Start a stopped container
docker start <container_name_or_id>

# Remove a container
docker rm <container_name_or_id>

# Remove all stopped containers
docker container prune
```

### Docker Compose (Plugin - Modern Syntax)
```bash
# Start services defined in docker-compose.yml
docker compose up -d

# Stop services
docker compose down

# View running services
docker compose ps

# View logs
docker compose logs

# Restart services
docker compose restart

# Pull latest images
docker compose pull
```

### Docker Networking
```bash
# List networks
docker network ls

# Inspect a network
docker network inspect <network_name>

# Create a network
docker network create <network_name>
```

### Useful Docker Run Options
```bash
# -d: Run container in detached mode (background)
# -p: Publish a container's port to the host (e.g., -p 8080:80)
# -P: Publish all exposed ports to random ports
# --name: Assign a name to the container
# -v: Bind mount a volume
# -e: Set environment variables
# --rm: Automatically remove container when it exits
# -it: Interactive terminal

# Example:
docker run -d -p 8080:80 --name webserver nginx
```
