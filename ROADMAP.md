# Lộ trình IT Support → Junior DevOps (Bám sát TechWorld with Nana Bootcamp)

## Mục tiêu & Ngữ cảnh
- **Mục tiêu:** Chuyển từ **IT Support → Junior DevOps** (hoặc **SysAdmin / Cloud Ops nghiêng DevOps**) trong **24 tuần (6 tháng)**, dự phòng **tháng 7–9** để phỏng vấn.
- **Tài liệu lõi duy nhất:** Bộ video **TechWorld with Nana | DevOps Bootcamp** (16 module).
- **Quỹ thời gian:** 2–3 giờ/ngày (14–18 giờ/tuần), kèm chế độ **MVD 15 phút** cho ngày mệt.
- **Hạ tầng lab chính:** **Mini PC Proxmox tại nhà** (thay thế DigitalOcean / Minikube) + **AWS Free Tier** (kiểm soát billing chặt).

> [!IMPORTANT]
> **Nguyên tắc tối ưu thời gian khi học bộ Nana (để không nản ở tuần 4):**
> Lộ trình này **tối ưu theo nền IT Support** (mạng cơ bản, Windows Server/AD, Linux CLI cơ bản, Proxmox): cắt khoảng **35% thời lượng không cần thiết**, đổi thứ tự để sớm thấy kết quả chạy được trên Proxmox.

## Ma trận lọc 16 module TechWorld with Nana

| Module trong khoá Nana | Chiến lược | Mức ưu tiên | Ghi chú thực tế (tận dụng Proxmox / IT Support) |
|---|---|---|---|
| **Mod 2: Linux Basics** | **Tua / Lọc bài** | Trung bình | **Bỏ:** OS, Virtualization, CLI cơ bản, Networking (đã biết). **Học kỹ:** Pipes/Redirects, Shell Scripting 1–3, Env Vars, SSH key |
| **Mod 3: Git** | **Học đủ & gõ theo** | Cao | Push toàn bộ bài thực hành thẳng lên repo này |
| **Mod 4: Build Tools** | **Xem 1.5x–2x** | Thấp | Chỉ cần hiểu khái niệm *build artifact* (`npm`, `mvn`); **không sa đà cài đặt trên máy cá nhân** |
| **Mod 5: DigitalOcean** | **Bỏ lab trả phí** | Rất thấp | Dùng **Proxmox** thay thế để tạo VM, firewall, SSH miễn phí |
| **Mod 6: Nexus** | **Xem hiểu khái niệm** | Thấp | Không bắt buộc dựng chạy 24/7; thực tế JD VN hay dùng GHCR / GitLab Registry / AWS ECR |
| **Mod 7: Docker** | **Học sâu 100%** | Rất cao | Nền tảng bắt buộc mọi vị trí DevOps |
| **Mod 8: Jenkins (CI/CD)** | **Học sâu phần lõi** | Cao | Dựng Jenkins bằng **Docker trên Proxmox**. Đủ vững tư duy CI/CD (+ 1 workflow **GitHub Actions** ngắn để đẹp CV) |
| **Mod 9: AWS Services** | **Học sâu 100%** | Rất cao | Đặt **Billing Alert \$5** ngay bài đầu; tắt/xóa resource sau buổi lab |
| **Mod 10: Kubernetes** | **Học sâu 100%** | Rất cao | Thay Minikube bằng **`k3s` trên 2 VM Proxmox** (nhẹ RAM, sát thực tế hơn) |
| **Mod 11: K8s on AWS (EKS)** | **Học hiểu + lab ngắn** | Trung bình | EKS tốn tiền (~$0.10/giờ control plane) → tạo bằng Terraform, test xong **`destroy` ngay trong ngày** |
| **Mod 12: Terraform (IaC)** | **Học sâu 100%** | Rất cao | Chuẩn số 1 thị trường Cloud/DevOps |
| **Mod 13: Python Basics** | **Lọc bài cốt lõi** | Trung bình | Học đến `try/except`, `loops`, `dict`, `modules`, API request. **Bỏ qua** OOP nặng & bài Spreadsheet |
| **Mod 14: Python Automation (Boto3)** | **Học thực chiến** | Cao | Rất hợp nền IT Support (health check, backup/cleanup EBS snapshot, cảnh báo lỗi) |
| **Mod 15: Ansible** | **Học sâu 100%** | Rất cao | Agentless qua SSH — rất hợp dân System/IT Support |
| **Mod 16: Monitoring (Prometheus)** | **Học sâu + mở rộng Grafana** | Cao | Dựng chạy 24/7 giám sát Proxmox + VM để có ảnh dashboard đẹp đưa vào CV |

> [!WARNING]
> **Rủi ro phát sinh tiền AWS:** Các bài **EC2, NAT Gateway, EKS** ở Module 9, 11, 12 có thể tính tiền nếu quên tắt. Quy tắc cứng: mỗi cuối buổi lab Cloud bắt buộc kiểm tra Billing hoặc chạy `terraform destroy`.

## Sơ đồ lộ trình 6 tháng

```mermaid
flowchart LR
    P1["GĐ 1 (T1-3): Mod 2 (lọc) + Mod 3 Git"] --> P2["GĐ 2 (T4-6): Mod 4 (lướt) + Mod 7 Docker"]
    P2 --> P3["GĐ 3 (T7-9): Mod 8 Jenkins (+ GH Actions)"]
    P3 --> P4["GĐ 4 (T10-13): Mod 9 AWS + Mod 12 Terraform"]
    P4 --> P5["GĐ 5 (T14-17): Mod 15 Ansible + Mod 13-14 Python"]
    P5 --> P6["GĐ 6 (T18-22): Mod 10 k3s + Mod 11 EKS + Mod 16 Monitoring"]
    P6 --> P7["GĐ 7 (T23-24): Portfolio + CV + Phỏng vấn"]
```

---

## Kế hoạch chi tiết 24 tuần

### [ ] Giai đoạn 1 — Tuần 1–3: Linux Scripting & Git (`Mod 2 [lọc]` + `Mod 3`)
- **Proxmox:** Dựng 1 VM template Ubuntu Server 24.04 sạch (SSH key, tắt password login, bật `ufw`, snapshot).
- **Video Nana cần học:**
  - `Mod 2`: Bài 11 (Pipes & Redirects), 12–14 (Shell Scripting 1–3), 15 (Env Vars), 17 (SSH key nếu cần ôn).
  - `Mod 3`: Toàn bộ 16 bài Git (ưu tiên: branch, MR/PR, conflict, `.gitignore`, undo).
- **Sản phẩm đẩy GitHub:**
  - `scripts/backup.sh` (tự backup + nén + xóa bản cũ > 7 ngày + chạy cronjob).
  - `scripts/healthcheck.sh` (kiểm tra CPU/RAM/Disk, ghi log).

### [ ] Giai đoạn 2 — Tuần 4–6: Build Tools lướt & Docker thực chiến (`Mod 4 [lướt]` + `Mod 7`)
- **Video Nana cần học:**
  - `Mod 4`: Xem nhanh tốc độ 1.5x để hiểu artifact là gì (tối đa 1–2 buổi).
  - `Mod 7`: Học kỹ toàn bộ Docker (image/container, CLI, debug, Dockerfile, Docker Compose, Volume, best practices). *Bài 15 (Nexus) chỉ xem hiểu.*
- **Sản phẩm đẩy GitHub:**
  - 1 app web mẫu + database chạy bằng `docker compose up -d` trên VM Proxmox, có volume bền vững & biến môi trường `.env`.

### [ ] Giai đoạn 3 — Tuần 7–9: CI/CD tự động hóa (`Mod 8 Jenkins` + GitHub Actions)
- **Video Nana cần học:**
  - `Mod 8`: Chạy Jenkins bằng Docker container trên Proxmox. Học Pipeline (`Jenkinsfile`), Jenkins Credentials, build Docker image & push lên **GHCR / Docker Hub**, deploy SSH về VM.
  - **Bổ sung thực tế (2 buổi):** Viết 1 file `.github/workflows/ci.yml` trên repo này để CV vừa có **Jenkins** vừa có **GitHub Actions**.
- **Sản phẩm đẩy GitHub:**
  - `Jenkinsfile` + `.github/workflows/` tự động build image mỗi khi push code.

### [ ] Giai đoạn 4 — Tuần 10–13: AWS & Terraform (`Mod 9` + `Mod 12`)
- **Video Nana cần học:**
  - `Mod 9 (Tuần 10–11)`: IAM (tạo user riêng, bật MFA, **Billing Alert \$5**), VPC/Subnet/Security Group, EC2, S3.
  - `Mod 12 (Tuần 12–13)`: Providers, Resources, State, Variables, Outputs, Modules, automate EC2 với Terraform. *(Phần EKS trong Mod 12 dời sang GĐ 6).*
- **Sản phẩm đẩy GitHub:**
  - Thư mục `terraform/aws-vpc-ec2/` dựng 1 VPC + Security Group + EC2 + S3 bằng code, `terraform plan/apply/destroy` sạch sẽ.

### [ ] Giai đoạn 5 — Tuần 14–17: Ansible & Python Automation (`Mod 15` + `Mod 13–14`)
- **Video Nana cần học:**
  - `Mod 15 (Tuần 14–15)`: Inventory, Ad-hoc, SSH keys, Playbooks, Variables, chạy Docker app bằng Ansible, kết hợp **Terraform + Ansible**.
  - `Mod 13 (Tuần 16)`: Xem nhanh các bài nền tảng (data types, functions, `if/else`, `try/except`, loops, dict, API request). **Bỏ qua** bài Spreadsheet/OOP dài dòng nếu thấy ngán.
  - `Mod 14 (Tuần 17)`: Boto3 health check EC2, backup/cleanup EBS snapshot, script monitor website báo lỗi.
- **Sản phẩm đẩy GitHub:**
  - `ansible/` biến VM Ubuntu trắng thành server cài sẵn Docker & hardening SSH chỉ với 1 lệnh.
  - `python-automation/` gồm 1–2 script Boto3/health-check thực tế.

### [ ] Giai đoạn 6 — Tuần 18–22: Kubernetes (`k3s` + `EKS`) & Monitoring (`Mod 10`, `Mod 11`, `Mod 16`)
- **Video Nana cần học:**
  - `Mod 10 (Tuần 18–20)`: Dựng cụm **`k3s`** trên 2 VM Proxmox. Học kỹ: Pod, Deployment, Service, Ingress, Volume, ConfigMap/Secret, Helm, `kubectl logs/describe/exec`, RBAC.
  - `Mod 11 (Tuần 21)`: Xem hiểu kiến trúc **AWS EKS**. Nếu làm lab tạo cluster → **chỉ bật 2–3 giờ test deploy xong `terraform destroy` ngay**.
  - `Mod 16 (Tuần 22)`: Dựng **Prometheus + Grafana + Node Exporter** bằng Docker Compose trên Proxmox để giám sát toàn bộ homelab 24/7.
- **Sản phẩm đẩy GitHub:**
  - `k8s/` manifest (Deployment, Service, Ingress, ConfigMap, Secret) deploy thành công app mẫu trên `k3s`.
  - `monitoring/` Compose stack + ảnh chụp dashboard Grafana đưa vào README.

### [ ] Giai đoạn 7 — Tuần 23–24: Đóng gói Portfolio, CV & Săn việc
- Hoàn thiện `README.md` chính của repo (sơ đồ kiến trúc Mermaid + mô tả từng dự án + ảnh chụp pipeline xanh & Grafana).
- Tối ưu CV định vị: **IT Support/System dày dặn vận hành (troubleshooting, network, Proxmox) + bộ kỹ năng DevOps từ thực chiến**.
- Luyện trả lời phỏng vấn và rải 5–10 JD/tuần (dự phòng tháng 7–9).

---

## Hệ thống chống nản (Anti-Burnout Protocol)

1. **Cách xem video Nana hiệu quả:** Không xem thụ động quá 30 phút. Xem 15–20 phút → tạm dừng → tự gõ lại trên Proxmox → hiểu rồi mới xem tiếp.
2. **Nhịp 2 chế độ:**
   - **Ngày bình thường (2–3 giờ):** 45p video (kèm dừng ghi chú) + 90p gõ lab trên Proxmox + 15p commit GitHub.
   - **Ngày mệt / bận (MVD 15 phút):** Xem 1 video ngắn (< 15p) hoặc đọc lại note hôm qua / fix 1 lỗi nhỏ rồi dừng. Không bỏ trắng 2 ngày liên tiếp.
3. **Quy tắc 20 phút debug:** Kẹt lỗi trên Proxmox/Docker/Terraform quá 20 phút → gửi **lệnh đã chạy + log lỗi** cho AI gỡ ngay, ghi lại vào [troubleshooting.md](./troubleshooting.md).
4. **Hỗ trợ tiếng Anh khi xem Nana:** Bật phụ đề tiếng Anh để quen từ khóa kỹ thuật; đoạn nào rối → nhờ AI tóm tắt ngắn gọn 5 dòng tiếng Việt.

## Tiêu chí kiểm chứng (Checkpoints)

- [ ] **GĐ 1:** Chạy `backup.sh` nén thành công + có cron/timer log; GitHub có ≥ 10 commit sạch.
- [ ] **GĐ 2:** Trên VM sạch, `docker compose up -d` chạy được App + DB, restart giữ nguyên dữ liệu (volume).
- [ ] **GĐ 3:** Push code mới → Jenkins pipeline (và/hoặc GitHub Actions) chạy xanh, build & push image tự động.
- [ ] **GĐ 4:** `terraform apply` dựng xong VPC + EC2 + S3; `terraform plan` lần 2 báo `No changes`; `terraform destroy` về `\$0`.
- [ ] **GĐ 5:** Chạy Ansible playbook lần 2 báo `changed=0` (idempotent); script Python Boto3 chạy lấy được thông tin/snapshot EC2.
- [ ] **GĐ 6:** `kubectl get pods,svc,ingress` trên `k3s` đều `Running`; xóa 1 Pod → tự tạo Pod mới; Grafana có biểu đồ sống từ Proxmox.
- [ ] **Phỏng vấn:** Tự giải thích trôi chảy trong 3 phút: *"Code từ GitHub đi qua CI/CD → Docker Image → Infrastructure (Terraform/Ansible) → AWS/K8s → Monitoring như thế nào?"*
