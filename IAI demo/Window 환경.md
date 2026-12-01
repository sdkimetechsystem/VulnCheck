# Window OS에서 IAI 환경 구성

### 1. WSL (Window Subsystem for Linux) 설치
- Powershell 관리자 권한 실행
- wsl --install
- 시스템 재시작
- 설치 자동 진행 & 완료
  
### 2. Docker Desktop 설치
- Download : https://www.docker.com/products/docker-desktop
- WSL 환경에서 다운로드 한 파일 설치

### 3. Powershell에서 Docker compose 설치 상태 확인
- docker composer version </br>
  Docker Compose version v5.8.1
- Docker 실행 후 WSL Integration 활성화 </br>
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/45720e7e-f198-47de-9719-f8f41ae6c1d7" />


### 4. WSL prompt 상에서 스크립트 실행
- ./start.sh </br>
  <img width="600" height="140" alt="image" src="https://github.com/user-attachments/assets/c84ab1de-0fe0-4311-b6b0-72f2c705bc47" />
