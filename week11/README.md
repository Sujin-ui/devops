# 11주차 
## 혼자 해보기
- Secret을 base64 -d로 읽은 화면이 안전하지 않은 이유? 
    - Base64는 암호화가 아니라 단순 문자 변환(인코딩) 방식이고 Secret 조회 권한만 있음 누구나 base -d 명령어로 원본 비밀번호는 즉시 복원할 수 있기 때문
- ConfigMap만 변경후 색이 바뀐 화면 
![confige컬러변경](confige-color.png)
- Readiness-Probe실패
![Probe 실패](Readiness-Probe-실패.png)
- 트러블슈팅 3단루틴 
    - 1단계
        - 전체상태 확인 (kubectl get pods)
            - 파드가 정상인지 아니면 Pending,ImagePullBackOff,CrashLoopBackOff,0/1 Running 등 상태에 멈춰 있는지 1차로 파악한다 
            - `비유: 환자 체온과 혈압 재서 이상부분 파악`
    - 2단계 (kubectl describe pod <POD 이름>)
        - 상세 설정 및 이벤트 조회 
            - 파드 내부에 연결된 ConfigMap·Secret설정과 하단의 Events로그를 확인함 
            - 헬스체크 실패, 자원 부족등 쿠버네티스 차원의 원인을 찾아냄
            - `비유: 병원의 차트와 검사기록을 보고 왜 열이 나는지 원인을 진단`
    - 3단계 (kubectl logs <pod이름>)
        - 애플리케이션 내부 로그 확인 
            - 컨테이너 안에서 실행 중인 파이썬/웹 애플리케이션 자체가 뱉어낸 에러메시지를 직접 읽어 코드나 환경변수 문제를 해결 
            - `비유: 환자에게 직접 어디가 어떻게 아픈지 들음`
--------------------------------------------------------------