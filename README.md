# 🎟️ Event Management System — Kubernetes & Ansible Deployment

## 🧠 Project Overview
This project is a **cloud-native Event Management System** designed to help organizers and administrators efficiently manage **event scheduling, participants, and ticket sales**.  
It demonstrates **containerization**, **automation**, and **orchestration** using **Docker**, **Ansible**, and **Kubernetes**.

---

## 🚀 Objectives
- Containerize frontend and backend applications using Docker.  
- Automate deployment using Ansible playbooks.  
- Orchestrate and scale services with Kubernetes.  
- Achieve high availability and zero-downtime deployment.

---

## 🧩 Technology Stack
| Layer | Technology |
|-------|-------------|
| Frontend | React.js |
| Backend | Node.js / Express |
| Database | MongoDB |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Automation | Ansible |
| Version Control | Git & GitHub |

---

## 📂 Repositories
- **Application Source Code:** [https://tinyurl.com/39a6vbp4](https://tinyurl.com/39a6vbp4)  
- **Dockerfiles & Ansible Templates:** [https://tinyurl.com/5us7tyyx](https://tinyurl.com/5us7tyyx)

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repositories
```bash
git clone https://tinyurl.com/39a6vbp4 event-management-app
git clone https://tinyurl.com/5us7tyyx ansible-playbooks
2️⃣ Build Docker Images
bash
Copy code
cd event-management-app/frontend
docker build -t event-frontend:latest .

cd ../backend
docker build -t event-backend:latest .
Push to Docker Hub:

bash
Copy code
docker push <your_dockerhub_username>/event-frontend:latest
docker push <your_dockerhub_username>/event-backend:latest
3️⃣ Configure Ansible Inventory
ini
Copy code
[kube_master]
master ansible_host=<master-ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
4️⃣ Deploy Using Ansible
bash
Copy code
ansible-playbook -i inventory site.yaml
5️⃣ Verify Kubernetes Deployment
bash
Copy code
kubectl get pods
kubectl get svc
kubectl get deployments
✅ Result
The Event Management full-stack application was successfully deployed on Kubernetes using Ansible automation, achieving:

Automated provisioning

Scalable microservices

High availability

Simplified updates

🧠 Analysis
Feature	Benefit
Automation	Simplifies deployment with Ansible
Scalability	Kubernetes scales pods automatically
Portability	Docker ensures consistency
High Availability	Replicas prevent downtime
Maintainability	Playbooks make redeployment easy

📚 References
Kubernetes Documentation

Ansible Documentation

Docker Official Docs

Source Code

Playbook Templates

👨‍💻 Author
Name: Abdul Razak
Project Title: Cloud-Native Deployment of Event Management System
Organization: HCL Technologies
Domain: Cloud Native Application Deployment using Kubernetes & Ansible
