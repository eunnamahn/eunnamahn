<h2 align="center">안녕하세요, AI 엔지니어 안은남입니다 👋</h2>
<p align="center">
  <b>수학 모델링 연구 경험으로 RAG를 만들고, 평가 코드로 답의 품질을 끝까지 끌어올리는 AI 엔지니어</b><br/>
  평가 점수가 오르지 않으면 모델을 바꾸기 전에 데이터와 설정부터 점검해 원인을 찾습니다.
</p>

<p align="center">
  <a href="https://eunnamahn.github.io"><img src="https://img.shields.io/badge/웹사이트-eunnamahn.github.io-1F4E8C?style=flat-square&logo=githubpages&logoColor=white"/></a>
  <a href="https://eunnamahn.github.io/en/"><img src="https://img.shields.io/badge/English-Website-1F4E8C?style=flat-square"/></a>
  <a href="https://www.linkedin.com/in/eunnamahn/"><img src="https://img.shields.io/badge/LinkedIn-eunnamahn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:baduk89@hanmail.net"><img src="https://img.shields.io/badge/Email-baduk89%40hanmail.net-555555?style=flat-square&logo=maildotru&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/TOEIC-985-555555?style=flat-square"/>
</p>

---

### 🙋 소개
- 대학원에서 해석해 유도, 실험계획법, 신경망 대리 모델 같은 수학적 모델링으로 시뮬레이터를 만들고 검증했고, 지금은 **RAG 파이프라인과 평가 코드**를 만듭니다.
- 입찰메이트에서는 점수를 막던 골든셋 오류와 근거 잘림을 찾아 고쳤고, SAVERS에서는 챗봇이 거절해야 할 질문에 답하는 결함을 찾아 검색 단계까지 추적했습니다.
- 미국 **펜실베이니아 주립대** 대학원에서 영어로 연구하고 논문을 쓰고 학부 수업을 가르쳤습니다.
- 코드잇 스프린트 AI 엔지니어 과정(7개월)에서 팀 프로젝트 3회와 해커톤 1회에 참여, **팀장 3회 역임**

> 해석해로 시뮬레이터를 검증하던 일과 골든셋으로 LLM을 검증하는 일은 "이 답을 믿어도 되는가"라는 같은 질문에서 출발합니다.

### 📄 논문
- **재난 취약계층을 위한 근거 기반 대피 안내 서비스의 설계 및 구현.**
  한국정보처리학회 학술대회(ACK 2026), KIPS_C2026B0142, *제1저자, 구두발표(2026.11.06)*
- **Multi-Well Analytical Solution for Coning Under Simultaneous Steady-State Flow of Three Phases.**
  SPE Improved Oil Recovery Conference, 2018, *제1저자, 구두발표, 영문*, [doi.org/10.2118/190182-MS](https://doi.org/10.2118/190182-MS)

### 🎯 프로젝트

**[입찰메이트](https://github.com/eunnamahn/bidmate-rfp-rag): 공공 RFP 문서 RAG 질의응답과 요약** | 2026.06–07 | 평가 파이프라인, 전처리 실험, 추천 API 개발 (5인) | [▶ 시연 영상](https://youtu.be/vdpqzdG4k2I)
- 문서 전처리와 청킹 **48개 조합** 실험으로 HWP를 100건 중 4건만 읽던 파서를 제외, 규칙 기반 공고 추천 API(FastAPI) 작성
- K-means로 대표 문서를 골라 골든셋 50건 제작 → **5유형 95문항**으로 확장, 유형별 채점 스크립트 구현
- 검색과 답변 설정 **708개 조합**을 95문항 개발셋으로 3단계 비교, 최종 설정 **MRR 0.977**, Hit@4 1.0, 거절 19/19 (선택과 평가에 같은 셋 사용)
- OpenAI 대신 직접 띄운 오픈 모델(KURE-v1, EXAONE 3.5, GCP VM의 Ollama): 평균 응답 **3.6초**, 외부 LLM API 비용 0원
- Hit@k가 0.3에서 멈춘 원인이 모델이 아닌 **골든셋의 정답 파일명 오류**임을 찾아 수정(수정 후 1.0), Ollama 컨텍스트 4K → 8K로 근거 잘림 해결, 지연만 6.75배 늘린 리랭커 제거
- 내가 쓴 코드: 골든셋과 전처리 실험([`experiments/`](https://github.com/eunnamahn/bidmate-rfp-rag/tree/main/experiments)), 공고 추천 API([`src/recommender.py`](https://github.com/eunnamahn/bidmate-rfp-rag/blob/main/src/recommender.py))

`LangChain` `FAISS` `KURE-v1` `EXAONE 3.5` `Ollama` `RAGAS` `FastAPI`

**[SAVERS](https://github.com/eunnamahn/savers-project): 재난 취약계층 맞춤 대피 안내** 🏆 | 2026.07–09 | 팀장, PM, 평가와 인프라 (4인) | [▶ 시연 영상](https://youtube.com/shorts/yv6POI7o4R8)
- 대피소와 도보 경로는 OSMnx와 NetworkX로 만든 **규칙 코드가 결정**하고, LLM은 정해진 결과를 설명만 하는 구조 (본선은 생성 자리를 스텁과 고정 템플릿으로 대체)
- 중도 하차한 팀원의 QA와 인프라를 이어받아 역할과 일정을 다시 정하고, FCM 실발송 연결과 Vercel과 AWS EC2 배포 담당
- 검증기를 시험할 평가셋 직접 작성: 보호자 응답 골든셋 **40건**(답변 35, 거절 5), 적대 회귀 **12건**, 거절 프로브 **34건**, 채점 스크립트
- 채점기 평가: 정답 답변 35건 중 잘못 막힌 답 **0건**, 오답 유도 12건은 처음 8건만 걸러져 놓친 4건을 분석하고 채점기를 보강해 **12/12**
- 챗봇 거절 프로브에서 부당 거절 1/28, **과소거절 6/6(100%)** 발견, 원인을 검증기가 아닌 앞단 검색으로 추적 (측정 당시 생성기는 스텁)
- 지인 52명 설문: 행동 명확성 **3.2 → 8.3점**(10점 만점, Wilcoxon p<0.001), "5분 안에 집을 나서겠다" 13% → 60%
- 고용노동부장관상(장려상, **326팀 중 공동 3위**), ACK 2026 제1저자
- 내가 쓴 코드: 평가 코드([`apps/ai-engine/eval`](https://github.com/eunnamahn/savers-project/tree/main/apps/ai-engine/eval)), FCM 실발송 [#214](https://github.com/team-savers/savers-project/pull/214), [#215](https://github.com/team-savers/savers-project/pull/215), Vercel, AWS EC2 배포

`FastAPI` `Docker Compose` `AWS EC2` `Vercel` `FCM` `pytest`

**[RFP 체크리스트 에이전트](https://github.com/eunnamahn/rfp-checklist-agent): 원문 인용이 붙은 입찰 체크리스트 생성** | 2026.11–12 | 개인 프로젝트 | [데모](https://eunnamahn.github.io/demos/rfp-checklist-agent/) | [▶ 시연 영상](https://eunnamahn.github.io/demos/rfp-checklist-agent/demo.mp4)
- 문제: RFP에서 입찰 준비 항목을 찾아 원문 인용과 쪽 번호가 붙은 체크리스트로 만드는 에이전트. 입찰메이트의 RFP와 골든셋을 재사용해 혼자 설계, 구현, 평가
- 평가 설계: 에이전트 없이 LLM을 한 번 부르는 비교 기준을 두고, 문서 단위 부트스트랩으로 신뢰구간 계산. 인용이 그 쪽 원문에 없으면 검증기가 거름
- 원인 분석: 문서 19개 중 6개가 항목 0개로 끝난 원인이 도구 없이 글로만 답하다 단계를 다 쓴 것임을 찾아, 도구 호출을 강제해 0개로
- 개선: 검색 설정 54개를 실험계획법으로 비교, 순차 설계로 전체의 22%인 12회만 돌려 좋은 설정을 찾음
- 결과: 사실 회수율 **0.43 → 0.57**, 차이의 95% 구간 +0.04 ~ +0.27. 같은 문서로 고치며 쟀으므로 처음 보는 문서에서는 차이가 줄 수 있음

`Anthropic tool calling` `BM25` `FastAPI` `pytest` `GitHub Actions`

**[PillScope](https://github.com/eunnamahn/OralMedicineImageDetection): 경구약제 이미지 객체 탐지** | 2026.04–05 | 팀장, PM, 모델 실험 (5인)
- 비슷한 56종, 학습 이미지 186장, 클래스 불균형 51배 → 비슷한 사진을 같은 split으로 묶어 **데이터 누수 방지**
- Crop & Paste 증강으로 **186 → 1,026장**, mAP@0.5 0.886 → 0.964, 탐지 못 하던 희귀 클래스까지 탐지
- 4종 모델 7단계 실험에서 YOLOv11l이 대회 지표 검증 mAP@[.75:.95] **0.936**으로 가장 높음(RF-DETR 0.882, RT-DETRv2 0.883, 학습 이미지 수가 달라 통제 비교는 아님), 신뢰도 임계값 조정과 3모델 WBF 앙상블로 Kaggle **0.851 → 0.9355**
- 내가 쓴 코드: COCO → YOLO 파이프라인, EDA, 전처리, 증강 노트북([`members/eunnam`](https://github.com/eunnamahn/OralMedicineImageDetection/tree/main/members/eunnam))

`YOLOv11` `RT-DETRv2` `RF-DETR` `COCO`

**[AI 광고 스튜디오](https://github.com/eunnamahn/ad-creative-studio): 소상공인용 광고 이미지와 문구 생성** | 2026.08 | 팀장, PM, 평가 기준 설계 (5인) | [▶ 시연 영상](https://youtu.be/dgjC8w8YQi8) | [생성 쇼츠 예시](https://youtu.be/k3lqPzKlClQ)
- **제품 보존율을 1순위 지표**로 정의, 마스크 영역 CLIP 유사도 0.85 이상과 육안 재검수로 대표 조합 **4/4** 통과(대규모 평가는 미실시)
- 4주 스프린트 운영, 최종 보고서 총괄
- 팀 성과: LCM-LoRA로 배경 생성 17.47초 → 1.72초, 자동화 테스트 486건 통과
- 내가 쓴 문서: 평가 기준 [`eval/eval_criteria.md`](https://github.com/eunnamahn/ad-creative-studio/blob/main/eval/eval_criteria.md)

`CLIP 유사도 평가 기준`

**생의학 논문 초록 문장 분류: BERT vs. SciBERT** | 2019 | Penn State 딥러닝 수업 프로젝트, 2인 팀(동일 기여)
- 문제: 논문 초록의 문장마다 배경, 목적, 방법, 결과, 결론 중 무엇인지 자동으로 분류하는 과제(PubMed 20k)
- BiLSTM-CRF의 Word2Vec 임베딩을 SciBERT로 교체해 어휘 수 **약 1/175**인 임베딩으로 정확도 유지(92.35% → 92.43%)

`TensorFlow`

### 🔬 대학원 연구 (펜실베이니아 주립대)
- **시공간 저류층 데이터와 딥러닝(Seq2Seq-LSTM)을 활용한 원유 생산량 예측** (박사 연구, 2021–2024): 운영 조건이 바뀔 때의 생산량 예측, 유전 알고리즘으로 튜닝해 테스트 **R² 0.81 이상**
- **실험계획법(DOE)을 결합한 인공신경망 대리 모델 개발** (박사 연구, 2019–2020): 느린 저류층 시뮬레이션을 대신하는 모델, 테스트 **평균 오차 2% 미만, 최대 8% 미만**
- **물과 가스 유입 현상(코닝)의 수학 공식 유도** (석사 논문, SPE 2018 제1저자, 2015–2018): 시뮬레이션 없이 계산하는 해석해를 **6가지 유정 배치**로 확장, 수치 시뮬레이터 검증 기준으로 제시
- **원유, 물, 가스 흐름 시뮬레이터** (수업 프로젝트, 2016): MATLAB 약 1,000줄로 **처음부터 구현**, Newton-Raphson과 GMRES, 매 스텝 질량 보존 검사로 수치 오류 감지

### 🛠️ 기술
**AI / LLM**<br/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square"/>
<img src="https://img.shields.io/badge/EXAONE%203.5-A50034?style=flat-square"/>

**평가**<br/>
<img src="https://img.shields.io/badge/골든셋%20설계-1F4E8C?style=flat-square"/>
<img src="https://img.shields.io/badge/Hit@k,%20MRR,%20거절%20정확도-1F4E8C?style=flat-square"/>
<img src="https://img.shields.io/badge/RAGAS-1F4E8C?style=flat-square"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

**백엔드 / 인프라**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>

**ML / 비전**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/YOLO-111F68?style=flat-square"/>
<img src="https://img.shields.io/badge/실험계획법%20(DOE)-555555?style=flat-square"/>
<img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square"/>
<br/>해석해 유도(라플라스 방정식, 중첩 원리), 실험계획법(DOE), 인공신경망 대리 모델, 유전 알고리즘, Seq2Seq-LSTM 시계열 예측, PDE 수치해석과 시뮬레이션

### 🎓 학력
- **펜실베이니아 주립대학교 (미국)**, 에너지광물공학 박사과정 수료 (부전공: 통계학, 계산과학(Computational Science), GPA 3.81/4.00), 2018–2024
- **펜실베이니아 주립대학교 (미국)**, 에너지광물공학 석사 (세부전공: 석유천연가스공학, GPA 3.71/4.00), 2015–2018
- **한양대학교**, 자원환경공학과 학사, 학과 수석(33명 중 1위), 제2공과대학 차석 졸업, 2009–2015

### 🏅 수상과 활동
- 고용노동부장관상(장려상), 제8회 K-디지털 트레이닝 해커톤 (326팀 중 공동 3위), 2026.09
- EME 올해의 대학원 조교상, 펜실베이니아 주립대 (학과 조교 약 60명 중 1명), 2017
- 대학원 학생회 공동회장, College of Earth and Mineral Sciences, 펜실베이니아 주립대, 2019–2024
- 대학생 논문 공모전 3회 입상 (GS에너지 3위, 한국광해관리공단과 한국환경산업기술원 2위), 2013–2014
- 국가 이공계 장학금, 4학기 전액, 2013–2014

### 📜 자격증과 교육
- 코드잇 스프린트 AI 엔지니어 10기 수료 (팀 프로젝트 3회와 해커톤 1회, 팀장 3회 역임), 2026.02–2026.08
- 데이터분석 준전문가(ADsP), 한국데이터산업진흥원, 2026.06
- TOEIC 985, 2026.03
- Engineer in Training(EIT), 미국 NCEES FE 시험 합격, 2017.03
