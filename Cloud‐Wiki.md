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

### VPC 및 Subnet CIDR 규칙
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
| 보안그룹 이름              | 대상 인스턴스       | 인바운드 규칙                                                              | 아웃바운드 |
|---------------------------|----------------------|------------------------------------------------------------------|------------|
| sg-public-frontend        | 프론트엔드 (웹 서버) | TCP 80, 443 → 0.0.0.0/0 <br> TCP 22 → 로컬 IP (예: 1.2.3.4/32)              | All        |
| sg-public-backend         | 백엔드 (Spring 등)   | TCP 8080 → sg-public-frontend<br>TCP 22 → 로컬 IP (예: 1.2.3.4/32)          | All        |
| sg-public-db              | DB (MySQL)           | TCP 3306 → sg-public-backend<br>TCP 22 → 로컬 IP (예: 1.2.3.4/32, 필요시)  | All        |
               
## GCP 공용 문서


## 개발 가이드 라인
### GCP AI 이미지 처리