# Linux Nginx Flask Deployment

## Project Overview
This capstone project demonstrates how to build and configure a Linux server by performing user management, firewall configuration, Nginx setup, and Flask application deployment.

## Technologies Used
- Ubuntu Linux
- Python
- Flask
- Nginx
- UFW Firewall

## Features
- User Management
- Firewall Configuration
- Nginx Installation
- Flask Application Deployment
- Nginx Reverse Proxy

## Commands Used

```bash
sudo apt update
sudo adduser testuser
sudo ufw allow 22
sudo ufw allow 80
sudo apt install nginx -y
sudo apt install python3-flask -y
python3 app.py
sudo nginx -t
sudo systemctl reload nginx
```

## Project Workflow

1. Launch Ubuntu EC2 instance.
2. Update the server.
3. Create a Linux user.
4. Configure the UFW firewall.
5. Install and start Nginx.
6. Install Flask.
7. Create and run a Flask application.
8. Configure Nginx as a reverse proxy.
9. Test and verify the deployment.

## Output

```
Hello from Flask!
```
