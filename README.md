# Lab 8: Phát hành Liên tục (CD) — Docker & Jenkins CD Pipeline

- **Sinh viên:** Nguyễn Hồng Phúc (`DTC235180142`) — Lớp `KTPM.K22B`
- **Môn học:** Vận hành & Bảo trì Phần mềm (DevOps 2026)
- **Docker Hub Image:** `tinhlinhlacloi/devops-lab8-app:1.0` & `tinhlinhlacloi/devops-lab8-app:latest`

## Cấu trúc thư mục
- `app/`: Ứng dụng Node.js Express (`server.js`, `package.json`) với endpoint `/` và `/health`
- `Dockerfile`: Multi-stage build tối ưu (`186MB`), non-root user `appuser`, `HEALTHCHECK`
- `Dockerfile.fat`: Dockerfile thường (`196MB`) dùng để đối chiếu kích thước image
- `docker-compose.yml` & `nginx.conf`: Multi-container stack (`app` + `redis` + `nginx` reverse proxy)
- `Jenkinsfile`: Declarative CD Pipeline 6 stages (`Checkout` → `Docker Build` → `Docker Scan` → `Push to Registry` → `Deploy Container` → `Verify Deploy`)
- `BAO_CAO_CI_VS_CD.md`: Bảng so sánh CI (Bài 7) và CD (Bài 8)
- `KET_QUA_CHAY_THUC_TE.md`: Log kết quả chạy thực tế & push Docker Hub
