# CD 파이프라인 구축

## 배포 방식의 진화와 CD의 필요성

### 1단계: 수동 배포 방식의 한계
전통적인 수동 배포 방식은 다음과 같은 심각한 한계점을 가지고 있습니다:
- **인적 오류 발생 가능성**: 사람이 직접 배포하는 과정에서 실수가 발생할 확률이 높습니다.
- **반복 작업으로 인한 비효율성**: 동일한 배포 작업을 반복적으로 수행하며 시간과 인력이 낭비됩니다.
- **배포 시간 지연**: 수동 작업은 속도가 느리고, 여러 환경에 배포할 경우 시간이 기하급수적으로 증가합니다.
- **배포 일관성 부재**: 동일한 애플리케이션이라도 배포하는 사람과 시점에 따라 결과물이 달라질 수 있습니다.
- **문서화 부족**: 배포 과정이 제대로 문서화되지 않아 추후 문제 해결이 어렵습니다.

### 2단계: 스크립트 기반 자동화의 한계
스크립트를 활용한 부분적 자동화 방식은 1단계보다 발전했지만, 여전히 다음과 같은 문제점이 있습니다:
- **환경별 일관성 부족**: 개발, 테스트, 운영 환경 간 구성 차이로 인한 문제가 발생합니다.
- **스크립트 유지보수 어려움**: 시간이 지남에 따라 스크립트가 복잡해지고 관리하기 어려워집니다.
- **통합된 가시성 부족**: 배포 과정 전반을 모니터링하고 관리할 수 있는 통합된 도구가 없습니다.
- **롤백 메커니즘 취약**: 배포 실패 시 이전 상태로 안전하게 롤백하기 어렵습니다.
- **테스트 통합 부재**: 배포 과정에 자동화된 테스트가 긴밀하게 통합되지 않습니다.

이러한 1단계와 2단계 배포 방식의 한계를 극복하기 위해, 지속적 배포(CD)라는 3단계 배포 방식이 등장하게 되었습니다. CD는 위에서 언급한 모든 문제점을 해결하고, 소프트웨어 개발과 배포 과정을 더욱 효율적이고 안정적으로 만들어줍니다.

## 1. CD(지속적 배포)의 개념
- **정의**: 지속적 배포(Continuous Deployment)는 개발자의 변경사항이 테스트를 거쳐 자동으로 운영 환경에 배포되는 소프트웨어 개발 방식입니다.
- **CI와의 차이점**: CI(지속적 통합)는 코드 변경사항을 정기적으로 빌드하고 테스트하는 과정인 반면, CD는 이 과정을 넘어 실제 운영 환경에 자동으로 배포하는 단계까지 포함합니다.

## 2. CD의 필요성
- **평가자 관점**: 
  - 지속적인 배포는 소프트웨어의 품질을 높이고, 빠른 피드백을 통해 문제를 조기에 발견할 수 있습니다.
  - 코드 품질과 안정성 향상을 객관적으로 평가할 수 있습니다.
  - 개발 프로세스의 성숙도를 확인할 수 있습니다.

- **실무자 관점**: 
  - 자동화된 배포는 인적 오류를 줄이고, 배포 시간을 단축시킵니다.
  - 개발자는 배포 작업보다 코드 개발에 더 집중할 수 있습니다.
  - 더 작은 단위의 변경을 더 자주 릴리스하여 위험을 분산시킬 수 있습니다.
  - 문제 발생 시 신속한 롤백이 가능합니다.

## 3. CD 파이프라인 구성 요소
- **소스 코드 관리**: Git, GitLab, GitHub 등을 통한 버전 관리
- **빌드 자동화**: Maven, Gradle, npm 등을 활용한 빌드 프로세스
- **테스트 자동화**: 단위 테스트, 통합 테스트, 기능 테스트 등
- **품질 분석**: SonarQube 등을 통한 코드 품질 검사
- **아티팩트 저장소**: Docker Hub, Nexus, JFrog Artifactory 등
- **배포 자동화**: Kubernetes, Docker, AWS CodeDeploy 등
- **모니터링**: Prometheus, Grafana, ELK 스택 등

## 4. 설계 과제
### 4.1 CD 적용 범위 및 방법 결정
- **적용 대상 서비스 선정**:
  - 백엔드 API 서비스
  - 프론트엔드 웹 애플리케이션
  - 데이터베이스 마이그레이션

- **도구 선택 및 설정**:
  - CI/CD 플랫폼: Jenkins
  - 컨테이너화: Docker
  - 컨테이너 오케스트레이션: Kubernetes
  - 설정 관리: Git 저장소에 Infrastructure as Code로 관리

### 4.2 CD 파이프라인 설계
파이프라인의 각 단계를 정의하고, 필요한 도구와 스크립트를 설계합니다.

1. **소스 코드 체크아웃**: Git 저장소에서 최신 코드 가져오기
2. **빌드**: 소스 코드를 실행 가능한 형태로 컴파일/패키징
3. **테스트**: 자동화된 테스트 실행
4. **코드 품질 검사**: 정적 분석 도구를 통한 코드 품질 평가
5. **이미지 빌드**: Docker 이미지 생성
6. **이미지 저장**: 레지스트리에 이미지 업로드
7. **스테이징 배포**: 스테이징 환경에 애플리케이션 배포
8. **통합 테스트**: 스테이징 환경에서 E2E 테스트 실행
9. **승인 단계**: 운영 환경 배포 전 수동 승인 (필요 시)
10. **운영 환경 배포**: 실제 운영 환경에 애플리케이션 배포
11. **모니터링 및 알림**: 배포 결과 모니터링 및 알림

### 4.3 파이프라인 구성 상세화
Jenkins 파이프라인을 활용한 CD 구성 예시:

```groovy
// Jenkinsfile 예시 - CD 파이프라인 구성
pipeline {
    agent any
    
    // 환경 변수 설정
    environment {
        // Docker Hub 자격 증명 설정
        DOCKER_HUB_CREDS = credentials('docker-hub-credentials')
        // 이미지 태그로 Git 커밋 해시 사용
        IMAGE_TAG = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
        // 애플리케이션 이름 설정
        APP_NAME = 'myapp'
        // Docker 이미지 이름 설정
        DOCKER_IMAGE = "myregistry/${APP_NAME}"
    }
    
    stages {
        // 1단계: 소스 코드 체크아웃
        stage('소스 코드 체크아웃') {
            steps {
                // Git 저장소에서 소스코드 가져오기
                git branch: 'main', url: 'https://github.com/organization/project.git'
                // 체크아웃 정보 로깅
                sh 'git log -1 --pretty=%B'
            }
        }
        
        // 2단계: 애플리케이션 빌드
        stage('애플리케이션 빌드') {
            steps {
                // Maven을 사용한 빌드 (테스트 스킵)
                sh 'mvn clean package -DskipTests'
                // 빌드 결과물 확인
                sh 'ls -la target/'
            }
        }
        
        // 3단계: 테스트 실행
        stage('테스트 실행') {
            steps {
                // 단위 테스트 실행
                sh 'mvn test'
            }
            post {
                always {
                    // JUnit 테스트 결과 보고서 수집
                    junit '**/target/surefire-reports/TEST-*.xml'
                }
            }
        }
        
        // 4단계: 코드 품질 분석
        stage('코드 품질 분석') {
            steps {
                // SonarQube 정적 코드 분석 실행
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar'
                }
                // 품질 게이트 확인 (10분 타임아웃)
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        // 5단계: Docker 이미지 빌드
        stage('Docker 이미지 빌드') {
            steps {
                // Dockerfile을 사용하여 이미지 빌드
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ."
                // 최신 태그 추가
                sh "docker tag ${DOCKER_IMAGE}:${IMAGE_TAG} ${DOCKER_IMAGE}:latest"
            }
        }
        
        // 6단계: Docker 이미지 푸시
        stage('Docker 이미지 푸시') {
            steps {
                // Docker Hub 로그인
                sh "echo ${DOCKER_HUB_CREDS_PSW} | docker login -u ${DOCKER_HUB_CREDS_USR} --password-stdin"
                // 이미지 푸시 (태그 버전 + latest)
                sh "docker push ${DOCKER_IMAGE}:${IMAGE_TAG}"
                sh "docker push ${DOCKER_IMAGE}:latest"
                // 로그아웃
                sh "docker logout"
            }
        }
        
        // 7단계: 스테이징 환경 배포
        stage('스테이징 환경 배포') {
            steps {
                // Kubernetes 배포 파일의 이미지 태그 업데이트
                sh "sed -i 's|IMAGE_TAG|${IMAGE_TAG}|g' kubernetes/staging/deployment.yaml"
                // 스테이징 환경에 배포
                sh "kubectl apply -f kubernetes/staging/ --namespace=staging"
                // 배포 상태 확인
                sh "kubectl rollout status deployment/${APP_NAME} --namespace=staging"
            }
        }
        
        // 8단계: 통합 테스트
        stage('통합 테스트') {
            steps {
                // API 통합 테스트 실행
                sh "newman run integration_tests.json -e staging_environment.json"
            }
        }
        
        // 9단계: 운영 환경 배포 승인
        stage('운영 환경 배포 승인') {
            steps {
                // 운영 환경 배포 전 수동 승인 단계
                timeout(time: 24, unit: 'HOURS') {
                    input message: '운영 환경에 배포하시겠습니까?', ok: '승인'
                }
            }
        }
        
        // 10단계: 운영 환경 배포
        stage('운영 환경 배포') {
            steps {
                // Kubernetes 배포 파일의 이미지 태그 업데이트
                sh "sed -i 's|IMAGE_TAG|${IMAGE_TAG}|g' kubernetes/production/deployment.yaml"
                // 운영 환경에 배포
                sh "kubectl apply -f kubernetes/production/ --namespace=production"
                // 배포 상태 확인
                sh "kubectl rollout status deployment/${APP_NAME} --namespace=production"
            }
        }
    }
    
    // 후처리 단계
    post {
        success {
            // 성공 시 슬랙 알림
            slackSend channel: '#deployments', color: 'good', message: "✅ 배포 성공: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
        }
        failure {
            // 실패 시 슬랙 알림
            slackSend channel: '#deployments', color: 'danger', message: "❌ 배포 실패: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
        }
        always {
            // 항상 작업 공간 정리
            cleanWs()
        }
    }
}
```

## 5. CD 파이프라인 구현 전략
### 5.1 배포 전략
- **블루/그린 배포**
  - 두 개의 동일한 프로덕션 환경(블루/그린)을 유지
  - 한 환경에서 새 버전을 테스트한 후 트래픽 전환
  - 장점: 무중단 배포, 빠른 롤백 가능
  
- **카나리 배포**
  - 새 버전을 일부 사용자에게만 점진적으로 노출
  - 문제 발생 시 영향 범위 최소화
  - 장점: 위험 분산, 실제 사용자 피드백 수집 가능

- **롤링 업데이트**
  - 인스턴스를 하나씩 순차적으로 업데이트
  - Kubernetes의 기본 배포 방식
  - 장점: 리소스 효율적 사용, 간단한 구현

### 5.2 환경 분리
- **개발 환경**: 개발자가 자유롭게 테스트하는 환경
- **스테이징 환경**: 운영 환경과 유사하게 구성하여 최종 테스트를 수행
- **운영 환경**: 실제 사용자가 접근하는 환경

### 5.3 보안 고려사항
- **시크릿 관리**: Jenkins Credentials, HashiCorp Vault 등을 활용
- **취약점 스캔**: Trivy, Clair 등을 통한 컨테이너 이미지 스캔
- **정적 코드 분석**: SonarQube를 통한 보안 취약점 검사
- **권한 분리**: 각 환경별 최소 권한 원칙 적용

## 6. CD 파이프라인 모니터링 및 개선
### 6.1 모니터링 지표
- **배포 소요 시간**: 코드 변경부터 운영 반영까지 걸리는 시간
- **배포 성공률**: 실패 없이 완료되는 배포의 비율
- **롤백 빈도**: 배포 후 롤백이 필요한 비율
- **평균 복구 시간(MTTR)**: 장애 발생 시 복구까지 소요되는 시간

### 6.2 지속적 개선
- **파이프라인 성능 최적화**: 병렬 실행, 캐싱 등을 통한 속도 개선
- **테스트 커버리지 확대**: 더 많은 코드 영역을 테스트로 커버
- **자동화 범위 확장**: 수동 단계의 점진적 자동화
- **피드백 루프 단축**: 개발자에게 더 빠른 피드백 제공

## 7. 제출 항목
### 7.1 CD 파이프라인 흐름도
전체 파이프라인의 흐름을 시각적으로 표현한 다이어그램 제출:
- 각 단계와 흐름을 표시
- 환경 간 배포 과정 표현
- 자동화된 단계와 수동 승인 단계 구분

### 7.2 설계 설명 문서
각 단계의 목적과 설계 의도를 설명하는 문서 제출:
- 파이프라인 설계 의도와 목표
- 각 단계별 상세 설명
- 도구 선택 이유와 대안 검토 내용
- 구현 시 고려사항 및 제약조건

### 7.3 설정 및 스크립트 명세서
사용된 설정 파일과 스크립트의 상세 명세 제출:
- Jenkinsfile 전체 코드
- Kubernetes 배포 YAML 파일
- Docker 이미지 빌드를 위한 Dockerfile
- 기타 설정 파일 및 스크립트

### 7.4 검증 및 테스트 결과
파이프라인 검증 결과 제출:
- 테스트 환경에서의 전체 파이프라인 실행 결과
- 각 단계별 성공/실패 지표
- 개선 사항 및 향후 계획

## 8. 참고 자료
- Jenkins 공식 문서: https://www.jenkins.io/doc/
- Kubernetes 배포 전략: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Docker 공식 문서: https://docs.docker.com/
- GitOps 원칙: https://www.gitops.tech/
