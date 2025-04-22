# CI 파이프라인 구축 설계 목차

- [1. 개요](#1-개요)
- [2. 아키텍처 및 리소스 구성](#2-아키텍처-및-리소스-구성)
  - [CI 파이프라인 다이어그램](#ci-파이프라인-다이어그램)
  - [Jenkins 구성](#jenkins-구성)
- [3. 도입 배경](#3-도입-배경)
  - [Git & GitHub 도입 이유](#git--github-도입-이유)
  - [CI 도입 이유](#ci-도입-이유)
  - [레포지토리 분리 이유](#레포지토리-분리-이유)
  - [Jenkins 도입 이유](#jenkins-도입-이유)
- [4. 설치 및 배포 방법](#4-설치-및-배포-방법)
  - [Jenkins 설치 및 구성 방법](#jenkins-설치-및-구성-방법)
  - [GitHub 연동 설정](#github-연동-설정)
  - [CI/CD 플러그인 구성](#cicd-플러그인-구성)
- [5. 상세 배포 절차](#5-상세-배포-절차)
  - [브랜치 전략](#브랜치-전략)
  - [트리거 전략](#트리거-전략)
  - [레포지토리별 파이프라인 단계](#레포지토리별-파이프라인-단계)
  - [Jenkinsfile 구조 예시](#jenkinsfile-구조-예시)
  - [브랜치별 환경 설정 파일 관리](#브랜치별-환경-설정-파일-관리)
- [6. 한계 분석](#6-한계-분석)
  - [현재 파이프라인의 한계](#현재-파이프라인의-한계)
  - [보완 필요 사항](#보완-필요-사항)
- [7. 향후 개선 방향](#7-향후-개선-방향)
  - [CD 파이프라인 구축](#cd-파이프라인-구축)
  - [모니터링 및 알림 고도화](#모니터링-및-알림-고도화)
  - [테스트 자동화 확대](#테스트-자동화-확대)

# 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

## ✅ 1. 개요

2단계에서는 수작업 배포(Big Bang)의 한계를 극복하고,  
팀 단위 협업 환경에서 안정적이고 반복 가능한 **코드 통합(CI, Continuous Integration)** 체계를 구축합니다.  
이를 위해 Git, GitHub를 도입하고, CI 도구로 Jenkins를 선택하여 **자동화된 빌드, 테스트, 산출물 관리 파이프라인**을 구성합니다.

프로젝트는 **프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI)** 세 개의 독립적인 레포지토리로 분리하여 관리하고, 각 레포지토리마다 별도의 CI 파이프라인을 구성합니다.

---

## ✅ 2. 아키텍처 및 리소스 구성

### AWS 인프라 아키텍처 구성도
<img width="1064" alt="스크린샷 2025-04-22 오후 3 09 20" src="https://github.com/user-attachments/assets/586c2ca5-2caf-4419-909a-582a8382812d" />

### CI 파이프라인 다이어그램

```mermaid
graph TD
    %% 메인 트리거 이벤트
    DEV_PUSH[개발자 GitHub Push] --> |트리거| JENKINS_DETECT[Jenkins 웹훅 감지]
    PR_CREATE[Pull Request 생성/업데이트] --> |트리거| JENKINS_DETECT
    SCHED[주간 예약 빌드] --> |트리거| JENKINS_DETECT

    %% 브랜치 분기
    JENKINS_DETECT --> BRANCH_CHECK{브랜치 확인}
    BRANCH_CHECK --> |dev 브랜치| DEV_ENV[개발 환경 설정]
    BRANCH_CHECK --> |main 브랜치| PROD_ENV[프로덕션 환경 설정]

    %% 프론트엔드 CI 파이프라인 (확장)
    subgraph "프론트엔드 CI 파이프라인"
        FE_CHECKOUT[코드 체크아웃] --> FE_ENV_SETUP[환경 설정 적용]
        FE_ENV_SETUP --> FE_NPM_INSTALL[npm ci로 의존성 설치]
        FE_NPM_INSTALL --> FE_LINT[ESLint/Prettier 검사]
        FE_LINT --> |통과| FE_TEST[Jest 단위 테스트]
        FE_LINT --> |실패| FE_DISCORD_FAIL[Discord 실패 알림]
        FE_TEST --> |통과| FE_BUILD[Next.js 빌드]
        FE_TEST --> |실패| FE_DISCORD_FAIL
        FE_BUILD --> |통과| FE_ARTIFACT[S3에 빌드 산출물 저장]
        FE_BUILD --> |실패| FE_DISCORD_FAIL
        FE_ARTIFACT --> FE_DEPLOY_NOTICE[배포 중 알림 페이지 설정]
        FE_DEPLOY_NOTICE --> FE_DISCORD_SUCCESS[Discord 성공 알림]
    end

    %% 백엔드 CI 파이프라인 (확장)
    subgraph "백엔드 CI 파이프라인"
        BE_CHECKOUT[코드 체크아웃] --> BE_ENV_SETUP[환경 설정 적용]
        BE_ENV_SETUP --> BE_STATIC_ANALYSIS[SpotBugs/CheckStyle 정적 분석]
        BE_STATIC_ANALYSIS --> |통과| BE_UNIT_TEST[JUnit 단위 테스트]
        BE_STATIC_ANALYSIS --> |실패| BE_DISCORD_FAIL[Discord 실패 알림]
        BE_UNIT_TEST --> |통과| BE_INT_TEST[통합 테스트]
        BE_UNIT_TEST --> |실패| BE_DISCORD_FAIL
        BE_INT_TEST --> |통과| BE_BUILD[Gradle 빌드]
        BE_INT_TEST --> |실패| BE_DISCORD_FAIL
        BE_BUILD --> |통과| BE_SECURITY[OWASP 보안 검사]
        BE_BUILD --> |실패| BE_DISCORD_FAIL
        BE_SECURITY --> |통과| BE_ARTIFACT[S3에 JAR 파일 저장]
        BE_SECURITY --> |실패| BE_DISCORD_FAIL
        BE_ARTIFACT --> BE_DEPLOY_NOTICE[배포 중 알림 페이지 설정]
        BE_DEPLOY_NOTICE --> BE_DISCORD_SUCCESS[Discord 성공 알림]
    end

    %% AI 서버 CI 파이프라인 (확장)
    subgraph "AI 서버 CI 파이프라인"
        AI_CHECKOUT[코드 체크아웃] --> AI_ENV_SETUP[환경 설정 적용]
        AI_ENV_SETUP --> AI_PIP_INSTALL[pip으로 의존성 설치]
        AI_PIP_INSTALL --> AI_LINT[Flake8/Black 코드 검사]
        AI_LINT --> |통과| AI_TEST[pytest 단위 테스트]
        AI_LINT --> |실패| AI_DISCORD_FAIL[Discord 실패 알림]
        AI_TEST --> |통과| AI_SECURITY[Safety 보안 검사]
        AI_TEST --> |실패| AI_DISCORD_FAIL
        AI_SECURITY --> |통과| AI_DOCKER_BUILD[Docker 이미지 빌드]
        AI_SECURITY --> |실패| AI_DISCORD_FAIL
        AI_DOCKER_BUILD --> |통과| AI_DOCKER_PUSH[Docker Registry 업로드]
        AI_DOCKER_BUILD --> |실패| AI_DISCORD_FAIL
        AI_DOCKER_PUSH --> AI_DEPLOY_NOTICE[배포 중 알림 페이지 설정]
        AI_DEPLOY_NOTICE --> AI_DISCORD_SUCCESS[Discord 성공 알림]
    end

    %% 브랜치별 환경에 따른 플로우 연결
    DEV_ENV --> FE_CHECKOUT & BE_CHECKOUT & AI_CHECKOUT
    PROD_ENV --> FE_CHECKOUT & BE_CHECKOUT & AI_CHECKOUT

    %% 클린업 프로세스
    FE_DISCORD_SUCCESS & BE_DISCORD_SUCCESS & AI_DISCORD_SUCCESS --> CLEANUP[작업 공간 정리]
    FE_DISCORD_FAIL & BE_DISCORD_FAIL & AI_DISCORD_FAIL --> CLEANUP

    %% 스타일 정의
    classDef success fill:#d0f0c0,stroke:#008000,stroke-width:2px;
    classDef failure fill:#ffcccb,stroke:#ff0000,stroke-width:2px;
    classDef important fill:#add8e6,stroke:#0000ff,stroke-width:2px;

    %% 스타일 적용
    class FE_DISCORD_SUCCESS,BE_DISCORD_SUCCESS,AI_DISCORD_SUCCESS success;
    class FE_DISCORD_FAIL,BE_DISCORD_FAIL,AI_DISCORD_FAIL failure;
    class JENKINS_DETECT,BRANCH_CHECK important;
```

### Jenkins 구성

Jenkins는 CI/CD 파이프라인의 중심 서버로서, 다음과 같은 주요 구성요소로 이루어집니다:

| 구성요소 | 설명 |
|----------|------|
| 마스터 서버 | 파이프라인 작업을 관리하고 웹 인터페이스 제공 (t3.medium) |
| 플러그인 | Git, GitHub, Docker, AWS 등 다양한 도구들과 연동 |
| Jenkinsfile | 각 레포지토리에 포함된 파이프라인 정의 파일 |
| 자격 증명 저장소 | GitHub 토큰, AWS 인증 정보 등 보안 자격 증명 관리 |
| 웹훅 연동 | GitHub 이벤트 기반 자동 빌드 트리거 |
| 알림 시스템 | 빌드 결과를 Discord를 통해 실시간 공유 |

---

## ✅ 3. 도입 배경

### Git & GitHub 도입 이유

| 필요성 | 설명 |
|--------|------|
| **버전 관리** | 개발 변경 사항을 이력으로 남기고, 커밋 단위로 추적 가능 |
| **협업 병합 관리** | 병합 전 Pull Request 기반 코드 리뷰 및 테스트 가능 |
| **롤백 기반 확보** | 오류 발생 시 안정된 커밋 기준으로 되돌릴 수 있음 |
| **CI 도구 연동** | Jenkins와의 연동으로 빌드 트리거 및 상태 확인 가능 |

### CI 도입 이유

| 문제점 (1단계에서 경험) | CI 도입 기대 효과 |
|-------------------------|---------------------|
| 수동 빌드/배포 반복 | 자동화된 빌드와 테스트 |
| 테스트 누락, 실수 잦음 | 커밋 시 자동 검증 |
| 배포 기록 없음 | 빌드 로그, 실패 시 알림 |
| 빌드 환경 불일치 | 동일한 빌드 환경 확보 |

### 레포지토리 분리 이유

| 분리 전 | 분리 후 |
|---------|---------|
| 모노레포로 인한 무거운 체크아웃 | 각 파트별 독립적인 체크아웃과 빌드 |
| 모든 컴포넌트가 동시에 빌드됨 | 변경된 컴포넌트만 빌드 가능 |
| 하나의 CI 파이프라인 유지 | 각 컴포넌트에 최적화된 CI 파이프라인 |
| 전체 테스트 수행으로 CI 시간 길어짐 | 필요한 테스트만 수행하여 CI 시간 단축 |

### Jenkins 도입 이유

#### Jenkins만의 강점 (vs GitHub Actions)

| 항목 | Jenkins | GitHub Actions |
|------|---------|----------------|
| **실행 환경 통제** | EC2 위에 직접 설치, 모든 리소스 내가 설정 | GitHub runner에서 제한된 자원 |
| **고급 스크립트 구성** | `Jenkinsfile` (Groovy) 기반 조건 분기, 병렬 실행 가능 | YAML 기반으로 구조는 단순하지만 유연성 낮음 |
| **플러그인 생태계** | Slack, Discord, Docker, Helm, ArgoCD 등 1800개 이상 | Actions Marketplace 기반이나 기능은 제한적 |
| **확장성/유연성** | Helm, Kubernetes, ArgoCD 연계에 강력 | 가능은 하지만 통합 과정 제약 있음 |

> GitHub Actions도 충분히 검토했으나(추가적인 컴퓨팅 리소스 사용이 필요없다는 점이 최대 강점),  
> **장기적으로 Kubernetes, Helm, ArgoCD와의 고도화된 연계를 고려한 CI 구조 설계**가 필요했고,  
> Jenkins의 높은 커스터마이징과 유연성은 이후의 **CD 및 모니터링 파이프라인 확장성** 측면에서 강점으로 작용한다고 판단했습니다.

---

## ✅ 4. 설치 및 배포 방법

### Jenkins 설치 및 구성 방법

#### Jenkins 설치 환경 준비

Jenkins는 별도의 EC2 인스턴스에 설치하여 운영하는 것이 권장됩니다. 이는 다음과 같은 이유 때문입니다:

1. **리소스 분리**: CI/CD 작업은 자원을 많이 소모하므로 애플리케이션 서버와 분리
2. **보안**: 빌드 환경과 운영 환경의 권한 분리
3. **확장성**: 빌드 작업 증가에 따른 독립적인 스케일링 가능

| 항목 | 권장 사양 |
|------|------------|
| 인스턴스 타입 | t3.medium 이상 (2vCPU, 4GB RAM) |
| 스토리지 | 최소 30GB (SSD) |
| 운영체제 | Ubuntu 20.04 LTS |
| 네트워크 | 프라이빗 서브넷 + NAT Gateway 구성 |
| 보안그룹 | SSH(22), Jenkins(8080) 포트 오픈 |

#### Jenkins 설치 단계

1) **EC2 인스턴스 준비**

```bash
# 시스템 패키지 업데이트
sudo apt update
sudo apt upgrade -y

# Java 설치 (Jenkins 요구사항)
sudo apt install openjdk-11-jdk -y

# Java 버전 확인
java -version
```

2) **Jenkins 저장소 추가 및 설치**

```bash
# Jenkins 저장소 키 추가
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -

# Jenkins 저장소 추가
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

# 패키지 업데이트 및 Jenkins 설치
sudo apt update
sudo apt install jenkins -y

# Jenkins 서비스 시작 및 자동 시작 설정
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins

# 초기 관리자 비밀번호 확인
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

3) **방화벽 설정 (필요한 경우)**

```bash
# Jenkins 포트(8080) 오픈
sudo ufw allow 8080
sudo ufw status
```

#### 📌 Jenkins 초기 설정

1) **웹 인터페이스 접속 및 설정**

1. 웹 브라우저에서 `http://<EC2-인스턴스-IP>:8080` 접속
2. 초기 관리자 비밀번호 입력 (`/var/lib/jenkins/secrets/initialAdminPassword`에서 확인)
3. "Install suggested plugins" 선택하여 기본 플러그인 설치
4. 관리자 계정 생성 및 설정
5. Jenkins URL 설정 (기본값 사용 가능)

2) **필수 플러그인 추가 설치**

Jenkins 관리 > 플러그인 관리 > 설치 가능 탭에서 다음 플러그인 설치:

| 플러그인 | 용도 |
|---------|------|
| Git Integration | Git 저장소 연동 |
| GitHub Integration | GitHub 웹훅 및 PR 연동 |
| Blue Ocean | 향상된 CI/CD 파이프라인 UI |
| Pipeline | 파이프라인 지원 |
| Docker | Docker 빌드 및 통합 |
| AWS CLI | AWS 서비스 연동 |
| Slack/Discord Notification | 빌드 알림 |
| Credentials | 보안 자격 증명 관리 |

---

## ✅ 4. 설치 및 배포 방법

### 📌 브랜치 전략

본 프로젝트에서는 단순하면서도 효과적인 브랜치 전략을 적용합니다:

| 브랜치 | 설명 | CI 동작 |
|--------|------|---------|
| `dev` | 개발 환경 브랜치, 기능 개발이 완료된 코드 통합 | 기본 빌드, 모든 테스트 실행, 개발 환경 설정 사용 |
| `main` | 프로덕션 환경 브랜치, 배포 가능한 안정적인 코드 | 모든 빌드 및 테스트, 추가 보안 검사, 프로덕션 환경 설정 사용 |

### 📌 트리거 전략

| 이벤트 | 동작 |
|--------|------|
| `dev` 브랜치 푸시 | 개발용 빌드 + 테스트 수행 |
| `main` 브랜치 푸시 | 프로덕션용 빌드 + 테스트 + 보안 검사 수행 |
| Pull Request 생성 시 | 병합 대상 브랜치 환경으로 테스트 |
| 주간 빌드 | 매주 일요일 새벽 자동 빌드 및 테스트 검증 |

### 📦 레포지토리별 파이프라인 단계

#### 프론트엔드 (Next.js)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| Dependency Install | 의존성 설치 | npm/yarn |
| Lint | ESLint, Prettier | ESLint |
| Unit Test | Jest, React Testing Library | Jest |
| Build | 환경별 빌드 | Next.js |
| Artifact 저장 | 빌드 산출물 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

#### 백엔드 (Spring Boot)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 정적 분석 | SpotBugs, CheckStyle | Gradle 플러그인 |
| Unit Test | JUnit | JUnit |
| Integration Test | 통합 테스트 | JUnit |
| Build | Gradle 빌드 | Gradle |
| 보안 검사 | OWASP Dependency Check | OWASP |
| Artifact 저장 | JAR 파일 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

#### AI 서버 (FastAPI)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 의존성 설치 | Python 패키지 설치 | pip |
| Lint | Flake8, Black | Flake8 |
| Unit Test | pytest | pytest |
| Build | Docker 이미지 빌드 | Docker |
| 보안 검사 | Safety | Safety |
| Artifact 저장 | Docker 이미지 저장 | Docker Registry |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

### 📌 Jenkinsfile 구조 예시

#### 프론트엔드 Jenkinsfile

```groovy
pipeline {
  agent any  // 모든 Jenkins 에이전트에서 실행 가능하도록 설정
  
  triggers {
    // GitHub 저장소의 dev 또는 main 브랜치에 코드가 푸시될 때 자동으로 파이프라인 실행
    githubPush(
      branches: ['dev', 'main']  // 특정 브랜치만 CI 파이프라인 트리거하도록 제한
    )
    // GitHub Pull Request가 생성되거나 업데이트될 때 자동으로 검증 파이프라인 실행
    githubPullRequests()
    // 정기적인 빌드 스케줄링: 매주 일요일 새벽 2시에 자동 실행하여 코드 상태 검증
    cron('0 2 * * 0')  // 크론 표현식: 분 시 일 월 요일(0=일요일)
  }

  environment {
    // Discord 알림용 웹훅 URL (Jenkins Credentials에서 안전하게 관리)
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    // Node.js 버전 명시 (프로젝트 요구사항에 맞춰 설정)
    NODE_VERSION = '16'
    // npm 캐시 디렉토리 설정 (빌드 속도 향상)
    NPM_CONFIG_CACHE = '.npm'
  }

  stages {
    stage('Checkout') {
      steps {
        // GitHub 저장소에서 소스 코드 체크아웃
        // scm 변수는 Jenkins가 자동으로 제공하는 소스 코드 관리 정보
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          // 현재 브랜치에 따라 적절한 환경 변수 설정
          if (env.BRANCH_NAME == 'main') {
            // 프로덕션(main) 브랜치용 환경 변수
            env.NODE_ENV = 'production'  // Node.js 환경 설정
            env.CONFIG_ENV = 'production'  // 구성 파일 선택용 변수
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            // 개발(dev) 브랜치용 환경 변수
            env.NODE_ENV = 'development'
            env.CONFIG_ENV = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // package-lock.json 기반으로 정확한 버전의 의존성 설치
        // npm ci는 npm install보다 빠르고 일관된 설치를 보장
        sh 'npm ci'
        
        // ESLint 및 Prettier를 사용한 코드 품질 및 스타일 검사
        // 코딩 표준 준수 여부 확인
        sh 'npm run lint'
        
        // Jest 기반 단위 테스트 실행 (간소화된 버전)
        // 코드의 기능적 정확성 검증
        sh 'npm test'
      }
    }

    stage('빌드') {
      steps {
        // 환경에 맞는 설정 파일 복사 (.env.development 또는 .env.production)
        // Next.js에서 환경별 설정을 적용하기 위한 준비
        sh "cp .env.${env.CONFIG_ENV} .env.local"
        
        // Next.js 프로젝트 빌드 실행
        // 프로덕션 배포용 정적 파일 생성
        sh 'npm run build'
      }
    }

    stage('산출물 저장') {
      when {
        // dev 또는 main 브랜치일 경우에만 실행 (feature 브랜치는 제외)
        // 주요 브랜치의 빌드 결과물만 보존
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // 빌드된 정적 파일을 AWS S3에 브랜치별, 빌드 번호별로 업로드
        // 버전 관리 및 롤백 가능성을 위해 각 빌드 산출물 보존
        sh "aws s3 sync out/ s3://my-frontend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 채널에 성공 메시지 전송
      // 팀원들에게 빌드 상태 실시간 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 채널에 실패 메시지 전송
      // 즉각적인 문제 해결을 위한 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 성공 여부와 관계없이 작업 공간 정리
      // 디스크 공간 확보 및 다음 빌드를 위한 환경 정리
      cleanWs()
    }
  }
}
```

#### 백엔드 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    JAVA_HOME = tool 'JDK17'
    PATH = "${env.JAVA_HOME}/bin:${env.PATH}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.SPRING_PROFILES_ACTIVE = 'production'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.SPRING_PROFILES_ACTIVE = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // CheckStyle을 사용한 Java 코드 스타일 검사
        // 코딩 표준 준수 여부 확인 (중괄호 위치, 들여쓰기 등)
        sh './gradlew checkstyleMain'
        
        // JUnit 기반 단위 테스트 실행
        // 각 컴포넌트의 기능적 정확성 검증
        sh './gradlew test'
      }
    }

    stage('빌드') {
      steps {
        // Gradle을 사용하여 프로젝트 빌드
        // clean: 이전 빌드 산출물 제거
        // build: 컴파일 및 JAR 파일 생성
        // -x test: 테스트는 이미 실행했으므로 빌드 시 제외 (시간 절약)
        sh './gradlew clean build -x test'
      }
    }

    stage('산출물 저장') {
      when {
        // dev 또는 main 브랜치일 경우에만 실행 (feature 브랜치는 제외)
        // 주요 브랜치의 빌드 결과물만 보존
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // 빌드된 JAR 파일을 AWS S3에 저장
        // 브랜치별, 빌드 번호별로 구분하여 롤백 가능성 확보
        sh "aws s3 cp build/libs/*.jar s3://my-backend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 백엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 백엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 항상 작업 공간 정리
      cleanWs()
    }
  }
}
```

#### AI 서버 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    PYTHON_VERSION = '3.9'
    DOCKER_REGISTRY = credentials('docker-registry')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.AI_ENV = 'production'
            env.IMAGE_TAG = 'prod'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.AI_ENV = 'development'
            env.IMAGE_TAG = 'dev'
            echo '개발 환경으로 설정합니다.'
          }
        }
        // 환경별 설정 파일 복사 (.env 파일 구성)
        // 데이터베이스 연결 정보, API 키 등 환경별 설정 적용
        sh "cp config/${env.AI_ENV}.env .env"
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // 프로젝트 의존성 설치
        sh 'pip install -r requirements.txt'
        
        // 테스트 및 코드 검사용 도구 설치
        sh 'pip install pytest flake8'
        
        // Flake8을 사용한 Python 코드 스타일 검사
        // PEP 8 준수 여부 확인
        sh 'flake8 app'
        
        // pytest를 사용한 단위 테스트 실행
        // API 엔드포인트 및 비즈니스 로직 검증
        sh 'pytest'
      }
    }

    stage('Docker 빌드') {
      when {
        // dev 또는 main 브랜치일 때만 Docker 이미지 빌드
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // Dockerfile 기반으로 Docker 이미지 빌드
        sh "docker build -t ai-service:${env.IMAGE_TAG} ."
        
        // 빌드된 이미지에 레지스트리 태그 추가
        sh "docker tag ai-service:${env.IMAGE_TAG} ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }

    stage('Docker 푸시') {
      when {
        // dev 또는 main 브랜치일 때만 Docker 이미지 배포
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // Docker 레지스트리에 로그인
        // DOCKER_REGISTRY_USR, DOCKER_REGISTRY_PSW는 자격 증명에서 자동 추출
        sh 'docker login -u ${DOCKER_REGISTRY_USR} -p ${DOCKER_REGISTRY_PSW}'
        
        // 이미지를 레지스트리에 푸시 (DockerHub 또는 ECR)
        sh "docker push ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ AI 서버(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ AI 서버(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 항상 작업 공간 정리
      cleanWs()
    }
  }
}
```

#### 브랜치별 환경 설정 파일

각 레포지토리는 `dev`와 `main` 브랜치에 맞는 환경 설정 파일을 관리합니다:

##### 프론트엔드 환경 설정 파일
```
# .env.development
NEXT_PUBLIC_API_URL=https://api-dev.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api-dev.example.com

# .env.production
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api.example.com
```

##### 백엔드 환경 설정 파일
```
# application-development.properties
spring.datasource.url=jdbc:postgresql://dev-db.example.com:5432/myapp
logging.level.root=DEBUG

# application-production.properties
spring.datasource.url=jdbc:postgresql://prod-db.example.com:5432/myapp
logging.level.root=INFO
```

##### AI 서버 환경 설정 파일
```
# config/development.env
DATABASE_URL=postgresql://user:password@dev-db.example.com:5432/ai_db
LOG_LEVEL=DEBUG

# config/production.env
DATABASE_URL=postgresql://user:password@prod-db.example.com:5432/ai_db
LOG_LEVEL=INFO
```

---

## ✅ 5. 상세 배포 절차

### 📌 브랜치 전략

본 프로젝트에서는 단순하면서도 효과적인 브랜치 전략을 적용합니다:

| 브랜치 | 설명 | CI 동작 |
|--------|------|---------|
| `dev` | 개발 환경 브랜치, 기능 개발이 완료된 코드 통합 | 기본 빌드, 모든 테스트 실행, 개발 환경 설정 사용 |
| `main` | 프로덕션 환경 브랜치, 배포 가능한 안정적인 코드 | 모든 빌드 및 테스트, 추가 보안 검사, 프로덕션 환경 설정 사용 |

### 📌 트리거 전략

| 이벤트 | 동작 |
|--------|------|
| `dev` 브랜치 푸시 | 개발용 빌드 + 테스트 수행 |
| `main` 브랜치 푸시 | 프로덕션용 빌드 + 테스트 + 보안 검사 수행 |
| Pull Request 생성 시 | 병합 대상 브랜치 환경으로 테스트 |
| 주간 빌드 | 매주 일요일 새벽 자동 빌드 및 테스트 검증 |

### 📦 레포지토리별 파이프라인 단계

#### 프론트엔드 (Next.js)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| Dependency Install | 의존성 설치 | npm/yarn |
| Lint | ESLint, Prettier | ESLint |
| Unit Test | Jest, React Testing Library | Jest |
| Build | 환경별 빌드 | Next.js |
| Artifact 저장 | 빌드 산출물 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

#### 백엔드 (Spring Boot)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 정적 분석 | SpotBugs, CheckStyle | Gradle 플러그인 |
| Unit Test | JUnit | JUnit |
| Integration Test | 통합 테스트 | JUnit |
| Build | Gradle 빌드 | Gradle |
| 보안 검사 | OWASP Dependency Check | OWASP |
| Artifact 저장 | JAR 파일 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

#### AI 서버 (FastAPI)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 의존성 설치 | Python 패키지 설치 | pip |
| Lint | Flake8, Black | Flake8 |
| Unit Test | pytest | pytest |
| Build | Docker 이미지 빌드 | Docker |
| 보안 검사 | Safety | Safety |
| Artifact 저장 | Docker 이미지 저장 | Docker Registry |
| 알림 | Discord Webhook | Discord API |
| **배포 중 알림** | 배포 중임을 알리는 프론트엔드로 연결 | Nginx |

### 📌 Jenkinsfile 구조 예시

#### 프론트엔드 Jenkinsfile

```groovy
pipeline {
  agent any  // 모든 Jenkins 에이전트에서 실행 가능하도록 설정
  
  triggers {
    // GitHub 저장소의 dev 또는 main 브랜치에 코드가 푸시될 때 자동으로 파이프라인 실행
    githubPush(
      branches: ['dev', 'main']  // 특정 브랜치만 CI 파이프라인 트리거하도록 제한
    )
    // GitHub Pull Request가 생성되거나 업데이트될 때 자동으로 검증 파이프라인 실행
    githubPullRequests()
    // 정기적인 빌드 스케줄링: 매주 일요일 새벽 2시에 자동 실행하여 코드 상태 검증
    cron('0 2 * * 0')  // 크론 표현식: 분 시 일 월 요일(0=일요일)
  }

  environment {
    // Discord 알림용 웹훅 URL (Jenkins Credentials에서 안전하게 관리)
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    // Node.js 버전 명시 (프로젝트 요구사항에 맞춰 설정)
    NODE_VERSION = '16'
    // npm 캐시 디렉토리 설정 (빌드 속도 향상)
    NPM_CONFIG_CACHE = '.npm'
  }

  stages {
    stage('Checkout') {
      steps {
        // GitHub 저장소에서 소스 코드 체크아웃
        // scm 변수는 Jenkins가 자동으로 제공하는 소스 코드 관리 정보
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          // 현재 브랜치에 따라 적절한 환경 변수 설정
          if (env.BRANCH_NAME == 'main') {
            // 프로덕션(main) 브랜치용 환경 변수
            env.NODE_ENV = 'production'  // Node.js 환경 설정
            env.CONFIG_ENV = 'production'  // 구성 파일 선택용 변수
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            // 개발(dev) 브랜치용 환경 변수
            env.NODE_ENV = 'development'
            env.CONFIG_ENV = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // package-lock.json 기반으로 정확한 버전의 의존성 설치
        // npm ci는 npm install보다 빠르고 일관된 설치를 보장
        sh 'npm ci'
        
        // ESLint 및 Prettier를 사용한 코드 품질 및 스타일 검사
        // 코딩 표준 준수 여부 확인
        sh 'npm run lint'
        
        // Jest 기반 단위 테스트 실행 (간소화된 버전)
        // 코드의 기능적 정확성 검증
        sh 'npm test'
      }
    }

    stage('빌드') {
      steps {
        // 환경에 맞는 설정 파일 복사 (.env.development 또는 .env.production)
        // Next.js에서 환경별 설정을 적용하기 위한 준비
        sh "cp .env.${env.CONFIG_ENV} .env.local"
        
        // Next.js 프로젝트 빌드 실행
        // 프로덕션 배포용 정적 파일 생성
        sh 'npm run build'
      }
    }

    stage('산출물 저장') {
      when {
        // dev 또는 main 브랜치일 경우에만 실행 (feature 브랜치는 제외)
        // 주요 브랜치의 빌드 결과물만 보존
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // 빌드된 정적 파일을 AWS S3에 브랜치별, 빌드 번호별로 업로드
        // 버전 관리 및 롤백 가능성을 위해 각 빌드 산출물 보존
        sh "aws s3 sync out/ s3://my-frontend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 채널에 성공 메시지 전송
      // 팀원들에게 빌드 상태 실시간 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 채널에 실패 메시지 전송
      // 즉각적인 문제 해결을 위한 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 성공 여부와 관계없이 작업 공간 정리
      // 디스크 공간 확보 및 다음 빌드를 위한 환경 정리
      cleanWs()
    }
  }
}
```

#### 백엔드 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    JAVA_HOME = tool 'JDK17'
    PATH = "${env.JAVA_HOME}/bin:${env.PATH}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.SPRING_PROFILES_ACTIVE = 'production'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.SPRING_PROFILES_ACTIVE = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // CheckStyle을 사용한 Java 코드 스타일 검사
        // 코딩 표준 준수 여부 확인 (중괄호 위치, 들여쓰기 등)
        sh './gradlew checkstyleMain'
        
        // JUnit 기반 단위 테스트 실행
        // 각 컴포넌트의 기능적 정확성 검증
        sh './gradlew test'
      }
    }

    stage('빌드') {
      steps {
        // Gradle을 사용하여 프로젝트 빌드
        // clean: 이전 빌드 산출물 제거
        // build: 컴파일 및 JAR 파일 생성
        // -x test: 테스트는 이미 실행했으므로 빌드 시 제외 (시간 절약)
        sh './gradlew clean build -x test'
      }
    }

    stage('산출물 저장') {
      when {
        // dev 또는 main 브랜치일 경우에만 실행 (feature 브랜치는 제외)
        // 주요 브랜치의 빌드 결과물만 보존
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // 빌드된 JAR 파일을 AWS S3에 저장
        // 브랜치별, 빌드 번호별로 구분하여 롤백 가능성 확보
        sh "aws s3 cp build/libs/*.jar s3://my-backend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 백엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 백엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 항상 작업 공간 정리
      cleanWs()
    }
  }
}
```

#### AI 서버 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    PYTHON_VERSION = '3.9'
    DOCKER_REGISTRY = credentials('docker-registry')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.AI_ENV = 'production'
            env.IMAGE_TAG = 'prod'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.AI_ENV = 'development'
            env.IMAGE_TAG = 'dev'
            echo '개발 환경으로 설정합니다.'
          }
        }
        // 환경별 설정 파일 복사 (.env 파일 구성)
        // 데이터베이스 연결 정보, API 키 등 환경별 설정 적용
        sh "cp config/${env.AI_ENV}.env .env"
      }
    }

    stage('코드 검사 및 테스트') {
      steps {
        // 프로젝트 의존성 설치
        sh 'pip install -r requirements.txt'
        
        // 테스트 및 코드 검사용 도구 설치
        sh 'pip install pytest flake8'
        
        // Flake8을 사용한 Python 코드 스타일 검사
        // PEP 8 준수 여부 확인
        sh 'flake8 app'
        
        // pytest를 사용한 단위 테스트 실행
        // API 엔드포인트 및 비즈니스 로직 검증
        sh 'pytest'
      }
    }

    stage('Docker 빌드') {
      when {
        // dev 또는 main 브랜치일 때만 Docker 이미지 빌드
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // Dockerfile 기반으로 Docker 이미지 빌드
        sh "docker build -t ai-service:${env.IMAGE_TAG} ."
        
        // 빌드된 이미지에 레지스트리 태그 추가
        sh "docker tag ai-service:${env.IMAGE_TAG} ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }

    stage('Docker 푸시') {
      when {
        // dev 또는 main 브랜치일 때만 Docker 이미지 배포
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        // Docker 레지스트리에 로그인
        // DOCKER_REGISTRY_USR, DOCKER_REGISTRY_PSW는 자격 증명에서 자동 추출
        sh 'docker login -u ${DOCKER_REGISTRY_USR} -p ${DOCKER_REGISTRY_PSW}'
        
        // 이미지를 레지스트리에 푸시 (DockerHub 또는 ECR)
        sh "docker push ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }

    stage('배포 중 알림') {
      steps {
        // 유지보수 HTML 페이지 생성 (더 보기 좋은 디자인)
        sh '''
        cat > /var/www/html/maintenance.html << 'EOF'
        <!DOCTYPE html>
        <html lang="ko">
        <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>시스템 점검 중</title>
          <style>
            body {
              font-family: 'Noto Sans KR', sans-serif;
              background-color: #f8f9fa;
              display: flex;
              justify-content: center;
              align-items: center;
              height: 100vh;
              margin: 0;
            }
            .maintenance-container {
              text-align: center;
              background-color: white;
              border-radius: 10px;
              padding: 40px;
              box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
              max-width: 500px;
            }
            h1 {
              color: #343a40;
              margin-bottom: 20px;
            }
            p {
              color: #495057;
              font-size: 18px;
              line-height: 1.6;
            }
            .emoji {
              font-size: 60px;
              margin-bottom: 20px;
            }
          </style>
        </head>
        <body>
          <div class="maintenance-container">
            <div class="emoji">🛠️</div>
            <h1>점검 중입니다</h1>
            <p>더 나은 서비스를 위해 시스템 업데이트를 진행하고 있습니다.</p>
            <p>잠시 후 다시 접속해 주세요.</p>
            <p>예상 완료 시간: <span id="completion-time">약 10분 이내</span></p>
          </div>
        </body>
        </html>
        EOF
        '''
        
        // Nginx 설정 백업
        sh 'sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak'
        
        // 유지보수 모드 Nginx 설정 적용
        sh '''
        sudo tee /etc/nginx/sites-available/default > /dev/null << 'EOF'
        server {
          listen 80 default_server;
          listen [::]:80 default_server;
          
          root /var/www/html;
          index maintenance.html;
          
          server_name _;
          
          location / {
            try_files /maintenance.html =503;
            add_header Retry-After 300;
          }
        }
        EOF
        '''
        
        // Nginx 설정 문법 검사
        sh 'sudo nginx -t'
        
        // Nginx 설정 적용
        sh 'sudo systemctl reload nginx'
        
        // 배포 시작 알림
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"🔄 배포가 시작되었습니다. 서비스가 점검 모드로 전환되었습니다.\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }

  post {
    success {
      // 빌드 성공 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ AI 서버(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      // 빌드 실패 시 Discord 알림
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ AI 서버(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      // 항상 작업 공간 정리
      cleanWs()
    }
  }
}
```

#### 브랜치별 환경 설정 파일

각 레포지토리는 `dev`와 `main` 브랜치에 맞는 환경 설정 파일을 관리합니다:

##### 프론트엔드 환경 설정 파일
```
# .env.development
NEXT_PUBLIC_API_URL=https://api-dev.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api-dev.example.com

# .env.production
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api.example.com
```

##### 백엔드 환경 설정 파일
```
# application-development.properties
spring.datasource.url=jdbc:postgresql://dev-db.example.com:5432/myapp
logging.level.root=DEBUG

# application-production.properties
spring.datasource.url=jdbc:postgresql://prod-db.example.com:5432/myapp
logging.level.root=INFO
```

##### AI 서버 환경 설정 파일
```
# config/development.env
DATABASE_URL=postgresql://user:password@dev-db.example.com:5432/ai_db
LOG_LEVEL=DEBUG

# config/production.env
DATABASE_URL=postgresql://user:password@prod-db.example.com:5432/ai_db
LOG_LEVEL=INFO
```

---

## ✅ 6. 한계 분석

### 현재 파이프라인의 한계

| 한계 | 설명 |
|------|------|
| **환경 설정 관리** | 환경 설정 값이 코드에 하드코딩되어 있어 보안 위험 발생 |
| **병렬 실행 부재** | 현재는 순차적 실행으로 파이프라인 소요 시간이 긺 |
| **메모리 관리** | 빌드 서버의 메모리 부족 시 빌드 실패 가능성 |
| **통합 테스트 범위** | 컴포넌트 간 통합 테스트가 제한적임 |

### 보완 필요 사항

| 보완 사항 | 설명 |
|-----------|------|
| **보안 강화** | 비밀번호, API 키 등은 Jenkins Credentials로 관리 필요 |
| **빌드 성능 개선** | 캐싱 전략 도입으로 빌드 속도 향상 필요 |
| **테스트 범위 확대** | E2E 테스트 등 추가 테스트 도입 검토 |
| **배포 자동화** | CD 파이프라인과의 연계 구축 필요 |

---

## ✅ 7. 향후 개선 방향

### 📌 CD 파이프라인 구축

- 자동화된 배포 프로세스 구축

### 📌 모니터링 및 알림 고도화

- 빌드 실패 시 즉시 알림
- 빌드 성공 시 후속 작업 자동화

### 📌 테스트 자동화 확대

- 자동화된 테스트 프레임워크 구축

---
