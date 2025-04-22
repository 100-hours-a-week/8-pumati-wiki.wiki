# Big Bang 방식 수작업 배포 목차

- [1. 개요](#1-개요)
- [2. 아키텍처 및 리소스 구성](#2-아키텍처-및-리소스-구성)
- [3. 도입 배경](#3-도입-배경)
- [4. 설치 및 배포 방법](#4-설치-및-배포-방법)
- [5. 상세 배포 절차](#5-상세-배포-절차)
- [6. 한계 분석](#6-한계-분석)
- [7. 향후 개선 방향](#7-향후-개선-방향)

# 1. 개요

이 문서는 초기 단계에서 **수작업(Big Bang) 방식으로 배포**를 수행하면서, 실서비스 수준의 구성 요소들을 각기 **EC2 인스턴스에 나누어 설치하고 구동하는 모든 과정**을 담고 있음.

Big Bang 배포는 **전체 시스템을 한 번에 교체**하는 전략으로, 모든 기능이 완성된 시점에 맞춰 **프론트엔드, 백엔드, AI 서버 등 전체 애플리케이션을 동시에 반영**하는 방식임.  
배포 이전에는 통합 테스트 및 기능 검증을 완료하며, 이후 **프로덕션 환경에 일괄 반영**함으로써 초기 MVP를 빠르게 출시할 수 있다는 특징이 있음.

---

# 2. 배포 리소스 및 아키텍처 구성도

## 2-1. 빅뱅 배포 리소스 구성

이 배포 단계에서는 각 서비스 역할에 맞게 2개의 EC2 인스턴스로 구성됨.  
AI 서버는 GCP에서 실행하며, 프론트와 백엔드 서비스는 AWS EC2에서 운영됨.

| 서비스       | 배포 위치          | 주요 구성 요소       |
|--------------|--------------------|------------------------|
| 프론트엔드    | AWS EC2 (Frontend) | **Next.js**, Nginx     |
| 백엔드 + DB  | AWS EC2 (Backend)  | Spring Boot, PostgreSQL |
| AI 서버      | GCP                | FastAPI                |

## 2-2. AWS 인프라 아키텍처 구성도
<img width="989" alt="스크린샷 2025-04-21 오후 5 53 42" src="https://github.com/user-attachments/assets/7ab4d11c-67af-4fe1-b60d-bbe7edb58c6b" />

## 2-3. 인프라 아키텍처 흐름 설명

### 💡 사용자 흐름 (User → 프론트 → 백엔드 → AI → 결과 표시)

1. 사용자가 웹 서비스에 접속하면, **Route53**을 통해 **도메인 이름 기반의 요청**이 AWS VPC 내 프론트엔드 EC2로 전달됨.
2. 프론트엔드 EC2에서는 **Nginx가 443 포트(HTTPS)**로 들어온 요청을 수신함.
3. 정적 자산 요청은 **Next.js** 앱의 3000번 포트로 프록시되어 SSR 페이지를 렌더링함.
4. 동적 요청(API)은 Nginx를 거쳐 **Reverse Proxy**를 통해 8080 포트로 전달됨. 이 포트는 백엔드(Spring Boot)가 리슨하고 있음.
5. 백엔드는 내부 DB인 **PostgreSQL(5432)**과 통신하며 요청을 처리함.
6. AI 분석 기능이 필요한 요청은 백엔드에서 외부의 **GCP FastAPI 서버**로 전달됨. (예: 이미지 생성 요청 등)
7. FastAPI는 AI 모듈과 통신하여 결과(이미지 등)를 생성하고, **AWS S3**에 저장함.
8. 백엔드는 해당 S3 객체 URL 등을 클라이언트에게 전달하고, 사용자 브라우저에서는 최종 결과를 받아 렌더링함.

### 💡 개발자 흐름 (배포 및 관리 관점)

1. 개발자는 EC2에 SSH로 직접 접근하여 애플리케이션 배포를 수행함.
2. 프론트/백엔드 모두 **수동 배포**로 관리되며, 빌드된 정적 자산과 JAR 파일이 각각 SCP방식으로 전송되어 EC2에서 압축해제 후 실행됨.
3. PostgreSQL 데이터베이스는 EC2 내에서 직접 운영되며, EC2-2 인스턴스에서 주기적으로 **S3로 백업**이 이뤄짐.
4. AI 서버는 GCP에서 독립적으로 운영되며, 결과물을 S3에 저장함으로써 **AWS와 연동**되는 구조를 유지함.

### 💡 주요 포인트 요약

- 프론트/백 모두 EC2에 배포되며, **Nginx + Reverse Proxy**를 통해 요청이 분기됨
- DB는 백엔드 EC2 내부 PostgreSQL 사용
- AI 기능은 GCP에서 독립 실행되고, 결과 이미지는 S3에 업로드됨
- Route53과 S3는 **도메인 관리 및 정적 리소스 전달**을 담당

---

# 3. 도입 배경 및 기술 스택 선정 이유

본 절에서는 Big Bang 방식의 수작업 배포 전략을 채택하게 된 기술적·운영적 배경과, 구성 요소별 설계 결정의 이유를 설명.
단기적으로 빠른 MVP 구현을 목표로 한 전략적 판단과, 장기적인 확장 및 자동화 전환을 고려한 구조적 접근을 함께 다룸.

### 🟢 프론트엔드: Next.js + Nginx

- **Next.js 선정 이유**
  - React 기반이지만 **서버 사이드 렌더링(SSR)**과 정적 페이지 빌드를 모두 지원하는 하이브리드 프레임워크
  - 빠른 페이지 로딩과 SEO 친화적인 구조 제공
  - 정적 자산 관리와 API 라우팅을 통합적으로 지원해 초기 MVP 구축에 효율적
  - 팀의 기존 React 경험을 그대로 활용할 수 있음

- **Nginx 선정 이유**
  - HTTPS 처리 및 **정적 자산 서빙**, **리버스 프록시 역할**로 구조적 분리를 실현
  - `/api` 요청은 백엔드(Spring)로 프록시, `/` 요청은 Next.js로 전달
  - 로드밸런싱, 캐시 설정 등 확장 시 고려 요소에도 강점을 가짐

→ **Next.js + Nginx 조합은 초기 개발 속도, 안정성, 분리된 아키텍처 구성을 동시에 만족시킴**

### 🟠 백엔드: Spring Boot + PostgreSQL

- **Spring Boot**
  - REST API 구성에 최적화된 프레임워크
  - 의존성 관리가 간편하고 빌드 자동화(Gradle), 테스트 도구와도 친화적
  - 팀의 백엔드 개발 경험과 가장 잘 맞는 선택지

- **PostgreSQL**
  - MySQL보다 **JSON 처리 성능이 뛰어나고**, **동시성 처리 및 트랜잭션 안정성**에 강점
  - AI 추론 결과의 복잡한 메타데이터 저장/분석에 적합
  - 오픈소스 기반이라 비용 부담 없이 운영 가능

→ **Spring Boot + PostgreSQL 조합은 안정성과 확장성을 모두 갖춘 표준적인 백엔드 구성**

### 🟣 AI 서버: FastAPI (GCP)

- **FastAPI**
  - Python 기반 경량 API 서버로, **AI 추론 처리**에 최적화됨
  - 비동기 I/O 지원으로 빠른 응답 가능
  - Swagger 문서 자동화, 타입 힌팅 등으로 개발과 유지보수 용이

- **GCP에 배포한 이유**
  - Google Cloud의 **무료 크레딧을 활용하여 GPU 인스턴스 운영** 가능
  - 비용 최적화와 고성능 추론 환경을 확보함
  - AI 서버는 독립적으로 구성되며, 결과는 S3에 저장되어 AWS와 연동됨

→ **FastAPI + GCP 조합은 AI 추론 API 특화 및 단기 운영비용 최소화 측면에서 이상적**

## 📦 아키텍처 전략 요약

- **프론트엔드**는 정적 파일 제공 및 API 프록시를 위해 Nginx로 래핑하여 EC2에 배포
- **백엔드**는 PostgreSQL과 함께 EC2 내에서 통합 운영되며, 주요 API를 담당
- **AI 서버**는 GCP에서 별도 운영되며, FastAPI로 추론 요청 처리 후 결과를 S3에 업로드

→ 각 구성 요소는 **비용, 성능, 개발 효율**의 균형을 고려하여 설계되었으며,  
단기 MVP 운영에 최적화된 구조로 구성됨.

---

# 4. 설치 및 배포 방법

## 4-1. EC2-1: 프론트

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop

# Node.js 설치
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# 코드 전송 (로컬에서 실행)
scp -r -i ~/.ssh/my-key.pem ./frontend/ ubuntu@{EC2-1-IP}:~/frontend/

# 빌드 및 실행
cd ~/frontend
cp .env.production .env.local
npm install && npm run build
nohup npm run start > frontend.log 2>&1 &
```

---

## 4-2. EC2-2: 백엔드 + PostgreSQL

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop

# Java, PostgreSQL 설치
sudo apt install openjdk-17-jdk postgresql postgresql-contrib -y
sudo systemctl enable postgresql && sudo systemctl start postgresql

# PostgreSQL 초기화
sudo -u postgres psql
# CREATE DATABASE backend_db;
# CREATE USER backend_user WITH PASSWORD 'backend_password';
# GRANT ALL PRIVILEGES ON DATABASE backend_db TO backend_user;

# 코드 전송 (로컬에서 실행)
scp -r -i ~/.ssh/my-key.pem ./backend/ ubuntu@{EC2-2-IP}:~/backend/

# 빌드 및 실행
cd ~/backend
./gradlew clean build
nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &
```

---

## 4-3. AI 서버 (GCP 인스턴스, DB 없음)

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop python3 python3-pip

# 코드 전송 (로컬에서 실행)
scp -r -i ~/.ssh/my-key.pem ./ai/ ubuntu@{GCP-IP}:~/ai/

# FastAPI 서버 실행
cd ~/ai
pip install -r requirements.txt
nohup python3 app.py > ai.log 2>&1 &
```
✅ 참고:

AI 서버는 GCP 인스턴스에서 실행되며, 자체 DB는 없고 연산 결과(예: 이미지)는 AWS S3에 업로드됨.
AI 서버는 백엔드 API의 요청을 받아 inference 결과만 반환하는 역할을 함.

---

## 4-4. 배포 체크리스트


### 1. 사전 준비 체크

- [ ] 소스코드 SCP 전송 완료 (모든 서버)
- [ ] 환경변수 설정 완료 (`.env.local`, `application.yml` 등)
- [ ] 배포 전 DB 백업 완료

### 2. 배포 과정 체크

- [ ] Build 성공 및 실행 완료
- [ ] 각 서버 프로세스 정상 실행 여부 확인 (`ps -ef | grep [프로세스명]`)
- [ ] 서비스 포트 LISTEN 상태 확인 (`netstat -tuln | grep [포트번호]`)

### 3. 배포 후 검증 체크

- [ ] 프론트엔드 페이지 로딩 테스트 (브라우저 접속)
- [ ] API 엔드포인트 접속 테스트 (`curl` 또는 Postman 사용)
- [ ] 각 서버의 DB 접속 및 쿼리 실행 테스트
- [ ] 주요 기능 동작 확인 (로그인, 데이터 조회, AI 모델 추론 등)
- [ ] 네트워크 연결성 확인 (서버 간 통신 테스트)

### 4. 롤백 준비 체크

- [ ] 이전 버전 소스코드 백업 유지
- [ ] 롤백용 실행 스크립트 준비 완료
- [ ] 롤백 책임자 지정

---

# 5. 상세 배포 절차

## 5-1. 배포 전 준비

- 클라우드 담당자는 디스코드 채널에 배포 시작 공지
- 백엔드 개발자는 PostgreSQL 백업을 수행

1. 클라우드 담당자는 디스코드 채널에 배포 시작 공지
2. 백엔드, ai 개발자는 PostgreSQL 백업 실행
   ```bash
   # EC2-2 서버에서 실행
   pg_dump -U backend_user -d backend_db -f /tmp/backup_$(date +%Y%m%d).sql
   
   # 백업 파일을 로컬 개발 환경으로 다운로드
   scp -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}:/tmp/backup_$(date +%Y%m%d).sql ./backups/
   
   # AWS S3에 백업 파일 업로드 (장기 보관용)
   aws s3 cp /tmp/backup_$(date +%Y%m%d).sql s3://mycompany-db-backups/
   ```
3. 백엔드, ai 개발자는 데이터베이스 스키마 변경 사항 검토
   ```bash
   # 스키마 변경이 필요한 경우 마이그레이션 스크립트 준비
   cat > /tmp/migration_$(date +%Y%m%d).sql << EOF
   -- 스키마 변경 SQL 구문
   ALTER TABLE users ADD COLUMN last_login TIMESTAMP;
   -- 기타 변경 사항
   EOF
   ```
4. 각 개발자는 자신의 코드 최종 점검 및 패키징

## 5-2. 프론트엔드 배포(EC2-1)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-1-IP}` | 프론트엔드 개발자 | 1분 |
| 기존 프로세스 종료 | `ps -ef \| grep node \| grep -v grep \| awk '{print $2}' \| xargs kill -9` | 프론트엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./frontend/ ubuntu@{EC2-1-IP}:~/frontend/` | 프론트엔드 개발자 | 2분 |
| 환경변수 설정 | `cp .env.production .env.local` | 프론트엔드 개발자 | 1분 |
| 빌드 및 실행 | `cd ~/frontend && npm install && npm run build && nohup npm run start > frontend.log 2>&1 &` | 프론트엔드 개발자 | 3분 |
| **다운타임** | - | - | **약 5분** |

## 5-3. 백엔드 배포(EC2-2)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}` | 백엔드 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | 백엔드 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U backend_user -d backend_db -f /tmp/migration_$(date +%Y%m%d).sql` | 백엔드 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep java \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | 백엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./backend/ ubuntu@{EC2-2-IP}:~/backend/` | 백엔드 개발자 | 2분 |
| 빌드 | `cd ~/backend && ./gradlew clean build` | 백엔드 개발자 | 2-3분 |
| 실행 | `nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &` | 백엔드 개발자 | 1분 |
| DB 연결 확인 | `tail -f backend.log | grep "Database connection"` | 백엔드 개발자 | 1분 |
| **다운타임** | - | - | **약 45초** |

## 5-4. AI 서버 배포(GCP)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-3-IP}` | AI 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | AI 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U ai_user -d ai_db -f /tmp/ai_migration_$(date +%Y%m%d).sql` | AI 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep python \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | AI 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./ai/ ubuntu@{EC2-3-IP}:~/ai/` | AI 개발자 | 1-2분 |
| 의존성 설치 | `cd ~/ai && pip install -r requirements.txt` | AI 개발자 | 1-2분 |
| 실행 | `nohup python3 app.py > ai.log 2>&1 &` | AI 개발자 | 1분 |
| DB 연결 확인 | `tail -f ai.log | grep "Database"` | AI 개발자 | 1분 |
| **다운타임** | - | - | **약 30초** |

## 5-5. 배포 검증

| 검증 항목 | 방법 | 담당자 | 소요 시간 |
|----------|------|--------|----------|
| 프론트엔드 접속 | 웹브라우저로 서비스 URL 접속 | 클라우드 엔지니어 | 1분 |
| 백엔드 API 테스트 | 주요 API 엔드포인트 호출 테스트 | 백엔드 개발자 | 3분 |
| DB 연결 확인 | 백엔드 로그 확인, 간단한 CRUD 테스트 | 백엔드 개발자 | 2분 |
| AI 기능 테스트 | AI 추론 API 호출 테스트 | AI 개발자 | 3분 |
| 통합 기능 테스트 | E2E 테스트 시나리오 실행 | 클라우드 엔지니어 | 5분 |

## 5-6. 롤백 계획 (문제 발생 시)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| 문제 발견 시 보고 | 디스코드 채널에 문제 내용 공유 | 문제 발견자 | 즉시 |
| 백엔드 DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/backend_backup_$(date +%Y%m%d).sql ubuntu@{EC2-2-IP}:/tmp/` | 백엔드 개발자 | 2분 |
| AI DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/ai_backup_$(date +%Y%m%d).sql ubuntu@{EC2-3-IP}:/tmp/` | AI 개발자 | 2분 |
| 백엔드 DB 복구 | `psql -U backend_user -d backend_db -f /tmp/backend_backup_$(date +%Y%m%d).sql` | 백엔드 개발자 | 5분 |
| AI DB 복구 | `psql -U ai_user -d ai_db -f /tmp/ai_backup_$(date +%Y%m%d).sql` | AI 개발자 | 5분 |
| 이전 버전 재배포 | 각 서버별 이전 버전 재배포 | 각 담당 개발자 | 15-20분 |

- 이전 버전 소스코드 재배포
- 예상 복구 소요 시간: 15~20분

## 5-7. 데이터베이스 관리 상세 절차

1. 정기 백업 계획
- **일일 백업**: 매일 새벽 3시 자동화된 스크립트로 DB 덤프 생성
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U backend_user -d backend_db -f /backups/backend/daily/backup_$(date +\%Y\%m\%d).sql
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U ai_user -d ai_db -f /backups/ai/daily/backup_$(date +\%Y\%m\%d).sql
  ```
- **주간 백업**: 매주 일요일 S3로 백업 파일 전송
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/backend/daily/ s3://mycompany-db-backups/backend/weekly/
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/ai/daily/ s3://mycompany-db-backups/ai/weekly/
  ```

2. EC2 재시작 후 데이터베이스 복구 절차
- EC2 인스턴스가 재시작된 경우
   ```bash
   # PostgreSQL 서비스 상태 확인
   sudo systemctl status postgresql
   
   # 서비스가 중지된 경우 시작
   sudo systemctl start postgresql
   
   # 데이터베이스 연결 확인
   sudo -u postgres psql -c "\l"
   ```

- 데이터베이스 손상이 발생한 경우
   ```bash
   # 손상된 DB 삭제
   sudo -u postgres psql -c "DROP DATABASE IF EXISTS mydb;"
   
   # 새 DB 생성
   sudo -u postgres psql -c "CREATE DATABASE mydb;"
   
   # 최근 백업에서 복구
   sudo -u postgres psql -d mydb -f /backups/daily/backup_$(ls -t /backups/daily/ | head -1)
   ```

- 백업 파일이 손상된 경우
   ```bash
   # S3에서 백업 파일 복원
   aws s3 cp s3://mycompany-db-backups/weekly/backup_YYYYMMDD.sql /tmp/
   
   # 복원된 파일로 데이터베이스 복구
   sudo -u postgres psql -d mydb -f /tmp/backup_YYYYMMDD.sql
   ```

3. 데이터베이스 마이그레이션 관리
- 모든 스키마 변경은 버전 관리되는 SQL 스크립트로 문서화
- 마이그레이션 실행 전후 스키마 검증 필수
  ```bash
  # 마이그레이션 전 스키마 덤프
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_before.sql
  
  # 마이그레이션 실행
  psql -U myuser -d mydb -f migration_script.sql
  
  # 마이그레이션 후 스키마 덤프 및 비교
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_after.sql
  diff /tmp/schema_before.sql /tmp/schema_after.sql
  ```
---

### 한계 분석

| 항목 | 내용 | 구체적 사례 |
|------|------|-------------|
| 평균 배포 소요 시간 | 약 15~20분 | 3개 서버에 각각 SSH 접속 후 코드 전송, 빌드, 실행까지 평균 5-7분/서버 소요 |
| 다운타임 발생률 | 100% | 모든 배포 시 서비스 전체 중단 발생, 백엔드 재시작 시 평균 45초 다운타임 발생 |
| 배포 실패율 | 약 30%(추정) | 수동으로 명령어 입력, 각각의 파트 개발자들이 직접 scp로 파일을 옮겨야 함 |
| 복구 평균 시간 | 10~15분 | 문제 파악 5분, 수정 및 재배포 5-10분 소요 |
| 수동 작업 오류 | 월 평균 4-5회 | 잘못된 서버에 배포, 설정 파일 누락, 잘못된 버전 배포 등 |
| 롤백 시간 | 평균 12분 | 이전 버전으로 롤백 시 전체 프로세스 반복 필요 |
| 배포 기록 관리 | 수동 문서화 | 배포 이력, 변경사항이 개발자의 메모에 의존 |

### 예상되는 문제점

1. **사용자 증가 시 다운타임 영향 확대:** 현재 사용자 수 기준으로는 영향이 제한적이나, 사용자 수가 많아지면 UX에 영향을 줄 수 있음
2. **배포 빈도 증가 시 운영 부담 급증:** 주 5회 이상 배포 시 수작업 배포에 따른 운영 부담 급증 예상
3. **확장성 한계:** 현재 EC2 3대로 운영 중이나, 사용자 증가 혹은 확장으로 인스턴스 수 증가 시 수작업 배포로는 관리 불가능

### 현황 요약

서비스는 일평균 예상 사용자 최대 150명, 일일 배포 1-2회 수준으로 수작업 배포로도 운영에 큰 문제는 없으나, 배포 시 약 45초간의 서비스 중단과 높은 배포 실패율은 사용자 경험과 개발 생산성에 부정적 영향을 미치고 있습니다.

---

##  플로우차트 (예시)

```mermaid
graph TD
A[개발 완료] --> B[EC2 SSH 접속]
B --> C[SCP로 소스코드 전송]
C --> D[Build & 실행]
D --> E[포트 오픈 확인]
E --> F[로그 확인 및 점검]
F --> G[배포 완료]
```

---

##  수작업 vs 자동화 비교

| 항목 | 수작업 배포 | 자동화 배포 |
|------|-------------|-------------|
| 배포 속도 | 느림 (10~20분) | 빠름 (수초~수분) |
| 다운타임 | 필연적 존재 | 무중단 가능 |
| 실수 발생 | 사람에 의존, 잦음 | 자동 검증으로 최소화 |
| 재현성 | 낮음 | 높음 (스크립트 기반) |
| 확장성 | 없음 | 컨테이너, 다중 노드 확장 가능 |

---

## 📋 배포 절차 설명서

### 담당자 역할 및 책임

| 역할 | 담당자 | 주요 책임 | 필요 권한 |
|------|--------|---------|----------|
| 배포 책임자 | 클라우드 엔지니어 | 전체 배포 프로세스 조율, 최종 승인 | 모든 EC2 SSH 접근, AWS 콘솔 |
| 프론트엔드 배포 | 프론트엔드 개발자 | EC2-1 배포, 프론트엔드 코드 빌드 및 실행 | EC2-1 SSH 접근 |
| 백엔드 배포 | 백엔드 개발자 | EC2-2 배포, 백엔드 코드 빌드 및 실행, DB 관리 | EC2-2 SSH 접근 |
| AI 서버 배포 | AI 개발자 | EC2-3 배포, AI 모델 및 서버 코드 실행 | EC2-3 SSH 접근 |

### 배포 일정 및 소요 시간

| 단계 | 구체적 작업 내용 | 예상 소요 시간 | 담당자 |
|------|----------------|--------------|--------|
| 배포 공지 | 팀 채널에 배포 일정 및 내용 안내 | 5분 | 클라우드 엔지니어 |
| DB 백업 | PostgreSQL 데이터 덤프 생성 및 백업 저장 | 5분 | 백엔드 개발자 |
| 코드 빌드 준비 | 코드 패키징 및 환경변수 설정 확인 | 5분 | 모든 개발자 |
| 각 서버 배포 | 3개 EC2에 병렬로 코드 전송 및 빌드 수행 | 10분 | 각 담당 개발자 |
| 서비스 재시작 | 각 서버 프로세스 재시작 및 구동 확인 | 5분 | 각 담당 개발자 |
| 배포 검증 | 주요 기능 테스트 및 모니터링 | 10분 | 모든 개발자 |
| **총 소요 시간** | **전체 배포 프로세스 (병렬 작업 포함)** | **약 20-25분** | - |

# 상세 배포 절차

#### 1. 배포 전 준비 (배포 당일 오전 9:30)

- 명령어를 자신의 환경에 맞게 수정해서 사용하세요.

1. 클라우드 담당자는 디스코드 채널에 배포 시작 공지
2. 백엔드, ai 개발자는 PostgreSQL 백업 실행
   ```bash
   # EC2-2 서버에서 실행
   pg_dump -U backend_user -d backend_db -f /tmp/backup_$(date +%Y%m%d).sql
   
   # 백업 파일을 로컬 개발 환경으로 다운로드
   scp -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}:/tmp/backup_$(date +%Y%m%d).sql ./backups/
   
   # AWS S3에 백업 파일 업로드 (장기 보관용)
   aws s3 cp /tmp/backup_$(date +%Y%m%d).sql s3://mycompany-db-backups/
   ```
3. 백엔드, ai 개발자는 데이터베이스 스키마 변경 사항 검토
   ```bash
   # 스키마 변경이 필요한 경우 마이그레이션 스크립트 준비
   cat > /tmp/migration_$(date +%Y%m%d).sql << EOF
   -- 스키마 변경 SQL 구문
   ALTER TABLE users ADD COLUMN last_login TIMESTAMP;
   -- 기타 변경 사항
   EOF
   ```
4. 각 개발자는 자신의 코드 최종 점검 및 패키징

#### 2. 프론트엔드 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-1-IP}` | 프론트엔드 개발자 | 1분 |
| 기존 프로세스 종료 | `ps -ef \| grep node \| grep -v grep \| awk '{print $2}' \| xargs kill -9` | 프론트엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./frontend/ ubuntu@{EC2-1-IP}:~/frontend/` | 프론트엔드 개발자 | 2분 |
| 환경변수 설정 | `cp .env.production .env.local` | 프론트엔드 개발자 | 1분 |
| 빌드 및 실행 | `cd ~/frontend && npm install && npm run build && nohup npm run start > frontend.log 2>&1 &` | 프론트엔드 개발자 | 3분 |
| **다운타임** | - | - | **약 5분** |

#### 3. 백엔드 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}` | 백엔드 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | 백엔드 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U backend_user -d backend_db -f /tmp/migration_$(date +%Y%m%d).sql` | 백엔드 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep java \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | 백엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./backend/ ubuntu@{EC2-2-IP}:~/backend/` | 백엔드 개발자 | 2분 |
| 빌드 | `cd ~/backend && ./gradlew clean build` | 백엔드 개발자 | 2-3분 |
| 실행 | `nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &` | 백엔드 개발자 | 1분 |
| DB 연결 확인 | `tail -f backend.log | grep "Database connection"` | 백엔드 개발자 | 1분 |
| **다운타임** | - | - | **약 45초** |

#### 4. AI 서버 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-3-IP}` | AI 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | AI 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U ai_user -d ai_db -f /tmp/ai_migration_$(date +%Y%m%d).sql` | AI 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep python \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | AI 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./ai/ ubuntu@{EC2-3-IP}:~/ai/` | AI 개발자 | 1-2분 |
| 의존성 설치 | `cd ~/ai && pip install -r requirements.txt` | AI 개발자 | 1-2분 |
| 실행 | `nohup python3 app.py > ai.log 2>&1 &` | AI 개발자 | 1분 |
| DB 연결 확인 | `tail -f ai.log | grep "Database"` | AI 개발자 | 1분 |
| **다운타임** | - | - | **약 30초** |

#### 5. 배포 검증

| 검증 항목 | 방법 | 담당자 | 소요 시간 |
|----------|------|--------|----------|
| 프론트엔드 접속 | 웹브라우저로 서비스 URL 접속 | 클라우드 엔지니어 | 1분 |
| 백엔드 API 테스트 | 주요 API 엔드포인트 호출 테스트 | 백엔드 개발자 | 3분 |
| DB 연결 확인 | 백엔드 로그 확인, 간단한 CRUD 테스트 | 백엔드 개발자 | 2분 |
| AI 기능 테스트 | AI 추론 API 호출 테스트 | AI 개발자 | 3분 |
| 통합 기능 테스트 | E2E 테스트 시나리오 실행 | 클라우드 엔지니어 | 5분 |

#### 6. 롤백 계획 (문제 발생 시)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| 문제 발견 시 보고 | 디스코드 채널에 문제 내용 공유 | 문제 발견자 | 즉시 |
| 백엔드 DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/backend_backup_$(date +%Y%m%d).sql ubuntu@{EC2-2-IP}:/tmp/` | 백엔드 개발자 | 2분 |
| AI DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/ai_backup_$(date +%Y%m%d).sql ubuntu@{EC2-3-IP}:/tmp/` | AI 개발자 | 2분 |
| 백엔드 DB 복구 | `psql -U backend_user -d backend_db -f /tmp/backend_backup_$(date +%Y%m%d).sql` | 백엔드 개발자 | 5분 |
| AI DB 복구 | `psql -U ai_user -d ai_db -f /tmp/ai_backup_$(date +%Y%m%d).sql` | AI 개발자 | 5분 |
| 이전 버전 재배포 | 각 서버별 이전 버전 재배포 | 각 담당 개발자 | 15-20분 |

#### 7. 데이터베이스 관리 상세 절차

##### 7.1 정기 백업 계획
- **일일 백업**: 매일 새벽 3시 자동화된 스크립트로 DB 덤프 생성
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U backend_user -d backend_db -f /backups/backend/daily/backup_$(date +\%Y\%m\%d).sql
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U ai_user -d ai_db -f /backups/ai/daily/backup_$(date +\%Y\%m\%d).sql
  ```
- **주간 백업**: 매주 일요일 S3로 백업 파일 전송
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/backend/daily/ s3://mycompany-db-backups/backend/weekly/
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/ai/daily/ s3://mycompany-db-backups/ai/weekly/
  ```

##### 7.2 EC2 재시작 후 데이터베이스 복구 절차
1. EC2 인스턴스가 재시작된 경우
   ```bash
   # PostgreSQL 서비스 상태 확인
   sudo systemctl status postgresql
   
   # 서비스가 중지된 경우 시작
   sudo systemctl start postgresql
   
   # 데이터베이스 연결 확인
   sudo -u postgres psql -c "\l"
   ```

2. 데이터베이스 손상이 발생한 경우
   ```bash
   # 손상된 DB 삭제
   sudo -u postgres psql -c "DROP DATABASE IF EXISTS mydb;"
   
   # 새 DB 생성
   sudo -u postgres psql -c "CREATE DATABASE mydb;"
   
   # 최근 백업에서 복구
   sudo -u postgres psql -d mydb -f /backups/daily/backup_$(ls -t /backups/daily/ | head -1)
   ```

3. 백업 파일이 손상된 경우
   ```bash
   # S3에서 백업 파일 복원
   aws s3 cp s3://mycompany-db-backups/weekly/backup_YYYYMMDD.sql /tmp/
   
   # 복원된 파일로 데이터베이스 복구
   sudo -u postgres psql -d mydb -f /tmp/backup_YYYYMMDD.sql
   ```

##### 7.3 데이터베이스 마이그레이션 관리
- 모든 스키마 변경은 버전 관리되는 SQL 스크립트로 문서화
- 마이그레이션 실행 전후 스키마 검증 필수
  ```bash
  # 마이그레이션 전 스키마 덤프
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_before.sql
  
  # 마이그레이션 실행
  psql -U myuser -d mydb -f migration_script.sql
  
  # 마이그레이션 후 스키마 덤프 및 비교
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_after.sql
  diff /tmp/schema_before.sql /tmp/schema_after.sql
  ```

---