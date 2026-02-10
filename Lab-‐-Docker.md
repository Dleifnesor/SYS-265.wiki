
**IP Address:** 10.0.5.12

**Hostname:** docker01-DanielR

**Domain:** DanielR.local

### Setup Notes

💡 This may prove more interesting than first expected, since your docker system is running Ubuntu server.

You will need to figure out how to use:

- netplan to configure a static IP address using `/etc/netplan/00-installer-config.yaml`
- update cloud.cfg to save the new hostname
- update hostname, host file

**Heads Up:** As discussed earlier, there's Doc Drift throughout, so please focus & proceed accordingly.

Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH ... just via Ubuntu and not CentOS.

**Note:** Ubuntu has a different group for admins than RockyOS. (Hint: use the `id` command as champuser to figure out what groups your named admin should be in).

### Deliverable 1

Screenshot showing PuTTY or PowerShell SSH session from mgmt01 (use hostname, not IP address). Elevate to root using `sudo -i` and within the session, ping champlain.edu.

---

## Install Docker

Follow the instructions for steps 1-3 on [DigitalOcean.com Community - How To Install and Use Docker on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

### Deliverable 2

Confirm the Docker Service is running and provide a screenshot similar to the one below.

### Deliverable 3

Confirm that your sudo user can access and print out version information using a screenshot similar to the one below.

---

## Docker Hello-World

### Deliverable 4

After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?

---

## Install Docker-Compose

Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.

### Deliverable 5

Provide a screenshot similar to the one below that shows the docker-compose version.

---

## Hello SYS-265

The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs `/bin/echo "HELLO SYS-265 SNOWY DAYS"` before deleting the container.

### Deliverable 6

Provide a screenshot similar to the one below showing your "Hello Message".

You can list the downloaded images on docker01 via the following command:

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

Provide a screenshot similar to the one below and an answer to the question: Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

---

## Docker Web Application

The following command will pull down the image, application and dependencies associated with a simple python web application.

### Deliverable 8

Research the docker run command. What does the `-d` and `-P` mean?

---

## Docker Networking

Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

We will call this "PortX" since we are rather creative. <eye_roll>

Docker has configured **packet forwarding** on your base OS. Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp. You will need to allow the port (32770/tcp in this case) that shows up in `docker ps` through your firewalld.

### Deliverable 9

Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in `docker ps` (you may have another port).

Stop the testapp:

```bash
docker stop <container_name>
```

---

## Dockerized WordPress

In this example, we will use a docker compose file (`docker-compose.yml`) to identify the attributes of a WordPress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new WordPress image. 

**Tip:** There are plenty of related sites to achieve this.

### Important Warning

💣 Typing a docker-compose.yml file by hand can be an exercise in frustration, if this is the first time you've attempted it. The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong. **Absolutely never use a tab.** Figure out how you can copy/paste into a file.

### Deliverable 10

Provide a screenshot showing a completed WordPress installation that contains reference to the course and your name. You should be accessing it by hostname and not IP address.

### Deliverable 11

Provide a link to your tech journal. In addition to your reflection on this lab, make sure you spend some time on how to:

- Configure networking and netplan on your Ubuntu system
- The differences in adding a sudo user
- Some of the frequently used docker commands you have been exposed to

**We are raising the bar on tech journal entries. They should actually be useful and exceptionally well-formatted.**

---

## Quick Reference Commands

```bash
# Check Docker service status
sudo systemctl status docker

# View Docker version
docker --version

# Run hello-world
docker run hello-world

# List images
docker images

# List running containers
docker ps

# List all containers
docker ps -a

# Stop a container
docker stop <container_name>

# Remove a container
docker rm <container_name>

# Docker compose commands
docker-compose up -d
docker-compose down
docker-compose ps
```
