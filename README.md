# 📖 방명록 (DevOps)

> 인하공업전문대학 컴퓨터정보공학과 **DevOps 수업** 실습 및 **방명록(Guestbook) 서비스 배포 프로젝트**입니다.
---

## 📑 목차

1. [아키텍처](#1-아키텍처)
2. [기술 스택](#2-기술-스택-tech-stack)
3. [실행 방법](#3-실행-방법)
4. [배포 절차](#4-배포-절차)
5. [설정 (ConfigMap / Secret)](#5-설정-configmap--secret)
6. [트러블슈팅 기록](#6-트러블슈팅-기록)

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

---

## 6. 트러블슈팅 기록

실습 및 배포 과정에서 발생한 주요 문제와 해결 과정입니다.

### 🔧 사례 1: Docker Compose 실행 시 환경 변수 누락 오류

| 항목 | 내용 |
|------|------|
| **증상** | `docker compose up -d` 실행 시 `required variable REDIS_PASSWORD is missing a value` 에러 발생 |
| **확인** | `compose.yaml`에서 참조하는 `.env` 파일이 작업 디렉터리에 존재하지 않음 |
| **원인** | 보안상 `.env` 파일이 Git 저장소에 포함되지 않아 초기 세팅 시 누락됨 |
| **조치** | `.env.example`을 복사해 `.env` 파일을 생성하고 `REDIS_PASSWORD` 값을 설정 |
| **결과** | `web`, `nginx`, `redis` 컨테이너 모두 정상 구동 및 `(healthy)` 상태 확인 ✅ |

### 🔧 사례 2: 화면 상단 불필요 문구 출력 및 제목 중복(new new) 문제

| 항목 | 내용 |
|------|------|
| **증상** | 웹 페이지 상단에 `docker build...` 문구가 노출되고 제목이 `방명록 (k8s) new new`로 중복 출력됨 |
| **확인** | `templates/index.html` 내부와 `k8s/configmap.yaml`의 `APP_TITLE` 양쪽 모두에 수정 내역이 겹쳐 있으며, Minikube에 구버전 이미지 캐시가 남아 있음 |
| **원인** | HTML 구조 수정 후 이미지 재빌드 및 Minikube 캐시 갱신이 누락되었고, 설정값이 하드코딩과 중복됨 |
| **조치** | `templates/index.html`에서 불필요한 문구와 중복 텍스트를 제거한 뒤 `docker build --no-cache`로 재빌드, `minikube image load` 적용 후 파드 재시작 |
| **결과** | 상단 문구가 제거되고 ConfigMap 설정값만 깔끔하게 화면에 반영됨 ✅ |