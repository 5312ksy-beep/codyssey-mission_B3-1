# B3-1 · 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

**[웹사이트 바로 열기](http://13.124.219.35/)**

AWS 서울 리전(`ap-northeast-2`)의 Public Subnet에 만든 `codyssey-web` EC2 한 대에서 Nginx로 웹페이지를 공개했다. 맥에서 AWS 콘솔로 네트워크와 EC2를 구성한 뒤, 그램에서 같은 인스턴스를 다시 시작하고 웹서버를 설치했다.

## 제출 결과물

| 항목 | 결과 |
|---|---|
| 외부 접속 검증 | **A 방식** · 그램 Chrome에서 실습 웹사이트에 접속해 페이지 표시 확인 |
| 브라우저 증빙 | [주소창과 웹페이지 스크린샷](docs/evidence/01-external-home.png) |
| 내부 및 외부 HTTP 검증 | EC2 내부 `/` 200, EC2 HTTPS 아웃바운드 200, 외부 `/` 200, 외부 `/health` 200 및 `OK` |
| 아키텍처 | [AWS 아키텍처 다이어그램](docs/architecture.png) |
| 트러블슈팅 | [SSH 타임아웃과 키 파일 권한 해결 기록](docs/troubleshooting.md) |
| 리소스 정리 | [정리 체크리스트](docs/cleanup-checklist.md) · 콘솔 종료 및 삭제 확인 대기 |

2026-12-03에 위 주소로 접속했다. 자동 할당 공인 IP는 인스턴스 재시작 시 바뀔 수 있으며, 제출 주소는 검증 당시의 기록이다. [AWS EC2 중지 및 시작](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)

![AWS 서울 리전의 아키텍처. 공개 HTTP 80은 EC2의 Nginx로, 학습자 공인 IPv4 한 개에 허용된 관리용 SSH 22는 EC2의 Linux 터미널로 연결된다.](docs/architecture.png)

## 실제 구성

| 항목 | 설정 |
|---|---|
| VPC | `codyssey-vpc` · `10.0.0.0/16` |
| Public Subnet | `codyssey-public-subnet` · `10.0.1.0/24` · `ap-northeast-2a` |
| 인터넷 경로 | Public Subnet에 연결된 라우팅 테이블의 `0.0.0.0/0 → codyssey-igw` |
| 보안 그룹 | `codyssey-web-sg` · HTTP 80 `0.0.0.0/0` · SSH 22 학습자 PC의 공인 IPv4 `/32` |
| EC2 | `codyssey-web` · `t3.micro` · Amazon Linux 2023 · 루트 EBS 8 GiB · 자동 할당 공인 IPv4 |
| AWS 권한 | 실습 IAM 사용자 `codyssey-lab` · 서울 리전 실습용 정책 `CodysseyLabSeoul` |

## 배포 및 검증

EC2에서 `sudo dnf install -y nginx`로 설치했다. [웹페이지](web/index.html)를 `/usr/share/nginx/html/index.html`에, [헬스체크 설정](web/default.conf)을 `/etc/nginx/default.d/codyssey-b3-1.conf`에 배치했다. `sudo nginx -t`로 설정을 확인하고 `sudo systemctl enable --now nginx`로 실행했다.

| 실행 위치 | 확인 명령 | 관찰한 결과 |
|---|---|---|
| 그램 | SSH로 EC2 접속 후 `whoami` | `ec2-user` |
| EC2 | `systemctl is-active nginx` | `active` · Nginx `1.30.7` |
| EC2 | `curl -fsS -o /dev/null -w '%{http_code}' http://localhost/` | `200` |
| EC2 | `curl -fsS -o /dev/null -w '%{http_code}' https://example.com/` | `200` |
| 그램 | Chrome에서 `http://13.124.219.35/` 열기 | B3-1 페이지 정상 표시, 별도 GET 요청에서도 `200` 확인 |
| 그램 | `curl.exe -i http://13.124.219.35/health` | HTTP `200`, 본문 `OK` |
