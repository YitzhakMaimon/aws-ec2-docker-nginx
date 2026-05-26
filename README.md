# AWS EC2 + Docker + Nginx Lab

This repository contains screenshots and documentation for a practical cloud deployment lab. The goal of this project was to deploy a containerized web server on an AWS EC2 instance and verify that it is publicly accessible via a web browser.

## 🛠️ Steps Performed

1. **EC2 Instance Setup:** Launched an Ubuntu-based AWS EC2 virtual machine using the Free Tier `t3.micro` instance type.

2. **Security Group Configuration:** Configured inbound rules to allow SSH (Port 22) for remote access and HTTP (Port 80) for web traffic.

3. **Docker Installation:** Connected to the instance via SSH and successfully installed Docker, ensuring the service was enabled and running.

4. **Nginx Deployment:** Pulled the official Nginx image from Docker Hub and ran a container with port 80 exposed on the host machine.

5. **Verification:** Confirmed successful deployment by accessing the Nginx “Welcome” page through the instance’s public IPv4 address in a browser.

6. **Cleanup:** Stopped and removed the container, then terminated the EC2 instance to avoid unnecessary AWS charges.
