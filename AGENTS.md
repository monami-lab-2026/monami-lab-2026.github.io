# AGENTS.md — MONAMI Lab 홈페이지 작업 메모

이 저장소는 전북대 MONAMI 연구실 홈페이지(https://monami-lab-2026.github.io/, GitHub Pages)예요.
새로 작업을 시작하는 에이전트는 먼저 이 문서를 읽고, 아래 "합의한 것"을 뒤집지 말고 이어서 작업해 주세요.
사용자는 한국어로 말해요. 답변도 한국어로, 짧고 읽기 쉽게 써요.

## 구조
- `index.html` — 사이트 전체(인라인 CSS/JS, 약 260KB). 해시 구간: `#about #research #people #publications #projects #lecture #join #contact`
- `research/research-direction1~4.html`, `research-language.js`, `research-topic.css` — 연구 상세 페이지
- `lecture/` — 강의 안내(`ne1-guide.html`, `ne2-guide.html`, `editor.html`, `content.enc.json`)
- `figure/` — 이미지·영상. 논문 원본은 `figure/publications/jN.(png|jpg|mp4|gif)`
- `stats.json` — 첫 화면 숫자 중 피인용 수(`{"citations": 233, ...}`). 값을 고치면 반영돼요.
- 영어가 기본 문구, 한국어는 `data-ko` 속성에 들어 있어요(언어 토글이 `innerHTML`을 바꿔요). 문구를 고칠 때 둘 다 맞춰요.

## 합의한 것 (사용자가 직접 정함)
**첫 화면**
- 처음 진입 인트로(전북대 정문 선그림·타이머·건너뛰기)는 없앴어요. 대신 MONAMI 첫 화면의 흐르는 입자가 전북대 정문 모양으로 모여요(`figure/intro/jbnu-gate.jpg`).
- 상단 숫자 띠: 저널 논문(목록 개수), 피인용 수(Google Scholar 기준, `stats.json`), 구성원, 개설 강의. 1부터 솨라락 올라가요. 숫자 위치는 정렬되어 있어야 해요. 값이 0이면 그 칸은 숨겨요.
- 뉴스 위에 모집 배너: "학부연구생, 석·박사과정생을 모집합니다" → 함께하기로 이동.

**연구 (이름과 번호는 홈페이지·상세 페이지·그림에서 모두 같아야 해요)**
1. 입자 기반 전산유체해석 → `research-direction2.html`
2. 다물리 연계해석 → `research-direction1.html` (카드는 "준비 중", 링크 없음)
3. 차세대 시스템 해석 → `research-direction3.html`
- 세 주제는 서로 독립이에요. 순서나 단계처럼 그리지 않아요. 이 셋이 엮여 응용(중대사고 해석, 차세대 원자로 다물리 해석)으로, 나중에 AI 기반으로 확장돼요.
- 디지털트윈·AI는 주제 카드에서 뺐어요. 그림에서는 "AI 기반 확장 (예정)"으로만 표현해요. `research-direction4.html`은 남겨 두되 내비게이션에는 없어요.
- 미션(소개 페이지)과 비전(연구 페이지 맨 위, 인라인 SVG 그림)은 구분해요. 연구 페이지는 비전 그림 → 연구 주제 카드 3개 순서예요.

**함께하기**
- 소개 문구: "원리를 탐구하고, 새로운 것을 만들어내는 일을 좋아하는 학생을 기다립니다. …" (뒷부분은 에이전트가 이어 쓴 문장이라 사용자가 다듬을 수 있어요)
- "중요하게 생각하는 것": 필수는 아니지만 Python, MATLAB, C++ 중 하나라도 경험이 있으면 좋다. 언어 태그 3개. 같은 내용을 두 곳에 두지 않아요.

**과제** (`#projects`, 논문과 강의 사이, 메뉴 이름 "과제")
- "진행 중" 묶음에 과제마다 한 줄: 제목(한글) → 영문 제목 → 한 줄 소개(있을 때) → 태그·기간 → 기관(줄바꿈) → 공동연구(있을 때).
- 구분 태그: 용역(주황 `is-contract`), 교내과제(보라 `is-internal`), 국가R&D(파랑 `is-national`), 산학과제(초록 `is-industry`). 역할 태그는 연구책임자(`project-role`).
- 지금 과제: MSR 단체표준 용역(선진원자로산업기술연구조합, 2026.12–2027.03, 공동연구 경희대 원자력공학과·전북대 건축공학과), 전북대 신임교원 연구지원사업(교내과제, 2026.09–2028.08).
- 계약금액은 넣지 않아요. MSR 용역 결과물은 조합 승인 없이 공개할 수 없어서 개요만 둬요.
- 영문 기관명·사업명(선진원자로산업기술연구조합, 신임교원 사업)은 임시 번역이에요. 공식 명칭이 나오면 바꿔요. 신임교원 과제 소개 문장은 아직 없어요.

**강의**: 핵공학개론은 전공, 핵과학(현대핵과학발전과 미래기술)은 교양. 과목마다 아이콘(전공=원자, 교양=전구)과 표시가 붙어 있어요.

**논문 그림**
- 목록 J1~J18과 대표논문 4편(J6, J9, J12, J16)의 그림은 모두 canvas 시뮬레이션이에요. 마우스를 올리면 `figure/publications/jN.*` 원본(이미지·영상)으로 바뀌어요.
- 시뮬레이션 코드는 `index.html` 맨 아래 `<script>`(`MAKERS`)에 있어요. `data-sim`으로 고르고 `data-v`로 변형을 정해요: boil(J15 `oxide`, J16), fsi(J12, J17 `block`), corium(J9, J11 `honey`), rt(J6), convect(J1 `cask`, J5), steady(J13), gpu(J2 `slosh`, J7 `spread`, J14 `swirl`), impact(J3, J4 `grains`), shock(J8), jet(J10), cabri(J18).
- 새 논문을 추가하면: `<li>`에 `<div class="publication-figure"><div class="pf-orig"></div><canvas class="pa-canvas pf-sim" data-sim=".." data-w="320" data-h="200" data-labels="0"></canvas>…` 를 넣고, 원본은 `figure/publications/jN.*`에 둬요(스크립트가 확장자를 찾아줘요).
- 논문 결과를 그대로 재현한 그림이 아니라 주제를 살린 단순화예요. 이 점은 공개 전에 사용자가 확인해요.

## 문체·취향
- 문구는 짧게. "너무 다다다 써있다"는 피드백이 있었어요. 한 문단에 한 가지만 담아요.
- 세련되고 약간 귀엽고 센스 있게. 밋밋한 그림은 "노잼"이라고 싫어해요. 움직이는 그림을 선호해요.
- 소개·미션 문구는 사용자 초안을 바탕으로 다듬되, 이어 쓴 부분은 사용자에게 알려요.

## 작업 방식
- 먼저 미리보기로 보여주고, 사용자가 말하면 커밋해요. 푸시는 사용자가 자기 터미널에서 해요(Cowork 환경은 GitHub 푸시가 막혀 있어요).
- 확인: 인라인 스크립트는 `node --check`, 화면은 headless Chrome 캡처(언어는 `document.documentElement.lang`을 바꿔 한국어로). 애니메이션이 실제 브라우저에서 부드러운지는 사용자 눈으로 확인해요.
- 폰트(Pretendard CDN)는 일부 환경에서 막혀 대체 글꼴로 보일 수 있어요. 오류가 아니에요.
- 파일 삭제는 사용자 승인이 필요해요. `.git/*.lock`이 남으면 `.git` 안에서 이름을 바꾸거나(삭제 권한이 있으면 지워요) 정리해요.
- `file://`로는 `stats.json`이 안 읽혀요. 확인할 땐 로컬 서버(VS Code Live Server)나 배포 사이트를 써요.

## 남은 일
- 푸시(로컬 커밋 4개, 사용자 터미널에서)
- 피인용 수 자동 갱신 여부 결정: 지금은 `stats.json`을 직접 고쳐요. Google Scholar는 자동 수집이 막혀요(OpenAlex 기반 GitHub Action이 대안).
- 연구 상세 페이지 본문에 예전 표현(디지털트윈 등)이 남았는지 점검
- `README - 복사본.md`는 옛 README 내용이라 남겨 뒀어요. 필요 없으면 삭제
