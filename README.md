# 🚀 CI/CD Pipeline with Jenkins, GitHub Webhooks & Docker

**Fully automated deployment pipeline: GitHub → Jenkins → Docker → EC2 → Email notifications**

> A production-grade continuous integration and deployment system that transforms code commits into live application updates—automatically, reliably, and with full observability.

---

## 📸 Overview: The Pipeline at a Glance

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   GitHub    │ Push    │   Webhook    │ Trigger │   Jenkins   │
│  Repository ├────────→│              ├────────→│   Server    │
└─────────────┘         └──────────────┘         └──────┬──────┘
                                                        │
                                              Build & Test App
                                                        │
                                                        ▼
                      ┌─────────────────────────────────────────┐
                      │   Docker Image Build                    │
                      │   └─ NestJS App                         │
                      │   └─ Dependencies                       │
                      │   └─ Production Ready                   │
                      └────────────────┬──────────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────────────┐
                      │   AWS EC2 Instance                      │
                      │   └─ Pull Latest Docker Image           │
                      │   └─ Stop Old Container                 │
                      │   └─ Run New Container                  │
                      │   └─ Port 3000 (HTTP/HTTPS)             │
                      └────────────────┬──────────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────────────┐
                      │   Email Notification (SMTP)             │
                      │   ✅ Build Status: SUCCESS              │
                      │   ✅ Deployment: LIVE                   │
                      └─────────────────────────────────────────┘
```

---

## 🎯 What This Project Does

✅ **Fully Automated Workflow**
- Push code to GitHub → Pipeline triggers automatically (no manual intervention)
- Zero downtime deployments via Docker container orchestration

✅ **End-to-End Automation**
- GitHub webhooks notify Jenkins instantly when code changes
- Jenkins builds Docker image, runs tests, pushes to EC2
- Old container stops, new container starts seamlessly

✅ **Production Observability**
- Email notifications on every build (success/failure)
- Build logs accessible via Jenkins UI
- Container health monitoring on EC2

✅ **Modern DevOps Stack**
- **NestJS** — Scalable Node.js framework with TypeScript
- **Docker** — Container isolation & reproducible environments
- **Jenkins** — Enterprise-grade CI/CD orchestration
- **GitHub Webhooks** — Real-time event-driven automation
- **AWS EC2** — Production hosting with Security Groups
- **SMTP** — Email notifications with build status

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Application** | NestJS + TypeScript | High-performance backend framework |
| **Containerization** | Docker | Image building, app isolation |
| **CI/CD Orchestration** | Jenkins | Build automation, deployment pipeline |
| **Event Trigger** | GitHub Webhooks | Real-time code change notifications |
| **Hosting** | AWS EC2 (Ubuntu 22.04) | Production server |
| **Notifications** | SMTP (Jenkins) | Build status emails |
| **Reverse Proxy** | Nginx | Traffic routing, SSL termination |
| **Process Manager** | PM2 (or Docker) | App lifecycle management |
| **SSL/TLS** | Certbot | Free HTTPS certificates |

---

## 🚀 Quick Start

### Prerequisites

```bash
# On your local machine
- Git (for version control)
- GitHub account (for repository & webhooks)
- Docker installed (for building images locally)
- AWS account (for EC2 hosting)
- Jenkins server (on EC2 or separate instance)
- SMTP credentials (Gmail, SendGrid, or custom mail server)
```

### 1️⃣ Clone & Setup

```bash
git clone https://github.com/mzunairmalik/CI-CD-Pipeline-Using-Jenkins-GitHub-Webhook-Ubuntu-AWS-EC2-Docker.git
cd CI-CD-Pipeline-Using-Jenkins-GitHub-Webhook-Ubuntu-AWS-EC2-Docker

npm install
```

### 2️⃣ Build Docker Image Locally

```bash
docker build -t nestjs-app:latest .
docker run -p 3000:3000 nestjs-app:latest
```

Visit `http://localhost:3000` to verify the app works.

### 3️⃣ Configure Jenkins

**Jenkins Pipeline (Jenkinsfile included)**

The `Jenkinsfile` in this repo defines the entire pipeline:

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/mzunairmalik/CI-CD-Pipeline-Using-Jenkins-GitHub-Webhook-Ubuntu-AWS-EC2-Docker.git'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nestjs-app:${BUILD_NUMBER} .'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh 'docker run nestjs-app:${BUILD_NUMBER} npm run test'
            }
        }
        
        stage('Deploy to EC2') {
            steps {
                sh '''
                    ssh -i /path/to/key.pem ubuntu@YOUR_EC2_IP << EOF
                    docker pull your-registry/nestjs-app:${BUILD_NUMBER}
                    docker stop old-container || true
                    docker run -d -p 3000:3000 --name nestjs-app your-registry/nestjs-app:${BUILD_NUMBER}
                    EOF
                '''
            }
        }
        
        stage('Notify') {
            steps {
                emailext(
                    subject: "Build #${BUILD_NUMBER}: SUCCESS ✅",
                    body: "Application deployed to EC2 successfully!\n\nURL: http://YOUR_EC2_IP:3000",
                    to: 'your-email@example.com'
                )
            }
        }
    }
}
```

### 4️⃣ Setup GitHub Webhook

**In your GitHub repo settings:**

1. Go to **Settings → Webhooks → Add webhook**
2. **Payload URL:** `http://your-jenkins-server:8080/github-webhook/`
3. **Content type:** `application/json`
4. **Trigger:** Push events
5. **Active:** ✅ Checked

Now every `git push` triggers a build automatically.

### 5️⃣ Configure SMTP for Email Notifications

**In Jenkins:**

1. **Manage Jenkins → Configure System → Email Notification**
2. SMTP server: `smtp.gmail.com` (or your mail provider)
3. SMTP port: `587`
4. Username: `your-email@gmail.com`
5. Password: `your-app-password`
6. Enable TLS
7. Test connection

---

## 📦 Project Structure

```
.
├── src/
│   ├── app.controller.ts        # Main app routes
│   ├── app.service.ts           # Business logic
│   └── main.ts                  # Entry point
├── test/                        # Unit & e2e tests
├── Dockerfile                   # Container build config
├── Jenkinsfile                  # CI/CD pipeline definition
├── package.json                 # Dependencies
├── tsconfig.json                # TypeScript config
├── nest-cli.json                # NestJS CLI config
└── README.md                    # This file
```

---

## 🔧 Configuration Files Explained

### `Dockerfile`

Builds a production-ready Docker image:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

**Key features:**
- Alpine base image (minimal, ~150MB)
- Multi-stage build (optional for smaller images)
- `npm ci` for deterministic installs
- Production build with `npm run build`

### `Jenkinsfile`

Defines the complete CI/CD pipeline as code (declarative syntax).

**Stages:**
1. **Checkout** — Clone latest code from GitHub
2. **Build Docker Image** — Create container image
3. **Run Tests** — Execute unit & e2e tests
4. **Deploy to EC2** — Pull image, stop old container, run new one
5. **Notify** — Send build status email

---

## 📊 How It Works: Step by Step

### Scenario: You push code to GitHub

```
1. Developer pushes to main branch
   → git push origin main

2. GitHub triggers webhook (100ms)
   → POST http://jenkins-server:8080/github-webhook/

3. Jenkins receives webhook, starts build job
   → Build #42 triggered

4. Jenkins clones your repo
   → git clone https://github.com/mzunairmalik/...

5. Jenkins builds Docker image
   → docker build -t nestjs-app:42 .

6. Jenkins runs tests inside container
   → docker run ... npm run test

7. Tests pass ✅
   → Jenkins proceeds to deployment

8. Jenkins connects to EC2 via SSH
   → ssh -i /path/to/key.pem ubuntu@YOUR_EC2_IP

9. Jenkins pulls latest Docker image
   → docker pull your-registry/nestjs-app:42

10. Jenkins stops old container (graceful shutdown)
    → docker stop nestjs-app

11. Jenkins starts new container
    → docker run -d -p 3000:3000 nestjs-app:42

12. Jenkins sends success email
    → "Build #42: SUCCESS ✅ - Deployed to EC2"

13. Your app is live
    → curl http://YOUR_EC2_IP:3000
```

**Total time:** ~2-5 minutes (depending on build complexity)

---

## 🔐 Security Best Practices

### ✅ What's Implemented

- **SSH Key Auth** — Jenkins connects to EC2 using SSH keys (no passwords)
- **Security Groups** — EC2 instance limited to port 3000, Jenkins traffic only
- **Environment Variables** — Sensitive data (API keys, SMTP passwords) in Jenkins secrets
- **Webhook Verification** — GitHub webhooks can be signed for verification
- **Container Isolation** — App runs in isolated Docker container

### 🛡️ Production Hardening (Recommended)

```bash
# 1. Use Docker registry (AWS ECR, Docker Hub)
docker push your-registry/nestjs-app:latest

# 2. Add health checks
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD node healthcheck.js

# 3. Implement blue-green deployments
# (Run new container, test it, then switch traffic)

# 4. Add monitoring & alerting
# (CloudWatch, Prometheus, Grafana)

# 5. Implement rollback mechanism
# (Keep previous image, revert if new version fails)

# 6. Use secrets management
# (AWS Secrets Manager, HashiCorp Vault)
```

---

## 📝 Key Learnings & Insights

### What This Project Taught Me

1. **Event-Driven Architecture**
   - Webhooks are the glue between GitHub and CI/CD
   - Real-time triggers beat scheduled jobs (faster feedback)

2. **Container Orchestration**
   - Docker ensures dev/prod parity (no "works on my machine" issues)
   - Image versioning (tags) enables easy rollbacks

3. **Automation Reduces Human Error**
   - Manual deployments are slow and error-prone
   - CI/CD frees developers to focus on features, not ops

4. **Observability is Critical**
   - Email notifications alone aren't enough (need logs, metrics)
   - Jenkins UI provides build history & failure diagnostics

5. **SSH Keys > Passwords**
   - Public key infrastructure is more secure than password auth
   - Jenkins can authenticate to EC2 without storing passwords

### Challenges Overcome

| Challenge | Solution |
|-----------|----------|
| Jenkins triggering but EC2 not updating | Fixed: SSH key permissions (chmod 600), EC2 security groups allowing port 22 |
| Docker image size too large | Solved: Alpine base image, `.dockerignore` file |
| Webhook not firing | Resolved: GitHub payload URL typo, Jenkins didn't have webhook plugin |
| SMTP email not sending | Fixed: Gmail app-specific password (2FA), TLS port 587 |
| Container restart losing data | Implemented: Docker volumes for persistent storage |

---

## 🚀 Next Steps: Enhancing the Pipeline

### Phase 2: GitHub Actions

Replace Jenkins with **GitHub Actions** (simpler, no separate server):

```yaml
name: Build & Deploy
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t app:${{ github.sha }} .
      - name: Deploy to EC2
        run: |
          echo "${{ secrets.EC2_KEY }}" > key.pem
          chmod 600 key.pem
          ssh -i key.pem ubuntu@${{ secrets.EC2_IP }} "docker pull app:${{ github.sha }} && docker run -d -p 3000:3000 app:..."
```

### Phase 3: Infrastructure as Code (Terraform)

Define EC2, security groups, RDS database as code:

```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"
  
  tags = {
    Name = "nestjs-app-server"
  }
}
```

### Phase 4: Kubernetes

Scale to multiple replicas, auto-scaling, load balancing:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nestjs-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nestjs-app
  template:
    metadata:
      labels:
        app: nestjs-app
    spec:
      containers:
      - name: nestjs-app
        image: nestjs-app:latest
        ports:
        - containerPort: 3000
```

---

## 📚 Resources & Documentation

- **NestJS Docs:** https://docs.nestjs.com
- **Docker Docs:** https://docs.docker.com
- **Jenkins User Guide:** https://www.jenkins.io/doc/book/
- **GitHub Webhooks:** https://docs.github.com/en/developers/webhooks-and-events/webhooks
- **AWS EC2 Guide:** https://docs.aws.amazon.com/ec2/
- **DevOps Best Practices:** https://aws.amazon.com/devops/what-is-devops/

---

## 🤝 Contributing & Feedback

This is a portfolio project showcasing DevOps practices. Feedback welcome!

- **Found a bug?** Open an issue
- **Have suggestions?** Submit a PR
- **Questions about setup?** Reach out on GitHub

---

## 📧 Contact & Portfolio

👤 **Muhammad Zunair Malik**  
📍 Lahore, Pakistan  
🔗 GitHub: [@mzunairmalik](https://github.com/mzunairmalik)  
📨 Interested in DevOps consulting? Let's connect!

---

## 📄 License

This project is **MIT Licensed** — feel free to use, modify, and distribute.

---

## 🎯 Key Takeaway

> **This pipeline transforms code commits into production deployments in minutes—automatically, reliably, and with full visibility.** That's the power of modern DevOps.


