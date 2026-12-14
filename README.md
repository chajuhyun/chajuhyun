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

## 🔍 Vision AI

### [FabRx: 트렌치 MOSFET 자율 진단·보정 가상 팹](https://github.com/chajuhyun/fabrx-virtual-fab)
`YOLO26n-seg` `Gaussian Process` `Jetson Orin` `Unity` · 포스코 온디바이스 AI 교육 1기 팀 프로젝트

직접 촬영한 MOSFET 사진으로 외관 불량(Crash, Bend)을 분할하는 YOLO 모델을 Jetson에서 돌리고, TCAD 합성 데이터로 학습한 서로게이트 모델과 진단 에이전트로 공정 이상의 원인과 보정안을 제시합니다. Unity 가상 팹에서 엔지니어가 결과를 보고 승인합니다.
- **내 담당**: 2단 GP 서로게이트(Vth 오차 2.19 mV), 베이지안 진단 에이전트(판정한 것 중 95% 정답), Jetson 서비스화(응답 6 ms)

### [SteelGuardian: 정상만 보고 불량을 찾는 표면 검사](https://github.com/chajuhyun/steelguardian-anomaly-inspection)
`PatchCore` `비지도 이상탐지` `FastAPI` · K-뉴딜 아카데미 AI 해커톤 수상

불량 사진 없이 정상 사진만으로 금속 부품의 스크래치·변색·휨을 찾습니다. 조도·회전·압축 등 카메라 악조건 7가지에서 판정이 바뀌는지 시험해 한계까지 정리했습니다.
- **내 담당**: PatchCore 모델링, 임계치 최적화, 성능·강건성 평가 (AUROC 0.9971, CPU 103 ms)

---

## 📈 ML · 데이터 분석

| 프로젝트 | 한 줄 요약 | 기술 |
|---|---|---|
| [전기차 배터리 선택적 열관리](https://github.com/chajuhyun/ev-battery-thermal-lstm) | 저온 리튬 플레이팅이 팩 수명의 병목임을 찾고, 4중 열관리로 SOH 편차 93% 감소 (시뮬레이션) · 모빌리티 공모전 팀장 | LSTM, Arrhenius, SciPy |
| [로봇 작업 단계 인식](https://github.com/chajuhyun/robot-teaching-data-analysis) | 무작위 분할 0.93 → 시나리오 분할 0.48 → Sim→Real 0.37, 데이터 누수를 찾아 검증 설계부터 다시 함 | 1D-CNN, ONNX, MySQL |
| [공장 전력 최대피크 예측](https://github.com/chajuhyun/manufacturing-data-competition) | 15분 최대수요전력을 1시간 전 98%, 하루 전 82% 경보 · 제조데이터 경진대회 | LightGBM, 로지스틱 회귀 |
| [신용 수준과 소비 경향](https://github.com/chajuhyun/credit-segment-consumption-analysis) | 카드사 고객 데이터로 세운 가설을 1년 반 뒤 원본 40만 명 데이터로 다시 검증 | CatBoost, 통계 검정 |

---

## 🛠 해커톤

| 대회 | 역할 | 레포 |
|---|---|---|
| 2025 구름톤 유니브 SEASONTHON | 백엔드 | [9oormthon-univ/2025_SEASONTHON_TEAM_53_BE](https://github.com/9oormthon-univ/2025_SEASONTHON_TEAM_53_BE) |
| 2025 충남톤 | 백엔드 | [2025Chungnamthon/2025_CHUNGNAM_TEAM_4_BE](https://github.com/2025Chungnamthon/2025_CHUNGNAM_TEAM_4_BE) |

---

## 📚 교육

- **포스코 온디바이스 AI 교육 1기** (K-뉴딜 아카데미 비전AI / 딥러닝 과정)
- **충남형 SW 인재 양성 과정** 머신러닝 수료
- **제3기 천안형 글로벌 인재육성 사업** 초급과정 수료 ((사)블루문드림)
