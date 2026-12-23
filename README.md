<div align="center">

<img width="100%" alt="Harshal Gharat | DevOps and AWS Cloud" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=175&section=header&text=Harshal%20Gharat&fontSize=44&fontColor=ffffff&fontAlignY=34&desc=DevOps%20%7C%20AWS%20Cloud&descAlignY=57&descSize=19"/>

<img alt="AWS infrastructure, Jenkins pipelines and Kubernetes deployments" src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1800&color=369AB4&center=true&vCenter=true&width=550&lines=Automating+AWS+infrastructure+with+Terraform;Building+CI%2FCD+pipelines+with+Jenkins;Deploying+applications+to+Amazon+EKS"/>

![Open to work](https://img.shields.io/badge/Open_to_work-DevOps_%7C_Cloud_%7C_SRE-167960?style=flat-square)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/harshaldgharat/)
[![Email](https://img.shields.io/badge/Email-B53A32?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harshalgharat154@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-166B64?style=for-the-badge&logo=googlechrome&logoColor=white)](http://portfolio.harshalgharat.site)

</div>

## 👋 Hi, I'm Harshal

I'm an **AWS Certified Cloud Practitioner** and Computer Engineering graduate with hands-on experience in cloud infrastructure, CI/CD automation and Kubernetes deployments.

I enjoy automating repetitive tasks, building reliable infrastructure and troubleshooting issues from the first Jenkins build to the Kubernetes rollout.

- ☁️ **Focused on** AWS, DevOps, Infrastructure as Code and DevSecOps
- 🎯 **Open to** entry-level DevOps, Cloud Engineer and SRE roles

[Projects](#projects) · [Technical skills](#skills) · [Troubleshooting](#debugging)

<a name="projects"></a>

## 🚀 Featured projects

### [🍔 Food Delivery · DevSecOps pipeline on AWS EKS](https://github.com/harshal019/food-delivery-devops-microservices)

I automated infrastructure provisioning, security checks and Kubernetes deployments for a food ordering app, then set up real-time monitoring on Amazon EKS.

![Terraform](https://img.shields.io/badge/Terraform-7044C4?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-B51F29?style=flat-square&logo=ansible&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-AC3031?style=flat-square&logo=jenkins&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1478BA?style=flat-square&logo=docker&logoColor=white) ![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-994B00?style=flat-square) ![SonarQube](https://img.shields.io/badge/SonarQube-246D92?style=flat-square&logo=sonarqube&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-302665?style=flat-square&logo=trivy&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-B24220?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-AE4900?style=flat-square&logo=grafana&logoColor=white)

- 🏗️ **Infrastructure** — Provisioned the VPC and EKS cluster with Terraform and configured build tools with Ansible.
- 🔐 **CI and security** — Integrated SonarQube, OWASP Dependency-Check and Trivy into a **6-stage Jenkins CI pipeline**.
- 🚀 **Delivery and scaling** — Automated rolling deployments and rollout checks. Configured the HPA for **2–5 replicas** at a **70% CPU target**.
- 📊 **Monitoring** — Collected cluster metrics with Prometheus and tracked CPU usage and pod health in Grafana.

<details>
<summary><strong>📐 View the CI/CD pipeline</strong></summary>

```mermaid
flowchart TD
    A["GitHub push"] --> B["Jenkins CI · Checkout"]
    B --> C["SonarQube code analysis"]
    C --> D["OWASP and Trivy scans"]
    D --> E["Build Docker image"]
    E --> F["Scan image with Trivy"]
    F --> G["Push image to Docker Hub"]
    G -->|Published image| H["Jenkins CD · Deploy to EKS"]
    H --> I["Verify rollout"]
    I --> J["Email deployment status"]
    H --> L["EKS workloads"]
    L -.->|Metrics| K["Prometheus and Grafana"]
    style G fill:#175D78,color:#fff
    style H fill:#126554,color:#fff
```

</details>

[![View repository](https://img.shields.io/badge/View_repository-203A43?style=for-the-badge&logo=github&logoColor=white)](https://github.com/harshal019/food-delivery-devops-microservices)

---

### [🏗️ Highly Available AWS Three-Tier Architecture using Terraform](https://github.com/harshal019/AWS-3-Tier-Architecture)

I provisioned a three-tier application across two Availability Zones using modular Terraform configurations. Only the web tier accepts public requests.

![Terraform](https://img.shields.io/badge/Terraform-7044C4?style=flat-square&logo=terraform&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-253C50?style=flat-square) ![VPC](https://img.shields.io/badge/VPC-604294?style=flat-square) ![EC2](https://img.shields.io/badge/EC2-A65000?style=flat-square) ![ALB](https://img.shields.io/badge/ALB-285C81?style=flat-square) ![Auto Scaling](https://img.shields.io/badge/Auto_Scaling-A65000?style=flat-square) ![RDS MySQL](https://img.shields.io/badge/RDS_MySQL-275B96?style=flat-square&logo=mysql&logoColor=white) ![CloudWatch](https://img.shields.io/badge/CloudWatch-87326E?style=flat-square)

- 🏗️ **Infrastructure as Code** — Organized provisioning into **seven Terraform modules** for networking, security, load balancing, compute, RDS, S3 and IAM.
- 🌐 **Networking** — Routed requests through an external load balancer to Nginx and forwarded API traffic through an internal load balancer to private application servers.
- ⚙️ **Availability** — Configured EC2 Auto Scaling across both zones and RDS MySQL Multi-AZ for database failover.
- 🔔 **Monitoring** — Connected CloudWatch alarms to SNS for infrastructure alerts.

<details>
<summary><strong>📐 View the three-tier request path</strong></summary>

```mermaid
flowchart TD
    DNS["Route 53"] -.->|DNS lookup result| U["Browser"]
    U --> E["External ALB"]
    E --> W1["Web · Nginx · AZ 1"]
    E --> W2["Web · Nginx · AZ 2"]
    W1 --> I["Internal ALB"]
    W2 --> I
    I --> A1["Application · EC2 · AZ 1"]
    I --> A2["Application · EC2 · AZ 2"]
    A1 --> P["RDS MySQL primary"]
    A2 --> P
    P -.->|Synchronous replication| S["Standby in second AZ"]
    style E fill:#175D78,color:#fff
    style I fill:#126554,color:#fff
    style P fill:#594990,color:#fff
```

</details>

[![View repository](https://img.shields.io/badge/View_repository-203A43?style=for-the-badge&logo=github&logoColor=white)](https://github.com/harshal019/AWS-3-Tier-Architecture)


---

### [🌍 Wanderlust · GitOps on Amazon EKS](https://github.com/harshal019/wanderlust-devsecops)

I built a GitOps workflow for a MERN travel blog on Amazon EKS. Jenkins publishes each release, and Argo CD keeps the cluster in sync with Git.

![Jenkins](https://img.shields.io/badge/Jenkins-AC3031?style=flat-square&logo=jenkins&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1478BA?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-305BC6?style=flat-square&logo=kubernetes&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-B33F21?style=flat-square&logo=argo&logoColor=white) ![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-994B00?style=flat-square) ![Helm](https://img.shields.io/badge/Helm-25276A?style=flat-square&logo=helm&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-B24220?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-AE4900?style=flat-square&logo=grafana&logoColor=white)

- 📦 **Continuous integration** — Configured Jenkins to scan code, build versioned images and publish them to Docker Hub.
- 🔄 **GitOps delivery** — Automated image tag updates in Git so Argo CD could sync the manifests and trigger rolling updates.
- 🔒 **HTTPS** — Pointed Route 53 at the application load balancer and configured TLS through Kubernetes Ingress with an ACM certificate.
- 📊 **Monitoring** — Deployed Prometheus and Grafana with Helm to track cluster health and resource usage.

<details>
<summary><strong>📐 View the GitOps workflow</strong></summary>

```mermaid
flowchart TD
    A["Application commit"] --> B["Jenkins · Build and scan"]
    B --> C["Publish image to Docker Hub"]
    B -->|After successful push| D["Jenkins · Commit new image tag"]
    D --> E["GitOps repository"]
    E -->|Desired state| F["Argo CD"]
    F -->|Sync manifests| G["EKS rolling update"]
    C -.->|Image pulled by nodes| G
    style E fill:#594990,color:#fff
    style G fill:#126554,color:#fff
```

</details>

[![View repository](https://img.shields.io/badge/View_repository-203A43?style=for-the-badge&logo=github&logoColor=white)](https://github.com/harshal019/wanderlust-devsecops)

---

<a name="skills"></a>

## 🛠️ Technical skills

**☁️ Cloud and infrastructure**

![AWS](https://img.shields.io/badge/AWS-253C50?style=flat-square) ![EC2](https://img.shields.io/badge/EC2-A65000?style=flat-square) ![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-994B00?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7044C4?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-B51F29?style=flat-square&logo=ansible&logoColor=white)

**📦 Containers and delivery**

![Docker](https://img.shields.io/badge/Docker-1478BA?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-305BC6?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-25276A?style=flat-square&logo=helm&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-AC3031?style=flat-square&logo=jenkins&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-B33F21?style=flat-square&logo=argo&logoColor=white)

**🔐 Security and monitoring**

![SonarQube](https://img.shields.io/badge/SonarQube-246D92?style=flat-square&logo=sonarqube&logoColor=white) ![OWASP](https://img.shields.io/badge/OWASP-263140?style=flat-square&logo=owasp&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-302665?style=flat-square&logo=trivy&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-B24220?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-AE4900?style=flat-square&logo=grafana&logoColor=white) ![CloudWatch](https://img.shields.io/badge/CloudWatch-87326E?style=flat-square)

**💻 Systems and scripting**

![Linux](https://img.shields.io/badge/Linux-343B42?style=flat-square&logo=linux&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-245843?style=flat-square&logo=gnubash&logoColor=white) ![Python](https://img.shields.io/badge/Python-356488?style=flat-square&logo=python&logoColor=white) ![Git](https://img.shields.io/badge/Git-BB391D?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-087842?style=flat-square&logo=nginx&logoColor=white)

<a name="debugging"></a>

## 🔍 Troubleshooting

Each case includes the change I made and the expected result of a follow-up check.

<details>
<summary><strong>EKS nodes failed to join the cluster</strong></summary>

**Cause and fix** — The public subnets for this node group had automatic public IPv4 assignment disabled. I enabled it for the subnets used by these nodes.

**Check** — Run `kubectl get nodes -o wide`. Confirm the new nodes appear with status `Ready`, then compare their private IPs with the node group instances.

</details>

<details>
<summary><strong>Private EC2 instances could not download updates</strong></summary>

**Cause and fix** — The private subnet's default route did not point to the NAT gateway. I corrected the route for `0.0.0.0/0`.

**Check** — On the affected Ubuntu instance, run `sudo apt-get update`. Look for successful repository responses and check for any remaining timeout or fetch warnings.

</details>

<details>
<summary><strong>Jenkins could not access the Docker socket</strong></summary>

**Cause and fix** — The build account on the Jenkins agent lacked access to the Docker daemon. I corrected permissions for that account.

**Check** — Run `whoami` and `docker version` in a job on the same agent. Confirm the expected build account runs the job and Docker returns both client and server versions.

</details>

<details>
<summary><strong>kubectl could not list pods on EKS</strong></summary>

**Cause and fix** — I compared the AWS session identity with the IAM principal granted cluster access and corrected the mapping.

**Check** — Confirm the intended role with `aws sts get-caller-identity`. Then run `kubectl auth can-i list pods -n zomato`. Expect `yes` and confirm `kubectl get pods -n zomato` succeeds without a permission error.

</details>

## 🏅 Certifications

[![AWS Certified Cloud Practitioner](https://img.shields.io/badge/AWS_Certified-Cloud_Practitioner-FF9900?style=for-the-badge&labelColor=232F3E)](https://www.credly.com/badges/64e2019b-b267-49b1-a333-49601d52771a/public_url)

**Amazon Web Services** · 25 January 2025 – 25 January 2028  
[Verify credential on Credly ↗](https://www.credly.com/badges/64e2019b-b267-49b1-a333-49601d52771a/public_url)

<div align="center">

### 🤝 Let's connect

[LinkedIn](https://www.linkedin.com/in/harshaldgharat/) · [Email me](mailto:harshalgharat154@gmail.com)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=80&section=footer"/>

</div>
