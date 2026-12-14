<div align="center">

# 차주현 | Vision AI · ML

**데이터를 의심하고, 숫자로 검증하고, 현장에서 돌아가게 만드는 것을 좋아합니다**

단국대학교 수학과 · 정보통계학과(복수전공) · 반도체(부전공)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/Jetson-76B900?logo=nvidia&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

</div>

---

## ⭐ 대표 프로젝트

| | 프로젝트 | 한 줄 요약 |
|---|---|---|
| 🔍 | [**FabRx**](https://github.com/chajuhyun/fabrx-virtual-fab) | 직접 촬영한 MOSFET 외관 불량을 YOLO로 분할해 Jetson에서 판정하고, 공정 이상의 원인과 보정안을 제시하는 가상 팹 |
| 🔍 | [**SteelGuardian**](https://github.com/chajuhyun/steelguardian-anomaly-inspection) | 불량 사진 없이 정상만으로 학습하는 표면 결함 검사, 카메라 악조건 강건성 시험까지 · 해커톤 수상 |

---

## 🗂 프로젝트 타임라인 (진행한 순서)

### 2025

#### 2025.04 – 06 · [신용 수준에 따라 소비 경향이 다를까?](https://github.com/chajuhyun/credit-segment-consumption-analysis)
`Python` `CatBoost` `통계 검정` · 천안형 글로벌 인재육성 사업 수료 프로젝트 · 팀장

카드사 고객 70,560명 데이터로 가설을 세우고, 발표 후 직접 재검증해 오류를 바로잡았어요. 1년 반 뒤 원본 40만 명 데이터로 다시 검증했어요.

#### 2025.07 · [충남톤 백엔드](https://github.com/2025Chungnamthon/2025_CHUNGNAM_TEAM_4_BE)
`Java` `Spring Boot` · 2025 구름톤 유니브 충남톤 · 팀 프로젝트 백엔드 참여

#### 2025.08 · [꽁돈버킷: 절세로 꿈을 이루다](https://github.com/chajuhyun/kkongdon-bucket)
`React` `Express` `Gemini API` `RAG` · 제7회 Future Finance A.I. Challenge · 3인 팀

절세로 아낀 돈을 버킷리스트와 연결하는 웹 서비스. 세법 상담 챗봇과 복지 데이터 검색을 붙였어요.

#### 2025.09 · [SEASONTHON 백엔드](https://github.com/9oormthon-univ/2025_SEASONTHON_TEAM_53_BE)
`Java` `Spring Boot` `Docker` · 2025 구름톤 유니브 SEASONTHON · 팀 프로젝트 백엔드 참여

### 2026

#### 2026.06 – 07 · [전기차 배터리 팩 선택적 열관리](https://github.com/chajuhyun/ev-battery-thermal-lstm)
`LSTM` `Arrhenius` `SciPy` · 제5회 모빌리티 공모전 AI 분야 · 팀장

저온 리튬 플레이팅이 팩 수명의 병목임을 찾고, 4중 열관리로 Zone 간 SOH 편차를 93% 줄였어요 (시뮬레이션).

#### 2026.07 · [Metal Defect Inspector](https://github.com/chajuhyun/metal-defect-inspector)
`YOLOv8` `ONNX` `INT8` · 포스코 온디바이스 AI 교육 · 개인 파일럿

강판 결함 데이터(NEU-DET)로 YOLOv8n을 학습하고, 다른 데이터(GC10-DET)에서 성능이 얼마나 떨어지는지 확인하도록 설계한 첫 Vision 파일럿이에요.

#### 2026.10 · [공장 전력 최대피크 예측·경보](https://github.com/chajuhyun/manufacturing-data-competition)
`LightGBM` `로지스틱 회귀` `부트스트랩` · 제6회 K-인공지능 제조데이터 분석 경진대회

15분 최대수요전력을 1시간 전 98%, 하루 전 82% 경보하고, 부하 재배분으로 최고점을 낮추는 시나리오를 만들었어요.

#### 2026.10 · 🔍 [FabRx: 트렌치 MOSFET 자율 진단·보정 가상 팹](https://github.com/chajuhyun/fabrx-virtual-fab)
`YOLO26n-seg` `Gaussian Process` `Jetson Orin` `Unity` · 포스코 온디바이스 AI 교육 1기 · 팀 프로젝트

- **내 담당**: 2단 GP 서로게이트(Vth 오차 2.19 mV), 베이지안 진단 에이전트(판정한 것 중 95% 정답), Jetson 서비스화(응답 6 ms)
- 팀 통합 레포: [posco-team4](https://github.com/ann-star20/posco-team4)

#### 2026.11 · [로봇 작업 단계 인식](https://github.com/chajuhyun/robot-teaching-data-analysis)
`1D-CNN` `ONNX` `MySQL`

무작위 분할 0.93 → 시나리오 분할 0.48 → Sim→Real 0.37. 데이터 누수를 찾아 검증 설계부터 다시 했어요.

#### 2026.11 · 🔍 [SteelGuardian: 정상만 보고 불량을 찾는 표면 검사](https://github.com/chajuhyun/steelguardian-anomaly-inspection)
`PatchCore` `비지도 이상탐지` `FastAPI` · K-뉴딜 아카데미 AI 해커톤 수상 · 5인 팀

- **내 담당**: PatchCore 모델링, 임계치 최적화, 성능·강건성 평가 (AUROC 0.9971, CPU 103 ms)

#### 2026.11 · [센서 이상 1차 필터](https://github.com/chajuhyun/airfirst-sensor-anomaly-filter)
`pandas` `이상 탐지` · 개인 미니 프로젝트

펌프 설비 센서 8개에서 이상 구간을 걸러 내고 센서 고장인지 설비 이상인지 1차로 구분해요. 일부러 고장을 넣어 보며 놓치는 경우까지 확인했어요.

#### 2026.11 · [산업가스 문서 근거 찾기](https://github.com/chajuhyun/airfirst-industrial-gas-doc-qa)
`TF-IDF` `RAG 검색` · 개인 미니 프로젝트

틀린 근거로 답하는 비율을 53%에서 17%로 줄이고, 답 없는 질문의 90%에 "모른다"고 답하게 만든 검색 프로토타입이에요.

---

## 📚 교육

- **포스코 온디바이스 AI 교육 1기** (K-뉴딜 아카데미 비전AI / 딥러닝 과정) · 2026
- **충남형 SW 인재 양성 과정** 머신러닝 수료
- **제3기 천안형 글로벌 인재육성 사업** 초급과정 수료 ((사)블루문드림) · 2025
