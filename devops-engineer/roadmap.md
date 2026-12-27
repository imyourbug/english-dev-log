# Interview Roadmap — DevOps Engineer

Nguồn câu hỏi: [`questions.md`](questions.md) — mỗi ngày ~10 câu, 13 ngày (11 ngày học + 2 ngày mock interview).

## Mục tiêu hằng ngày (30–40 phút)
- [ ] Đọc 10 câu hỏi của ngày, ghi ý chính bằng tiếng Anh dạng gạch đầu dòng — không viết cả bài (10 phút)
- [ ] Trả lời to từng câu trong 1–2 phút, ghi âm lại, nghe lại 2–3 câu (15 phút)
- [ ] Voice với AI: nhờ AI đóng vai interviewer, hỏi 2–3 câu khó nhất + câu hỏi follow-up (10–15 phút)
- [ ] Ghi câu trả lời tốt nhất + từ mới vào `daily-logs/YYYY-MM-DD.md` & `vocabulary.md`, `git commit` (3 phút)

> Mẹo: trả lời theo khung **Definition → How it works → Example from my project → Trade-off**.
> Câu troubleshooting/scenario: **Check impact → Gather data (logs, metrics) → Narrow down → Fix / rollback → Prevent**.
> Câu behavioral dùng **STAR**: Situation → Task → Action → Result.

---

## Tiến độ

### Tuần 1

- [ ] **Ngày 1 — Introduction & Behavioral**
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

- [ ] **Ngày 2 — Linux (1)**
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

- [ ] **Ngày 3 — Linux (2) & Networking (1)**
  1. How does `systemd` work? How do you create a service?
  2. How do you schedule a job? (cron)
  3. Write a Bash script to find the 10 biggest files in a directory / to parse a log and count errors.
  4. What's the difference between `grep`, `sed`, and `awk`?
  5. Explain the OSI model and the TCP/IP model.
  6. TCP vs UDP — differences and use cases.
  7. Explain the TCP three-way handshake.
  8. How does DNS resolution work? What are A, AAAA, CNAME, MX, TXT records?
  9. What happens when you type a URL into the browser and press Enter?
  10. What is a subnet? What does `/24` mean in CIDR?

- [ ] **Ngày 4 — Networking (2) & CI/CD (1)**
  1. What's the difference between a public IP and a private IP? What is NAT?
  2. Layer 4 vs Layer 7 load balancer?
  3. What is a reverse proxy? Forward proxy vs reverse proxy?
  4. How does HTTPS / TLS work? How do you manage certificates?
  5. You can't connect to a service. How do you debug it? (`ping`, `nc`, `curl`, `dig`, `traceroute`, `ss`)
  6. What is CI/CD? What's the difference between Continuous Delivery and Continuous Deployment?
  7. Describe a CI/CD pipeline you have built. What were the stages?
  8. Git merge vs rebase — when do you use each?
  9. Explain a branching strategy you've used (Git Flow, trunk-based development…).
  10. How do you handle secrets in a CI/CD pipeline?

- [ ] **Ngày 5 — CI/CD (2) & Docker (1)**
  1. What deployment strategies do you know? (rolling, blue-green, canary, recreate)
  2. How do you roll back a bad deployment?
  3. How do you make a pipeline faster? (caching, parallel jobs, smaller images…)
  4. Jenkins vs GitLab CI vs GitHub Actions — what have you used and what are the trade-offs?
  5. What is GitOps? (Argo CD, Flux)
  6. What's the difference between a container and a virtual machine?
  7. What's the difference between an image and a container?
  8. Explain Docker image layers. How do you reduce image size?
  9. What is a multi-stage build?
  10. `CMD` vs `ENTRYPOINT`? `COPY` vs `ADD`?

### Tuần 2

- [ ] **Ngày 6 — Docker (2) & Kubernetes (1)**
  1. How do containers communicate with each other? Explain Docker network types.
  2. How do you persist data in Docker? (volumes vs bind mounts)
  3. How do you debug a container that keeps crashing?
  4. What are namespaces and cgroups?
  5. How do you secure a Docker image? (non-root user, minimal base image, image scanning)
  6. Explain the Kubernetes architecture (control plane: API server, etcd, scheduler, controller manager; nodes: kubelet, kube-proxy).
  7. What is a Pod? Why not run containers directly?
  8. Deployment vs StatefulSet vs DaemonSet vs Job?
  9. Explain Service types: ClusterIP, NodePort, LoadBalancer. What is an Ingress?
  10. ConfigMap vs Secret?

- [ ] **Ngày 7 — Kubernetes (2)**
  1. What are liveness, readiness, and startup probes?
  2. What are resource requests and limits? What happens when a Pod exceeds its memory limit?
  3. How does the Horizontal Pod Autoscaler work?
  4. A Pod is in `CrashLoopBackOff` / `Pending` / `ImagePullBackOff`. How do you troubleshoot it?
  5. How does a rolling update work in Kubernetes? How do you roll back?
  6. What are PersistentVolume, PersistentVolumeClaim, and StorageClass?
  7. What are namespaces, RBAC, and NetworkPolicies used for?
  8. What is Helm? Why use it?
  9. Taints/tolerations vs node affinity?

- [ ] **Ngày 8 — Cloud (AWS / GCP / Azure)**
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

- [ ] **Ngày 9 — Infrastructure as Code & Configuration Management**
  1. What is Infrastructure as Code? Why is it important?
  2. Terraform vs CloudFormation vs Pulumi?
  3. What is the Terraform state file? Where do you store it, and why do you need state locking?
  4. Explain `terraform plan` vs `terraform apply`. What is drift?
  5. How do you structure Terraform code for multiple environments (dev / staging / prod)?
  6. What are Terraform modules?
  7. Ansible vs Terraform — what's the difference?
  8. What does "idempotent" mean in configuration management?
  9. Mutable vs immutable infrastructure?

- [ ] **Ngày 10 — Monitoring, Logging & Reliability (SRE)**
  1. Monitoring vs observability? What are the three pillars? (metrics, logs, traces)
  2. What tools have you used? (Prometheus, Grafana, ELK/EFK, Loki, Datadog, CloudWatch…)
  3. How does Prometheus collect metrics? (pull model, exporters)
  4. What are the Golden Signals? (latency, traffic, errors, saturation)
  5. What are SLI, SLO, SLA, and error budget?
  6. How do you design good alerts? How do you avoid alert fatigue?
  7. Walk me through how you handle an incident from alert to postmortem.
  8. How do you centralize logs from many services?
  9. What is distributed tracing?

### Tuần 3

- [ ] **Ngày 11 — Security & Scenarios**
  1. How do you manage secrets? (Vault, AWS Secrets Manager, Sealed Secrets…)
  2. What is DevSecOps? What security checks do you add to a pipeline? (SAST, dependency scan, image scan)
  3. How do you harden a Linux server?
  4. Scenario: the website is down. What do you check first?
  5. Scenario: a deployment went out and the error rate jumped. What do you do?
  6. Scenario: the database CPU is at 100%. How do you investigate?
  7. Scenario: someone pushed an AWS access key to a public GitHub repo. What do you do?
  8. Design a CI/CD pipeline and infrastructure for a new web application from scratch.

### Ôn tập & Mock Interview

- [ ] **Ngày 12 — Mock Interview 1 (45 phút):** nhờ AI làm interviewer, bốc ngẫu nhiên 3 câu behavioral + 5 câu technical + 2 câu scenario. Ghi âm toàn bộ.
- [ ] **Ngày 13 — Mock Interview 2 + Review:** làm lại các câu đã đánh dấu "yếu" từ ngày 1–12, so sánh với bản ghi âm Ngày 12, ghi lại tiến bộ vào daily log.
