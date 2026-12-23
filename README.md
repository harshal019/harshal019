<div align="center">

<img width="100%" alt="Harshal Gharat | DevOps and AWS Cloud" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=175&section=header&text=Harshal%20Gharat&fontSize=44&fontColor=ffffff&fontAlignY=34&desc=DevOps%20%7C%20AWS%20Cloud&descAlignY=57&descSize=19"/>

**Open to entry-level DevOps, Cloud Engineering and SRE roles** · Mumbai, India

[LinkedIn](https://www.linkedin.com/in/harshaldgharat/) · [Portfolio](http://portfolio.harshalgharat.site) · [Email](mailto:haarshalgharat@gmail.com)

</div>

## 👋 About me

I'm Harshal, a Computer Engineering graduate and AWS Certified Cloud Practitioner with project-based DevOps internship experience. I build CI/CD pipelines and automate AWS infrastructure. I especially enjoy tracing deployment failures across Jenkins, Kubernetes and AWS networking.

## 🚀 Featured projects

### [Food Delivery · DevSecOps on Amazon EKS](https://github.com/harshal019/food-delivery-devops-microservices)

- Provisioned AWS infrastructure with Terraform and configured Jenkins, Docker and deployment tools with Ansible.
- Built a **6-stage Jenkins CI pipeline** with SonarQube, OWASP Dependency-Check and Trivy. A separate delivery pipeline deploys to EKS, verifies the rollout and sends an email notification.
- Configured Kubernetes to scale between **2 and 5 replicas** at a **70% CPU utilization target**. Monitored pod health and resource usage with Prometheus and Grafana.

### [Highly Available AWS Three-Tier Architecture using Terraform](https://github.com/harshal019/AWS-3-Tier-Architecture)

- Split the web, application and database tiers across **2 Availability Zones**. Routed requests through an external load balancer to Nginx and an internal load balancer to private application servers.
- Used EC2 Auto Scaling for application capacity and Amazon RDS MySQL Multi-AZ for database failover.

### [Wanderlust · GitOps delivery on Amazon EKS](https://github.com/harshal019/wanderlust-devsecops)

- Configured Jenkins to build and publish versioned Docker images for a MERN travel blog, then update the image tag in Git.
- Used Argo CD to sync the Kubernetes manifests from Git to EKS, making each deployment traceable to a commit.

## 🛠️ Technical skills

| Area | Tools and services |
| --- | --- |
| AWS | EC2, VPC, IAM, EKS, RDS, S3, Route 53, CloudWatch |
| Infrastructure automation | Terraform, Ansible |
| Containers and delivery | Docker, Kubernetes, Helm, Jenkins, Argo CD |
| Security and monitoring | SonarQube, OWASP Dependency-Check, Trivy, Prometheus, Grafana |
| Systems and scripting | Linux, Bash, Python, Git, Nginx |

## 🔍 Problems I've debugged

- **EKS nodes failed to join the cluster.** I checked the node group's subnet settings and enabled automatic public IPv4 assignment for the public subnets used in that setup.
- **Private EC2 instances couldn't download updates.** I traced the outbound route and corrected the private subnet's default route to the NAT gateway.

## 🎓 Certification and training

- **AWS Certified Cloud Practitioner** · Amazon Web Services · Valid through January 2028
- **DevOps Engineer Program** · StarAgile · 2026
- **B.E. in Computer Engineering** · MMCOE, Pune · 2025

Currently learning how to build reusable Terraform modules and automate infrastructure checks with GitHub Actions.
