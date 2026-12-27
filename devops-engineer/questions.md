# DevOps Engineer — Common Interview Questions

The questions interviewers ask most often in DevOps / SRE / Platform Engineer interviews, grouped by topic.
Practice answering each one **out loud in English** in 1–2 minutes.

---

## 1. Introduction & Behavioral

1. Tell me about yourself.
2. What does DevOps mean to you? Is it a role or a culture?
3. Walk me through the infrastructure of your current / latest project.
4. Tell me about the worst production incident you've handled. What was the root cause?
5. Tell me about a time you automated something that saved the team a lot of time.
6. How do you handle a developer who wants to skip the deployment process "just this once"?
7. How do you prioritize when several things are on fire at the same time?
8. What is a blameless postmortem? Have you written one?
9. Why do you want to join us?
10. Do you have any questions for us?

## 2. Linux & Scripting

1. What happens when a Linux machine boots?
2. How do you check CPU, memory, and disk usage on a server?
3. A server is slow. Walk me through how you troubleshoot it. (`top`, `htop`, `vmstat`, `iostat`, `df`, `free`…)
4. The disk is 100% full but `du` doesn't show big files. Why? (deleted files still held open)
5. What's the difference between a process and a thread? What is a zombie process?
6. Explain Linux file permissions (`chmod 755`, owner/group/others). What are SUID and sticky bit?
7. What's the difference between a hard link and a soft link?
8. What is an inode?
9. How do you find which process is listening on a port?
10. What's the difference between `kill`, `kill -9`, and `kill -15`?
11. How does `systemd` work? How do you create a service?
12. How do you schedule a job? (cron)
13. Write a Bash script to find the 10 biggest files in a directory / to parse a log and count errors.
14. What's the difference between `grep`, `sed`, and `awk`?

## 3. Networking

1. Explain the OSI model and the TCP/IP model.
2. TCP vs UDP — differences and use cases.
3. Explain the TCP three-way handshake.
4. How does DNS resolution work? What are A, AAAA, CNAME, MX, TXT records?
5. What happens when you type a URL into the browser and press Enter?
6. What is a subnet? What does `/24` mean in CIDR?
7. What's the difference between a public IP and a private IP? What is NAT?
8. Layer 4 vs Layer 7 load balancer?
9. What is a reverse proxy? Forward proxy vs reverse proxy?
10. How does HTTPS / TLS work? How do you manage certificates?
11. You can't connect to a service. How do you debug it? (`ping`, `telnet`/`nc`, `curl`, `dig`, `traceroute`, `ss`/`netstat`)

## 4. Git & CI/CD

1. What is CI/CD? What's the difference between Continuous Delivery and Continuous Deployment?
2. Describe a CI/CD pipeline you have built. What were the stages?
3. Git merge vs rebase — when do you use each?
4. Explain a branching strategy you've used (Git Flow, trunk-based development…).
5. How do you handle secrets in a CI/CD pipeline?
6. What deployment strategies do you know? (rolling, blue-green, canary, recreate)
7. How do you roll back a bad deployment?
8. How do you make a pipeline faster? (caching, parallel jobs, smaller images…)
9. Jenkins vs GitLab CI vs GitHub Actions — what have you used and what are the trade-offs?
10. What is GitOps? (Argo CD, Flux)

## 5. Docker & Containers

1. What's the difference between a container and a virtual machine?
2. What's the difference between an image and a container?
3. Explain Docker image layers. How do you reduce image size?
4. What is a multi-stage build?
5. `CMD` vs `ENTRYPOINT`? `COPY` vs `ADD`?
6. How do containers communicate with each other? Explain Docker network types.
7. How do you persist data in Docker? (volumes vs bind mounts)
8. How do you debug a container that keeps crashing?
9. What are namespaces and cgroups?
10. How do you secure a Docker image? (non-root user, minimal base image, image scanning)

## 6. Kubernetes

1. Explain the Kubernetes architecture (control plane: API server, etcd, scheduler, controller manager; nodes: kubelet, kube-proxy).
2. What is a Pod? Why not run containers directly?
3. Deployment vs StatefulSet vs DaemonSet vs Job?
4. Explain Service types: ClusterIP, NodePort, LoadBalancer. What is an Ingress?
5. ConfigMap vs Secret?
6. What are liveness, readiness, and startup probes?
7. What are resource requests and limits? What happens when a Pod exceeds its memory limit?
8. How does the Horizontal Pod Autoscaler work?
9. A Pod is in `CrashLoopBackOff` / `Pending` / `ImagePullBackOff`. How do you troubleshoot it?
10. How does a rolling update work in Kubernetes? How do you roll back?
11. What are PersistentVolume, PersistentVolumeClaim, and StorageClass?
12. What are namespaces, RBAC, and NetworkPolicies used for?
13. What is Helm? Why use it?
14. Taints/tolerations vs node affinity?

## 7. Cloud (AWS / GCP / Azure)

1. What cloud services have you used day to day?
2. Explain regions and availability zones. How do you design for high availability?
3. Explain a VPC: public vs private subnets, route tables, Internet Gateway, NAT Gateway.
4. Security Group vs Network ACL?
5. What's the difference between IAM users, roles, and policies? What is least privilege?
6. EC2 vs ECS vs EKS vs Lambda — when would you use each?
7. S3 storage classes? How do you secure an S3 bucket?
8. How does auto scaling work?
9. How do you reduce cloud costs?
10. How do you design a disaster recovery plan? What are RTO and RPO?

## 8. Infrastructure as Code & Configuration Management

1. What is Infrastructure as Code? Why is it important?
2. Terraform vs CloudFormation vs Pulumi?
3. What is the Terraform state file? Where do you store it, and why do you need state locking?
4. Explain `terraform plan` vs `terraform apply`. What is drift?
5. How do you structure Terraform code for multiple environments (dev / staging / prod)?
6. What are Terraform modules?
7. Ansible vs Terraform — what's the difference?
8. What does "idempotent" mean in configuration management?
9. Mutable vs immutable infrastructure?

## 9. Monitoring, Logging & Reliability (SRE)

1. Monitoring vs observability? What are the three pillars? (metrics, logs, traces)
2. What tools have you used? (Prometheus, Grafana, ELK/EFK, Loki, Datadog, CloudWatch…)
3. How does Prometheus collect metrics? (pull model, exporters)
4. What are the Golden Signals? (latency, traffic, errors, saturation)
5. What are SLI, SLO, SLA, and error budget?
6. How do you design good alerts? How do you avoid alert fatigue?
7. Walk me through how you handle an incident from alert to postmortem.
8. How do you centralize logs from many services?
9. What is distributed tracing?

## 10. Security & Scenarios

1. How do you manage secrets? (Vault, AWS Secrets Manager, Sealed Secrets…)
2. What is DevSecOps? What security checks do you add to a pipeline? (SAST, dependency scan, image scan)
3. How do you harden a Linux server?
4. Scenario: the website is down. What do you check first?
5. Scenario: a deployment went out and the error rate jumped. What do you do?
6. Scenario: the database CPU is at 100%. How do you investigate?
7. Scenario: someone pushed an AWS access key to a public GitHub repo. What do you do?
8. Design a CI/CD pipeline and infrastructure for a new web application from scratch.
