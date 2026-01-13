# 🚀 STEP-BY-STEP IMPLEMENTATION

## Prerequisite
1. Create Cloud Account (skip if already created)
Choose **one**:

- **AWS Free Tier**
- **Azure Student Subscription**

  Both are fine. Choose whichever you prefer.

2. Download Git bash

## ⭐ STEP 1 — CREATE LINUX VM

### Option 1 — AWS EC2 (Ubuntu)

1. Go to **AWS Console**
2. Search **EC2**
3. Click **Launch Instance**
4. Configure:
   - **Name:** `Project1-webserver`
   - **Image:** Ubuntu 22.04 LTS
   - **Instance type:** `t3.micro` (Free Tier)
   - **Key pair:** Create new → download `.pem` file
5. **Allow inbound rules:**
   - SSH (22)
   - HTTP (80)
6. Click **Launch**
7. Copy **Public IPv4 address**

### Option 2 — Azure VM (Ubuntu)

1. Go to **Azure Portal**
2. Click **Create Resource**
3. Choose **Virtual Machine**
4. Configure:
   - **OS:** Ubuntu 22.04 LTS
   - **Size:** B1s (Free credit eligible)
5. **Allow inbound ports:**
   - SSH (22)
   - HTTP (80)
6. Click **Create**
7. Copy **Public IP**

## ⭐ STEP 2 — CONNECT TO VM
1. Opne the Git bash and navigate to the directory where you downloaded the YourKey.pem file.
2. Replace:
   - `Yourkey.pem` → your key file
   - `YOUR_PUBLIC_IP` → VM IP

```bash
ssh -i Yourkey.pem ubuntu@YOUR_PUBLIC_IP
```

#### ❌ Permission Denied Error?
```bash
chmod 400 key.pem
```
## ⭐ STEP 3 — UPDATE & UPGRADE SERVER
```bash
sudo apt update
sudo apt upgrade -y
```
## ⭐ STEP 4 — INSTALL WEB SERVER (NGINX)

- Install NGINX:
```bash
sudo apt install nginx -y
```

- Start service:
```bash
sudo systemctl start nginx
```

- Enable auto-start on reboot:
```bash
sudo systemctl enable nginx
```
- Check status:
```bash
sudo systemctl status nginx
```
You should see **active (running).**

## ⭐ STEP 5 — OPEN FIREWALL PORTS (UFW)

- Enable the firewall
```bash
sudo ufw enable
```
- check status
```bash
sudo ufw status
```
- Allows web traffic
```bash
sudo ufw allow 80
sudo ufw allow 22
```

## ⭐ STEP 6 — CREATE YOUR WEBSITE

- Go to website folder:
```bash
cd /var/www/html
```

- Edit index file:
```bash
sudo nano index.html
```
- Paste the code shared in index.html
- Save and exit:
  - Ctrl + O
  - Enter
  - Ctrl + X

## ⭐ STEP 7 — VIEW YOUR WEBSITE

- Open browser and visit:
  - http://YOUR_PUBLIC_IP
 
## ⭐ STEP 8 — SECURITY HARDENING
- Disable unused ports:
```bash
sudo ufw deny 21
sudo ufw deny 25
sudo ufw deny 3306
```
