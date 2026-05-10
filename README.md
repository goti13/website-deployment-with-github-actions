# ⚡ Automated Static Site Deployment — GitHub Actions → EC2 → Nginx
 
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-Secure%20Deploy-4D4D4D?style=for-the-badge&logo=openssh&logoColor=white)
 
**A fully automated CI/CD pipeline that deploys a static website to an AWS EC2 instance running Nginx on every `git push` — no manual steps, no downtime.**
 
[Architecture](#-architecture) · [Quick Start](#-quick-start) · [Pipeline Walkthrough](#-pipeline-walkthrough) · [Troubleshooting](#-troubleshooting) · [Cleanup](#-cleanup)
 
---
 
## 📌 What This Project Demonstrates
 
This project showcases real-world DevOps skills applied to a complete deployment workflow:
 
| Skill | Technology |
|---|---|
| **CI/CD Automation** | GitHub Actions — triggered on every push to `main` |
| **Secure Remote Access** | SSH key authentication, `ssh-keyscan` host verification |
| **File Transfer** | `appleboy/scp-action` — secure copy over SSH |
| **Web Server Configuration** | Nginx server blocks, custom document root, cache headers |
| **Linux Administration** | File permissions, `www-data` ownership, `systemd` service management |
| **Secrets Management** | GitHub Encrypted Secrets — no credentials in code |
| **Cloud Infrastructure** | AWS EC2, Security Groups, IAM best practices |
 
---
 
## 🏗 Architecture
 
```
┌──────────────┐      git push        ┌──────────────────┐
│  Developer   │ ───────────────────> │   GitHub Repo    │
│  Workstation │                      │   (main branch)  │
└──────────────┘                      └───────┬──────────┘
                                              │
                                              │ triggers workflow
                                              ▼
                                      ┌──────────────────┐
                                      │  GitHub Actions  │
                                      │                  │
                                      │  ① Checkout      │
                                      │  ② Prepare SSH   │
                                      │  ③ SCP Transfer  │
                                      │  ④ Remote Deploy │
                                      │  ⑤ Nginx Reload  │
                                      └───────┬──────────┘
                                              │ SSH / SCP
                                              ▼
                                      ┌──────────────────┐
                                      │   EC2 (Ubuntu)   │
                                      │                  │
                                      │  /usr/site/      │
                                      │  Nginx :80       │
                                      └───────┬──────────┘
                                              │
                                              ▼
                                      ┌──────────────────┐
                                      │    Browser       │
                                      │  http://<EC2-IP> │
                                      └──────────────────┘
```
 
### Key Design Decisions
 
- **Custom Nginx server block** — site is served from `/usr/site` using a dedicated config, leaving the default Nginx site untouched
- **Two-step deploy pattern** — files are copied to a temp folder first, then moved to `/usr/site` with `sudo` to avoid permission conflicts with `www-data`
- **`ssh-keyscan` host verification** — prevents man-in-the-middle attacks by verifying the EC2 host fingerprint before transferring files
- **Encrypted GitHub Secrets** — SSH private key, host, and username are never exposed in the codebase
---
 
## 📋 Prerequisites
 
Before running this project, ensure you have:
 
- [ ] AWS account with permission to create EC2 instances
- [ ] GitHub account
- [ ] Local terminal with SSH installed
- [ ] `git` installed locally
---
 
## ⚡ Quick Start
 
### 1. Launch EC2 Instance
 
In the AWS Console:
 
1. Launch **Ubuntu Server 22.04 LTS** (`t2.micro` or `t3.micro`)
2. Create or select a **Key Pair** — download the `.pem` file
3. Configure **Security Group** inbound rules:
| Type | Port | Source |
|---|---|---|
| SSH | 22 | Your IP |
| HTTP | 80 | 0.0.0.0/0 |
 
4. Note the **Public IPv4** of your instance
### 2. Prepare the EC2 Instance
 
```bash
# Connect via SSH
chmod 600 ~/Downloads/my-ec2-key.pem
ssh -i ~/Downloads/my-ec2-key.pem ubuntu@<EC2_PUBLIC_IP>
```
 
```bash
# Install dependencies
sudo apt update
sudo apt -y install nginx rsync
 
# Create web root and set ownership
sudo mkdir -p /usr/site
sudo chown -R www-data:www-data /usr/site
sudo chmod -R 2755 /usr/site
```
 
```bash
# Create Nginx server block
sudo nano /etc/nginx/sites-available/ec2-static
```
 
Paste the following configuration:
 
```nginx
server {
    listen 80;
    server_name _;
 
    root /usr/site;
    index index.html;
 
    location / {
        try_files $uri $uri/ =404;
    }
 
    location ~* \.(?:css|js|jpg|jpeg|gif|png|svg|ico)$ {
        try_files $uri =404;
        expires 30d;
        add_header Cache-Control "public";
    }
}
```
 
```bash
# Create the symlink for your custom site (if not already present)
sudo ln -sf /etc/nginx/sites-available/ec2-static /etc/nginx/sites-enabled/ec2-static

# Remove the default site symlink
sudo rm /etc/nginx/sites-enabled/default

# Test and reload Nginx
sudo nginx -t

sudo systemctl reload nginx
```
 
### 3. Add GitHub Secrets
 
Navigate to **Settings → Secrets and variables → Actions** in your repo:
 
| Secret | Value |
|---|---|
| `EC2_HOST` | Your EC2 public IP or DNS |
| `EC2_USER` | `ubuntu` |
| `EC2_SSH_KEY` | Full contents of your `.pem` file (including `-----BEGIN/END-----` lines) |
 
### 4. Push and Deploy
 
```bash
git add .
git commit -m "feat: initial static site deployment"
git push origin main
```
 
Watch the pipeline run live under the **Actions** tab. Once complete, open:
 
```
http://<EC2_PUBLIC_IP>/
```
 
---
 
## 🔁 Pipeline Walkthrough
 
The workflow defined in `.github/workflows/deploy.yml` executes these steps on every push to `main`:
 
```
① Checkout        — pulls latest code into the GitHub Actions runner
② Prepare SSH     — writes private key to runner, scans EC2 host fingerprint
③ SCP Transfer    — securely copies site files to /home/ubuntu/temp on EC2
④ Remote Commands — moves files from temp → /usr/site with correct permissions
⑤ Nginx Reload    — validates config with nginx -t, reloads if clean
```
 
> Every `git push` to `main` triggers a full deploy automatically — no manual SSH required.
 
---
 
## 📁 Project Structure
 
```
ec2-static-site/
│
├── index.html                        # Main HTML page
├── style.css                         # Stylesheet
├── main.js                           # Client-side interactivity
│
├── .github/
│   └── workflows/
│       └── deploy.yml                # GitHub Actions CI/CD pipeline
│
└── README.md
```
 
---
 
## 🌐 Live Result
 
Once deployed, the site is accessible at:
 
```
http://<EC2_PUBLIC_IP>/
```
 
Features:
- **Deployed by GitHub Actions** heading confirms successful pipeline execution
- **Interactive button** confirms `main.js` is served and executed correctly
- **Cached static assets** — CSS, JS, and images served with 30-day cache headers
---
 
## 🔧 Troubleshooting
 
| Issue | Cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Wrong SSH key in secret | Re-copy the full `.pem` contents including `BEGIN/END` lines |
| `i/o timeout` on port 22 | Security Group blocks GitHub runners | Allow inbound SSH from `0.0.0.0/0` temporarily |
| `rsync not found` | Not installed on EC2 | `sudo apt -y install rsync` |
| Nginx reload fails | Config syntax error | Run `sudo nginx -t` and check `/var/log/nginx/error.log` |
| Outdated files in browser | Browser cache | Hard refresh with `Ctrl/Cmd + Shift + R` |
| Files missing from `/usr/site` | Deploy didn't complete | Check Actions logs for the failed step |
 
---
 
## 🧹 Cleanup
 
To avoid AWS charges when done:
 
```bash
# Stop or terminate the EC2 instance
# AWS Console → EC2 → Instances → Stop / Terminate
```
 
```bash
# Remove the SSH secret from GitHub
# Settings → Secrets and variables → Actions → Delete EC2_SSH_KEY
```
 
---
 
## 🛠 Tech Stack
 
| Layer | Technology |
|---|---|
| Source Control | Git, GitHub |
| CI/CD | GitHub Actions |
| File Transfer | `appleboy/scp-action@v1` |
| Remote Execution | `appleboy/ssh-action@v1` |
| Web Server | Nginx (Ubuntu 22.04) |
| Cloud Infrastructure | AWS EC2 (`t2.micro`) |
| Security | SSH Key Auth, GitHub Encrypted Secrets |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
 
---
 
Built with ❤️ by **Gerald** · [LinkedIn](https://linkedin.com) · [GitHub](https://github.com/goti13)
 
*This project demonstrates a real-world CI/CD deployment pattern used to automate web application delivery to cloud infrastructure — eliminating manual deployment steps and reducing human error.*
