# 방명록 (Kubernetes 실습 기록)

> Kubernetes(Minikube) 환경에서 방명록(guestbook) 웹 애플리케이션의 **화면 제목(`APP_TITLE`)**, **테마 색상(`THEME_COLOR`)**, **서비스 포트(Service)** 변경 및 **이미지 빌드·배포 과정**을 정리한 문서입니다.

---

## 목차

1. [프로젝트 구조 및 역할 분리](#1-프로젝트-구조-및-역할-분리)
2. [설정 및 화면 변경 방법](#2-설정-및-화면-변경-방법)

---

## 1. 프로젝트 구조 및 역할 분리

애플리케이션 소스 코드(정적 템플릿)와 쿠버네티스 환경 설정을 **분리하여 관리**합니다.

```text
guestbook/
├── app.py                  # Flask 백엔드 애플리케이션
├── Dockerfile              # 컨테이너 이미지 빌드 명세
├── templates/
│   └── index.html          # 웹 화면 UI 템플릿 (정적 파일)
└── k8s/
    ├── configmap.yaml      # 일반 설정 (APP_TITLE, THEME_COLOR, REDIS_HOST 등)
    ├── secret.yaml         # 민감 정보 (REDIS_PASSWORD)
    ├── deployment.yaml     # 파드 배포 및 컨테이너 이미지 태그 관리
    └── service.yaml        # 외부 노출 포트(NodePort) 설정
```

---

## 2. 설정 및 화면 변경 방법

### ① 동적 설정 변경 (ConfigMap 수정)

방명록 상단 제목(`APP_TITLE`)과 강조 색상(`THEME_COLOR`)은 `k8s/configmap.yaml`에서 관리합니다.
따라서 **Docker 이미지를 다시 빌드하지 않고**, 설정 적용 후 파드만 재시작하면 즉시 반영됩니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: guestbook-config
data:
  APP_TITLE: "수진 방명록(202508066)"
  THEME_COLOR: "#2563eb"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
```

```bash
# ConfigMap 적용 및 파드 재시작
kubectl apply -f k8s/configmap.yaml
kubectl rollout restart deployment guestbook
```

### ② 정적 화면 코드 변경 (`templates/index.html` 수정)

HTML 구조나 하드코딩된 텍스트를 수정할 때는 `kubectl apply`가 아니라
**Docker 이미지 재빌드 및 Deployment 이미지 교체**가 필요합니다.

```bash
# 1. 캐시 없이 새 태그(:v3)로 이미지 빌드 및 Minikube 로드
docker build --no-cache -t ghcr.io/sujin-ui/guestbook:v3 .
minikube image load ghcr.io/sujin-ui/guestbook:v3

# 2. Deployment 이미지 교체 및 롤아웃 확인
kubectl set image deployment/guestbook web=ghcr.io/sujin-ui/guestbook:v3
kubectl rollout status deployment/guestbook
```

### ③ 서비스 외부 포트 변경 (Service 수정)

외부 접속용 NodePort 또는 로컬 포트 포워딩 포트를 변경할 수 있습니다.

```bash
# 방법 A: k8s/service.yaml에서 nodePort 수정 후 적용
kubectl apply -f k8s/service.yaml

# 방법 B: 로컬 브라우저 접속 포트만 임시 변경 (예: 9090)
kubectl port-forward svc/guestbook 9090:80
```

### 📌 변경 대상별 정리

| 변경 대상 | 관리 위치 | 반영 방법 |
|-----------|-----------|-----------|
| `APP_TITLE`, `THEME_COLOR` | `k8s/configmap.yaml` | `kubectl apply` → `rollout restart` |
| HTML 구조 / 하드코딩 텍스트 | `templates/index.html` | 이미지 재빌드 → `minikube image load` → `kubectl set image` |
| 서비스 포트 | `k8s/service.yaml` | `kubectl apply` 또는 `port-forward` |

