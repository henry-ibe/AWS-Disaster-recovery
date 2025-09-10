This project demonstrates how to design, automate, and test disaster recovery (DR) on AWS using Kubernetes (EKS), Route 53 failover, and GitHub Actions.  
The goal is to prove resilience by showing that workloads can seamlessly fail over from one AWS region to another during outages.

📄 Full detailed walkthrough is available in [AWS-Disaster-Recovery.pdf](AWS-Disaster-Recovery.pdf).

---

##  Objectives
- Deploy primary & DR EKS clusters (us-east-1 + us-west-2)
- Run a simple Flask app with `/` and `/health` endpoints
- Configure Route 53 failover DNS with health checks
- Automate deployments and DR drills using GitHub Actions (OIDC auth)
- Validate that traffic automatically switches to DR during outages

---

##  Architecture Overview
1. EKS Clusters  
   - Primary cluster in **us-east-1**  
   - Secondary cluster in **us-west-2**

2. Application
   - Flask app containerized & deployed on both clusters  
   - Exposed via Kubernetes LoadBalancer Services  

3. DNS & Failover  
   - Route 53 hosted zone with health-checked failover records  
   - `app.<domain>` always resolves to the healthy region  

4. CI/CD (GitHub Actions)
   - Build & push container images to GHCR  
   - Deploy to both clusters  
   - Manage Route 53 failover records  
   - Run DR drill workflow (scale primary to 0, confirm DR serves, scale back)

---

##  Tech Stack
- AWS Services: EKS, EC2, Route 53, IAM (OIDC), CloudWatch
- CI/CD: GitHub Actions with OIDC authentication
- Kubernetes: kubectl, eksctl, Helm, Kustomize
- App: Python Flask + Gunicorn
- Container Registry: GitHub Container Registry (GHCR)

##  Key Takeaways
- Resilience is measurable → DR drills validated DNS flipped to DR within TTL  
- Security improved → OIDC for GitHub → AWS auth (no long-lived keys)  
- Ops simplified → Automated deployments, failover, and drills  
- Scalable design → Works for both demo apps and production workloads  
