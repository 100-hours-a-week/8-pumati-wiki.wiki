# 품앗이(Pumati) Cloud Wiki

- [클라우드 배포 단계](#클라우드-배포-단계)
- [aws 공용 문서](#aws-공용-문서)
- [gcp 공용 문서](#gcp-공용-문서)
- [개발 가이드 라인](#개발-가이드-라인)


## 클라우드 배포 단계
### [1단계 : Big Bang 방식 수작업 배포 설계](클라우드-1단계-BigBang-배포)
### [2단계 : CI(지속적 통합) 파이프라인 구축 설계](클라우드-2단계-CI-파이프라인-구축-설계)
### [3단계 : CD(지속적 배포) 파이프라인 구축 설계](클라우드-3단계-CD-파이프라인-구축)
### [4단계 : Docker 컨테이너화 배포](클라우드-4단계‐Docker-컨테이너화-배포)
### [5단계 : Kubeadm 오케스트레이션](클라우드-5단계-Kubeadm-오케스트레이션)
### [6단계 : Kubernetes 기반 배포 자동화](클라우드-6단계-Kubernetes(EKS)-기반-배포-자동화)

## AWS 공용 문서
### AWS 클라우드 환경 구조
가용 영역은 단일(Azone)영역만 사용
| VPC 이름              | VPC CIDR      | Subnet 이름                     | Subnet 타입  | Subnet CIDR       | 
|----------------------|---------------|--------------------------------|-------------|-------------------|
| pumati-shared-vpc    | 10.0.0.0/16   | pumati-shared-subnet-public-a             | public      | 10.0.0.0/24       | 
| pumati-dev-vpc       | 10.1.0.0/16   | pumati-dev-subnet-public-frontend-a       | public      | 10.1.0.0/24       | 
|                      |               | pumati-dev-subnet-private-backend-a       | private     | 10.1.1.0/24       | 
|                      |               | pumati-dev-subnet-private-db-a            | private     | 10.1.2.0/24       | 
| pumati-prod-vpc      | 10.2.0.0/16   | pumati-prod-subnet-public-frontend-a      | public      | 10.2.0.0/24       | 
|                      |               | pumati-prod-subnet-private-backend-a      | private     | 10.2.1.0/24       | 
|                      |               | pumati-prod-subnet-private-db-a           | private     | 10.2.2.0/24       | 

1. VPC CIDR 규칙
   - 전체 CIDR 블록은 `10.x.0.0/16` 형식으로 사용
   - 두 번째 옥텟 `x`는 환경 구분용으로 사용:
      - `10.0.0.0/16` → shared VPC
      - `10.1.0.0/16` → dev VPC
      - `10.2.0.0/16` → prod VPC

2. Subnet CIDR 규칙
   - 각 VPC의 Subnet은 `/24` 블록으로 분할
   - 세 번째 옥텟은 목적별 리소스에 따라 고정:
      - `10.x.0.0/24` → public-subnet-frontend
      - `10.x.1.0/24` → private-subnet-backend
      - `10.x.2.0/24` → private-subnet-db

### 보안그룹
| 보안그룹 이름           | 대상       | 인바운드 규칙                             | 아웃바운드 규칙                           |
|------------------------|------------|-------------------------------------------|-------------------------------------------|
| sg-pumati-frontend     | 프론트엔드 | SSH 22 → 개발자 IP <br> HTTP/HTTPS 80, 443 → 0.0.0.0/0 | 8080 → sg-pumati-backend |
| sg-pumati-backend      | 백엔드 | SSH 22 → 개발자 IP <br> 8080(Nginx) → sg-pumati-frontend | 3306 → sg-pumati-db                   |
| sg-pumati-db           | DB | SSH 22 → 개발자 IP(필요 시)<br>3306 → sg-pumati-backend | DNS 53(UDP) → VPC DNS<br>NTP 123(UDP) → 0.0.0.0/0 |

1. sg-pumati-frontend
   - 사용자의 브라우저 요청을 직접 받는 Nginx 프론트엔드 서버
   - 인바운드 설정
      - TCP 22 -> 개발자 IP : SSH 접속은 운영자만 가능해야 하므로 로컬 IP로 제한
      - TCP 80, 443 -> 0.0.0.0/0 : HTTP/HTTPS는 전 세계에서 접근 가능해야 하므로 외부 전체에 개방 
   - 아웃바운드 설정 
      - TCP 8080 -> sg-pumati-backend : 백엔드 서버에 API 요청을 전달해야 하므로 허용

2. sg-pumati-backend
   - 내부 비즈니스 로직을 처리하는 Spring 등의 백엔드 서버
   - 인바운드 설정
      - TCP 22 -> 개발자 IP : SSH 접속은 로컬 운영자만 허용
      - TCP 8080 -> sg-pumati-frontend : 프론트엔드에서 오는 요청만 수용
   - 아웃바운드 설정
      - TCP 3306 -> sg-pumati-db : 데이터베이스에 접근해 정보를 조회/저장해야 하므로 허용

3. sg-pumati-db
![ChatGPT Image 2025년 5월 7일 오전 11_37_22](https://github.com/user-attachments/assets/cb03ebf6-d9bc-4db8-8838-71d1f984fb83)
   - MySQL 데이터베이스 서버
   - 인바운드 설정
      - TCP 22 -> 개발자 IP (선택적) : 수동 작업 필요 시만 열기 (왠만하면 닫을 것)
      - TCP 3306 -> sg-pumati-backend : 백엔드 서버에서 오는 DB 요청만 수용
   - 아웃바운드 설정
      - UDP 53 -> VPC DNS : 도메인 이름 해석을 위한 DNS 요청
      - UDP 123 -> 0.0.0.0/0 : 시간 동기화를 위한 NTP 요청

               
## GCP 공용 문서


## 개발 가이드 라인
### GCP AI 이미지 처리