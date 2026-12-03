# Kết quả Chạy Kiểm chứng Thực tế — Lab 8

## 1. Build & So sánh Kích thước Docker Image (Multi-stage vs Fat)
```
IMAGE                    ID             DISK USAGE   CONTENT SIZE
devops-lab8-app:1.0      aaa7a3547229        186MB         45.6MB
devops-lab8-app:fat      753550c3f6da        196MB         47.4MB
devops-lab8-app:latest   151a89baa4f8        186MB         45.6MB
```
- Multi-stage build giảm kích thước từ `196MB` xuống `186MB` và chạy với non-root user `appuser` + `HEALTHCHECK`.

## 2. Docker Compose Stack (`app + redis + nginx`)
```
NAME         IMAGE                    SERVICE   STATUS                            PORTS
lab8-app     devops-lab8-app:latest   app       Up 3 seconds (health: starting)   0.0.0.0:3000->3000/tcp
lab8-nginx   nginx:alpine             nginx     Up 3 seconds                      0.0.0.0:80->80/tcp
lab8-redis   redis:7-alpine           redis     Up 3 seconds                      0.0.0.0:6379->6379/tcp
```
- Kiểm tra qua Nginx Reverse Proxy (`http://localhost/` & `http://localhost/health`):
  ```json
  {"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"production","timestamp":"2026-12-03T14:50:15.124Z","host":"e20c2413a4d3"}
  {"status":"OK","uptime":3.639128072}
  ```

## 3. Push & Pull từ Docker Hub (`tinhlinhlacloi/devops-lab8-app`)
- Repository: `https://hub.docker.com/r/tinhlinhlacloi/devops-lab8-app`
- Đã push thành công cả 2 tag `:1.0` và `:latest`:
  - Digest: `sha256:aaa7a35472290800c3b901e31958091ed331d9930496fe0e056f150fd8a8f456`
- Pull về chạy kiểm chứng ở cổng `3001`:
  ```json
  {"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"development","timestamp":"2026-12-03T14:51:06.192Z","host":"9a0c051c3b1d"}
  ```
