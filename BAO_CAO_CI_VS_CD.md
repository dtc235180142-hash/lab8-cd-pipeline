# Báo cáo Bước 5: So sánh CI (Bài 7) vs CD (Bài 8)

## 1. Bảng So sánh CI vs CD

| Tiêu chí | CI (Continuous Integration — Bài 7) | CD (Continuous Delivery / Deployment — Bài 8) |
|----------|-------------------------------------|-----------------------------------------------|
| **Mục đích** | Kiểm tra code mới tích hợp có lỗi biên dịch, test hay chất lượng code không | Đóng gói và đưa phần mềm đã qua kiểm thử đến môi trường chạy thực tế (staging/production) |
| **Output** | File `.jar` / artifact đã build, test report, báo cáo SonarQube | Docker image trên Registry (Docker Hub) và Container đang chạy |
| **Công cụ** | Git, Jenkins, Maven, JUnit, SonarQube, Nexus Repository | Docker, Dockerfile, Docker Compose, Docker Hub, Jenkins (hoặc K8s) |
| **Câu hỏi trả lời** | *"Code này có an toàn để merge vào nhánh chính không?"* | *"Ứng dụng đã sẵn sàng phát hành lên production chưa?"* |
| **Tần suất** | Mỗi lần có commit / pull request | Mỗi lần CI pipeline pass |
| **Thất bại nghĩa là** | Code lỗi cú pháp, fail unit test hoặc không đạt quality gate | Lỗi đóng gói Docker image, push registry hoặc deploy/healthcheck thất bại |

## 2. Pipeline CI + CD Kết hợp (Tham khảo cho dự án Java)

```groovy
pipeline {
    agent any
    stages {
        // ===== CI STAGES (Bài 7) =====
        stage('CI: Build')   { steps { sh 'mvn clean compile' } }
        stage('CI: Test')    { steps { sh 'mvn test' } }
        stage('CI: Package') { steps { sh 'mvn package' } }

        // ===== CD STAGES (Bài 8) =====
        stage('CD: Docker Build') { steps { sh 'docker build -t app:${BUILD_NUMBER} .' } }
        stage('CD: Push')         { steps { sh 'docker push app:${BUILD_NUMBER}' } }
        stage('CD: Deploy')       { steps { sh 'docker run -d -p 3000:3000 --name app app:${BUILD_NUMBER}' } }
    }
}
```
