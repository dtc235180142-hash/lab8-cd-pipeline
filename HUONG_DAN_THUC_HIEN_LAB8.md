# Hướng dẫn Thực hiện & Nộp bài Lab 8 (CD Pipeline)

Thư mục này đã chuẩn bị sẵn đầy đủ theo đúng `Lab8_HuongDan.md`:
- `app/package.json` & `app/server.js` (Node.js Express app, port `3000`, endpoint `/` và `/health`)
- `Dockerfile` (Multi-stage build tối ưu, non-root `appuser`, `HEALTHCHECK`)
- `Dockerfile.fat` (Bản không multi-stage để chạy so sánh kích thước trên PowerShell)
- `docker-compose.yml` & `nginx.conf` (Stack 3 services: `app` + `redis` + `nginx`)
- `Jenkinsfile` (CD Pipeline 6 stages: Checkout -> Docker Build -> Docker Scan -> Push to Registry -> Deploy Container -> Verify Deploy)
- `BAO_CAO_CI_VS_CD.md` (Bảng so sánh CI vs CD hoàn chỉnh)

## Các bước chạy trên PowerShell (khi đã bật Docker Desktop)

### Bước 1: Build & So sánh Docker Image
```powershell
cd C:\Users\ADMIN\.gemini\antigravity\scratch\Lab8_CD_Pipeline

# Build ban multi-stage
docker build -t devops-lab8-app:1.0 .

# Build ban khong multi-stage de so sanh
docker build -t devops-lab8-app:fat -f Dockerfile.fat .

# Xem kich thuoc 2 image (chup anh screenshots/02-docker-images-size.png)
docker images devops-lab8-app

# Chay thu container
docker run -d -p 3000:3000 --name lab8-app devops-lab8-app:1.0
curl.exe http://localhost:3000/
curl.exe http://localhost:3000/health
docker logs lab8-app
```
*(Chụp `screenshots/01-docker-build.png` và `screenshots/02-docker-images-size.png`)*

### Bước 2: Chạy Docker Compose (3 services: App + Redis + Nginx)
```powershell
docker stop lab8-app; docker rm lab8-app
docker compose up -d
docker compose ps
curl.exe http://localhost/
curl.exe http://localhost/health
```
*(Chụp `screenshots/03-compose-ps.png`, sau đó dừng lại trước khi chạy Jenkins CD: `docker compose down`)*

### Bước 3: Push Image lên Docker Hub
```powershell
docker login
$env:DOCKER_USER = "<YOUR_DOCKER_USERNAME>"
docker tag devops-lab8-app:1.0 "$($env:DOCKER_USER)/devops-lab8-app:1.0"
docker tag devops-lab8-app:1.0 "$($env:DOCKER_USER)/devops-lab8-app:latest"
docker push "$($env:DOCKER_USER)/devops-lab8-app:1.0"
docker push "$($env:DOCKER_USER)/devops-lab8-app:latest"
```
*(Chụp `screenshots/04-docker-hub.png` trên hub.docker.com)*

### Bước 4: Chạy Jenkins CD Pipeline
1. Sửa dòng `DOCKER_USER = 'YOUR_DOCKER_USERNAME'` trong `Jenkinsfile` thành Docker Hub username của bạn.
2. Push thư mục `Lab8_CD_Pipeline` lên GitHub (`lab8-cd-pipeline`).
3. Đảm bảo container Jenkins (từ Lab 7 hoặc `jenkins_jdk21`) có quyền Docker CLI & Docker socket:
   ```powershell
   # Neu dung container lab7-jenkins:
   docker exec -u root lab7-jenkins bash -c "apt-get update && apt-get install -y docker.io && chmod 666 /var/run/docker.sock"
   ```
4. Trong Jenkins (`http://localhost:8080`):
   - **Manage Jenkins -> Credentials -> Global -> Add Credentials**:
     - Kind: `Username with password`
     - Username: `<YOUR_DOCKER_USERNAME>`, Password: `<Docker Hub Access Token>`
     - ID: `docker-hub-credentials_1`
   - **New Item** -> `DevOps-Lab8-CD-Pipeline` -> **Pipeline** -> SCM: Git -> URL repo `lab8-cd-pipeline` -> Script Path: `Jenkinsfile` -> **Build Now**.
5. Verify deploy trên host:
   ```powershell
   curl.exe http://localhost:3002/
   curl.exe http://localhost:3002/health
   ```
   *(Chụp `screenshots/05-jenkins-cd-pipeline.png`, `screenshots/06-verify-deploy.png`, và chụp bảng trong `BAO_CAO_CI_VS_CD.md` thành `screenshots/07-ci-vs-cd-table.png`)*

### Bước 5: Dọn dẹp
```powershell
docker compose down
docker stop lab8-cd-production; docker rm lab8-cd-production
```
