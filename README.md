# DevOps Homelab Journey

Lộ trình thực hành chuyển đổi **IT Support → Junior DevOps** (bám sát **TechWorld with Nana | DevOps Bootcamp**) trên **Proxmox Homelab + AWS Free Tier**.

- Kế hoạch chi tiết 24 tuần & ma trận lọc 16 module: [ROADMAP.md](./ROADMAP.md)
- Nhật ký gỡ lỗi (áp dụng quy tắc 20 phút debug): [troubleshooting.md](./troubleshooting.md)

## Cấu trúc dự kiến

- `scripts/` — Bash scripting (backup, healthcheck, cron/systemd timer)
- `docker/` — Dockerfile & Docker Compose thực chiến
- `ci-cd/` — Jenkinsfile & GitHub Actions workflows
- `terraform/` — IaC trên AWS (VPC, EC2, S3)
- `ansible/` — Playbooks cấu hình & hardening Ubuntu VM
- `python-automation/` — Automation scripts với Python / Boto3
- `k8s/` — Kubernetes manifests trên `k3s` (Proxmox)
- `monitoring/` — Prometheus + Grafana + Node Exporter stack
