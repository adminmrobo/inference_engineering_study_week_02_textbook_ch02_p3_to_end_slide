**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 병목을 찾아라 — 인퍼런스러닝 3주차 발표 슬라이드

**AI 공장은 어디서 막히는가: 속도·품질·비용의 균형**
『Inference Engineering』 2장 2.3–2.5 (2.1–2.2 복습 포함) · 발표 약 35–40분

▶ **슬라이드 열기:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/
▶ **같은 범위의 읽기용 해설:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

발표 · 안상선 ((주)M-Robo 대표)
원전 · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2장

---

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 이번 주 자료 모음

| 자료 | 무엇 | 열기 |
|---|---|---|
| 읽기용 해설 | 아홉 걸음 인터랙티브 해설 (블로그) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 본 발표 슬라이드 | 본편 46장 + 부록 17장, 공장 비유·GPU 10종 대시보드 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/ |
| 쉬운 가이드 | 도입 12장 + 핵심만 쉽게 17장(흰 배경, 초보자용) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.html |
| "캐릭터 춤춰" GPU 시뮬레이터 | 춤 영상이 만들어지는 동안 GPU의 열·전력·시간·데드락·병목을 직접 일으켜 보는 5쪽 시뮬레이터, 연구실 캐릭터 튜토리얼 13단계, GitHub 아이디로 겨루는 명예의 전당, 3시간을 넘기면 폭발하는 조수의 인내심 게이지 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html |

## 구성: 본편 46장 + 부록 17장

발표는 본편 46장으로 하고(용어를 공장 비유로 푸는 장 7개, 학습과 손실을 아주 쉽게 푸는 장 4개, 현실 점검 1장을 더해 약 40–45분), 질의응답과 복습에 쓸 상세 내용은 부록 17장(A1–A17)에 남겼습니다. 슬라이드 흐름은 교재 순서를 따르고, 책의 그림 번호(그림 2.10–2.18)는 그대로 씁니다.

| 구간 | 슬라이드 | 내용 |
|---|---|---|
| 도입 · 왜 이 강의를 듣나 | 1–10 | 지금 원하는 일("춤춰" 한 마디 → 춤 영상) → 예전의 AI(동작 탐지·텍스트 분류·GAN·DLSS) → 공장 비유(예전: 따로 떨어진 공방 / 지금: 하나로 이어진 라인) → 대시보드 A 병목 · B 비용·전력 · C 품질 → 사례: 우리 서버 → 오늘의 지도 |
| 복습 · 2.1–2.2 | 11–13 | 글 공장(자기회귀: 하나 만들고 다시 넣고 다음 하나), 그림 공장(반복 디노이징: 전체를 여러 번 다듬기), 기계가 하는 일(행렬곱: 설계도 한 번에 제품 몇 개) |
| 2.3 이미지·영상 생성 | 14–29 | 그림 공장의 세 기계(접수→다듬기→인쇄), 그림 2.10 디노이징(잠재 값은 정답이 아님), 순전파(라인 한 바퀴 → 잡음 지도 → 샘플러가 덜어냄), 디노이저는 어떻게 배우나(정답은 섞은 잡음, 손실은 MSE·분류 아님), 학습과 손실 아주 쉽게 4장(정답을 아는 퀴즈 → 칸 4개 손실을 손으로 계산·왜 제곱 → 고르기(분류, −log) vs 맞히기(회귀, 차이²) → 다이얼 돌려 벌점 줄이기·경사 하강), 한 단계에 두 바퀴(가이던스), SDXL과 확산 트랜스포머, 그림 2.11 SDXL 공정도, SDXL vs Qwen Image, 퓨스텝, 영상 생성(오차 누적), 결과를 잰 거리 vs 학습용 손실, LLM 2023 vs 영상 2025 |
| 2.4 병목 | 30–40 | ops:byte(GPU 10종 비교), 산술 강도(작업의 성질), 그림 2.12–2.13 루프라인(GPU 10종 · 현실 보정), 현실 점검(VRAM 용량·보드 PCIe·모델 크기), 프리필과 디코드, 어텐션이란(왜 등장했나), 그림 2.14–2.18 어텐션 계산표, 62의 뜻(기계 가동률 약 21%), 이미지 생성 병목 |
| 2.5 어텐션 최적화 | 41–44 | 왜 어텐션인가, FlashAttention, PagedAttention, 새 알고리즘과 맘바 |
| 판정 · 정리 | 45–46 | 우리 서버 판정, 공장으로 돌아가기(속도·품질·비용 레이더) |
| 부록 | A1–A17 | KV 캐시, MoE, 잠재 공간 계산, 패치, 영상 비용, 그림 2.12·2.16·2.17 상세, 행렬 크기, 두 카드와 VRAM, 네 가설 투표, 토론 질문, 용어 모아 보기, 출처 |

## 발표 역할

| 캐릭터 | 발표에서 맡는 일 |
|---|---|
| 박사 | 절마다 질문을 던지고 한 줄로 정리 |
| 조수 하루 | 교재 용어를 쉬운 말로 풀이 |
| 초파리 연구원 | 현장 엔지니어, "우리 서버에선?" |
| 주판봇 | 공장장 겸 회계, 속도·비용 숫자 |

## 조작

| 키 | 동작 |
|---|---|
| ← → (또는 PageUp/PageDown, 스페이스) | 넘기기 |
| Home / End | 첫 장 / 본편 마지막 장 |
| T | 목차 (본편·부록 바로 가기) |
| G | 용어 모아 보기 |
| N | 발표자 노트 |
| F | 전체 화면 |
| Esc | 목차·용어 창 닫기 |

- 휴대폰·태블릿에서는 좌우로 밀어 넘깁니다.
- 페이지 번호는 본편 "n / 42", 부록 "부록 n / 17"로 표시되고 부록에서는 진행 막대가 파란색으로 바뀝니다.
- 본편 곳곳의 **"부록: … →"** 링크로 부록 상세에 들어갔다가 **"본편으로 돌아가기 ←"**로 원래 장에 돌아올 수 있습니다.
- 슬라이드 아래쪽 **용어 띠**에 그 장에 나온 교재 용어의 쉬운 풀이가 있습니다.
- 대시보드는 슬라이더·버튼으로 바로 움직입니다(GPU 고르기, 전기 요금 바꾸기, 단계 수 바꾸기 등).

## 숫자 표기

- **책** 표시가 붙은 숫자는 원전의 값입니다 (예: H100 FP16 ops:byte ≈ 295, 어텐션 산술 강도 62, 디노이징 30–50단계).
- 전기 요금(기본 150원/kWh) 등 **가정값**은 화면에 가정값이라고 적었고 직접 바꿀 수 있습니다.
- GPU 사양은 제조사 공개 자료 기준이며 텐서 FP16 **밀집** 값을 씁니다(희소성 제외).
  - NVIDIA GeForce(RTX 5060 Ti·5070·5080·5090)는 추론에서 흔한 **FP32 누산** 기준입니다. 이 조건에서 텐서 속도는 FP16 누산의 절반입니다(NVIDIA RTX Blackwell 백서). RTX 5060 Ti는 백서의 비율로 산출했습니다.
  - Quadro RTX 5000과 H100은 FP32 누산도 같은 속도입니다.
  - AMD(RX 9070 XT, Radeon AI PRO R9700)는 제조사 FP16 행렬 밀집값입니다. RX 9070 XT는 R9700 데이터시트 기준 어림입니다.
  - Intel(Arc B580, Arc Pro B60)은 공개 INT8 TOPS의 절반으로 어림했습니다.
- "현실 보정"(계산 60%·대역폭 80%)과 "현실 점검"의 작업 메모리 20%·PCIe 이론값은 **가정값**입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 슬라이드 본체 (단일 파일, 그림·사진 포함) |
| `IMG_03_slides.md` | 슬라이드용 이미지 제작 명세서: 표지 배경·공유 미리보기 프롬프트와 넣는 법 |
| `images/` | 받은 그림을 넣는 폴더 (`images/README.md` 참고) |

외부 스크립트 없이 파일 하나로 동작합니다. 글꼴만 Google Fonts에서 받고, 오프라인이면 기본 글꼴로 열립니다. 발표장 인터넷이 불안하면 `index.html`을 내려받아 브라우저로 여세요.

## 출처와 표기

- 원전: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2장 2.1–2.5. 책 그림은 번호를 그대로 두고 다시 그렸습니다.
- 2.1–2.2 복습: 인퍼런스러닝 2주차 해설 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 도입 그림: 『AI는 동작을 어떻게 알아보고 만들까? — 긴급 미션 다섯 개』 (안상선, https://adminmrobo.github.io/motion_ai_series_01/) 미션 5-1~5-5
- 사례 사진: 발표자의 실험 서버와 GPU
- 캐릭터(박사·조수(하루)·초파리 연구원·주판봇) 기준 그림: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 안상선 ((주)M-Robo)

## 쉬운 가이드 (easy_guide.html)

본 발표의 도입 12장에, 12장 이후 내용을 핵심 키워드 위주로 쉽게 줄인 17장(학습과 손실을 아주 쉽게 푸는 4장 포함)을 붙인 29장짜리 합본입니다. 흰 배경이며, 대시보드도 쉬운 버전(잡음 걷기, 잠재 공간, 순전파, 정리)으로 바꿨습니다. 조작은 본 발표와 같습니다.

## 시뮬레이터 미리보기

생성형 AI에 "캐릭터 춤춰"라고 했을 때 GPU 안에서 무슨 일이 일어나는지 값을 직접 바꾸며 보는 실험실입니다. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.html

![춤 이벤트 6칸: 프롬프트부터 완성 영상까지](images/sim_dance.webp)
**① 춤 이벤트 6칸.** 프롬프트 → 텍스트 인코더 → 동작 생성(막대 인형) → 포즈 맵(관절 13개) → 포즈 기반 생성(잡음이 걷힘) → 영상. 고른 GPU의 속도대로 칸이 하나씩 켜집니다.

![GPU 실물과 구조도](images/sim_gpu.webp)
**② GPU 실물 · 구조도.** Quadro RTX 5000이 14B 모델을 돌리는 중. SM 48칸이 열 색으로 깜박이고, VRAM이 모자라 24.7GB를 시스템 RAM에서 PCIe로 실어 옵니다. 실행 중인 커널, 병목 꼬리표, 온도·팬·전력이 함께 보입니다.

![조절판과 계기판](images/sim_ctl.webp)
**③ 조절판 · 계기판.** GPU 10종, 모델, 정밀도, 해상도, 단계, FlashAttention, 바깥 창고 쓰기(오프로딩), 동시 요청, 냉각을 바꾸면 전력·온도·VRAM·시간이 다시 계산됩니다.

![연구실 튜토리얼](images/sim_tut.webp)
**④ 연구실 튜토리얼.** 박사·조수·초파리 연구원·주판봇이 13단계로 안내합니다. "실험 1"을 누르면 RTX 5070에서 VRAM 부족(OOM)이 일어나 5번 칸부터 멈춥니다.

해 볼 수 있는 사건: VRAM 부족(OOM) · 데드락 · 열 제한(83°C, 클럭 −15%) · 3시간이 넘으면 폭발하는 조수의 인내심 · 처방(FlashAttention·FP8·적은 단계) · GPU 10종 비교 · 도전 모드("어쭈!" 360p → 4K)

## 시뮬레이터 (gpu_dance_simulator.html)

생성형 AI에 "캐릭터 춤춰"라고 했을 때 GPU 안에서 일어나는 일을 직접 조절하며 보는 5쪽 시뮬레이터입니다.

| 쪽 | 내용 |
|---|---|
| ① 공정 보기 | 춤 이벤트 6칸(프롬프트 → 텍스트 인코더 → 동작 생성 → 포즈 맵 → 포즈 기반 생성 → 영상), GPU 실물(팬·열·전력)과 구조도(SM·L2·메모리 칩·PCIe, 실행 중인 커널과 병목), 도전 모드(성공하면 "어쭈!" 하며 360p → 4K), <b>조수의 인내심</b>(시뮬레이션 3시간 분노 게이지, 칸마다 걸린 시간·병목을 맞춰 "범인" 표시, 3시간을 넘으면 폭발과 GAME OVER), 공장 공정도 |
| ② 조절판 · 계기판 | GPU 10종, 보드 PCIe, 모델(Wan 2.1 1.3B·14B), 정밀도, 해상도, 프레임, 단계, 가이던스, FlashAttention, 바깥 창고 쓰기(오프로딩), 동시 요청, 작업 배분, 전력 제한, 냉각, 실내 온도 |
| ③ 사건 로그 · 해설 | 드라이버 로그처럼 쌓이는 사건 18종, 교재 표현을 빌린 해설과 처방 |
| ④ GPU 10종 비교 · 진단 | 같은 설정으로 10종을 돌린 시간(로그 눈금)·전기요금·최고 온도, 카드별 실효 계산, 진단 |
| ⑤ 명예의 전당 | 도전 모드 기록을 GitHub 이슈로 올려 겨루는 순위표(공식·자유 부문, 부문별 1위), 내 기기 최고 기록 |

맨 위 **튜토리얼** 버튼을 누르면 박사·조수·초파리 연구원·주판봇이 13단계로 실험을 안내합니다(OOM·데드락 일으키기, FlashAttention 처방, 도전 모드).

도전 모드의 별 3개는 **완성 · 오프로딩 없음(창고 하나로 끝!) · 열 제한 없음**입니다.

### 명예의 전당은 이렇게 돌아갑니다

- 기록 글에는 판마다 **설정값만** 들어갑니다. 저장소의 GitHub Actions 검사기(`.github/workflows/hall-of-fame.yml`)가 시뮬레이터와 같은 계산 엔진(`.github/hof/engine.js`)으로 시간·전기·별을 다시 계산합니다. 숫자를 고쳐 올려도 소용이 없습니다.
- 통과하면 `명예의 전당` 꼬리표, 계산이 맞지 않으면 `기록 오류` 꼬리표와 함께 이슈가 자동으로 닫힙니다.
- 이름은 GitHub 아이디로만 나오고, 한 사람당 가장 좋은 기록 하나만 셉니다.
- 관리자가 `제외` 꼬리표를 붙이면 순위에서 빠집니다.
- 공식 부문은 프레임 81장·20단계 이상·가이던스 켬. 나머지는 자유 부문입니다.
- `engine.js`는 `sim/build` 때 시뮬레이터 코드에서 자동으로 뽑습니다. 손으로 고치지 마세요.

숫자는 사양표와 공식으로 만든 어림값입니다. 실효 계산은 NVIDIA 현행 카드에 사양의 60%를, 사양표만 큰 카드에는 공개 확산 모델 측정에 맞춘 낮은 비율(Quadro RTX 5000 23%, Radeon 18%, Arc 22%)을 씁니다. 막대 인형·조수 영상은 「동작 AI · 5-5 "춤춰"에서 춤 영상으로」(안상선)의 생성 영상입니다.

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).

---

<a id="en"></a>

# Find the Bottleneck — Inference Learning Week 3 presentation slides

**Where an AI factory gets stuck: balancing speed, quality, and cost**
"Inference Engineering" Chapter 2, sections 2.3–2.5 (including review of 2.1–2.2) · Talk about 35–40 minutes

▶ **Open the slides:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html
▶ **Reading version of the same range:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Presented by Ahn Sangsun (CEO, M-Robo Inc.)
Original source · Philip Kiely, "Inference Engineering" (Baseten Books, 2026), Chapter 2

---

## Language

This series is available in the Korean original plus six translated editions.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## This week's materials

| Material | What it is | Open |
|---|---|---|
| Reading commentary | Nine-step interactive commentary (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| This presentation's slides | Main talk 46 slides + appendix 17 slides, factory analogy and 10-GPU dashboard | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html |
| Easy guide | Intro 12 slides + 17 simplified slides (white background, for beginners) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.en.html |
| "Dance, character" GPU simulator | A 5-page simulator that lets you directly trigger GPU heat, power draw, time, deadlocks, and bottlenecks while a dance video is generated; a 13-step lab tutorial with the characters; a Hall of Fame where you compete using your GitHub ID; and the Assistant's patience gauge, which blows up if you go past 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses 46 main slides (7 slides that explain terms through a factory analogy, 4 slides that make training and loss very easy to follow, and 1 reality-check slide, for about 40–45 minutes). The detailed material for Q&A and review is kept in 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as they are.

| Section | Slide | Content |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word, "dance" → a dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost and power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregressive: make one, feed it back in, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint yields several products at once) |
| 2.3 Image and video generation | 14–29 | The image factory's three machines (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the correct answer), forward pass (one trip down the line → noise map → the sampler removes it), how the denoiser learns (the target is the mixed-in noise, the loss is MSE and not classification), training and loss made very easy in 4 slides (quiz with a known answer → compute the loss for 4 boxes by hand, and why squaring → choosing (classification, −log) vs hitting the target (regression, difference²) → turn the dial to reduce the penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, FuseStep, video generation (error accumulation), distance measured on the result vs the training loss, LLM 2023 vs video 2025 |
| 2.4 Bottlenecks | 30–40 | ops:byte (comparison of 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, the meaning of 62 (machine utilization about 21%), the image generation bottleneck |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict for our server, back to the factory (radar of speed, quality, and cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, detailed Figures 2.12, 2.16, and 2.17, matrix sizes, two cards and VRAM, the four-hypothesis vote, discussion questions, glossary of terms, sources |

## Presentation roles

| Character | Role in the presentation |
|---|---|
| Doctor | Asks a question in each section and sums it up in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Fruit Fly Researcher | Field engineer, "what about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Go to next/previous |
| Home / End | First slide / last main slide |
| T | Table of contents (shortcut to main and appendix) |
| G | Glossary, all in one place |
| N | Presenter notes |
| F | Full screen |
| Esc | Close the contents or glossary window |

- On a phone or tablet, swipe left or right to move between slides.
- Page numbers show "n / 42" for the main talk and "Appendix n / 17" for the appendix; in the appendix the progress bar turns blue.
- Links marked **"Appendix: … →"** throughout the main talk take you to the detailed appendix slide, and **"Back to main talk ←"** returns you to the original slide.
- The **term strip** at the bottom of each slide gives plain-language explanations of the textbook terms used on that slide.
- The dashboards respond directly to sliders and buttons (choosing a GPU, changing the electricity rate, changing the number of steps, and so on).

## Number notation

- Numbers marked with **Book** are values from the original text (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen, and you can change them directly.
- GPU specifications are based on manufacturers' public data and use the tensor FP16 **dense** value (sparsity excluded).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** basis common in inference. Under this condition, tensor speed is half the FP16-accumulate speed (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was calculated using the ratio from the whitepaper.
  - Quadro RTX 5000 and H100 run at the same speed with FP32 accumulate too.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense value. RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated at half of the published INT8 TOPS.
- The "realistic correction" (60% compute, 80% bandwidth) and the 20% working-memory and PCIe theoretical values in the "reality check" are **assumed values**.

## File structure

| Files | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share-preview prompts, and how to insert them |
| `images/` | Folder for the images you receive (see `images/README.md`) |

Runs as a single file with no external scripts. Only the font is loaded from Google Fonts; offline it opens with the default font. If the venue's internet is unreliable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. The book's figures keep their numbers and were redrawn.
- 2.1–2.2 review: Inference Learning Week 2 explanation (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figures: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference images (the Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Easy guide (easy_guide.html)

A combined 29-slide deck: the 12 intro slides of this talk, plus 17 slides that simplify the material after slide 12 around its key keywords (including 4 slides that make training and loss very easy to follow). The background is white, and the dashboards are swapped for easier versions (noise walking, latent space, forward pass, summary). The controls are the same as the main talk.

## Simulator preview

A lab where you change values yourself to see what happens inside the GPU when you ask generative AI to "dance the character". ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.en.html

![Six-step dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-step dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-based generation (noise is removed) → video. Each step lights up one by one at the speed of the chosen GPU.

![GPU photo and structure diagram](images/sim_gpu.webp)
**② GPU photo · structure diagram.** A Quadro RTX 5000 is running a 14B model. The 48 SM cells blink in heat colors, and because VRAM is short, 24.7 GB is loaded from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are all shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPU types, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** The Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" on an RTX 5070 causes an out-of-VRAM error (OOM) and stops at step 5.

Incidents to try: out of VRAM (OOM) · deadlock · thermal limit (83°C, clock −15%) · the assistant's patience explodes after 3 hours · remedies (FlashAttention, FP8, fewer steps) · compare 10 GPU models · Challenge Mode ("Whoa!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-page simulator where you directly adjust and watch what happens inside the GPU when you ask generative AI to "dance the character".

| page | Content |
|---|---|
| ① Process view | Six dance-event cells (prompt → text encoder → motion generation → pose map → pose-conditioned generation → video), real GPU hardware (fan, heat, power) and a structure diagram (SM, L2, memory chips, PCIe, with the running kernel and bottleneck), Challenge Mode ("Whoa!" 360p → 4K on success), <b>the assistant's patience</b> (a 3-hour anger gauge in the simulation, marking the "culprit" by matching the time spent and bottleneck per cell; exceeding 3 hours causes an explosion and GAME OVER), and a factory process diagram |
| ② Controls · gauges | 10 GPU types, board PCIe, model (Wan 2.1 1.3B and 14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Event log · commentary | 18 kinds of events that accumulate like a driver log, with explanations and remedies that borrow the textbook's wording |
| ④ 10-GPU comparison · diagnosis | Time for the same settings across 10 GPUs (log scale), electricity cost, peak temperature, effective computation per card, and a diagnosis |
| ⑤ Hall of fame | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, first place in each), plus your device's best record |

Press the **Tutorial** button at the top, and the Doctor, Assistant, Fruit Fly Researcher, and AbaBot guide you through the experiment in 13 steps (causing OOM and deadlock, the FlashAttention remedy, challenge mode).

The 3 stars for challenge mode are **completion · no offloading (done with one storage area!) · no heat limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for the run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) uses the same calculation engine as the simulator (`.github/hof/engine.js`) to recalculate time, electricity, and stars. Editing the numbers and submitting them does nothing.
- If it passes, it gets a `Hall of Fame` tag; if the calculation doesn't match, it gets a `Record error` tag and the issue is closed automatically.
- Names appear only as GitHub IDs, and each person counts only one best record.
- If an administrator adds the `exclude` tag, the entry is removed from the ranking.
- The official category uses 81 frames, 20 or more steps, and guidance on. Everything else is the free category.
- `engine.js` is generated automatically from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective computation, NVIDIA's current cards use 60% of the spec, and cards whose only figure is the spec sheet use lower ratios matched to public diffusion-model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Assistant video are generated videos from "Motion AI · 5-5 From "dance" to a dance video" (Ahn Sangsun).

---

<a id="zh"></a>

# 找出瓶颈 — Inference Learning 第 3 周讲座幻灯片

**AI 工厂在哪里卡住：速度·质量·成本的平衡**
《Inference Engineering》第 2 章 2.3–2.5（含 2.1–2.2 复习）· 讲座约 35–40 分钟

▶ **打开幻灯片：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html
▶ **同一范围的阅读版解说：** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

讲座 · 安相善（(株)M-Robo 代表）
原著 · Philip Kiely，《Inference Engineering》（Baseten Books，2026）第 2 章

---

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言受支持，会切换到该语言版本。直接通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 本周资料汇总

| 资料 | 内容 | 打开 |
|---|---|---|
| 阅读版解说 | 九步交互式解说（博客） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本次讲座幻灯片 | 正文 46 页 + 附录 17 页，工厂比喻·GPU 10 种仪表板 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html |
| 简易指南 | 导入 12 页 + 精简版 17 页（白底，适合初学者） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.zh.html |
| “角色跳舞” GPU 模拟器 | 在视频生成过程中，您可以亲自观察 GPU 的发热、功耗、耗时、死锁和瓶颈：5 页模拟器、实验室角色教程（13 步）、用 GitHub 账号参与的名人堂，以及超过 3 小时就会爆炸的助手耐心槽。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html |

## 结构：正文 46 张 + 附录 17 张

演讲以正文 46 张为主（其中 7 张用工厂比喻讲解术语，4 张非常通俗地讲解学习与损失，另有 1 张现实检查，约 40–45 分钟）。问答与复习用的详细内容放在附录 17 张（A1–A17）。幻灯片顺序遵循教材，书中的图号（图 2.10–2.18）保持不变。

| 部分 | 幻灯片 | 内容 |
|---|---|---|
| 导入 · 为什么要听这节课 | 1–10 | 现在想要的事（一句“跳舞吧”→舞蹈视频）→ 以前的 AI（动作检测、文本分类、GAN、DLSS）→ 工厂比喻（以前：各自独立的作坊 / 现在：连成一条线的流水线）→ 仪表盘 A 瓶颈 · B 成本与功耗 · C 质量 → 案例：我们的服务器 → 今天的路线图 |
| 复习 · 2.1–2.2 | 11–13 | 文字工厂（自回归：生成一个，再放回去生成下一个）、图像工厂（迭代去噪：对整体反复精修）、机器做的事（矩阵乘法：一次设计图能产出多个产品） |
| 2.3 图像与视频生成 | 14–29 | 图像工厂的三台机器（接收→精修→印刷）、图 2.10 去噪（潜变量不是标准答案）、前向传播（流水线走一圈 → 噪声图 → 采样器去掉一部分）、去噪器如何学习（标准答案是混入的噪声，损失是 MSE 而非分类）、学习与损失通俗四讲（有答案的小测验 → 手算 4 个格子的损失、为什么要平方 → 选择（分类，−log）与命中（回归，差的平方）→ 拧旋钮减少扣分、梯度下降）、一步两圈（引导）、SDXL 与扩散 Transformer、图 2.11 SDXL 流程图、SDXL vs Qwen Image、Pust 步、视频生成（误差累积）、衡量结果的距离 vs 训练用损失、LLM 2023 vs 视频 2025 |
| 2.4 瓶颈 | 30–40 | ops:byte（10 款 GPU 对比）、算术强度（工作的性质）、图 2.12–2.13 屋脊线（GPU 10 款 · 现实修正）、现实检查（显存容量·主板 PCIe·模型大小）、预填充与解码、什么是注意力（为什么出现）、图 2.14–2.18 注意力计算表、62 的含义（机器利用率约 21%）、图像生成的瓶颈 |
| 2.5 注意力优化 | 41–44 | 为什么是注意力、FlashAttention、PagedAttention、新算法与 Mamba |
| 判定 · 总结 | 45–46 | 我们服务器的判定，回到工厂（速度·质量·成本雷达图） |
| 附录 | A1–A17 | KV 缓存、MoE、潜空间计算、补丁、视频成本、图 2.12·2.16·2.17 详解、矩阵大小、两张卡与显存、四个假设投票、讨论问题、术语一览、出处 |

## 演讲分工

| 角色 | 在演讲中负责的事 |
|---|---|
| 博士 | 每节提出问题并用一句话总结 |
| 助手 Haru | 用通俗的话解释教材术语 |
| 果蝇研究员 | 现场工程师，“我们的服务器上呢？” |
| 算盘宝 | 工厂厂长兼会计，速度与成本数字 |

## 操作

| 按键 | 动作 |
|---|---|
| ← → （或 PageUp/PageDown、空格） | 翻页 |
| Home / End | 第一张 / 正文最后一张 |
| T | 目录（快速跳转正文与附录） |
| G | 术语汇总 |
| N | 演讲者备注 |
| F | 全屏 |
| Esc | 关闭目录·术语窗口 |

- 在手机或平板上可左右滑动翻页。
- 页码在正文显示为“n / 42”，附录显示为“附录 n / 17”，进入附录时进度条会变成蓝色。
- 正文各处的 **“附录：… →”** 链接可进入附录详解，点 **“← 返回正文”** 即可回到原来的章节。
- 幻灯片下方的 **术语条** 给出本页出现的教材术语的通俗解释。
- 仪表盘可直接用滑块与按钮操作（选择 GPU、更改电价、更改步数等）。

## 数字标注

- 带 **书** 标记的数字为原书数值（例如 H100 FP16 ops:byte ≈ 295，注意力算术强度 62，去噪 30–50 步）。
- 电价（默认 150 韩元/kWh）等 **假设值** 在画面上已注明为假设，可直接修改。
- GPU 规格以厂商公开资料为准，采用张量 FP16 **稠密**值（不含稀疏）。
  - NVIDIA GeForce（RTX 5060 Ti·5070·5080·5090）按推理中常见的 **FP32 累加** 计算。在此条件下，张量速度为 FP16 累加的一半（NVIDIA RTX Blackwell 白皮书）。RTX 5060 Ti 按白皮书比例推算。
  - Quadro RTX 5000 与 H100 的 FP32 累加速度相同。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）为厂商公布的 FP16 矩阵稠密值。RX 9070 XT 依据 R9700 数据手册估算。
  - Intel（Arc B580、Arc Pro B60）按公开 INT8 TOPS 的一半估算。
- “现实修正”（计算 60%·带宽 80%）以及“现实检查”中工作内存 20%、PCIe 理论值均为 **假设值**。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 幻灯片正文（单文件，含图片与照片） |
| `IMG_03_slides.md` | 幻灯片配图制作说明：封面背景与分享预览提示词及使用方法 |
| `images/` | 放置所收到图片的文件夹（参见 `images/README.md`） |

无需外部脚本，单个文件即可运行。仅字体从 Google Fonts 加载，离线时以默认字体打开。若演讲场地网络不稳定，可下载 `index.html` 后用浏览器打开。

## 出处与标注

- 原著：Philip Kiely，*Inference Engineering*，Baseten Books，2026，第 2 章 2.1–2.5。书中图表保留编号并重新绘制。
- 2.1–2.2 复习：推理学习第 2 周解读 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 导入图：《AI 如何辨认并生成动作？—— 五个紧急任务》（安相善，https://adminmrobo.github.io/motion_ai_series_01/）任务 5-1~5-5
- 案例照片：演讲者的实验服务器与 GPU
- 角色（博士·助手 Haru·果蝇研究员·算盘宝）标准图：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© 安相善 ((株)M-Robo)

## 通俗指南 (easy_guide.html)

这是一份 29 张的合订本：前 12 张为本次演讲的导入部分，其后接 17 张将第 12 张之后的内容浓缩为核心关键词的通俗版（包括 4 张非常通俗的学习与损失讲解）。背景为白色，仪表盘也换成了通俗版（去噪行走、潜空间、前向传播、总结）。操作方式与本次演讲相同。

## 模拟器预览

这是一个实验室，让你亲手改变数值，观察当你对生成式 AI 说“让角色跳舞”时 GPU 内部会发生什么。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.zh.html

![跳舞事件 6 格：从提示词到完成视频](images/sim_dance.webp)
**① 跳舞事件 6 格。** 提示词 → 文本编码器 → 动作生成（火柴人）→ 姿态图（13 个关节）→ 基于姿态的生成（噪声逐渐去除）→ 视频。随所选 GPU 的速度，各格依次点亮。

![GPU 实物与结构图](images/sim_gpu.webp)
**② GPU 实物 · 结构图。** Quadro RTX 5000 正在运行 14B 模型。48 个 SM 格子按温度颜色闪烁；显存不足，24.7GB 通过 PCIe 从系统内存搬运。同时显示正在运行的内核、瓶颈标签，以及温度·风扇·功耗。

![调节面板与仪表](images/sim_ctl.webp)
**③ 调节面板 · 仪表。** 更改 GPU 10 款、模型、精度、分辨率、步数、FlashAttention、外部仓库写入（卸载）、并发请求、散热后，功耗·温度·显存·时间会重新计算。

![实验室教程](images/sim_tut.webp)
**④ 实验室教程。** 博士·助手·果蝇研究员·算盘宝以 13 步进行引导。点击“实验 1”，RTX 5070 会因显存不足（OOM）在第 5 格停下。

可体验的事件：显存不足(OOM) · 死锁 · 温度限制（83°C，频率 −15%） · 超过3小时就会爆发的助手耐心 · 对策（FlashAttention、FP8、减少步数） · 10款GPU对比 · 挑战模式（“哇！”从360p升到4K）

## 模拟器 (gpu_dance_simulator.html)

这是一个 5 页模拟器，可亲手调节，观察生成式 AI 收到“让角色跳舞”指令后 GPU 内部发生的事。

| 页 | 内容 |
|---|---|
| ① 工序查看 | 舞蹈事件6格（提示词 → 文本编码器 → 动作生成 → 姿态图 → 基于姿态的生成 → 视频），GPU实物（风扇、温度、功耗）与结构图（SM、L2、显存颗粒、PCIe，运行中的内核与瓶颈），挑战模式（成功则“哇！”并从360p升到4K），<b>助手的耐心</b>（模拟3小时愤怒条，每格耗时与瓶颈标出“凶手”，超过3小时爆发并GAME OVER），工厂流程图 |
| ② 调节盘 · 仪表盘 | GPU 10 款、主板 PCIe、模型（Wan 2.1 1.3B·14B）、精度、分辨率、帧数、步数、引导强度、FlashAttention、外部仓库写入（卸载）、并发请求、任务分配、功率限制、散热、室温 |
| ③ 事件日志 · 解说 | 像驱动日志一样累积的 18 种事件，并附引用教材表述的解说与对策 |
| ④ GPU 10 种对比 · 诊断 | 同一设置下 10 款 GPU 的耗时（对数刻度）、电费与最高温度，各卡的实效计算与诊断 |
| ⑤ 名人堂 | 将挑战模式的记录以 GitHub 议题提交并比拼的排行榜（官方·自由两类，各类别第一名），以及本机最佳记录 |

点击顶部的 **教程** 按钮，博士·助手·果蝇研究员·算盘宝会以 13 步引导实验（触发 OOM·死锁、FlashAttention 对策、挑战模式）。

挑战模式的 3 星条件为 **完成 · 无卸载（只用一个仓库就完成！）· 无热限制**。

### 名人堂的运作方式

- 每次记录的帖子中只包含 **设置值**。仓库中的 GitHub Actions 检查器（`.github/workflows/hall-of-fame.yml`）会用与模拟器相同的计算引擎（`.github/hof/engine.js`）重新计算时间·电量·星级。即使手动修改数字提交也无效。
- 通过时会附上 `名人堂` 标签；计算不符时会附上 `记录错误` 标签，并自动关闭议题。
- 名字只以 GitHub 账号显示，每人只计入最佳记录一条。
- 管理员添加 `排除` 标签后会从排名中移除。
- 官方类别为 81 帧、20 步以上、开启引导。其余为自由类别。
- `engine.js` 在 `sim/build` 时会从模拟器代码自动提取。请勿手动修改。

数值是根据规格表与公式得出的估算值。实效计算对 NVIDIA 现行显卡采用规格的 60%，对仅有规格表数值偏大的显卡则采用根据公开扩散模型测量得出的较低比例（Quadro RTX 5000 为 23%，Radeon 为 18%，Arc 为 22%）。火柴人与助手视频来自安相善的「动作 AI · 5-5 “跳舞吧”到舞蹈视频」的生成视频。

---

<a id="ja"></a>

# ボトルネックを探せ — インファレンスラーニング 3 週目 発表スライド

**AI 工場はどこで詰まるのか：速度・品質・コストのバランス**
『Inference Engineering』2 章 2.3–2.5（2.1–2.2 の復習を含む）· 発表約 35–40 分

▶ **スライドを開く:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html
▶ **同じ範囲の読み物解説:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

発表 · 安相善（(株)M-Robo 代表）
原典 · Philip Kiely, 『Inference Engineering』（Baseten Books, 2026）2 章

---

## 言語

このシリーズは韓国語の原本と外国語版 6 つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## 今週の資料まとめ

| 資料 | 内容 | 開く |
|---|---|---|
| 読み物解説 | 九つのステップのインタラクティブ解説（ブログ） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| 本発表のスライド | 本編 46 枚 + 付録 17 枚、工場のたとえ・GPU 10 種のダッシュボード | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html |
| やさしいガイド | 導入 12 枚 + 要点をやさしく 17 枚（白背景、初心者向け） | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ja.html |
| 「キャラクターを踊らせて」GPU シミュレーター | GPU の熱・電力・時間・デッドロック・ボトルネックを実際に起こして確かめられる5ページのシミュレーター、研究室キャラクターによる13段階のチュートリアル、GitHub アカウントで競うハイスコア殿堂、3時間を超えると爆発する助手の我慢ゲージ。 | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html |

## 構成：本編46枚 + 付録17枚

発表は本編46枚で行います（用語を工場のたとえで解く章7つ、学習と損失をとても平易に解く章4つ、現実チェック1枚を含め約40〜45分）。質疑応答と復習に使う詳細は付録17枚（A1〜A17）にまとめました。スライドの流れは教材の順序に従い、書籍の図番号（図2.10〜2.18）もそのまま使っています。

| 区間 | スライド | 内容 |
|---|---|---|
| 導入 · なぜこの講義を聞くのか | 1–10 | いま求めていること（「踊って」の一言 → ダンス動画）→ 以前のAI（動作検出・テキスト分類・GAN・DLSS）→ 工場のたとえ（以前：バラバラの工房 / いま：一本につながったライン）→ ダッシュボード A ボトルネック・B コスト/電力・C 品質 → 事例：うちのサーバー → 今日の地図 |
| 復習 · 2.1〜2.2 | 11–13 | 文章工場（自己回帰：一つ作って再び入れ、次の一つ）、絵の工場（反復ノイズ除去：全体を何度も磨く）、機械がすること（行列積：設計図を一度に製品いくつか） |
| 2.3 画像・動画生成 | 14–29 | 絵の工場の三つの機械（受付→磨き→印刷）、図2.10のノイズ除去（潜在値は正解ではない）、順伝播（ラインを一周 → ノイズ地図 → サンプラーが取り除く）、ディノイザーはどう学ぶか（正解は混ぜたノイズ、損失は MSE であり分類ではない）、学習と損失をとても平易に解く4枚（正解を知っているクイズ → マス4つの損失を手で計算・なぜ二乗か → 選ぶ（分類、−log）と当てる（回帰、差²）→ ダイヤルを回して減点を減らす・勾配降下）、一ステップで二周（ガイダンス）、SDXL と拡散トランスフォーマー、図2.11 SDXL の工程図、SDXL と Qwen Image の比較、フュースステップ、動画生成（誤差の累積）、結果を測る距離と学習用の損失、LLM 2023 と動画 2025 |
| 2.4 ボトルネック | 30–40 | ops:byte（GPU 10機種の比較）、算術強度（作業の性質）、図2.12〜2.13 ルーフライン（GPU 10機種・現実補正）、現実チェック（VRAM 容量・ボードの PCIe・モデルサイズ）、プリフィルとデコード、アテンションとは（なぜ登場したか）、図2.14〜2.18 アテンション計算表、62の意味（機械の稼働率約21%）、画像生成のボトルネック |
| 2.5 アテンション最適化 | 41–44 | なぜアテンションか、FlashAttention、PagedAttention、新しいアルゴリズムとマンバ |
| 判定 · まとめ | 45–46 | うちのサーバーの判定、工場に戻る（速度・品質・コストのレーダー） |
| 付録 | A1–A17 | KV キャッシュ、MoE、潜在空間の計算、パッチ、動画のコスト、図2.12・2.16・2.17 の詳細、行列の大きさ、二枚のカードと VRAM、四つの仮説の投票、討論の質問、用語のまとめ、出典 |

## 発表の役割

| キャラクター | 発表で担当すること |
|---|---|
| 博士 | 各節で問いを投げ、一行にまとめる |
| 助手ハル | 教材の用語をやさしい言葉で解説 |
| ショウジョウバエ研究員 | 現場のエンジニア、「うちのサーバーでは？」 |
| アバボット | 工場長兼会計、速度・コストの数字 |

## 操作

| キー | 動作 |
|---|---|
| ← → （または PageUp/PageDown、スペース） | ページめくり |
| Home / End | 最初のスライド / 本編の最後のスライド |
| T | 目次（本編・付録へのショートカット） |
| G | 用語をまとめて見る |
| N | 発表者ノート |
| F | 全画面 |
| Esc | 目次・用語の窓を閉じる |

- スマートフォン・タブレットでは左右にスワイプしてめくります。
- ページ番号は本編が「n / 42」、付録が「付録 n / 17」と表示され、付録では進捗バーが青色に変わります。
- 本編の各所にある **「付録: … →」** リンクから付録の詳細に入り、**「本編に戻る ←」** で元の章に戻れます。
- スライド下部の **用語バー** に、その章に出てきた教材用語のやさしい解説があります。
- ダッシュボードはスライダーやボタンで直接動かせます（GPU の選択、電気料金の変更、ステップ数の変更など）。

## 数字の表記

- **書籍** の印が付いた数字は原典の値です（例：H100 FP16 ops:byte ≈ 295、アテンションの算術強度 62、ノイズ除去 30〜50ステップ）。
- 電気料金（既定値 150ウォン/kWh）などの **仮定値** は、画面上で仮定値と明記しており、直接変更できます。
- GPU の仕様は製造元の公開資料に基づき、テンソル FP16 **密** 値を使っています（スパース性は除く）。
  - NVIDIA GeForce（RTX 5060 Ti・5070・5080・5090）は、推論でよく使われる **FP32 累積** を基準にしています。この条件ではテンソル速度は FP16 累積の半分になります（NVIDIA RTX Blackwell ホワイトペーパー）。RTX 5060 Ti はホワイトペーパーの比率で算出しました。
  - Quadro RTX 5000 と H100 は FP32 累積でも同じ速度です。
  - AMD（RX 9070 XT、Radeon AI PRO R9700）は製造元の FP16 行列の密値です。RX 9070 XT は R9700 のデータシートに基づく概算です。
  - Intel（Arc B580、Arc Pro B60）は公開の INT8 TOPS の半分で概算しました。
- 「現実補正」（計算 60%・帯域 80%）と「現実チェック」の作業メモリ 20%・PCIe の理論値は **仮定値** です。

## ファイル構成

| ファイル | 説明 |
|---|---|
| `index.html` | スライド本体（単一ファイル、図・写真を含む） |
| `IMG_03_slides.md` | スライド用画像の制作仕様書：表紙背景・共有プレビュー用プロンプトと入れ方 |
| `images/` | 受け取った画像を入れるフォルダ（`images/README.md` を参照） |

外部スクリプトなしで、ファイル一つで動作します。フォントだけ Google Fonts から取得し、オフラインでは標準フォントで開きます。発表会場のネットが不安定な場合は `index.html` をダウンロードしてブラウザで開いてください。

## 出典と表記

- 原典：Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 第2章 2.1〜2.5。書籍の図は番号をそのままにして描き直しました。
- 2.1〜2.2 復習：推論ラーニング2週目の解説 (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- 導入の図：『AI は動作をどう見分け、作るのか？ — 緊急ミッション五つ』（アン・サンソン、https://adminmrobo.github.io/motion_ai_series_01/）ミッション 5-1〜5-5
- 事例の写真：発表者の実験用サーバーと GPU
- キャラクター（博士・助手ハル・ショウジョウバエ研究員・アバボット）の基準画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© アン・サンソン ((株)M-Robo)

## やさしいガイド (easy_guide.html)

本発表の導入12枚に、12枚以降の内容を要点中心にやさしくまとめた17枚（学習と損失をとても平易に解く4枚を含む）を加えた29枚の合本です。背景は白で、ダッシュボードもやさしい版（ノイズ除去の歩み、潜在空間、順伝播、まとめ）に変えました。操作は本発表と同じです。

## シミュレーターのプレビュー

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で何が起きるかを、値を直接変えながら見る実験室です。▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ja.html

![ダンスイベント6マス：プロンプトから完成動画まで](images/sim_dance.webp)
**① ダンスイベント6マス。** プロンプト → テキストエンコーダー → 動作生成（棒人形）→ ポーズマップ（関節13個）→ ポーズに基づく生成（ノイズが晴れる）→ 動画。選んだ GPU の速度に合わせてマスが一つずつ点灯します。

![GPU の実物と構造図](images/sim_gpu.webp)
**② GPU の実物・構造図。** Quadro RTX 5000 が 14B モデルを動かしている最中です。SM 48個が熱の色で点滅し、VRAM が足りないため 24.7GB をシステム RAM から PCIe 経由で運んでいます。実行中のカーネル、ボトルネックの札、温度・ファン・電力も一緒に見えます。

![調整盤と計器盤](images/sim_ctl.webp)
**③ 調整盤・計器盤。** GPU 10機種、モデル、精度、解像度、ステップ数、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、冷却を変えると、電力・温度・VRAM・時間が再計算されます。

![研究室のチュートリアル](images/sim_tut.webp)
**④ 研究室のチュートリアル。** 博士・助手・ショウジョウバエ研究員・アバボットが13段階で案内します。「実験1」を押すと RTX 5070 で VRAM 不足（OOM）が起き、5番目のマスから止まります。

起こりうる出来事: VRAM不足(OOM)・デッドロック・熱制限(83°C、クロック−15%)・3時間を超えると爆発する助手の忍耐・対処法(FlashAttention・FP8・ステップ数を減らす)・GPU 10機種の比較・チャレンジモード(「おっ！」360p→4K)

## シミュレーター (gpu_dance_simulator.html)

生成 AI に「キャラクター踊って」と頼んだとき、GPU の中で起きることを自分で調整しながら見る5ページのシミュレーターです。

| ページ | 内容 |
|---|---|
| ① 工程を見る | ダンスイベント6マス(プロンプト→テキストエンコーダ→動作生成→ポーズマップ→ポーズに基づく生成→映像)、GPUの実物(ファン・熱・電力)と構造図(SM・L2・メモリチップ・PCIe、実行中のカーネルとボトルネック)、チャレンジモード(成功すると「おっ！」と言って360p→4K)、<b>助手の忍耐</b>(シミュレーション3時間の怒りゲージ、マスごとにかかった時間・ボトルネックを合わせて「犯人」を表示、3時間を超えると爆発してGAME OVER)、工場の工程図 |
| ② 調整板・計器盤 | GPU 10機種、ボードの PCIe、モデル（Wan 2.1 1.3B・14B）、精度、解像度、フレーム数、ステップ数、ガイダンス、FlashAttention、外部倉庫への書き出し（オフロード）、同時リクエスト、作業の配分、電力制限、冷却、室温 |
| ③ イベントログ・解説 | ドライバーのログのように積み重なる出来事18種、教材の表現を借りた解説と対処 |
| ④ GPU 10種比較・診断 | 同じ設定で10機種を動かした時間（ログ目盛り）・電気代・最高温度、カードごとの実効計算、診断 |
| ⑤ 殿堂 | チャレンジモードの記録を GitHub の issue に上げて競うランキング（公式・自由部門、部門ごとの1位）、自分の機器の最高記録 |

一番上の **チュートリアル** ボタンを押すと、博士・助手・ショウジョウバエ研究員・アバボットが13段階で実験を案内します（OOM・デッドロックを起こす、FlashAttention による対処、チャレンジモード）。

チャレンジモードの星3つは **完成・オフロードなし（倉庫ひとつで完結！）・熱制限なし** です。

### ハイスコア殿堂の仕組み

- 記録の投稿には、プレイごとに **設定値だけ** が入ります。リポジトリの GitHub Actions 検査ツール（`.github/workflows/hall-of-fame.yml`）が、シミュレーターと同じ計算エンジン（`.github/hof/engine.js`）で時間・電気・星を再計算します。数字を書き換えて提出しても意味がありません。
- 通れば `殿堂入り` のラベル、計算が合わなければ `記録エラー` のラベルとともに issue が自動で閉じられます。
- 名前は GitHub アカウントの名前だけで表示され、一人につき最も良い記録一つだけを数えます。
- 管理者が `除外` のラベルを付けるとランキングから外れます。
- 公式部門はフレーム数81・20ステップ以上・ガイダンス有効です。それ以外は自由部門です。
- `engine.js` は `sim/build` の際にシミュレーターのコードから自動で取り出されます。手で直さないでください。

数字は仕様表と公式から作った概算値です。実効計算では、NVIDIA の現行カードには仕様の60%を、仕様表だけが大きいカードには公開の拡散モデル測定に合わせた低い比率（Quadro RTX 5000 23%、Radeon 18%、Arc 22%）を使います。棒人形・助手の映像は「動作 AI · 5-5『踊って』からダンス動画へ」（アン・サンソン）の生成映像です。

---

<a id="uz"></a>

# Tiqilinchni toping — Inferens Learning 3-hafta ma’ruza slaydlari

**AI zavodi qayerda to‘xtaydi: tezlik, sifat va xarajat muvozanati**
『Inference Engineering』 2-bob 2.3–2.5 (2.1–2.2 takrori bilan) · ma’ruza taxminan 35–40 daqiqa

▶ **Slaydlarni ochish:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html
▶ **Shu doiradagi o‘qish uchun sharh:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Taqdimot · Ahn Sangsun (M-Robo kompaniyasi rahbari)
Asl manba · Philip Kiely, 『Inference Engineering』 (Baseten Books, 2026) 2-bob

---

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet el tilidagi nusxaga ega.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tadi. Tarjima manzili orqali kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Til nusxasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Bu haftaning materiallari

| Material | Nima | Ochish |
|---|---|---|
| O‘qish uchun sharh | To‘qqiz qadamli interaktiv sharh (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Ushbu ma’ruza slaydlari | Asosiy qism 46 slayd + ilova 17 slayd, zavod tashbehi · GPU 10 turli boshqaruv paneli | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html |
| Oson qo‘llanma | Kirish 12 slayd + asosiy 17 slayd (oq fon, boshlang‘ichlar uchun) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.uz.html |
| «Personaj raqs tushsin» GPU simulyatori | GPU ichidagi issiqlik, quvvat, vaqt, deadlock va bottleneck'larni bevosita keltirib chiqarib koʻradigan 5 sahifali simulyator; laboratoriya personajlari bilan 13 bosqichli qoʻllanma; GitHub ID bilan bellashadigan Shon-sharaf zali; 3 soatdan oshsa portlaydigan yordamchining sabr oʻlchagichi | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html |

## Tarkibi: asosiy qism 46 slayd + ilova 17 slayd

Taqdimot asosiy 46 slayddan iborat (atamalarni zavod tashbehi bilan tushuntiruvchi 7 slayd, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd, real tekshiruv 1 slayd qoʻshilib, taxminan 40–45 daqiqa). Savol-javob va takrorlash uchun batafsil mazmun 17 ilova slaydiga (A1–A17) joylashtirildi. Slaydlar ketma-ketligi darslik tartibiga amal qiladi, kitobdagi rasm raqamlari (2.10–2.18) oʻzgarishsiz qoldirilgan.

| Bo‘lim | Slayd | Mazmun |
|---|---|---|
| Kirish · Nega bu dars? | 1–10 | Hozir kerak boʻlgan ish ("raqs tushir" degan bir gap → raqs videosi) → avvalgi AI (harakatni aniqlash, matn tasnifi, GAN, DLSS) → zavod tashbehi (avval: alohida ustaxonalar / hozir: bir liniyaga ulangan) → boshqaruv paneli A bottleneck · B xarajat va quvvat · C sifat → misol: bizning server → bugungi xarita |
| Takrorlash · 2.1–2.2 | 11–13 | Matn zavodi (avtoregressiya: bittasini yasash, qayta kiritish, keyingisi), rasm zavodi (takroriy denoising: butunni bir necha marta silliqlash), mashina nima qiladi (matritsa koʻpaytirish: bitta chizmadan bir nechta mahsulot) |
| 2.3 Tasvir va video yaratish | 14–29 | Rasm zavodining uch mashinasi (qabul → silliqlash → chop etish), 2.10-rasm denoising (latent qiymat javob emas), oldinga yoʻnalish (liniya bir aylanishi → shovqin xaritasi → sampler olib tashlaydi), denoiser qanday oʻrganadi (javob aralashtirilgan shovqin, yoʻqotish MSE, tasnif emas), oʻrganish va yoʻqotish juda sodda 4 slayd (javobi maʼlum test → 4 katakli yoʻqotishni qoʻlda hisoblash, nega kvadrat → tanlash (tasnif, −log) va taxmin (regressiya, farq²) → tugmani burab jarimani kamaytirish, gradient tushishi), bir qadamda ikki aylanish (guidance), SDXL va diffuzion transformer, 2.11-rasm SDXL jarayon sxemasi, SDXL va Qwen Image, FuseStep, video yaratish (xatolar yigʻilishi), natijani oʻlchagan masofa va oʻquv yoʻqotishi, LLM 2023 va video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (10 GPU taqqoslash), arifmetik intensivlik (ishning xususiyati), 2.12–2.13-rasm roofline (10 GPU · real tuzatish), real tekshiruv (VRAM hajmi, plata PCIe, model hajmi), prefill va decode, attention nima (nega paydo boʻldi), 2.14–2.18-rasm attention hisob jadvali, 62 nimani bildiradi (mashina bandligi taxminan 21%), rasm yaratish bottleneck'i |
| 2.5 Attention optimallashtirish | 41–44 | Nega attention, FlashAttention, PagedAttention, yangi algoritmlar va Mamba |
| Hukm · Xulosa | 45–46 | Bizning server boʻyicha hukm, zavodga qaytish (tezlik · sifat · xarajat radari) |
| Ilova | A1–A17 | KV kesh, MoE, latent fazo hisobi, patchlar, video xarajati, 2.12·2.16·2.17-rasmlar batafsil, matritsa oʻlchamlari, ikki karta va VRAM, toʻrt gipoteza ovoz berish, muhokama savollari, atamalar lugati, manbalar |

## Taqdimot rollari

| Personaj | Taqdimotdagi vazifasi |
|---|---|
| Doktor | Har bo‘limda savol beradi va bir gapda xulosa qiladi |
| Yordamchi Haru | Darslik atamalarini oddiy tilda tushuntiradi |
| Meva pashshasi tadqiqotchisi | Dala muhandisi, "bizning serverda-chi?" |
| AbaBot | Zavod boshligʻi va hisobchi, tezlik va xarajat raqamlari |

## Boshqaruv

| Tugma | Amal |
|---|---|
| ← → (yoki PageUp/PageDown, probel) | Oʻtish |
| Home / End | Birinchi slayd / asosiy qismning oxirgi slayди |
| T | Mundarija (asosiy qism va ilova uchun tezkor havola) |
| G | Atamalar toʻplami |
| N | Ma’ruzachi izohi |
| F | To‘liq ekran |
| Esc | Mundarija va lugat oynasini yopish |

- Telefon yoki planshetda chapga-oʻngga surib oʻtiladi.
- Sahifa raqami asosiy qismda "n / 42", ilovada "Ilova n / 17" shaklida koʻrsatiladi, ilovada progress chizigʻi koʻk rangga oʻtadi.
- Asosiy qism ichidagi **"Ilova: … →"** havolalari ilova batafsiliga olib boradi, **"Asosiy qismga qaytish ←"** orqali esa oʻsha slaydga qaytiladi.
- Slayd pastidagi **atamalar tasmasi**da oʻsha slaydda uchragan darslik atamalarining oddiy izohi bor.
- Boshqaruv paneli surgich va tugmalar bilan darhol ishlaydi (GPU tanlash, elektr narxini oʻzgartirish, bosqichlar sonini oʻzgartirish va boshqalar).

## Raqamlar belgisi

- **Kitob** belgisi bilan koʻrsatilgan raqamlar asl manbadagi qiymatlar (masalan H100 FP16 ops:byte ≈ 295, attention arifmetik intensivligi 62, denoising 30–50 bosqich).
- Elektr narxi (standart 150 won/kWh) kabi **taxminiy qiymatlar** ekrandа taxmin deb yozilgan va siz uni oʻzgartirishingiz mumkin.
- GPU spetsifikatsiyalari ishlab chiqaruvchining ochiq maʼlumotlari asosida, tensor FP16 **zich** qiymatlari olingan (siyraklik hisobga olinmagan).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) xulosa chiqarishda keng tarqalgan **FP32 akkumulyator** asosida olingan. Bu sharoitda tensor tezligi FP16 akkumulyatordagi tezlikning yarmi (NVIDIA RTX Blackwell oq qogʻozi). RTX 5060 Ti oq qogʻozdagi nisbat boʻyicha hisoblangan.
  - Quadro RTX 5000 va H100 da FP32 akkumulyator tezligi ham bir xil.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) ishlab chiqaruvchining FP16 matritsa zich qiymatlari. RX 9070 XT R9700 datasheet boʻyicha taxminiy.
  - Intel (Arc B580, Arc Pro B60) ochiq INT8 TOPS qiymatining yarmi sifatida taxminan olingan.
- "Real tuzatish" (hisoblash 60%, polosa 80%) va "real tekshiruv"dagi ish xotirasi 20% hamda PCIe nazariy qiymati **taxminiy qiymatlar**.

## Fayl tuzilishi

| Fayllar | Izoh |
|---|---|
| `index.html` | Slaydlarning asosiy fayli (yagona fayl, rasm va fotosuratlar bilan) |
| `IMG_03_slides.md` | Slayd uchun rasm yaratish spetsifikatsiyasi: muqova foni va ulashish oldindan koʻrinishi uchun prompt hamda uni qanday qoʻyish |
| `images/` | Olingan rasmlarni qoʻyadigan papka (`images/README.md` ga qarang) |

Tashqi skriptsiz bitta fayl sifatida ishlaydi. Faqat shrift Google Fonts dan olinadi, oflaynda standart shrift bilan ochiladi. Taqdimot zalida internet notekis boʻlsa, `index.html` ni yuklab brauzerda oching.

## Manbalar va belgilash

- Asl manba: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, 2-bob 2.1–2.5. Kitob rasmlari raqami saqlangan holda qayta chizilgan.
- 2.1–2.2 takrori: Inferens o‘rganish 2-hafta sharhi (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Kirish rasmi: «AI harakatni qanday tanib, yaratadi? — beshta shoshilinch topshiriq» (An Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) 5-1~5-5 topshiriqlar
- Misol fotosurati: ma’ruzachining tajriba serveri va GPU
- Personajlar (doktor·yordamchi Haru·meva pashshasi tadqiqotchisi·AbaBot) uchun asosiy rasmlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo)

## Oson qoʻllanma (easy_guide.html)

Bu taqdimotning kirish qismidagi 12 slayd va 12-slayddan keyingi mazmunni asosiy kalit soʻzlar boʻyicha soddalashtirilgan 17 slayd (jumladan, oʻrganish va yoʻqotishni juda sodda tushuntiruvchi 4 slayd) qoʻshilgan 29 slaydli birlashtirilgan nusxa. Oq fonda, boshqaruv paneli ham oson versiyaga oʻzgartirilgan (shovqinni tozalash, latent fazo, oldinga yoʻnalish, xulosa). Boshqaruv asosiy taqdimot bilan bir xil.

## Simulyator oldindan koʻrinishi

Bu sinov xonasi: generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini qiymatlarni oʻzgartirib bevosita koʻrasiz. ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.uz.html

![Raqs voqeasi 6 katakda: promptdan tayyor videogacha](images/sim_dance.webp)
**① Raqs voqeasi 6 katak.** Prompt → matn enkoderi → harakat yaratish (tayoqcha figura) → poza xaritasi (13 bo‘g‘in) → poza asosida yaratish (shovqin tozalanadi) → video. Tanlangan GPU tezligida kataklar birma-bir yonadi.

![GPU jismoniy koʻrinishi va tuzilmasi](images/sim_gpu.webp)
**② GPU jismoniy koʻrinishi · tuzilma.** Quadro RTX 5000 14B modelni ishga tushirmoqda. 48 SM katakchasi issiqlik rangida porlaydi, VRAM yetmagani uchun 24.7GB tizim RAM dan PCIe orqali keltiriladi. Ishlayotgan yadro, bottleneck yorligʻi, harorat·ventilyator·quvvat bilan birga koʻrinadi.

![Boshqaruv paneli va oʻlchov asboblari](images/sim_ctl.webp)
**③ Boshqaruv paneli · oʻlchov asboblari.** GPU 10 tur, model, aniqlik, oʻlcham, bosqichlar, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, sovutishni oʻzgartirsangiz, quvvat·harorat·VRAM·vaqt qayta hisoblanadi.

![Laboratoriya qoʻllanmasi](images/sim_tut.webp)
**④ Laboratoriya qoʻllanmasi.** Doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqich boʻyicha yoʻl koʻrsatadi. "1-tajriba"ni bossangiz RTX 5070 da VRAM yetishmovchiligi (OOM) yuz beradi va 5-katakdan toʻxtaydi.

Boshdan kechirish mumkin bo‘lgan voqealar: VRAM yetishmasligi (OOM) · deadlock · issiqlik cheklovi (83°C, chastota −15%) · 3 soatdan oshsa portlaydigan yordamchining sabr-toqati · dorilar (FlashAttention·FP8·kam qadam) · 10 turdagi GPU taqqoslash · jang rejimi ("Voy!" 360p → 4K)

## Simulyator (gpu_dance_simulator.html)

Generativ AI ga "personaj raqsga tushsin" degan buyruq berilganda GPU ichida nima boʻlishini oʻzingiz boshqarib koʻradigan 5 sahifali simulyator.

| -bet | Mazmun |
|---|---|
| ① Jarayonni ko‘rish | Raqs voqeasi 6 katak (so‘rov → matn kodlovchi → harakat generatsiyasi → poza xaritasi → poza asosidagi generatsiya → video), GPU jismoniy ko‘rinishi (fan·issiqlik·quvvat) va sxema (SM·L2·xotira chiplari·PCIe, ishlayotgan yadro va tor joy), jang rejimi (muvaffaqiyatda "Voy!" deb 360p → 4K), <b>yordamchining sabr-toqati</b> (simulyatsiya 3 soatlik g‘azab o‘lchagichi, har katakda sarflangan vaqt va tor joy «aybdor» sifatida belgilanadi, 3 soatdan oshsa portlash va GAME OVER), zavod jarayon sxemasi |
| ② Boshqaruv · ko‘rsatkichlar | GPU 10 tur, plata PCIe, model (Wan 2.1 1.3B·14B), aniqlik, oʻlcham, kadrlar, bosqichlar, gidance, FlashAttention, tashqi omborga yozish (offloading), parallel soʻrovlar, ish taqsimoti, quvvat cheklovi, sovutish, xona harorati |
| ③ Voqealar jurnali · izoh | Drayver jurnali kabi yigʻiladigan 18 hodisa, darslik iboralaridan foydalangan izoh va davolash usullari |
| ④ 10 GPU solishtirish · tashxis | Bir xil sozlamada 10 kartaning vaqti (jurnal shkalasi), elektr narxi, eng yuqori harorat, kartalar boʻyicha samarali hisob, tashxis |
| ⑤ Shon-sharaf zali | Chaqiriq rejimi natijalarini GitHub issue orqali joylab bellashadigan reyting (rasmiy va erkin toifa, toifa boʻyicha 1-oʻrin), oʻz qurilmangizning eng yaxshi natijasi |

Yuqoridagi **Qoʻllanma** tugmasini bossangiz, doktor·yordamchi·meva pashshasi tadqiqotchisi·AbaBot 13 bosqichda tajribani koʻrsatadi (OOM va deadlock keltirib chiqarish, FlashAttention davosi, chaqiriq rejimi).

Chaqiriq rejimidagi 3 yulduz **toʻliq · tashqi omborsiz (bitta ombor bilan tugaydi!) · issiqlik cheklovisiz** degani.

### Shon-sharaf zali shunday ishlaydi

- Har bir natija postida faqat **sozlamalar qiymati** boʻladi. Repozitoriydagi GitHub Actions tekshiruvchisi (`.github/workflows/hall-of-fame.yml`) simulyator bilan bir xil hisoblash mexanizmi (`.github/hof/engine.js`) orqali vaqt, elektr va yulduzlarni qayta hisoblaydi. Raqamni tahrirlab yuborish foydasiz.
- Oʻtsa `Shon-sharaf` yorligʻi, hisob mos kelmasa `Natija xato` yorligʻi bilan issue avtomatik yopiladi.
- Ism faqat GitHub ID bilan koʻrsatiladi, bir kishidan faqat eng yaxshi bitta natija hisobga olinadi.
- Administrator `chiqarish` yorligʻini qoʻysa, reytingdan chiqariladi.
- Rasmiy toifa: 81 kadr, 20 bosqichdan koʻp, gidance yoqilgan. Qolganlari erkin toifa.
- `engine.js` `sim/build` vaqtida simulyator kodidan avtomatik olinadi. Qoʻlda tahrirlamang.

Raqamlar spetsifikatsiya jadvali va formulalar asosida olingan taxminiy qiymatlar. Samarali hisob NVIDIA ning joriy kartalari uchun spetsifikatsiyaning 60% ini, faqat spetsifikatsiya jadvali katta boʻlgan kartalar uchun esa ochiq diffuzion model oʻlchovlariga mos past nisbatni (Quadro RTX 5000 23%, Radeon 18%, Arc 22%) oladi. Harakatli figura va yordamchi videolari «Harakat AI · 5-5 "Raqs tushir"dan raqs videosigacha» (An Sangsun) dagi yaratilgan videolardir.

---

<a id="ru"></a>

# Найди узкое место — слайды 3-й недели курса инференс-обучения

**Где в AI-фабрике возникают затыки: баланс скорости, качества и стоимости**
«Inference Engineering», глава 2, разделы 2.3–2.5 (с повторением 2.1–2.2) · презентация около 35–40 минут

▶ **Открыть слайды:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html
▶ **Текст для чтения по тому же диапазону:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Презентация · Ан Сансун (генеральный директор M-Robo)
Первоисточник · Philip Kiely, «Inference Engineering» (Baseten Books, 2026), глава 2

---

## Язык

Этот цикл доступен на корейском оригинале и на шести иностранных языках.

- Выбор: выберите в верхнем меню поле 🌐 Язык или банер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если открыт адрес переводной версии, она откроется как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Материалы этой недели

| Материал | Что это | Открыть |
|---|---|---|
| Текст для чтения | Интерактивный разбор в девяти шагах (блог) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Слайды этой презентации | Основная часть 46 слайдов + приложение 17 слайдов, аналогия с фабрикой, панель 10 GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html |
| Простой гид | Введение 12 слайдов + главное в 17 слайдах (белый фон, для начинающих) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.ru.html |
| Симулятор GPU «Танцуй, персонаж» | Симулятор на 5 экранов, где вы сами запускаете перегрев, простой и дедлок GPU во время генерации танцевального видео; 13-шаговый учебник с персонажами лаборатории; зал славы с рейтингом по GitHub-ID; шкала терпения ассистента, которая взрывается, если прошло больше 3 часов. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html |

## Состав: основная часть 46 слайдов + приложение 17 слайдов.

Доклад — это основная часть из 46 слайдов (7 слайдов, где термины объясняются через аналогию с фабрикой, 4 слайда, где обучение и функция потерь объясняются очень просто, и 1 слайд практической проверки; примерно 40–45 минут). Подробности для вопросов и повторения оставлены в приложении из 17 слайдов (A1–A17). Порядок слайдов следует учебнику, номера рисунков книги (рис. 2.10–2.18) сохранены.

| Раздел | Слайды | Содержание |
|---|---|---|
| Вступление · Зачем этот курс | 1–10 | Что нужно сейчас (одна фраза «танцуй» → танцевальное видео) → прежний ИИ (распознавание движения, классификация текста, GAN, DLSS) → аналогия с фабрикой (раньше: отдельные мастерские / теперь: единая линия) → панель A узкое место · B стоимость и энергия · C качество → кейс: наш сервер → карта на сегодня |
| Повторение · 2.1–2.2 | 11–13 | Фабрика текстов (авторегрессия: создать один элемент, снова подать его, создать следующий), фабрика картинок (повторное шумоподавление: несколько раз дорабатывать всё целиком), что делает машина (матричное умножение: один чертёж — сразу несколько изделий) |
| 2.3 Генерация изображений и видео | 14–29 | Три машины фабрики картинок (приём → доработка → печать), рис. 2.10 шумоподавление (латентное значение не является правильным ответом), прямой проход (один проход линии → карта шума → сэмплер убирает шум), как обучается шумоподавитель (правильный ответ — смешанный шум, функция потерь — MSE, а не классификация), обучение и функция потерь очень просто, 4 слайда (викторина с известным ответом → вычисляем потери по 4 клеткам вручную, зачем возведение в квадрат → выбор (классификация, −log) против угадывания (регрессия, квадрат разницы) → крутим ручку, чтобы уменьшить штраф, градиентный спуск), два прохода за один шаг (guidance), SDXL и диффузионный трансформер, рис. 2.11 схема SDXL, SDXL против Qwen Image, шаги fusion, генерация видео (накопление ошибки), расстояние до результата против функции потерь обучения, LLM 2023 против видео 2025 |
| 2.4 Узкие места | 30–40 | ops:byte (сравнение 10 GPU), арифметическая интенсивность (свойство работы), рис. 2.12–2.13 roofline (10 GPU · поправка на реальность), практическая проверка (объём VRAM, PCIe платы, размер модели), prefill и decode, что такое внимание (почему появилось), рис. 2.14–2.18 таблица вычислений внимания, смысл 62 (загрузка машины около 21%), узкое место генерации изображений |
| 2.5 Оптимизация внимания | 41–44 | Почему внимание, FlashAttention, PagedAttention, новые алгоритмы и Mamba |
| Вердикт · Итоги | 45–46 | Вердикт для нашего сервера, возвращение на фабрику (радар скорости, качества и стоимости) |
| Приложение | A1–A17 | KV-кэш, MoE, расчёт латентного пространства, патчи, стоимость видео, подробно рис. 2.12·2.16·2.17, размеры матриц, две карты и VRAM, голосование по четырём гипотезам, вопросы для обсуждения, словарь терминов, источники |

## Роли в докладе

| Персонаж | Что делает в докладе |
|---|---|
| Доктор | Задаёт вопрос на каждом разделе и подводит итог одной строкой |
| Ассистент Хару | Объясняет термины учебника простыми словами |
| Исследователь-дрозофила | Полевой инженер, «а как у нас на сервере?» |
| АбаБот | Начальник цеха и бухгалтер, цифры скорости и стоимости |

## Управление

| Клавиша | Действие |
|---|---|
| ← → (или PageUp/PageDown, пробел) | Листать |
| Home / End | Первый слайд / последний слайд основной части |
| T | Оглавление (быстрый переход к основной части и приложению) |
| G | Все термины |
| N | Заметки докладчика |
| F | Полный экран |
| Esc | Закрыть окна оглавления и словаря |

- На телефоне и планшете листайте влево и вправо.
- Номер страницы отображается как «n / 42» в основной части и «Приложение n / 17» в приложении; в приложении полоса прогресса становится синей.
- По всей основной части есть ссылки **«Приложение: … →»**, ведущие к подробностям приложения; **«← Вернуться к основной части»** возвращает на исходный слайд.
- В нижней полосе терминов каждого слайда есть простое объяснение терминов учебника, использованных на этом слайде.
- Панели управляются ползунками и кнопками напрямую (выбор GPU, изменение тарифа на электричество, количество шагов и т. д.).

## Обозначение чисел

- Числа с пометкой **книга** взяты из оригинала (например, H100 FP16 ops:byte ≈ 295, арифметическая интенсивность внимания 62, 30–50 шагов шумоподавления).
- **Допущения**, такие как тариф на электричество (по умолчанию 150 вон/кВт·ч), подписаны на экране как допущения, и их можно менять.
- Характеристики GPU — по публичным данным производителей, используются плотные значения тензорного FP16 (без учёта разреженности).
  - NVIDIA GeForce (RTX 5060 Ti·5070·5080·5090) для инференса считается с **накоплением FP32**, которое часто используется. В этом режиме скорость тензорных операций вдвое ниже, чем при накоплении FP16 (NVIDIA, белая книга RTX Blackwell). Для RTX 5060 Ti пересчёт сделан по соотношению из белой книги.
  - Quadro RTX 5000 и H100 работают с накоплением FP32 на той же скорости.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) — заявленные производителем плотные значения FP16 для матричных операций. Для RX 9070 XT — приблизительная оценка по datasheet R9700.
  - Intel (Arc B580, Arc Pro B60) — приблизительно половина заявленных значений INT8 TOPS.
- «Поправка на реальность» (вычисления 60%, пропускная способность 80%) и 20% рабочей памяти и теоретический PCIe в «практической проверке» — **допущения**.

## Состав файлов

| Файлы | Описание |
|---|---|
| `index.html` | Основной файл слайдов (один файл, включая рисунки и фото) |
| `IMG_03_slides.md` | Техническое задание на изображения для слайдов: промпты для фона обложки и превью для шаринга и порядок их вставки |
| `images/` | Папка для вставки полученных рисунков (см. `images/README.md`) |

Работает одним файлом без внешних скриптов. Только шрифты загружаются из Google Fonts; офлайн откроется со шрифтом по умолчанию. Если интернет на площадке нестабилен, скачайте `index.html` и откройте в браузере.

## Источники и attribution

- Первоисточник: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, глава 2, разделы 2.1–2.5. Рисунки книги перерисованы с сохранением номеров.
- Повторение 2.1–2.2: разбор 2-й недели курса инференс-инжиниринга (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Рисунок вступления: «Как ИИ распознаёт движения и создаёт их? — пять срочных миссий» (Ан Сансун, https://adminmrobo.github.io/motion_ai_series_01/) миссии 5-1~5-5
- Фото кейса: тестовый сервер и GPU докладчика
- Эталонные рисунки персонажей (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Inc.)

## Простое руководство (easy_guide.html)

Сводная версия из 29 слайдов: 12 вступительных слайдов этого доклада и 17 слайдов, в которых содержание после 12-го слайда сокращено до ключевых слов (включая 4 слайда, где обучение и функция потерь объясняются очень просто). Белый фон; симулятор тоже переделан в простую версию (шаги шумоподавления, латентное пространство, прямой проход, итоги). Управление такое же, как в основном докладе.

## Предпросмотр симулятора

Лаборатория, где можно менять значения и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж». ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.ru.html

![Шесть этапов танцевального события: от промпта до готового видео](images/sim_dance.webp)
**① Шесть этапов танцевального события.** Промпт → текстовый кодировщик → генерация движения (фигурка-палочка) → карта позы (13 суставов) → генерация по позе (шум уходит) → видео. Этапы загораются один за другим с той скоростью, которую задаёт выбранный GPU.

![Реальный GPU и схема](images/sim_gpu.webp)
**② Реальный GPU · схема.** Quadro RTX 5000 запускает модель на 14B. 48 SM мигают цветом нагрева, а VRAM не хватает, поэтому 24,7 ГБ подгружаются из системной RAM по PCIe. Видны работающее ядро, метка узкого места, температура, вентилятор и мощность.

![Панель управления и приборы](images/sim_ctl.webp)
**③ Панель управления · приборы.** Выбор из 10 GPU, модели, точности, разрешения, шагов, FlashAttention, выгрузки во внешнее хранилище (offloading), параллельных запросов, охлаждения — при изменении пересчитываются мощность, температура, VRAM и время.

![Учебник лаборатории](images/sim_tut.webp)
**④ Учебник лаборатории.** Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов. «Эксперимент 1» на RTX 5070 вызывает нехватку VRAM (OOM), и работа останавливается с 5-го шага.

Случаи, которые можно разобрать: нехватка VRAM (OOM) · взаимная блокировка · ограничение по нагреву (83°C, частота −15%) · терпение ассистента, которое лопается после 3 часов · лекарства (FlashAttention, FP8, меньше шагов) · сравнение 10 видов GPU · режим испытания («Ого!» 360p → 4K)

## Симулятор (gpu_dance_simulator.html)

Симулятор на 5 экранов, где можно регулировать и смотреть, что происходит внутри GPU, когда в генеративный ИИ вводят «танцуй, персонаж».

| экран | Содержание |
|---|---|
| ① Вид процесса | Шесть клеток танцевального события (промпт → текстовый энкодер → генерация движения → карта позы → генерация по позе → видео), физический GPU (вентилятор, нагрев, питание) и схема (SM, L2, чипы памяти, PCIe с запущенным ядром и узким местом), режим испытания (при успехе «Ого!» и 360p → 4K), <b>терпение ассистента</b> (шкала гнева 3 часа симуляции, на каждой клетке — время и узкое место с отметкой «виновник», после 3 часов взрыв и GAME OVER), схема производственного процесса |
| ② Регуляторы · приборы | 10 GPU, PCIe платы, модель (Wan 2.1 1.3B·14B), точность, разрешение, кадры, шаги, guidance, FlashAttention, выгрузка во внешнее хранилище (offloading), параллельные запросы, распределение работы, ограничение мощности, охлаждение, комнатная температура |
| ③ Журнал событий · разбор | 18 типов событий, которые накапливаются, как журнал драйвера, пояснения и рецепты с опорой на формулировки учебника |
| ④ Сравнение 10 GPU · диагностика | Время при одинаковых настройках для 10 GPU (логарифмическая шкала), стоимость электричества, максимальная температура, эффективные вычисления по каждой карте, диагностика |
| ⑤ Зал славы | Рейтинг, где результаты режима испытания отправляются как GitHub Issues (официальная и свободная категории, первые места в каждой), личный рекорд на вашем устройстве |

Нажмите кнопку **Учебник** вверху, и Доктор, ассистент, исследователь-дрозофила и АбаБот проведут вас через 13 шагов эксперимента (вызов OOM и дедлока, рецепт FlashAttention, режим испытания).

Три звезды в режиме испытания: **готово · без выгрузки (всё в одном хранилище!) · без ограничения по теплу**.

### Как работает зал славы

- В записи о результате сохраняются **только значения настроек**. Проверяющий GitHub Actions в репозитории (`.github/workflows/hall-of-fame.yml`) пересчитывает время, электричество и звёзды тем же вычислительным движком, что и симулятор (`.github/hof/engine.js`). Подправить цифры невозможно.
- Если проверка пройдена, добавляется метка `зал славы`; если расчёт не сходится, добавляется метка `ошибка записи`, и issue закрывается автоматически.
- Имя отображается только как GitHub-ID, и у каждого человека учитывается один лучший результат.
- Если администратор ставит метку `исключено`, запись выпадает из рейтинга.
- Официальная категория: 81 кадр, 20 или больше шагов, guidance включён. Остальное — свободная категория.
- `engine.js` автоматически извлекается из кода симулятора при `sim/build`. Не редактируйте его вручную.

Цифры — приблизительные значения по таблицам характеристик и формулам. Для эффективных вычислений у актуальных карт NVIDIA берётся 60% от заявленного, а для карт, где есть только таблица характеристик, — более низкий коэффициент, подобранный по измерениям публичных диффузионных моделей (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). Фигурка-палочка и видео Хару — генерированные видео из «Движущийся ИИ · 5-5 "Танцуй" — от танца к видео» (Ан Сансун).

---

<a id="vi"></a>

# Đi tìm nghẽn — slide thuyết trình tuần 3 Inference Learning

**Nhà máy AI bị kẹt ở đâu: cân bằng giữa tốc độ, chất lượng và chi phí**
『Inference Engineering』 chương 2 mục 2.3–2.5 (kèm ôn tập 2.1–2.2) · Thuyết trình khoảng 35–40 phút

▶ **Mở slide:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html
▶ **Bài giải thích cùng phạm vi:** https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/

Thuyết trình · Ahn Sangsun (Giám đốc điều hành M-Robo)
Nguyên tác · Philip Kiely, "Inference Engineering" (Baseten Books, 2026) chương 2

---

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp chọn 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html) |
<!-- /i18n:langtable -->

## Tổng hợp tài liệu tuần này

| Tài liệu | Nội dung | Mở |
|---|---|---|
| Bài giải thích để đọc | Giải thích tương tác 9 bước (blog) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end/ |
| Slide thuyết trình chính | 46 slide phần chính + 17 slide phụ lục, bảng điều khiển nhà máy và 10 loại GPU | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/index.vi.html |
| Hướng dẫn dễ | 12 slide mở đầu + 17 slide ngắn gọn cho người mới (nền trắng) | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/easy_guide.vi.html |
| Mô phỏng GPU "nhảy theo nhân vật" | A 5-slide simulator where you directly trigger heat, power, time, deadlocks, and bottlenecks on the GPU while a dance video is generated; a 13-step lab character tutorial; a Hall of Fame competing by GitHub ID; and Haru's patience gauge that explodes after 3 hours. | https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html |

## Structure: 46 main slides + 17 appendix slides

The talk uses the 46 main slides (7 slides explaining terms with a factory analogy, 4 slides explaining learning and loss very simply, 1 reality-check slide; about 40–45 minutes). Detailed content for Q&A and review is kept in the 17 appendix slides (A1–A17). The slide flow follows the textbook order, and the textbook figure numbers (Figures 2.10–2.18) are kept as is.

| Section | Slides | Nội dung |
|---|---|---|
| Intro · Why take this lecture | 1–10 | What we want now (one word "dance" → dance video) → earlier AI (motion detection, text classification, GAN, DLSS) → factory analogy (before: separate workshops / now: one connected line) → dashboard A bottleneck · B cost & power · C quality → case: our server → today's map |
| Review · 2.1–2.2 | 11–13 | Text factory (autoregression: make one, feed it back, make the next), image factory (iterative denoising: refine the whole thing several times), what the machine does (matrix multiplication: one blueprint produces several products) |
| 2.3 Image & video generation | 14–29 | The three machines of the image factory (intake → refinement → printing), Figure 2.10 denoising (the latent value is not the answer), forward pass (one pass through the line → noise map → sampler removes it), how the denoiser learns (the target is the mixed-in noise; the loss is MSE, not classification), learning and loss explained very simply in 4 slides (quiz with known answers → computing loss by hand with 4 cells, why squared → choosing (classification, −log) vs hitting the number (regression, difference²) → turning the dial to reduce penalty, gradient descent), two passes per step (guidance), SDXL and the diffusion transformer, Figure 2.11 SDXL process diagram, SDXL vs Qwen Image, Fuse step, video generation (accumulated error), distance measured on results vs training loss, LLM 2023 vs video 2025 |
| 2.4 Bottleneck | 30–40 | ops:byte (comparing 10 GPUs), arithmetic intensity (the nature of the workload), Figures 2.12–2.13 roofline (10 GPUs · realistic correction), reality check (VRAM capacity, board PCIe, model size), prefill and decode, what attention is (why it appeared), Figures 2.14–2.18 attention calculation table, what 62 means (machine utilization about 21%), bottleneck of image generation |
| 2.5 Attention optimization | 41–44 | Why attention, FlashAttention, PagedAttention, new algorithms and Mamba |
| Verdict · Summary | 45–46 | Verdict on our server, back to the factory (radar of speed · quality · cost) |
| Appendix | A1–A17 | KV cache, MoE, latent space calculation, patches, video cost, details of Figures 2.12·2.16·2.17, matrix sizes, two cards and VRAM, four-hypothesis vote, discussion questions, term glossary, sources |

## Talk roles

| Character | Role in the talk |
|---|---|
| Tiến sĩ | Asks a question on each section and summarizes in one line |
| Assistant Haru | Explains textbook terms in plain words |
| Nhà nghiên cứu ruồi giấm | Field engineer, "how about on our server?" |
| AbaBot | Factory manager and accountant, speed and cost numbers |

## Controls

| Key | Action |
|---|---|
| ← → (or PageUp/PageDown, Space) | Next / previous |
| Home / End | First slide / last main slide |
| T | Table of contents (jump to main or appendix) |
| G | Term glossary |
| N | Presenter notes |
| F | Full screen |
| Esc | Close table of contents / glossary |

- On phones and tablets, swipe left and right to move between slides.
- Page numbers show "n / 42" for main slides and "Appendix n / 17" for the appendix; the progress bar turns blue in the appendix.
- Links marked **"Appendix: … →"** throughout the main slides take you to appendix details, and **"← Back to main"** returns you to the original slide.
- The **term strip** at the bottom of each slide has simple explanations of the textbook terms that appear on that slide.
- Dashboards respond directly to sliders and buttons (choosing a GPU, changing electricity rates, changing the number of steps, etc.).

## Number notation

- Numbers marked with a **Book** label are values from the original source (e.g., H100 FP16 ops:byte ≈ 295, attention arithmetic intensity 62, denoising 30–50 steps).
- **Assumed values** such as the electricity rate (default 150 KRW/kWh) are labeled as assumptions on screen and can be changed directly.
- GPU specifications are based on public manufacturer data and use the tensor FP16 **dense** values (excluding sparsity).
  - NVIDIA GeForce (RTX 5060 Ti, 5070, 5080, 5090) uses the **FP32 accumulate** baseline common in inference. Under this condition, tensor speed is half of FP16 accumulate (NVIDIA RTX Blackwell whitepaper). The RTX 5060 Ti was estimated using the whitepaper ratio.
  - Quadro RTX 5000 and H100 have the same speed for FP32 accumulate.
  - AMD (RX 9070 XT, Radeon AI PRO R9700) uses the manufacturer's FP16 matrix dense values. The RX 9070 XT is an estimate based on the R9700 datasheet.
  - Intel (Arc B580, Arc Pro B60) is estimated as half of the published INT8 TOPS.
- "Realistic correction" (compute 60%, bandwidth 80%), and the working memory 20% and PCIe theoretical values in "reality check", are **assumed values**.

## File structure

| Tệp | Description |
|---|---|
| `index.html` | Slide body (single file, including figures and photos) |
| `IMG_03_slides.md` | Image production spec for slides: cover background and share preview prompts and how to insert them |
| `images/` | Folder where received figures go (see `images/README.md`) |

Works as a single file without external scripts. Only the font is fetched from Google Fonts; offline it opens with the default font. If the venue's internet is unstable, download `index.html` and open it in a browser.

## Sources and attribution

- Original: Philip Kiely, *Inference Engineering*, Baseten Books, 2026, Chapter 2, 2.1–2.5. Book figures keep their numbers and were redrawn.
- Review of 2.1–2.2: Inference Learning Week 2 commentary (https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p1_p2/)
- Intro figure: "How does AI recognize and create motion? — Five urgent missions" (Ahn Sangsun, https://adminmrobo.github.io/motion_ai_series_01/) missions 5-1 to 5-5
- Case photo: the presenter's experiment server and GPU
- Character reference art (Dr., Assistant Haru, fruit-fly researcher, AbaBot): [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

© Ahn Sangsun (M-Robo Co., Ltd.)

## Easy guide (easy_guide.html)

A 29-slide combined deck: the 12 intro slides of this talk, followed by 17 slides condensing the content after slide 12 into key-keyword form (including 4 slides explaining learning and loss very simply). White background; the dashboard was also changed to the easy version (noise walk, latent space, forward pass, summary). Controls are the same as the main talk.

## Simulator preview

A lab where you adjust values directly to see what happens inside the GPU when you tell generative AI "dance, character." ▶ https://adminmrobo.github.io/inference_engineering_study_week_02_textbook_ch02_p3_to_end_slide/gpu_dance_simulator.vi.html

![Six-cell dance event: from prompt to finished video](images/sim_dance.webp)
**① Six-cell dance event.** Prompt → text encoder → motion generation (stick figure) → pose map (13 joints) → pose-guided generation (noise is removed) → video. Cells light up one by one at the selected GPU's speed.

![Physical GPU and structure diagram](images/sim_gpu.webp)
**② Physical GPU · structure diagram.** A Quadro RTX 5000 is running the 14B model. The 48 SM cells flicker with heat colors, and because VRAM is insufficient, 24.7GB is pulled from system RAM over PCIe. The running kernel, bottleneck tags, and temperature, fan, and power are shown together.

![Control panel and gauges](images/sim_ctl.webp)
**③ Control panel · gauges.** Change the 10 GPUs, model, precision, resolution, steps, FlashAttention, external storage writes (offloading), concurrent requests, and cooling, and power, temperature, VRAM, and time are recalculated.

![Lab tutorial](images/sim_tut.webp)
**④ Lab tutorial.** Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 steps. Pressing "Experiment 1" causes insufficient VRAM (OOM) on the RTX 5070, stopping at cell 5.

Các sự cố có thể gặp: thiếu VRAM (OOM) · deadlock · giới hạn nhiệt (83°C, xung nhịp −15%) · sự kiên nhẫn của trợ lý phát nổ sau 3 giờ · phương án xử lý (FlashAttention·FP8·ít bước hơn) · so sánh 10 loại GPU · Chế độ thử thách ("Ồ!" 360p → 4K)

## Simulator (gpu_dance_simulator.html)

A 5-slide simulator where you adjust directly and watch what happens inside the GPU when you tell generative AI "dance, character."

| slide | Nội dung |
|---|---|
| ① Xem công đoạn | 6 ô sự kiện nhảy (prompt → bộ mã hóa văn bản → sinh chuyển động → bản đồ tư thế → sinh theo tư thế → video), GPU thực tế (quạt·nhiệt·công suất) và sơ đồ cấu trúc (SM·L2·chip bộ nhớ·PCIe, kernel đang chạy và nút thắt), Chế độ thử thách (thành công thì "Ồ!" và 360p → 4K), <b>sự kiên nhẫn của trợ lý</b> (đồng hồ giận dữ mô phỏng 3 giờ, đánh dấu "thủ phạm" khớp với thời gian và nút thắt của từng ô, vượt 3 giờ thì phát nổ và GAME OVER), sơ đồ quy trình nhà máy |
| ② Núm điều chỉnh · đồng hồ | 10 GPUs, board PCIe, model (Wan 2.1 1.3B·14B), precision, resolution, frames, steps, guidance, FlashAttention, external storage writes (offloading), concurrent requests, work distribution, power limit, cooling, room temperature |
| ③ Nhật ký sự kiện · giải thích | 18 kinds of events accumulated like a driver log, with explanations and remedies that borrow the textbook's expressions |
| ④ So sánh 10 GPU · chẩn đoán | Time for 10 GPUs under the same settings (log scale), electricity cost, peak temperature, effective calculation per card, and diagnosis |
| ⑤ Bảng vinh danh | A leaderboard where challenge-mode records are posted as GitHub issues to compete (official and free categories, #1 per category), and your device's best record |

Press the **Tutorial** button at the top, and Dr., the assistant, the fruit-fly researcher, and AbaBot guide you through 13 experiment steps (triggering OOM and deadlock, FlashAttention remedy, challenge mode).

The 3 stars in challenge mode are **complete · no offloading (done with just one storage) · no thermal limit**.

### How the Hall of Fame works

- Each record post contains **only the settings** for each run. The GitHub Actions checker in the repository (`.github/workflows/hall-of-fame.yml`) recalculates time, electricity, and stars using the same calculation engine as the simulator (`.github/hof/engine.js`). Editing the numbers and submitting them does nothing.
- If it passes, the issue is tagged `Hall of Fame`; if the calculation doesn't match, it is tagged `Record error` and the issue is closed automatically.
- Names appear only as GitHub IDs, and only one best record per person counts.
- If an admin adds the `Excluded` tag, the record is removed from the rankings.
- The official category requires 81 frames, 20 or more steps, and guidance on. All others are free category.
- `engine.js` is automatically extracted from the simulator code during `sim/build`. Do not edit it by hand.

The numbers are estimates made from spec sheets and formulas. For effective calculation, current NVIDIA cards use 60% of the spec, while cards where only the spec sheet is large use lower ratios matched to public diffusion model measurements (Quadro RTX 5000 23%, Radeon 18%, Arc 22%). The stick figure and Haru videos are generated videos from "Motion AI · 5-5 'Dance' to dance video" (Ahn Sangsun).
