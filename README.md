<h1 align="center">Burhan Bashir Hakim</h1>

<p align="center">
  <b>Cloud & DevOps Engineer</b><br/>
  <i>I build infrastructure, load it, break it, and fix it.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/burhan-bashir-hakim-48a8a3225">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:burhanbash8@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

## About Me

I'm an electrical engineer who moved into cloud and DevOps after 3.5 years in construction, compliance, and banking. Those jobs taught me to follow process, document clearly, and stay calm when something fails, which turns out to be a big part of running reliable systems.

Since February 2026 I've been training through the **Advanced Certification in Cloud Computing & DevOps** at iHUB DivyaSampark, IIT Roorkee. I learn by building: every project below was deployed, tested under realistic conditions, and debugged when it broke.

📍 Srinagar, India
🎯 Open to: DevOps Engineer • Cloud Engineer • Infrastructure & Cloud Operations • AWS Support (India and remote)

---

## Projects

| Project | What it does | Stack |
|---|---|---|
| [**Kubernetes Deployment Pipeline**](https://github.com/Burhan-Hakim/analytics-k8s-deployment) ([live demo](https://burhan-hakim.github.io/analytics-k8s-deployment/demo/)) | A 3-node Kubernetes cluster on AWS built with Terraform and Ansible, with one Jenkins pipeline for builds and another for scheduled releases. | Terraform, Ansible, Jenkins, Docker, Kubernetes |
| [**Multi-Stage CI/CD Pipeline**](https://github.com/Burhan-Hakim/devops-cicd-pipeline) | A Jenkins master with test and production agents. A GitHub webhook builds, tests, and deploys a Docker image, and only `master` reaches production. | Ansible, Jenkins, Docker, AWS EC2 |
| [**Highly Available Multi-Tier App**](https://github.com/Burhan-Hakim/retailcorp-aws-multi-tier-deployment) | A PHP app on EC2 behind a load balancer with an RDS MySQL database. Scaling from 2 to 4 instances and back was tested under real CPU load. | EC2, RDS, ALB, Auto Scaling, CloudWatch |
| [**Private SNS with CloudFormation**](https://github.com/Burhan-Hakim/hospital-secure-reports-aws) | The whole network, IAM role, and SNS endpoint in one template, so traffic stays private. CloudWatch metrics confirmed it. | CloudFormation, VPC Endpoints, IAM, SNS |
| [**Multi-VPC Network**](https://github.com/Burhan-Hakim/aws-multi-vpc-architecture) | A four-tier production network and a separate dev network joined by VPC peering, with layered Security Group and NACL rules. | VPC, NAT, Peering, NACLs |
| [**S3 Static Website**](https://github.com/Burhan-Hakim/aws-s3-static-website) | A static site hosted on S3 with a bucket policy. | S3 |

### Things I debugged along the way

- A Kubernetes control plane that kept crashing after `kubeadm init`. The cause was a cgroup driver mismatch between containerd and kubelet. I fixed it in Ansible and added a check that fails early if it comes back.
- An Auto Scaling Group that terminated new instances before they finished starting. I traced it to health check settings and tuned the grace period and thresholds.
- A Jenkins pipeline that failed on its first run because of a Docker Hub credential mistake.

> The company names in the project READMEs are fictional training scenarios from the IIT Roorkee program. The infrastructure, code, and testing are my own work.

---

## Tech Stack

**Cloud**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)

**DevOps and Infrastructure as Code**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)

**Systems and Version Control**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**Scripting**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

---

## Certifications and Training

| Credential | Issuer | Status |
|---|---|---|
| Advanced Certification in Cloud Computing & DevOps | iHUB DivyaSampark, IIT Roorkee | In progress (Feb 2026 to present) |
| AWS Solutions Architect and AWS Courses | Intellipaat (IIT Roorkee program) | Completed, Jul 2026 |
| DevOps Course | Intellipaat (IIT Roorkee program) | Completed, Sep 2026 |
| Azure Administrator Course (AZ-104) | Intellipaat (IIT Roorkee program) | Completed, Oct 2026 |
| Python Certification Course | Intellipaat (IIT Roorkee program) | Completed, Oct 2026 |
| LFS101: Introduction to Linux | The Linux Foundation | Completed, May 2026 |

---

<p align="center">
  Let's connect on <a href="https://www.linkedin.com/in/burhan-bashir-hakim-48a8a3225">LinkedIn</a> or write to <a href="mailto:burhanbash8@gmail.com">burhanbash8@gmail.com</a>
</p>
