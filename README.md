# 📖 방명록 (DevOps)

> 인하공업전문대학 컴퓨터정보공학과 **DevOps 수업** 실습 및 **방명록(Guestbook) 서비스 배포 프로젝트**입니다.
---

## 📑 목차

1. [아키텍처](#1-아키텍처)
2. [기술 스택](#2-기술-스택-tech-stack)
3. [실행 방법](#3-실행-방법)
4. [배포 절차](#4-배포-절차)
5. [설정 (ConfigMap / Secret)](#5-설정-configmap--secret)

---

## 1. 아키텍처

사용자의 요청이 **Nginx 또는 Kubernetes Ingress/Service**를 거쳐 다중 컨테이너(Web)로 분산되고, 방명록 데이터가 **Redis**에 영구 저장되는 구조입니다.

```text
[Client / Browser]
       │
       ▼
[Nginx / K8s Service (Load Balancing)]
       │
       ▼
[Flask Web Application (Replicas)] ──▶ [Redis (In-Memory DB & Volume)]
```

---

## 2. 기술 스택 (Tech Stack)

본 프로젝트의 개발, 컨테이너화, CI/CD 자동화 및 클러스터 배포에 사용된 주요 기술 스택입니다.

| 구분 | 기술 |
|------|------|
| **Backend / Web** | Python, Flask, Nginx |
| **Database** | Redis |
| **Container & Orchestration** | Docker, Docker Compose, Kubernetes (Minikube) |
| **CI/CD & GitOps** | Git, GitHub, GitHub Actions, GitHub Container Registry (GHCR), ArgoCD |
| **OS / Scripting** | Linux (Ubuntu / WSL2), Bash Shell Script |

---

## 3. 실행 방법

처음 프로젝트를 내려받는 사람이 **로컬 환경에서 바로 실행**할 수 있는 절차입니다.

### ① Docker Compose로 실행하기

```bash
# 1. 저장소 클론 및 디렉터리 이동
git clone https://github.com/Sujin-ui/devops.git
cd devops/guestbook

# 2. 환경 변수 파일(.env) 생성
cp .env.example .env

# 3. 컨테이너 백그라운드 실행
docker compose up -d
```

🌐 브라우저 접속: http://localhost:8080

### ② Kubernetes (Minikube)로 실행하기

```bash
# 1. Minikube 클러스터 시작
minikube start --driver=docker

# 2. ConfigMap, Secret, Deployment, Service 배포
kubectl apply -f k8s/

# 3. 서비스 URL 접속 확인
minikube service guestbook
```

---

## 4. 배포 절차

소스 코드 수정부터 실제 쿠버네티스 클러스터 반영까지의 **자동화 파이프라인 흐름**입니다.

```text
1. Local 코드 수정 및 Git Commit & Push (GitHub main 브랜치)
       │
       ▼
2. GitHub Actions 워크플로우 자동 트리거 (CI)
       │
       ▼
3. Docker 이미지 빌드 및 GHCR(ghcr.io/sujin-ui/guestbook) 푸시
       │
       ▼
4. Kubernetes(Minikube) / ArgoCD 동기화를 통한 롤링 업데이트 반영 (CD)
```

---

## 5. 설정 (ConfigMap / Secret)

애플리케이션의 환경 설정과 민감 정보를 **코드에서 분리**하여 관리합니다.

| 리소스 | 이름 | 관리 항목 | 비고 |
|--------|------|-----------|------|
| **ConfigMap** | `guestbook-config` | `APP_TITLE`, `THEME_COLOR`, `REDIS_HOST`, `REDIS_PORT` 등 | 이미지 재빌드 없이 화면 타이틀 및 테마 변경 가능 |
| **Secret** | `guestbook-secret` | `REDIS_PASSWORD` 등 외부에 노출되면 안 되는 정보 | Base64 인코딩 적용, `.env` 파일은 `.gitignore`로 Git 추적 제외 |

