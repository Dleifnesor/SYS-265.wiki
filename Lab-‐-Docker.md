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

**Heads Up:** As discussed earlier, there's Doc Drift throughout, so please focus & proceed accordingly.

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

#### Creating a Sudo User

Create your named admin user and add them to the sudo group:

```bash
# Create a new user (as root or with sudo)
sudo adduser danielr
# Follow the prompts to set password and user information

# Add user to sudo group (Ubuntu's admin group)
sudo usermod -aG sudo danielr

# Verify group membership
id danielr
# Should show uid, gid, and groups including sudo

# Or check groups specifically
groups danielr
# Should show: danielr : danielr sudo

# Test sudo access
su - danielr  # Switch to the new user
sudo whoami   # Should output: root (after entering password)
exit          # Return to previous user
```

**Ubuntu vs CentOS/Rocky Admin Groups:**
- **Ubuntu**: Uses `sudo` group for administrative privileges
- **CentOS/Rocky**: Uses `wheel` group for administrative privileges
- Configuration: `/etc/sudoers` or `/etc/sudoers.d/` files
- Both groups grant full sudo access to members

#### Additional User Configuration (Optional)

```bash
# Allow user to run sudo without password (use with caution)
sudo visudo
# Add this line:
# danielr ALL=(ALL) NOPASSWD: ALL

# Or create a file in /etc/sudoers.d/
echo "danielr ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/danielr
sudo chmod 440 /etc/sudoers.d/danielr

# Set up SSH key authentication for the user
# On your local machine (mgmt01):
ssh-keygen -t ed25519 -C "danielr@docker01"
ssh-copy-id danielr@docker01-DanielR.DanielR.local

# Test SSH key authentication
ssh danielr@docker01-DanielR.DanielR.local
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

#### Hostname and Domain Configuration

Set the system hostname and configure the hosts file:

```bash
# Set the hostname
sudo hostnamectl set-hostname docker01-DanielR

# Verify hostname was set
hostnamectl
# or
hostname

# Edit /etc/hosts to add FQDN
sudo nano /etc/hosts

# Add these lines (adjust IPs as needed):
# 127.0.0.1       localhost
# 127.0.1.1       docker01-DanielR.DanielR.local docker01-DanielR
# 10.0.5.12       docker01-DanielR.DanielR.local docker01-DanielR
#
# ::1             localhost ip6-localhost ip6-loopback
# ff02::1         ip6-allnodes
# ff02::2         ip6-allrouters

# Verify hostname resolution
hostname -f  # Should show: docker01-DanielR.DanielR.local
hostname -s  # Should show: docker01-DanielR

# Test DNS resolution
ping -c 2 docker01-DanielR.DanielR.local
```

**Important:** The `/etc/hosts` file should have:
- `127.0.1.1` pointing to your FQDN (for hostname resolution)
- Your actual IP (`10.0.5.12`) also pointing to your FQDN (for network access)

#### Verify Complete Network Setup

After configuring netplan, hostname, and DNS:

```bash
# Check IP configuration
ip addr show

# Check routing
ip route show

# Check DNS resolution
resolvectl status
# or
systemd-resolve --status

# Test connectivity
ping -c 3 champlain.edu
ping -c 3 8.8.8.8

# Test DNS resolution in DanielR.local domain
nslookup docker01-DanielR.DanielR.local

# Test reverse DNS (optional)
nslookup 10.0.5.12
```

### Deliverable 1

Screenshot showing PuTTY or PowerShell SSH session from mgmt01 (use hostname, not IP address). Elevate to root using `sudo -i` and within the session, ping champlain.edu.

---

## Complete Setup Workflow

Here's a condensed workflow of all commands needed to set up docker01 from a fresh Ubuntu installation:

```bash
# === INITIAL SYSTEM SETUP ===

# Update system
sudo apt update && sudo apt upgrade -y

# Set hostname
sudo hostnamectl set-hostname docker01-DanielR

# Configure /etc/hosts
sudo nano /etc/hosts
# Add: 10.0.5.12 docker01-DanielR.DanielR.local docker01-DanielR

# Disable cloud-init networking
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

# Configure netplan
sudo nano /etc/netplan/50-cloud-init.yaml
# (See netplan configuration example above)

# Apply netplan configuration
sudo netplan try
sudo netplan apply

# === USER SETUP ===

# Create sudo user
sudo adduser danielr
sudo usermod -aG sudo danielr

# Verify user
id danielr
groups danielr

# === SSH HARDENING ===

# Configure SSH
sudo nano /etc/ssh/sshd_config
# Set: PermitRootLogin no
sudo systemctl restart sshd

# === DOCKER INSTALLATION ===

# Remove old Docker versions
sudo apt remove docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc

# Install prerequisites
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker GPG key
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Configure Docker for user
sudo usermod -aG docker $USER
newgrp docker

# Enable Docker on boot
sudo systemctl enable docker containerd

# === VERIFICATION ===

# Test Docker
docker run hello-world
docker --version
docker compose version

# Verify networking
ip addr show
ping -c 3 champlain.edu
hostname -f

# Check services
sudo systemctl status docker
sudo systemctl status sshd
```

This workflow ensures all components are properly configured before starting the lab exercises.

---

## Deliverables

### Deliverable 1

---

## Install Docker

Follow the official Docker installation method for Ubuntu. The steps below are current as of 2025.

### Pre-Installation Checks

First, verify your Ubuntu version and check for any existing Docker installations:

```bash
# Check Ubuntu version
lsb_release -a

# Check if Docker is already installed
docker --version
# or
which docker

# Check system architecture (should be x86_64 or amd64)
uname -m
dpkg --print-architecture
```

### Step 0: Remove Old Docker Installations (if any)

If you have any old Docker packages installed, remove them first:

```bash
# Remove any old Docker packages
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do 
  sudo apt remove $pkg
done

# Or use this single command
sudo apt remove docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc
```

Don't worry if it says "unable to locate package" - that just means they weren't installed.

### Step 1: Update system and install prerequisites

Update your package index and install required packages:

```bash
# Update package index
sudo apt update

# Upgrade existing packages (optional but recommended)
sudo apt upgrade -y

# Install required packages
sudo apt install -y ca-certificates curl gnupg lsb-release

# Verify the packages are installed
dpkg -l | grep -E 'ca-certificates|curl'
```

These packages are needed for:
- `ca-certificates`: Allows apt to verify SSL certificates
- `curl`: Downloads files from the internet
- `gnupg`: Handles GPG key verification
- `lsb-release`: Provides distribution information

### Step 2: Add Docker's official GPG key

Create the keyrings directory and add Docker's GPG key:

```bash
# Create directory for keyrings (if it doesn't exist)
sudo install -m 0755 -d /etc/apt/keyrings

# Download Docker's GPG key
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

# Set proper permissions so apt can read it
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Verify the key was downloaded
ls -l /etc/apt/keyrings/docker.asc
# Should show a file with 644 permissions (readable by all)
```

The GPG key ensures that the packages you download are authentic and haven't been tampered with.

### Step 3: Add Docker repository

Add the Docker repository to your system's software sources:

```bash
# Add Docker's official repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Verify the repository was added
cat /etc/apt/sources.list.d/docker.list
# Should show something like: deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu jammy stable

# Update package index to include Docker packages
sudo apt update
```

**What this command does:**
- `$(dpkg --print-architecture)`: Automatically detects your CPU architecture (amd64, arm64, etc.)
- `$(. /etc/os-release && echo "$VERSION_CODENAME")`: Gets your Ubuntu version codename (jammy for 22.04, noble for 24.04)
- `stable`: Uses the stable release channel (recommended for production)

### Step 4: Install Docker Engine and components

Install Docker and all necessary components:

```bash
# Update package index again (to include Docker packages)
sudo apt update

# Install Docker Engine, CLI, containerd, and plugins
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify the installation
docker --version
# Should show: Docker version 27.x.x, build xxxxx

# Check detailed version info
docker version

# Verify Docker service is running
sudo systemctl status docker
# Should show "active (running)"

# Check that all components are installed
dpkg -l | grep docker
```

**Packages installed:**
- `docker-ce`: Docker Community Edition (the main Docker engine)
- `docker-ce-cli`: Docker command-line interface
- `containerd.io`: Container runtime
- `docker-buildx-plugin`: Extended build capabilities
- `docker-compose-plugin`: Docker Compose (for multi-container apps)

**Note:** This installs Docker Compose as a plugin. Use `docker compose` (without hyphen) instead of the legacy `docker-compose` command.

### Step 5: Add your user to the docker group

By default, Docker requires root privileges. Add your user to the docker group to run Docker commands without sudo:

```bash
# Add your current user to the docker group
sudo usermod -aG docker $USER

# Verify the docker group exists
getent group docker
# Should show: docker:x:999:your_username (after the next step)

# Apply the group membership without logging out
newgrp docker

# Alternatively, log out and log back in for changes to take effect
# OR run: su - $USER

# Verify you're in the docker group
id
# Look for "docker" in the groups list

# Or more specifically:
groups
# Should show docker in the list

# Test Docker without sudo
docker run hello-world
# If this works without sudo, you're good!
```

**Why is this needed?**
- Docker daemon runs as root
- Docker socket (`/var/run/docker.sock`) is owned by root:docker
- Adding your user to docker group gives access to the socket
- **Security note**: Users in docker group have root-equivalent privileges

### Step 6: Enable Docker to start on boot

Configure Docker to start automatically when the system boots:

```bash
# Enable Docker service
sudo systemctl enable docker

# Enable containerd service
sudo systemctl enable containerd

# Verify services are enabled
sudo systemctl is-enabled docker
# Should output: enabled

sudo systemctl is-enabled containerd
# Should output: enabled

# Check that Docker is currently running
sudo systemctl status docker

# If Docker is not running, start it:
sudo systemctl start docker

# Verify Docker is working
docker info
# Should show system information without errors
```

**What this does:**
- `systemctl enable`: Creates symlinks so services start at boot
- Ensures Docker daemon runs automatically after system reboots
- Critical for production servers and services that depend on Docker

### Post-Installation Verification

Run these commands to verify everything is working:

```bash
# Check Docker version
docker --version
docker version

# Check Docker Compose (plugin)
docker compose version

# View system-wide Docker information
docker info

# Run test container (without sudo)
docker run hello-world

# Check running containers
docker ps

# Check all containers (including stopped)
docker ps -a

# List downloaded images
docker images

# Clean up test container (optional)
docker rm $(docker ps -aq -f ancestor=hello-world)
docker rmi hello-world
```

**Expected results:**
- All commands run without sudo
- `docker run hello-world` successfully pulls and runs
- No permission errors
- Docker service shows as "active (running)"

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

### Understanding Docker Images and Containers

Before running hello-world, understand these concepts:

**Docker Images:**
- Read-only templates used to create containers
- Stored locally after pulling from a registry (like Docker Hub)
- Layered filesystem (each instruction = new layer)
- Can be versioned with tags (e.g., `ubuntu:22.04`, `nginx:latest`)

**Docker Containers:**
- Running instances of images
- Have a writable layer on top of the read-only image
- Can be started, stopped, restarted, deleted
- Changes in containers don't affect the original image

**Docker Workflow:**
1. `docker pull` - Download image from registry (optional, happens automatically)
2. `docker create` - Create container from image
3. `docker start` - Start the container
4. `docker run` - Pull + Create + Start in one command
5. Container executes its process and exits (or keeps running)

**Container States:**
- Created: Container exists but hasn't started
- Running: Container is currently executing
- Paused: Container is frozen
- Stopped/Exited: Container has finished executing
- Removed: Container is deleted (image remains)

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

Understanding containers vs virtual machines is crucial for this section.

### Containers vs Virtual Machines

**Virtual Machines:**
- Full operating system with its own kernel
- Hardware virtualization (CPU, RAM, disk)
- Hypervisor (VMware, VirtualBox, Proxmox)
- Large size (GBs), slow boot
- Complete isolation

**Containers:**
- Share the host kernel
- Process isolation using namespaces and cgroups
- No hardware virtualization needed
- Small size (MBs), instant start
- Lightweight isolation

**Key Point:** Containers do NOT have their own kernel - they use the host's kernel. This is why they're so lightweight and fast.

### Testing Kernel Sharing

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

### Understanding Docker Networking

Docker creates virtual networks to connect containers to each other and to the outside world.

**Docker Network Types:**
- **bridge** (default): Containers get private IPs, accessed via port mapping
- **host**: Container uses host's network directly (no isolation)
- **none**: Container has no network access
- **custom**: User-defined networks for multi-container apps

**Port Mapping:**
- Containers have internal ports (e.g., web server on port 80)
- Host has external ports (e.g., 32768-65535 range for random mappings)
- Docker forwards traffic: `host_ip:host_port` → `container_ip:container_port`
- `-p 8080:80` maps host port 8080 to container port 80 (explicit)
- `-P` maps all exposed ports to random high ports (automatic)

**How Docker Handles Networking:**
1. Creates a virtual bridge network (`docker0`)
2. Assigns containers private IPs (usually 172.17.0.x)
3. Uses iptables NAT rules to forward traffic
4. Bypasses host firewall rules (goes straight to iptables)

### Examining Docker Network Configuration

Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

```bash
# View Docker networks
docker network ls

# Inspect the default bridge network
docker network inspect bridge

# View iptables rules created by Docker
sudo iptables -t nat -L -n | grep DOCKER

# Check Docker's virtual network interface
ip addr show docker0
```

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

### Understanding Docker Compose

**What is Docker Compose?**
- Tool for defining and running multi-container applications
- Uses YAML files to configure application services
- Single command to start/stop entire application stack
- Manages networks, volumes, and dependencies automatically

**Why Use Docker Compose?**
- **Multi-container apps**: WordPress needs both web server and database
- **Reproducibility**: Same configuration works everywhere
- **Dependency management**: Ensures DB starts before WordPress
- **Easy teardown**: Remove entire stack with one command

**Docker Compose Workflow:**
1. Write `docker-compose.yml` defining services, networks, volumes
2. `docker compose up -d` - Start all services in detached mode
3. Services can communicate by name (e.g., `wordpress` → `db`)
4. `docker compose down` - Stop and remove all services

**Key docker-compose.yml Concepts:**
- **services**: Different containers (web, db, cache, etc.)
- **image**: Which Docker image to use
- **ports**: Port mappings (host:container)
- **environment**: Environment variables for configuration
- **volumes**: Persistent data storage
- **depends_on**: Service startup order

### Lab: WordPress with MySQL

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

---

## Additional Resources

### Official Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Docker Engine Installation](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker CLI Reference](https://docs.docker.com/engine/reference/commandline/cli/)

### Ubuntu Networking
- [Ubuntu Server Network Configuration](https://documentation.ubuntu.com/server/explanation/networking/configuring-networks/)
- [Netplan Documentation](https://netplan.io/)
- [systemd-resolved](https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html)

### Docker Learning Resources
- [Docker Hub](https://hub.docker.com/) - Official image registry
- [Docker Awesome Compose](https://github.com/docker/awesome-compose) - Sample applications
- [Play with Docker](https://labs.play-with-docker.com/) - Interactive Docker tutorial

### Troubleshooting
- [Docker Troubleshooting Guide](https://docs.docker.com/config/daemon/troubleshoot/)
- [Netplan Troubleshooting](https://netplan.io/faq/)
- [Ubuntu Community Help](https://help.ubuntu.com/)

### Security Best Practices
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [Ubuntu Security](https://ubuntu.com/security)

---

## Lab Completion Checklist

Before submitting, verify you have completed:

- [ ] Configured static IP using netplan with DanielR.local domain
- [ ] Set hostname to docker01-DanielR
- [ ] Created sudo user and disabled root SSH login
- [ ] Installed Docker Engine and all components
- [ ] Added user to docker group (can run docker without sudo)
- [ ] Verified Docker service is enabled and running
- [ ] Completed all 11 deliverables with screenshots
- [ ] Tested SSH access from mgmt01 using hostname
- [ ] Successfully ran hello-world container
- [ ] Deployed and accessed WordPress using docker compose
- [ ] Created comprehensive tech journal entry
- [ ] Documented all commands used and troubleshooting steps

**Reminder:** Access all services by hostname (docker01-DanielR.DanielR.local), not by IP address!
