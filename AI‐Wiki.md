# 품앗이(Pumati) AI Wiki

<img src="https://github.com/user-attachments/assets/af88622f-8fa0-4c8c-9cac-0da80280742d" alt="KTB_team8_logo" width="400"/>



<br><br>


## 스프린트 백로그(AI)

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| AI 기능 기획 완료 및 기술 스택(모델, 데이터 등) 확정 | 2025.03.31 - 2025.04.13 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| MVP 설계: 개발자 운세 생성 및 댓글 알바 기능의 모델 설계 완료 | 2025.04.14 - 2025.04.27 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| 🚀 MVP 개발: 개발자 운세, 댓글 알바 기능 개발 진행 및 1차 릴리즈 | 2025.04.28 - 2025.05.11 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| mvp 회고: 피드백에 따른 2차 서비스 출시 계획 수립 완료 | 2025.05.12 - 2025.05.18 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V2 설계: 노트북, 뱃지 이미지 생성 모델 설계 완료 | 2025.05.19 - 2025.06.25 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V2 개발: 노트북, 뱃지 이미지 생성 모델 설계 진행 | 2025.05.26 - 2025.06.01 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| 🚀 V2 개발: 노트북 + 뱃지 이미지 생성 모델 개발 진행 및 2차 릴리즈 | 2025.06.02 - 2025.06.15 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V2 회고: 피드백에 따른 3차 유지보수 계획 논의 완료 | 2025.06.16 - 2025.06.22 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V3 설계: 유지보수(최적화 및 성능개선) 계획 수립 완료 | 2025.06.23 - 2025.06.29 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| 🚀 V3 개발: 유지보수 진행 및 3차 릴리즈 | 2025.06.30 - 2025.07.6 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V3 회고: 사용자 피드백 수집 및 기능 보완 시작 | 2025.07.07 - 2025.07.13 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V4 설계: 사용자 피드백 기반 기능 설계 계획 수립 완료 | 2025.07.14 - 2025.07.18 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| V4 개발: 기능 개발 | 2025.07.21 - 2025.07.31 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |
| 문서화 및 최종 발표 | 2025.08.01 - 2025.08.01 | [@sunnyanna0](https://github.com/sunnyanna0) [@PHBeen](https://github.com/PHBeen) |


<br>

## 1단계 : API 명세서 작성
링크: [pumati AI API 명세서 바로가기](https://docs.google.com/spreadsheets/d/11mC2l4wSilvr1A9-pm-k6sO7oHnlzVz36EtErmSniaQ/edit?usp=sharing)


<br><br>

## 2단계: 모델 추론 성능 최적화 – AI 뱃지 생성 소요시간 줄이기.

### 최적화 목적

현재 서비스는 각 팀 프로젝트의 이미지와 상세 설명을 입력받고, 해당 텍스트를 기반으로 AI 뱃지를 생성하는 파이프라인으로 구성되어 있다. <br>이 과정에서 두 번의 추론이 발생하며, 특히 이미지→텍스트 변환, 텍스트→이미지 생성 두 단계 모두 딥러닝 모델의 자원 소모가 크고 추론 시간이 길어 사용자 경험에 부정적인 영향을 줄 수 있다. <br>모델 추론 최적화는 이 과정에서 발생하는 전체 지연(latency)을 줄이고, 서버 자원 소모를 최소화함으로써 뱃지 생성 및 노트북 이미지 생성 서비스의 실시간성과 확장성을 확보하는 데 필수적이다. 

### 모델 선정.

기준: 경량화 모델 중 성능이 좋으며, 학습이 가능한 모델.
  
- 이미지 → 텍스트 (CLIP, BLIP 등의 모델 사용 가능. 모델 미정.)  
- 텍스트 → 이미지 (Stable Diffusion 기반 모델 사용 예정)

### 최적화 도전 사항

- 2차 설계 기간동안 서빙이 가능한 AI 모델 선정
- 이후 성능의 발전이 가능한 AI 모델 선정.
- GPU 사용량이 가장 적은 경량화 모델.

### 이후 진행 사항

- 현재 파이프라인 구성도 (이미지→텍스트→뱃지,노트북 생성)  
- 각 단계의 추론 시간 및 자원(GPU) 사용량 측정. 
- 성능 병목 분석 (예: 이미지 인코딩 속도, SD 모델 추론 속도 등)  
- 최적화 기법 선정.
- 최적화 전후의 성능 비교 지표 (latency, GPU 사용량, throughput 등)

### 예시 흐름도
[ 팀 이미지, 상세설명 업로드 ] → [ 이미지 → 텍스트 ] → [ 프롬프트 자동 생성 ] → [ 텍스트 → 뱃지, 노트북 이미지 ] → [ 사용자 버튼 클릭 ] -> [사용자에게 이미지 제공]

### 현재 뱃지 생성 결과
<img width="219" alt="image" src="https://github.com/user-attachments/assets/d2eb3479-ee92-4176-918e-2faa7cb78938" />


