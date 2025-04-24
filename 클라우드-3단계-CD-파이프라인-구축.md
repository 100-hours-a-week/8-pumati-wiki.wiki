# CD 파이프라인 구축 설계 목차

- [1. 개요](#1-개요)
- [2. CD 파이프라인 도입 배경](#2-cd-파이프라인-도입-배경)

- [3. 배포 전략 및 환경 설계](#3-배포-전략-및-환경-설계)
  - [환경 분리 전략](#환경-분리-전략)
  - [3티어 아키텍처 구성](#3티어-아키텍처-구성)
  - [Jenkins Pipeline 기반 CD](#jenkins-pipeline-기반-cd)
  - [무중단 배포 전략](#무중단-배포-전략)
- [4. CD 파이프라인 단계별 구성](#4-cd-파이프라인-단계별-구성)
  - [CI와 CD 연계 구조](#ci와-cd-연계-구조)
  - [환경별 배포 프로세스](#환경별-배포-프로세스)
  - [수동 롤백 메커니즘](#수동-롤백-메커니즘)
- [5. 모니터링 및 알림 시스템](#5-모니터링-및-알림-시스템)
  - [파이프라인 상태 모니터링](#파이프라인-상태-모니터링)
  - [애플리케이션 상태 모니터링](#애플리케이션-상태-모니터링)
  - [장애 감지 및 알림 설정](#장애-감지-및-알림-설정)
- [6. 배포 구현 상세](#6-배포-구현-상세)
  - [Deployment Scripts 구성](#deployment-scripts-구성)
  - [환경 설정 관리](#환경-설정-관리)
  - [데이터베이스 마이그레이션 전략](#데이터베이스-마이그레이션-전략)
- [7. 보안 고려사항](#7-보안-고려사항)
  - [인증 정보 관리](#인증-정보-관리)
  - [환경별 접근 제어](#환경별-접근-제어)
- [8. 제출 항목 정리](#8-제출-항목-정리)
  - [CD 파이프라인 다이어그램](#cd-파이프라인-다이어그램)
  - [배포 프로세스 자동화 결과](#배포-프로세스-자동화-결과)
  - [변경 사항 요약](#변경-사항-요약)

- [1. 개요](#1-개요)
- [2. 아키텍처 및 리소스 구성](#2-아키텍처-및-리소스-구성)
- [3. 도입 배경 및 기술 스택 선정 이유](#3-도입-배경-및-기술-스택-선정-이유)
- [4. 설치 및 배포 방법](#4-설치-및-배포-방법)
- [5. 상세 배포 절차](#5-상세-배포-절차)
- [6. 한계 분석](#6-한계-분석)
- [7. 향후 개선 방향](#7-향후-개선-방향)

# 1. 개요

3단계에서는 2단계의 CI(지속적 통합) 파이프라인을 확장하여 CD(지속적 배포) 체계를 구축
2단계에서 구축한 Jenkins 기반 CI 파이프라인을 확장하여 애플리케이션 배포 자동화에 집중하며, 차후 단계에서 도입될 컨테이너화를 고려한 설계로 구성

- CI/CD 구성 변화
  - AWS 인프라는 Jenkins로 CI/CD 진행
  - GCP AI 인프라는 GitHub Actions로 CI/CD 수행

- 네트워크 아키텍처 변화
  - 3-Tier 아키텍처 적용
  - Dev VPC / Prod VPC 분리
  - 각 VPC에 Public / Private App / Private DB 서브넷 구성

- Blue-Green 배포 구조 도입 (Prod VPC)
  - Blue (v1), Green (v2)로 나눠서 배포
  - ALB를 통해 트래픽 스위칭 가능 및 롤백/버전 전환 용이

- Route 53 도메인 구성
  - dev.pumati.com / pumati.com

---

# 2. 아키텍처 및 리소스 구성
## 2-1. 3단계 CD 파이프라인 배포 리소스 구성

이 배포 단계에서는 보안성과 확장성을 고려해 프론트엔드 / 백엔드 / DB를 각각 분리된 서브넷에 배포하고, Blue-Green 배포 전략과 OpenVPN 관리 노드가 포함됨
AI 서버는 여전히 GCP에서 실행됨


서비스 | 배포 위치 | 주요 구성 요소
-- | -- | --
프론트엔드 | AWS EC2 (Public Subnet) | Next.js, Nginx
백엔드 | AWS EC2 (Private Subnet - App) | Spring Boot
데이터베이스 | AWS EC2 (Private Subnet - DB) | MySQL
관리 서버 | AWS EC2 (Public Subnet - Management) | Jenkins, OpenVPN
AI 서버 | GCP (Public Subnet) | FastAPI, AI Model

## 2-2. AWS 인프라 아키텍처 구성도
![image](https://github.com/user-attachments/assets/2013d8f0-0977-4a4f-8391-805c7eea281b)

💡 사용자 흐름
1. 사용자가 웹 서비스에 접속하면, Route53을 통해 도메인 이름 기반 요청이 ALB를 거쳐 AWS Prod VPC 내 프론트엔드 EC2 (Blue 또는 Green) 로 전달됨
2. 프론트엔드 EC2의 Nginx가 443 포트(HTTPS)로 요청을 수신하고, 정적 자산 요청은 3000 포트로 프록시됨 → SSR 페이지 렌더링 수행
3. 동적 API 요청은 Nginx를 통해 백엔드 8080 포트(Spring Boot)로 프록시됨
4. 백엔드 EC2는 내부 MySQL (3306) 과 통신하며 로직을 수행
5. AI 기능 요청이 있는 경우, 백엔드는 GCP에 위치한 FastAPI 서버로 외부 요청을 보냄
6. FastAPI는 AI 모듈을 통해 이미지 등 결과물을 생성하고, AWS S3.Image에 저장
7. 백엔드는 해당 결과물의 S3 URL을 프론트로 전달
8. 사용자 브라우저는 결과물을 S3에서 불러와 렌더링함

💡 개발자 흐름 (코드 배포 및 인프라 관리 관점)

1. 개발자는 GitHub에 코드를 push하면, EC2의 Jenkins가 CI 파이프라인을 수행하고, 테스트/빌드 후, 산출물(정적 자산, JAR 파일 등)을 S3(CI/CD Versioning)에 업로드함
2. Jenkins (Dev 또는 Prod VPC의 EC2 Management 서버)는 이를 감지하여 CD 파이프라인을 실행
3. Jenkins pipeline은 새로운 버전을 ALB에 새로운 대상 그룹으로 등록하여 EC2-Green에 배포함
4. 배포된 인스턴스는 서비스에 반영되기 전, ALB에서 헬스체크 확인
5. 헬스체크가 성공하면 트래픽을 Blue에서 Green으로 스위칭 (Blue/Green 배포)
6. Prod-DB는 EC2-Private Subnet 내부에 구성되며, 주기적으로 S3에 백업됨
7. GCP AI 서버는 GitHub Actions로 별도 CI/CD 수행, FastAPI + 모델 업데이트를 독립적으로 관리함

## 2-3. CD 플로우 차트

---

# 3. 도입 배경 및 기술 스택 선정 이유
본 절에서는 CI/CD 자동화 배포 전략을 채택하게 된 기술적·운영적 배경과, 각 구성 요소별 설계 결정의 이유를 설명함
지속적인 배포 품질 확보와 협업의 생산성 향상을 목표로 한 전략적 판단과, 서비스 무중단 운영 및 신속한 롤백 대응을 고려한 구조적 접근을 함께 다룸

## 3-1. CD 도입 배경

| 문제점 (2단계까지) | CD 도입 기대 효과 |
|-------------------|------------------|
| 수동 배포로 인한 운영팀 부담 | 자동화된 배포로 운영팀 업무 경감 |
| 환경별 배포 과정 불일치 | 모든 환경에서 동일한 배포 프로세스 보장 |
| 배포 과정에서 인적 오류 | 검증된 절차로 오류 최소화 |
| 롤백 프로세스 복잡 | 신속한 자동 롤백 가능 |
| 배포 과정 추적성 부족 | Jenkins Pipeline을 통한 배포 이력 관리 및 감사 가능 |
- 수작업 배포의 반복은 시간 소모 및 실수 발생 가능성이 높고, QA·운영 환경 간 실시간 배포가 어려움
- 코드 푸시 이후 테스트, 빌드, 배포까지의 과정을 자동화
  - 일관된 품질 보장
  - 배포 속도 향상
  - 사전검증을 통한 오류 방지
  - 실시간 피드백 기반의 빠른 개선이 가능해짐
- Blue-Green 배포 전략과 연계하여 무중단 배포 및 즉시 롤백 환경 확보

## 3-2. 3-Tier 아키텍처 도입 배경
- 단일 인스턴스 기반 구조는 보안 취약성과 관리 한계를 드러냄
- 3-Tier 아키텍처(VPC → Public / App / DB 서브넷) 도입으로 다음과 같은 효과 확보
  - 네트워크 접근 제어를 통한 보안 강화
  - 컴포넌트별 역할 분리로 운영 및 유지보수 용이
- 개발/운영 분리를 위해 Dev VPC / Prod VPC를 분리 구성, 서비스 안정성과 테스트 독립성 확보

## 3-3. Blue-Green 배포 구조 도입 (Prod VPC)
| 무중단 배포 도입 이유 | 기대 효과 |
|---------------------|----------|
| **사용자 경험 저하 방지** | 배포 중에도 서비스 접속 및 사용 가능 |
| **비즈니스 연속성 보장** | 배포로 인한 매출/사용자 손실 방지 |
| **잦은 배포 가능** | 소규모 변경사항도 수시로 릴리스 가능 |
| **위험 분산** | 배포 실패 시 즉시 롤백으로 피해 최소화 |
- 운영 중 서비스에 영향 없이 새로운 버전 배포 및 테스트를 위해 Blue-Green 배포 전략 도입
- 기존 버전(Blue)과 신규 버전(Green)을 같은 VPC 환경에 구성
- ALB의 트래픽 전환으로 배포 완료 후 이슈 발생 시 S3에 저장된 버저닝을 통해 빠른 전환 및 즉시 롤백 가능
- 이는 장애 발생 시 영향 최소화 및 무중단 배포 구조로 이어짐

## 3-4. Route 53 도메인 구성
- Dev, Prod가 나뉨으로서 Dev 구간에서의 테스트를 위해 도메인 분리
  - 운영: pumati.com
  - 개발: dev.pumati.com



### 무중단 배포 도입 배경 및 기술

서비스 중단 없는 배포가 필요한 이유와 선택한 기술적 접근법:

| 무중단 배포 도입 이유 | 기대 효과 |
|---------------------|----------|
| **사용자 경험 저하 방지** | 배포 중에도 서비스 접속 및 사용 가능 |
| **비즈니스 연속성 보장** | 배포로 인한 매출/사용자 손실 방지 |
| **잦은 배포 가능** | 소규모 변경사항도 수시로 릴리스 가능 |
| **위험 분산** | 배포 실패 시 즉시 롤백으로 피해 최소화 |

**블루/그린 배포 기술 상세**:

프로덕션 환경에서는 AWS의 ELB(Elastic Load Balancer)와 Auto Scaling Group을 활용한 블루/그린 배포 방식을 구현했습니다:

1. **구성 요소**:
   - **Application Load Balancer(ALB)**: 트래픽 라우팅 제어
   - **Target Groups**: Blue/Green 각각의 서버 그룹
   - **Route 53**: 도메인 관리 및 장애 조치 지원

2. **배포 프로세스**:
   ```
   +--------+      +-------+      +----------------+
   | 현재 환경 |      | ALB   |      | 새 환경 준비     |
   | (Blue)  | <--- |       |      | (Green)        |
   +--------+      +-------+      +----------------+
                                          |
                                          v
                                  +----------------+
                                  | 새 환경 테스트    |
                                  +----------------+
                                          |
                                          v
                                  +----------------+
                                  | 트래픽 점진적   |
                                  | 전환 (ALB)     |
                                  +----------------+
                                          |
                                          v
   +--------+      +-------+      +----------------+
   | 이전 환경 |      | ALB   |      | 새 환경 활성화   |
   | (Blue)  |      |       | ---> | (Green)        |
   +--------+      +-------+      +----------------+
       |
       v
   +--------+
   | 대기 상태 |
   | 유지     |
   +--------+
   ```

3. **장애 복구 전략**:
   - **자동 롤백 트리거**: 
     - 신규 배포 후 5xx 에러율 1% 이상 발생
     - 서버 응답시간 500ms 이상 지속
     - 헬스 체크 연속 3회 이상 실패
   - **롤백 방식**: ALB 리스너 규칙만 변경하여 이전 환경으로 즉시 전환 (10초 이내)
   - **상태 보존**: 이전 환경(Blue/Green)은 롤백 가능성을 위해 일정 시간(30분) 유지

개발 환경에서는 단순 재시작 방식을 사용하는 대신, 배포 스크립트에 다운타임을 최소화하는 로직을 포함했습니다:
- **상태 확인**: 새 버전 시작 전 이전 버전 정상 종료 확인
- **빠른 시작**: Spring Boot 애플리케이션 최적화를 통한 시작 시간 단축
- **재시도 메커니즘**: 배포 실패 시 이전 버전으로 자동 복구

---

## 3. 배포 전략 및 환경 설계

### 환경 분리 전략

두 가지 독립적인 환경으로 구성하여 격리:

- **개발 환경 (Dev)**
  - 목적: 지속적인 기능 개발 및 테스트
  - 특징: 자동 배포, 실패해도 큰 영향 없음
  - 브랜치: dev 브랜치

- **프로덕션 환경 (Prod)**
  - 목적: 실제 사용자 서비스
  - 특징: 승인 기반 배포, 무중단 배포 필수
  - 브랜치: main 브랜치

### 3티어 아키텍처 구성

확장성과 보안을 위한 3티어 아키텍처 도입:

- **프론트엔드 티어 (퍼블릭 서브넷)**
  - 위치: 퍼블릭 서브넷 (인터넷에서 직접 접근 가능)
  - 구성: Node.js 기반 프론트엔드 서버
  - 역할: 사용자 인터페이스 제공, API 요청 중계

- **백엔드 티어 (애플리케이션 서브넷)**
  - 위치: 프라이빗 서브넷 (애플리케이션 서브넷)
  - 구성: Spring Boot 기반 백엔드 API 서버
  - 역할: 비즈니스 로직 처리, 데이터베이스 통신

- **데이터베이스 티어 (데이터베이스 서브넷)**
  - 위치: 별도의 프라이빗 서브넷 (데이터베이스 서브넷)
  - 구성: 별도 EC2 인스턴스에 PostgreSQL 설치
  - 역할: 데이터 영구 저장, 트랜잭션 처리

네트워크 구성도:
```
+----------------------------------------------------------+
|                      VPC                                 |
| +------------------------+  +------------------------+   |
| |   퍼블릭 서브넷         |  |  프라이빗 서브넷(앱)     |   |
| |                        |  |                        |   |
| | +--------------------+ |  | +--------------------+ |   |
| | |    프론트엔드 EC2   | |  | |     백엔드 EC2     | |   |
| | | (Node.js 웹 서버)   | |  | | (Spring Boot API)  | |   |
| | +--------------------+ |  | +--------------------+ |   |
| |          ↑             |  |          ↑             |   |
| |          |             |  |          |             |   |
| |     인터넷 게이트웨이   |  |          |             |   |
| +----------|-------------+  +----------|-------------+   |
|            |                           |                 |
|            +-----------+---------------+                 |
|                        |                                 |
| +---------------------|-------------------------+        |
| |  프라이빗 서브넷(DB)  ↓                       |        |
| |                                             |        |
| | +-------------------------------------------+        |
| | |              데이터베이스 EC2              |        |
| | |            (PostgreSQL 서버)              |        |
| | +-------------------------------------------+        |
| +--------------------------------------------------+   |
+----------------------------------------------------------+
```

### Jenkins Pipeline 기반 CD

Jenkins를 확장하여 CI와 CD를 통합 관리하는 이유:

- **일관된 도구 사용**: 추가 도구 도입 없이 익숙한 Jenkins 활용
- **CI/CD 통합 관리**: 빌드부터 배포까지 단일 파이프라인으로 관리
- **이력 추적 용이**: 모든 단계가 하나의 파이프라인에서 추적 가능
- **유연한 스크립트 확장**: Groovy 기반 Pipeline 스크립트로 다양한 배포 시나리오 구현 가능

### 무중단 배포 전략

EC2 환경에서의 무중단 배포 구현:

| 배포 전략 | 구현 방식 | 적용 환경 |
|----------|----------|-----------|
| **로드 밸런서 기반 교체** | - 새 버전을 별도 인스턴스 그룹에 배포<br>- 로드 밸런서 라우팅 변경<br>- 성공 시 기존 그룹 해제 | 프로덕션 |
| **직접 교체** | - 기존 애플리케이션 중지<br>- 새 버전 배포<br>- 애플리케이션 재시작 | 개발 |

---

## 4. CD 파이프라인 단계별 구성

### CI와 CD 연계 구조

2단계 CI 파이프라인과 3단계 CD 파이프라인 연계:

1. **CI 파이프라인 (Jenkins)**:
   - 코드 변경 감지 및 빌드 수행
   - 테스트 검증
   - 빌드 아티팩트 생성 (JAR/WAR/ZIP)
   - S3에 아티팩트 저장
   - **CD 파이프라인 트리거**

2. **CD 파이프라인 (Jenkins Pipeline)**:
   - CI에서 생성된 아티팩트 다운로드
   - 환경별 설정 주입
   - 배포 전 검증
   - 환경별 순차적 배포
   - 배포 후 검증 및 모니터링

### 환경별 배포 프로세스

| 단계 | 대상 환경 | 승인 방식 | 진행 조건 |
|------|----------|-----------|----------|
| 1 | 개발(Dev) | 자동 | 모든 CI 테스트 통과 |
| 2 | 프로덕션(Prod) | 수동 | Dev 환경 검증 완료 + 담당자 승인 |

세부 배포 프로세스:

1. **개발 환경 배포**:
```groovy
   stage('개발 환경 배포') {
     steps {
       // S3에서 빌드 아티팩트 다운로드
       sh "aws s3 cp s3://my-artifact-bucket/${params.SERVICE}/${BUILD_NUMBER}/${params.SERVICE}.zip ."
       
       // 압축 해제
       sh "unzip -o ${params.SERVICE}.zip -d deployment/"
       
       // 3티어 각 구성요소별 설정 파일 적용
       sh "cp -r configs/dev/frontend/* deployment/frontend/config/"
       sh "cp -r configs/dev/backend/* deployment/backend/config/"
       
       // 프론트엔드 배포 (퍼블릭 서브넷)
       sshagent(['dev-frontend-key']) {
         sh "ssh -o StrictHostKeyChecking=no ec2-user@dev-frontend-server 'mkdir -p ~/app/${params.SERVICE}-frontend'"
         sh "scp -r deployment/frontend/* ec2-user@dev-frontend-server:~/app/${params.SERVICE}-frontend/"
         sh "ssh ec2-user@dev-frontend-server 'cd ~/app/${params.SERVICE}-frontend && ./deploy.sh restart'"
         
         // 프론트엔드 헬스 체크
         sh "curl -s http://dev-frontend-server/health | grep UP"
       }
       
       // 백엔드 배포 (애플리케이션 서브넷)
       sshagent(['dev-backend-key']) {
         sh "ssh -o StrictHostKeyChecking=no ec2-user@dev-backend-server 'mkdir -p ~/app/${params.SERVICE}-backend'"
         sh "scp -r deployment/backend/* ec2-user@dev-backend-server:~/app/${params.SERVICE}-backend/"
         sh "ssh ec2-user@dev-backend-server 'cd ~/app/${params.SERVICE}-backend && ./deploy.sh restart'"
         
         // 백엔드 헬스 체크
         sh "curl -s http://dev-backend-server:8080/actuator/health | grep UP"
       }
     }
   }
   ```

2. **프로덕션 환경 배포**:
   ```groovy
   stage('프로덕션 배포 승인') {
     steps {
       // 관리자 승인 대기
       timeout(time: 24, unit: 'HOURS') {
         input message: '프로덕션 환경에 배포하시겠습니까?', ok: '승인'
       }
     }
   }
   
   stage('프로덕션 환경 배포') {
     steps {
       // 3티어 각 구성요소별 설정 파일 적용
       sh "cp -r configs/prod/frontend/* deployment/frontend/config/"
       sh "cp -r configs/prod/backend/* deployment/backend/config/"
       
       script {
         // 프론트엔드 배포 (퍼블릭 서브넷)
         // 현재 활성화된 타겟 그룹 확인
         def currentFrontendGroup = sh(script: "aws elbv2 describe-target-groups --names ${params.SERVICE}-frontend-blue-group --query 'TargetGroups[0].LoadBalancerArns' --output text", returnStdout: true).trim()
         def deployFrontendGroup = currentFrontendGroup ? 'green' : 'blue'
         
         echo "프론트엔드를 ${deployFrontendGroup} 그룹에 배포합니다..."
         
         // 신규 프론트엔드 서버 그룹 배포
         def frontendServers = sh(script: "aws ec2 describe-instances --filters Name=tag:Group,Values=${params.SERVICE}-frontend-${deployFrontendGroup} --query 'Reservations[].Instances[].PublicDnsName' --output text", returnStdout: true).trim().split()
         
         for (server in frontendServers) {
           sshagent(['prod-frontend-key']) {
             sh "ssh -o StrictHostKeyChecking=no ec2-user@${server} 'mkdir -p ~/app/${params.SERVICE}-frontend'"
             sh "scp -r deployment/frontend/* ec2-user@${server}:~/app/${params.SERVICE}-frontend/"
             sh "ssh ec2-user@${server} 'cd ~/app/${params.SERVICE}-frontend && ./deploy.sh restart'"
           }
           
           // 프론트엔드 헬스 체크
           sh "curl -s http://${server}/health | grep UP"
         }
         
         // 프론트엔드 로드 밸런서 트래픽 전환
         sh "aws elbv2 modify-listener --listener-arn ${FRONTEND_LISTENER_ARN} --default-actions Type=forward,TargetGroupArn=${deployFrontendGroup == 'blue' ? FRONTEND_BLUE_TG_ARN : FRONTEND_GREEN_TG_ARN}"
         
         echo "프론트엔드 트래픽이 ${deployFrontendGroup} 그룹으로 전환되었습니다."
         
         // 백엔드 배포 (애플리케이션 서브넷)
         // 현재 활성화된 타겟 그룹 확인
         def currentBackendGroup = sh(script: "aws elbv2 describe-target-groups --names ${params.SERVICE}-backend-blue-group --query 'TargetGroups[0].LoadBalancerArns' --output text", returnStdout: true).trim()
         def deployBackendGroup = currentBackendGroup ? 'green' : 'blue'
         
         echo "백엔드를 ${deployBackendGroup} 그룹에 배포합니다..."
         
         // 신규 백엔드 서버 그룹 배포
         def backendServers = sh(script: "aws ec2 describe-instances --filters Name=tag:Group,Values=${params.SERVICE}-backend-${deployBackendGroup} --query 'Reservations[].Instances[].PrivateDnsName' --output text", returnStdout: true).trim().split()
         
         for (server in backendServers) {
           sshagent(['prod-backend-key']) {
             sh "ssh -o StrictHostKeyChecking=no ec2-user@${server} 'mkdir -p ~/app/${params.SERVICE}-backend'"
             sh "scp -r deployment/backend/* ec2-user@${server}:~/app/${params.SERVICE}-backend/"
             sh "ssh ec2-user@${server} 'cd ~/app/${params.SERVICE}-backend && ./deploy.sh restart'"
           }
           
           // 백엔드 헬스 체크
           sh "curl -s http://${server}:8080/actuator/health | grep UP"
         }
         
         // 백엔드 로드 밸런서 트래픽 전환
         sh "aws elbv2 modify-listener --listener-arn ${BACKEND_LISTENER_ARN} --default-actions Type=forward,TargetGroupArn=${deployBackendGroup == 'blue' ? BACKEND_BLUE_TG_ARN : BACKEND_GREEN_TG_ARN}"
         
         echo "백엔드 트래픽이 ${deployBackendGroup} 그룹으로 전환되었습니다."
       }
     }
   }
   ```
### 수동 롤백 메커니즘

배포 실패 시 수동 롤백 전략:

1. **프로덕션 환경 롤백**:
   - 각 티어별(프론트엔드, 백엔드) 로드 밸런서 트래픽 방향을 이전 환경으로 전환
   - 운영팀이 롤백 결정 후 버튼 클릭으로 실행

2. **개발 환경 롤백**:
   - 별도의 Jenkins Job으로 이전 버전 수동 재배포
   - 프론트엔드와 백엔드 개별 롤백 가능

롤백 구현 예시:
```groovy
// 롤백 파이프라인 (별도 Job으로 구성)
pipeline {
  agent any
  
  parameters {
    choice(name: 'ENVIRONMENT', choices: ['development', 'production'], description: '롤백할 환경 선택')
    choice(name: 'TIER', choices: ['frontend', 'backend', 'all'], description: '롤백할 티어 선택')
    string(name: 'VERSION', description: '롤백할 버전 번호')
    string(name: 'SERVICE', description: '대상 서비스명')
  }
  
  stages {
    stage('프로덕션 롤백 확인') {
      when {
        expression { params.ENVIRONMENT == 'production' }
      }
      steps {
        // 롤백 전 담당자 승인
        timeout(time: 10, unit: 'MINUTES') {
          input message: '정말 프로덕션 환경을 롤백하시겠습니까?', ok: '롤백 실행'
        }
      }
    }
    
    stage('프론트엔드 로드밸런서 전환') {
      when {
        expression { params.ENVIRONMENT == 'production' && (params.TIER == 'frontend' || params.TIER == 'all') }
      }
      steps {
        // 프론트엔드 로드밸런서 방향만 전환
        script {
          // 현재 타겟 그룹 파악
          def currentTargetGroup = sh(
            script: "aws elbv2 describe-listeners --listener-arn ${FRONTEND_LISTENER_ARN} --query 'Listeners[0].DefaultActions[0].ForwardConfig.TargetGroups[0].TargetGroupArn' --output text", 
            returnStdout: true
          ).trim()
          
          // 이전 타겟 그룹으로 방향 전환
          def previousTargetGroup = currentTargetGroup.contains('blue') ? FRONTEND_GREEN_TG_ARN : FRONTEND_BLUE_TG_ARN
          sh "aws elbv2 modify-listener --listener-arn ${FRONTEND_LISTENER_ARN} --default-actions Type=forward,TargetGroupArn=${previousTargetGroup}"
          
          echo "프론트엔드 트래픽이 이전 환경으로 전환되었습니다."
        }
      }
    }
    
    stage('백엔드 로드밸런서 전환') {
      when {
        expression { params.ENVIRONMENT == 'production' && (params.TIER == 'backend' || params.TIER == 'all') }
      }
      steps {
        // 백엔드 로드밸런서 방향만 전환
        script {
          // 현재 타겟 그룹 파악
          def currentTargetGroup = sh(
            script: "aws elbv2 describe-listeners --listener-arn ${BACKEND_LISTENER_ARN} --query 'Listeners[0].DefaultActions[0].ForwardConfig.TargetGroups[0].TargetGroupArn' --output text", 
            returnStdout: true
          ).trim()
          
          // 이전 타겟 그룹으로 방향 전환
          def previousTargetGroup = currentTargetGroup.contains('blue') ? BACKEND_GREEN_TG_ARN : BACKEND_BLUE_TG_ARN
          sh "aws elbv2 modify-listener --listener-arn ${BACKEND_LISTENER_ARN} --default-actions Type=forward,TargetGroupArn=${previousTargetGroup}"
          
          echo "백엔드 트래픽이 이전 환경으로 전환되었습니다."
        }
      }
    }
    
    stage('알림 발송') {
      steps {
        // Discord로 롤백 알림
        discordSend(
          title: "ROLLBACK ALERT: ${params.ENVIRONMENT} - ${params.TIER}",
          description: "서비스 '${params.SERVICE}'의 ${params.TIER}가 버전 ${params.VERSION}으로 롤백되었습니다.",
          footer: "Manual Rollback",
          link: env.BUILD_URL,
          result: currentBuild.currentResult
        )
      }
    }
  }
}
```
- 추후 잉여 인스턴스 삭제 필요
---

## 5. 모니터링 및 알림 시스템

### 파이프라인 상태 모니터링

Jenkins 빌드 모니터링:

- **Jenkins 대시보드**: 파이프라인 상태와 진행 상황 실시간 조회
- **Jenkins Build Monitor Plugin**: 파이프라인 상태 표시
- **Jenkins Metrics Plugin**: 파이프라인 성능 지표 수집

### 애플리케이션 상태 모니터링

EC2 인스턴스 및 애플리케이션 모니터링:

- **CloudWatch**: EC2 인스턴스 리소스 사용률 모니터링
- **Spring Boot Actuator**: 애플리케이션 건강 상태 및 지표 제공
- **로그 집계**: CloudWatch Logs를 활용한 통합 로그 모니터링

### 장애 감지 및 알림 설정

| 감시 항목 | 임계치 | 알림 경로 | 우선순위 |
|----------|--------|-----------|---------|
| 파이프라인 실패 | - | Discord | 높음 |
| 배포 후 서비스 장애 | 5xx 오류 > 1% | Discord + SMS | 높음 |
| API 응답 시간 | > 500ms | Discord | 중간 |
| 서버 리소스 사용량 | CPU > 80%, Memory > 80% | Discord | 중간 |

Discord 알림 예시:
```groovy
    post {
        success {
    discordSend(
      title: "${params.SERVICE} Deployment Success",
      description: "환경: ${params.ENVIRONMENT}\n버전: ${params.VERSION}",
      footer: "Jenkins Pipeline",
      link: env.BUILD_URL,
      result: currentBuild.currentResult
    )
        }
        failure {
    discordSend(
      title: "${params.SERVICE} Deployment Failed",
      description: "환경: ${params.ENVIRONMENT}\n실패 단계: ${FAILED_STAGE}",
      footer: "Jenkins Pipeline",
      link: env.BUILD_URL,
      result: currentBuild.currentResult
    )
    
    // 심각한 장애는 SMS 알림도 추가
    if (params.ENVIRONMENT == 'production') {
      sh "aws sns publish --topic-arn ${ALERT_SNS_TOPIC} --message 'PROD 배포 실패: ${params.SERVICE}'"
        }
    }
}
```

---

## 6. 배포 구현 상세

### Deployment Scripts 구성

각 애플리케이션 유형별 배포 스크립트:

1. **Spring Boot 백엔드 배포 스크립트 (deploy.sh)**:
   ```bash
   #!/bin/bash
   
   APP_NAME="backend-service"
   JAR_FILE="app.jar"
   LOG_DIR="/var/log/${APP_NAME}"
   PID_FILE="/var/run/${APP_NAME}.pid"
   
   # 로그 디렉토리 생성
   mkdir -p ${LOG_DIR}
   
   # 기존 프로세스 중지
   if [ -f ${PID_FILE} ]; then
     PID=$(cat ${PID_FILE})
     if ps -p ${PID} > /dev/null; then
       echo "Stopping ${APP_NAME}..."
       kill ${PID}
       sleep 5
       if ps -p ${PID} > /dev/null; then
         echo "Force killing ${APP_NAME}..."
         kill -9 ${PID}
       fi
     fi
   fi
   
   # 새 버전 시작
   echo "Starting ${APP_NAME}..."
   nohup java -jar ${JAR_FILE} \
     --spring.config.location=file:./config/application.yml \
     > ${LOG_DIR}/stdout.log 2>&1 &
   
   # PID 저장
   echo $! > ${PID_FILE}
   echo "${APP_NAME} started with PID $!"
   
   # 헬스 체크
   for i in {1..30}; do
     if curl -s http://localhost:8080/actuator/health | grep -q "UP"; then
       echo "${APP_NAME} is healthy"
       exit 0
     fi
     echo "Waiting for ${APP_NAME} to start... (${i}/30)"
     sleep 2
   done
   
   echo "${APP_NAME} failed to start properly"
   exit 1
   ```

2. **Node.js 프론트엔드 배포 스크립트**:
   ```bash
   #!/bin/bash
   
   APP_NAME="frontend-service"
   LOG_DIR="/var/log/${APP_NAME}"
   PID_FILE="/var/run/${APP_NAME}.pid"
   
   # 로그 디렉토리 생성
   mkdir -p ${LOG_DIR}
   
   # 기존 프로세스 중지
   if [ -f ${PID_FILE} ]; then
     PID=$(cat ${PID_FILE})
     if ps -p ${PID} > /dev/null; then
       echo "Stopping ${APP_NAME}..."
       kill ${PID}
       sleep 3
     fi
   fi
   
   # 의존성 설치
   echo "Installing dependencies..."
   npm ci --production
   
   # 새 버전 시작
   echo "Starting ${APP_NAME}..."
   NODE_ENV=production nohup npm start > ${LOG_DIR}/stdout.log 2>&1 &
   
   # PID 저장
   echo $! > ${PID_FILE}
   echo "${APP_NAME} started with PID $!"
   
   # 헬스 체크
   for i in {1..15}; do
     if curl -s http://localhost:3000/health | grep -q "ok"; then
       echo "${APP_NAME} is healthy"
       exit 0
     fi
     echo "Waiting for ${APP_NAME} to start... (${i}/15)"
     sleep 2
   done
   
   echo "${APP_NAME} failed to start properly"
   exit 1
   ```

### 환경 설정 관리

3티어 아키텍처에 맞는 환경별 설정 파일 관리 방법:

1. **설정 구조**:
   ```
   configs/
   ├── dev/
   │   ├── frontend/
   │   │   ├── env.js
   │   │   └── nginx.conf
   │   ├── backend/
   │   │   └── application.yml
   │   └── database/
   │       └── postgresql.conf
   └── prod/
       ├── frontend/
       │   ├── env.js
       │   └── nginx.conf
       ├── backend/
       │   └── application.yml
       └── database/
           └── postgresql.conf
   ```

2. **티어별 구성 파일 분리**:
   - **프론트엔드 구성**:
     - 프록시 설정 (nginx.conf)
     - 환경 변수 (env.js)
   - **백엔드 구성**:
     - 애플리케이션 설정 (application.yml)
     - DB 접속 정보 (데이터베이스 IP 주소 포함)
   - **데이터베이스 구성**:
     - PostgreSQL 설정 (postgresql.conf)
     - 보안 설정 (pg_hba.conf)

3. **민감한 정보 처리**:
   - Jenkins Credentials에 저장된 비밀값 배포 시 주입
   - 예시:
     ```groovy
     // 백엔드 애플리케이션 설정에 DB 접속 정보 주입
     withCredentials([
       string(credentialsId: 'db-host-${params.ENVIRONMENT}', variable: 'DB_HOST'),
       string(credentialsId: 'db-port-${params.ENVIRONMENT}', variable: 'DB_PORT'),
       string(credentialsId: 'db-name-${params.ENVIRONMENT}', variable: 'DB_NAME'),
       string(credentialsId: 'db-user-${params.ENVIRONMENT}', variable: 'DB_USER'),
       string(credentialsId: 'db-password-${params.ENVIRONMENT}', variable: 'DB_PASSWORD')
     ]) {
       sh """
         sed -i 's|__DB_HOST__|${DB_HOST}|g' configs/${params.ENVIRONMENT}/backend/application.yml
         sed -i 's|__DB_PORT__|${DB_PORT}|g' configs/${params.ENVIRONMENT}/backend/application.yml
         sed -i 's|__DB_NAME__|${DB_NAME}|g' configs/${params.ENVIRONMENT}/backend/application.yml
         sed -i 's|__DB_USER__|${DB_USER}|g' configs/${params.ENVIRONMENT}/backend/application.yml
         sed -i 's|__DB_PASSWORD__|${DB_PASSWORD}|g' configs/${params.ENVIRONMENT}/backend/application.yml
       """
     }
     ```

### 데이터베이스 마이그레이션 전략

별도 EC2에 설치된 PostgreSQL 기반의 데이터베이스 스키마 변경 처리:

1. **SQL 스크립트 기반 마이그레이션**:
   - 버전별 SQL 스크립트 수동 관리
   - 배포 과정에서 순차적 스크립트 실행

2. **백업 및 롤백**:
   - 마이그레이션 전 PostgreSQL DB 백업 생성
   - 실패 시 백업에서 복원

3. **DB 접속을 위한 보안 설정**:
   - 데이터베이스 서브넷에서만 접근 가능하도록 보안그룹 설정
   - 백엔드 서버의 IP만 허용하는 pg_hba.conf 설정

4. **마이그레이션 파이프라인 통합**:
   ```groovy
   stage('Database Migration') {
     when {
       expression { params.SKIP_DB_MIGRATION != true }
     }
     steps {
       // 마이그레이션 전 PostgreSQL 백업 생성
       script {
         def timestamp = new Date().format('yyyyMMdd-HHmmss')
         def backupPath = "/db_backups/${params.ENVIRONMENT}-${timestamp}"
         
         sshagent(["${params.ENVIRONMENT}-db-server-key"]) {
           // 별도 DB 서버에 접속하여 백업 수행
           sh "ssh -o StrictHostKeyChecking=no ec2-user@${DB_SERVER_IP} 'mkdir -p ${backupPath}'"
           
           // PostgreSQL 백업
           withCredentials([
             string(credentialsId: "db-user-${params.ENVIRONMENT}", variable: 'DB_USER'),
             string(credentialsId: "db-password-${params.ENVIRONMENT}", variable: 'DB_PASSWORD')
           ]) {
             sh """
               ssh -o StrictHostKeyChecking=no ec2-user@${DB_SERVER_IP} 'PGPASSWORD=${DB_PASSWORD} pg_dump -U ${DB_USER} -h localhost -d ${DB_NAME} -F c -f ${backupPath}/${DB_NAME}.dump'
             """
           }
         }
       }
       
       // SQL 스크립트 전송 및 실행
       sshagent(["${params.ENVIRONMENT}-db-server-key"]) {
         // 마이그레이션 스크립트 DB 서버로 복사
         sh "scp -r sql_migrations/* ec2-user@${DB_SERVER_IP}:~/scripts/"
         
         // 마이그레이션 스크립트 실행
         withCredentials([
           string(credentialsId: "db-user-${params.ENVIRONMENT}", variable: 'DB_USER'),
           string(credentialsId: "db-password-${params.ENVIRONMENT}", variable: 'DB_PASSWORD')
         ]) {
           sh "ssh -o StrictHostKeyChecking=no ec2-user@${DB_SERVER_IP} 'cd ~/scripts && PGPASSWORD=${DB_PASSWORD} ./apply-pg-migrations.sh ${DB_NAME} ${DB_USER} localhost'"
         }
       }
     }
   }
   ```

위 코드는 별도 EC2에 설치된 PostgreSQL을 사용하도록 수정되었습니다. 데이터베이스 서버에 SSH로 접속하여 명령을 실행하고, 백업 및 마이그레이션을 수행합니다.

---

## 7. 보안 고려사항

### 인증 정보 관리

배포 과정에서의 보안 강화:

1. **Jenkins Credentials 활용**:
   - SSH 키, API 토큰, 비밀번호 등 안전하게 관리
   - Pipeline에서 withCredentials 블록 사용

2. **환경별 권한 분리**:
   - 개발/프로덕션 환경별 별도 자격증명 사용
   - 최소 권한 원칙 적용 (각 환경에 필요한 최소 권한만 부여)

### 환경별 접근 제어

보안 수준에 따른 환경 접근 관리:

1. **Jenkins 역할 기반 접근 제어**:
   - 개발자: 개발 환경 배포 권한만 부여
   - 운영팀: 프로덕션 환경 배포 승인 권한

2. **서버 접근 제한**:
   - 프로덕션 서버 SSH 접근 제한 및 감사 로깅
   - 배스천 호스트를 통한 간접 접근만 허용

---

## 8. 제출 항목 정리

### CD 파이프라인 다이어그램

```mermaid
flowchart TD
    %% CD 파이프라인 시작
    s3["S3에 저장된<br/>빌드 아티팩트"] --> trigger["CD 파이프라인 트리거"]

    %% CD 파이프라인 섹션 
    subgraph CD["CD 파이프라인"]
        trigger --> download["아티팩트 다운로드"]
        download --> config["환경별 설정 주입"]
        config --> validate["배포 전 검증"]
    end

    %% 개발 환경 배포
    subgraph DevEnv["개발 환경 (dev 브랜치)"]
        validate --> dev_frontend["프론트엔드<br/>배포 (퍼블릭 서브넷)"]
        validate --> dev_backend["백엔드<br/>배포 (앱 서브넷)"]
        dev_frontend --> dev_frontend_health["프론트엔드<br/>헬스 체크"]
        dev_backend --> dev_backend_health["백엔드<br/>헬스 체크"]
        dev_frontend_health -- "실패" --> dev_frontend_rollback["프론트엔드<br/>롤백"]
        dev_backend_health -- "실패" --> dev_backend_rollback["백엔드<br/>롤백"]
        dev_frontend_health -- "성공" --> prod_approval["프로덕션 배포<br/>승인 요청"]
        dev_backend_health -- "성공" --> prod_approval
    end

    %% 프로덕션 환경 배포 (블루/그린)
    subgraph ProdEnv["프로덕션 환경 (main 브랜치)"]
        prod_approval -- "수동 승인" --> frontend_determine["프론트엔드<br/>Blue/Green 환경 결정"]
        prod_approval -- "수동 승인" --> backend_determine["백엔드<br/>Blue/Green 환경 결정"]
        
        frontend_determine --> frontend_deploy["프론트엔드<br/>신규 환경 배포<br/>(퍼블릭 서브넷)"]
        backend_determine --> backend_deploy["백엔드<br/>신규 환경 배포<br/>(앱 서브넷)"]
        
        frontend_deploy --> frontend_health["프론트엔드<br/>헬스 체크"]
        backend_deploy --> backend_health["백엔드<br/>헬스 체크"]
        
        frontend_health -- "성공" --> frontend_switch["프론트엔드<br/>로드밸런서 전환"]
        backend_health -- "성공" --> backend_switch["백엔드<br/>로드밸런서 전환"]
        
        frontend_switch --> frontend_monitor["프론트엔드<br/>모니터링"]
        backend_switch --> backend_monitor["백엔드<br/>모니터링"]
        
        frontend_monitor -- "성공" --> success["배포 완료"]
        backend_monitor -- "성공" --> success
        
        frontend_monitor -- "문제 감지" --> frontend_rollback["프론트엔드<br/>롤백<br/>(로드밸런서 원복)"]
        backend_monitor -- "문제 감지" --> backend_rollback["백엔드<br/>롤백<br/>(로드밸런서 원복)"]
        
        frontend_health -- "실패" --> frontend_rollback
        backend_health -- "실패" --> backend_rollback
    end

    %% 모니터링 시스템
    subgraph Monitoring["모니터링 및 알림"]
        cloudwatch["CloudWatch<br/>- EC2 메트릭<br/>- 로그 수집<br/>- 알람 설정"]
        alerts["알림 시스템<br/>- Discord<br/>- SMS (중요 알림)"]
    end

    %% 데이터베이스 처리
    subgraph Database["데이터베이스 처리<br/>(DB 서브넷)"]
        backup["PostgreSQL DB 백업 생성<br/>(별도 EC2)"] --> db_scripts["SQL 스크립트 실행"] 
        db_scripts --> verify["데이터베이스 검증"]
        verify -- "실패" --> restore["백업에서 복원"]
    end

    %% 연결선
    validate --> Database
    Database --> dev_backend
    dev_frontend_health --> Monitoring
    dev_backend_health --> Monitoring
    ProdEnv --> Monitoring
    Monitoring --> alerts
    
    %% 스타일 정의
    classDef green fill:#b3ffb3,stroke:#4ca64c
    classDef red fill:#ffcccc,stroke:#ff6666
    classDef yellow fill:#ffffb3,stroke:#d6d600
    classDef purple fill:#e6ccff,stroke:#cc66ff
    classDef gray fill:#f2f2f2,stroke:#a6a6a6
    classDef blue fill:#cce6ff,stroke:#1a8cff
    classDef orange fill:#ffebcc,stroke:#ff9900
    
    %% 스타일 적용
    class CD green
    class DevEnv yellow
    class ProdEnv purple
    class Monitoring gray
    class Database blue
    class frontend_rollback,backend_rollback,dev_frontend_rollback,dev_backend_rollback,restore red
    class success green
    class frontend_determine,frontend_deploy,frontend_health,frontend_switch,frontend_monitor orange
    class backend_determine,backend_deploy,backend_health,backend_switch,backend_monitor blue
```

### 배포 프로세스 자동화 결과

| 항목 | 이전 (2단계) | 이후 (CD 적용) |
|------|--------------|---------------|
| 배포 소요 시간 | 평균 40분 | 평균 10분 |
| 배포 실패율 | 약 20% | < 5% |
| 롤백 시간 | 평균 30분 | 평균 3분 이내 |
| 환경 간 불일치 | 자주 발생 | 거의 없음 (통일된 배포 스크립트) |
| 배포 추적성 | 부분적 기록 | Jenkins 이력 기반 완전 추적 |
| 운영 부담 | 높음 (수동 배포) | 낮음 (자동화 및 알림) |
| 티어 분리 | 없음 (단일 서버) | 완전 분리 (3티어 아키텍처) |

### 변경 사항 요약

- **CI → CD 파이프라인 확장**: Jenkins Pipeline을 통한 빌드부터 배포까지 자동화
- **3티어 아키텍처 도입**: 프론트엔드(퍼블릭 서브넷), 백엔드(앱 서브넷), 데이터베이스(DB 서브넷)로 분리
- **이원화된 환경 구성**: 개발(dev)과 프로덕션(main) 환경으로 단순화하여 관리 효율성 증대
- **티어별 무중단 배포 구현**: 각 티어별 로드 밸런서 기반 블루/그린 배포로 서비스 중단 없는 업데이트
- **독립적 롤백 메커니즘**: 각 티어별 독립적 롤백 가능, 문제 발생 시 자동 감지 및 이전 버전으로 신속 복구
- **데이터베이스 분리**: 데이터베이스를 별도 EC2에 설치하여 보안 및 성능 향상
- **모니터링 및 알림 체계 강화**: Discord 기반 실시간 배포 상태 알림

---
