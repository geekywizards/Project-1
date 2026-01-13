# Project 1 – Host and Secure Website on Linux VM (Cloud & DevOps Project Series)

## 🚀 Project Objective
Deploy a static website on a Linux virtual machine in the cloud and secure it using firewall rules, SSH key authentication, and basic Linux server hardening techniques.

## 🛠 Technologies Used
- Cloud: AWS EC2 / Azure Virtual Machine
- Operating System: Ubuntu 22.04 LTS
- Web Server: Apache / Nginx
- Security:
  - SSH
  - UFW Firewall
  - Security Groups / NSG

## 🧠 Architecture
User → Internet → Public IP → Linux VM → Web Server → Website Files

## 🧭 Step-by-Step Guide
1. Create Ubuntu VM on AWS/Azure
2. Connect via SSH using key pair
3. Update & upgrade Linux packages
4. Install Apache or Nginx web server
5. Deploy website to `/var/www/html`
6. Enable UFW firewall and allow SSH+HTTP
7. Test website using public IP

## 🔒 Security Measures Implemented
- SSH key authentication
- Disabled unused ports
- Linux UFW firewall
- Updated OS packages
- Non-root access used

## 🧪 Verification Checklist
- Website loads via browser
- Apache/Nginx running
- Port 80 and 22 open only
- Custom HTML page deployed
- Firewall enabled and active

## 📚 Learnings
- Linux server management
- Cloud VM provisioning
- Networking ports & firewall
- Web hosting fundamentals
- Security best practices

## 🏷 Status
Project: 1
Status: ✅ Completed

## 👇 Join Our Community
- YouTube: https://www.youtube.com/@Geekywizards
- Telegram: https://t.me/geekywizards
- WhatsApp: https://whatsapp.com/channel/0029VbCQmf9C6Zvd4Rydy63q
- Instagram: https://www.instagram.com/geekywizards
- Linkedin: https://www.linkedin.com/in/geekywizards
