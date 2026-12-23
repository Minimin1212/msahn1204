# msahn1204

이 저장소는 [Academic Research Skills (ARS)](https://github.com/Imbad0202/academic-research-skills) 플러그인을 사용하도록 설정되어 있습니다.
ARS의 스킬 5개는 `.claude/skills/`에 직접 복사되어 있어서(공식 문서의 복사 설치 방식) 세션을 열면 바로 적용됩니다. 클라우드 세션은 플러그인을 자동으로 설치하지 않았기 때문에, `/ars-*` 슬래시 명령은 사용할 수 없고 말로 요청해야 합니다.
`.claude/settings.json`에는 플러그인도 등록되어 있어서, 내 컴퓨터의 Claude Code에서 설치하면 `/ars-*` 명령도 쓸 수 있습니다. 이 경우 같은 스킬이 두 번 보일 수 있습니다.

## 사용법

자연어로 원하는 작업을 말하면 Claude가 알맞은 스킬과 모드를 고릅니다. 아래 `/ars-*`는 플러그인을 설치했을 때의 단축키이고, 클라우드 세션에서는 오른쪽 문장처럼 말로 요청하세요.

| 하고 싶은 일 | 이렇게 말하거나 입력 |
|---|---|
| 막연한 아이디어로 연구 질문 다듬기 | "○○에 관심이 있는데 연구 질문을 같이 잡아줘" |
| 빠른 문헌 요약 | "○○ 관련 문헌을 빠르게 정리해줘" |
| 체계적 문헌고찰 (PRISMA) | "○○에 대해 체계적 문헌고찰을 해줘" |
| 논문 구조 계획 (소크라테스식 대화) | `/ars-plan` |
| 개요 + 근거 지도 | `/ars-outline` |
| 문헌고찰 형식의 주석 참고문헌 | `/ars-lit-review` |
| 초록 + 키워드 (이중 언어) | `/ars-abstract` |
| 인용 오류 점검 | `/ars-citation-check` |
| 모의 동료 심사 | `/ars-reviewer` |
| 심사 의견 반영 수정본 + 답변서 | `/ars-revision` |
| 수정 로드맵 코칭 | `/ars-revision-coach` |
| LaTeX / DOCX / PDF / Markdown 변환 | `/ars-format-convert` |
| 연구 → 집필 → 심사 → 수정 → 완성 전체 파이프라인 | `/ars-full` |

전체 파이프라인은 단계마다 멈추고 사용자의 확인을 받습니다.

## 논문용 그림 만들기 (scientific-figure-making 스킬)

`.claude/skills/scientific-figure-making/`에 [figures4papers](https://github.com/ChenLiu-1996/figures4papers)의 그림 스킬이 들어 있습니다.
matplotlib로 학술지 수준의 막대그래프, 추세선, 히트맵, 레이더 차트, 여러 패널 그림을 만들어 줍니다.

예시 요청:
- "이 데이터로 모델 성능 비교 막대그래프를 논문용으로 그려줘. PNG와 PDF로 저장해줘"
- "월별 추이를 논문용 선 그래프로 그려줘"

## 영상·팟캐스트 요약 (playback-notes 스킬)

`.claude/skills/playback-notes/`에 [playback-notes](https://github.com/AgwaB/playback-notes)가 들어 있습니다.
강의, 학회 발표, 팟캐스트를 요약 보고서(HTML, Markdown, PDF)로 만들고, 모든 내용에 녹화의 시간 표시를 달아 줍니다.
세션이 시작될 때 `.claude/hooks/session-start.sh`가 Node.js 24와 필요한 패키지를 자동으로 설치합니다.

예시 요청:
- "첨부한 강의 자막 파일로 핵심 요약 보고서 만들어줘" (SRT, VTT, TXT)
- "첨부한 발표 영상 깊이 있게 분석해서 PDF로 줘"

유튜브, X, Apple Podcasts 링크를 쓰려면 클라우드 환경 설정의 네트워크 허용 도메인에
`www.youtube.com` 등을 추가해야 합니다.

## 데이터 분석과 글쓰기 보조 (knowledge-work-plugins에서 고른 스킬)

[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)에서 외부 서비스 연결이 필요 없는 스킬 5개만 `.claude/skills/`에 넣었습니다.

- `explore-data`: 데이터 파일의 구조, 결측치, 이상값을 먼저 훑어봅니다.
- `statistical-analysis`: 기술통계, 가설검정, 이상치 탐지 방법을 알려 줍니다 (자동으로 참고).
- `validate-data`: 분석을 공유하거나 투고하기 전에 방법과 편향, 계산 오류를 점검합니다.
- `draft-content`: 뉴스레터, 블로그, SNS 글의 초안과 제목 후보를 만듭니다.
- `content-creation`: 위 초안 작성의 채널별 형식 가이드입니다 (자동으로 참고).

## 계획 점검 (/grill-me)

[mattpocock/skills](https://github.com/mattpocock/skills)의 `grill-me`와 `grilling` 스킬이 `.claude/skills/`에 들어 있습니다.
`/grill-me`를 입력하고 점검받고 싶은 계획을 말하면, Claude가 의사결정 가지를 하나씩 따라가며 집요하게 질문합니다. 질문마다 Claude의 추천 답이 붙어 있어서 맞으면 "네"라고만 답해도 됩니다.
모든 가지를 살펴볼 때까지 계속되고, 합의했다고 확인하기 전에는 실행하지 않습니다.

예시: `/grill-me 내 논문의 연구 설계`, `/grill-me 뉴스레터 월간 발행 계획`

## 문체 다듬기 (/humanizer)

[blader/humanizer](https://github.com/blader/humanizer)의 스킬이 `.claude/skills/humanizer/`에 들어 있습니다.
AI가 쓴 티가 나는 글(`~가 아니라 ~이다` 식의 대비, 한 줄짜리 마무리 문장, 억지로 맞춘 3개 나열, 부풀린 표현 등)을 찾아서, 내용은 그대로 두고 글쓴이의 말투로 고쳐 줍니다.
문체 편집 도구이고, AI 탐지기를 피하는 것은 목표가 아닙니다. 논문에 AI를 썼다면 투고처 규정에 따라 `/ars-disclosure`로 공개 문구를 만드세요.

예시: `/humanizer` 다음에 글을 붙여넣기, 내 예전 글을 함께 주면 그 말투에 맞춰 줍니다.
영어 글에 가장 잘 맞고, 한국어는 같은 종류의 패턴만 비슷하게 잡아냅니다.

## 한국어 글 윤문 (/humanize-korean)

[nathankim0/humanize-korean](https://github.com/nathankim0/humanize-korean)의 스킬이 `.claude/skills/humanize-korean/`에 들어 있습니다.
한국어 글의 사실과 의미는 그대로 두고 AI 티, 번역투, 맞춤법, 군더더기, 경어법을 다듬습니다. 모드는 AI 티 제거, 전체 윤문, 교정·교열, 문장 다듬기, 번역 윤문, 문체 변환, AI 신호 진단, 공동 교정의 8가지입니다.
AI 탐지기 회피가 목표가 아니며, 가짜 경험이나 수치, 일부러 낸 오탈자로 사람 글처럼 위장하지 않습니다.
긴 글은 문장 단위 작업표로 나눠 빠짐없이 처리하며, 이 과정에는 Python 3이 필요합니다.

예시: `/humanize-korean` 다음에 글을 붙여넣기, "보수적으로 맞춤법만 봐줘", "존댓말로 바꿔줘"
영어 글은 `/humanizer`, 한국어 글은 `/humanize-korean`을 쓰세요.

## 글쓰기 진단과 재작성 (sepia)

[Nanako0129/sepia](https://github.com/Nanako0129/sepia)의 스킬 6개가 `.claude/skills/`에 들어 있습니다 (`sepia`와 `sepia-*` 다섯 개는 함께 있어야 동작합니다).
AI가 쓴 티가 나는 글을 고칩니다. 소설은 이야기 구조부터, 릴리스 노트·PR 답글·사고 보고서·티켓·기술 글·장문 저널리즘은 글 종류별 규칙으로 다룹니다.

- `/sepia-review`: 고치지 않고 AI 티만 진단
- `/sepia-refactor`: 최소한만 고침
- `/sepia-recreate`: 전체를 다시 씀
- `/sepia-write`: 새 글을 씀
- `/sepia-hemingway`: 헤밍웨이 문체로 씀

영어와 중국어 중심입니다. 한국어 규칙은 들어 있지 않으니 한국어 글은 `/humanize-korean`을 쓰세요.

## 개인정보처리방침·이용약관 초안 (/privacy-kr)

[kimlawtech/korean-privacy-terms](https://github.com/kimlawtech/korean-privacy-terms)의 한국 개인정보보호법용 스킬 `privacy-kr`이 `.claude/skills/privacy-kr/`에 들어 있습니다.
`/privacy-kr`을 입력하면 서비스에 대한 질문에 답하는 인터뷰로 개인정보처리방침과 이용약관 초안을 만들고, Next.js 프로젝트라면 동의 모달과 쿠키 배너 컴포넌트도 만듭니다.
**법률 자문이 아니라 참고용 초안입니다.** 실제 서비스에 쓰기 전에 변호사 검토를 받으세요(`DISCLAIMER.md`).
EU, 미국, 일본용 스킬은 넣지 않았습니다. 필요하면 원본 저장소에서 추가할 수 있습니다.

## 논문 인용 검증·문헌·답변서 (ARIS에서 가져온 스킬 3개)

[wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)(ARIS)에서 논문과 관련된 스킬 3개만 `.claude/skills/`에 넣었습니다.

- `citation-audit`: 참고문헌이 실제로 있는 논문인지, 저자와 연도가 맞는지, 그 논문이 인용된 주장을 뒷받침하는지 확인합니다.
- `research-lit`: 논문을 찾고 관련 연구를 정리합니다.
- `rebuttal`: 외부 심사 의견을 분석해서 글자 수 제한에 맞는 답변서를 씁니다.
- `shared-references`: 위 스킬들이 읽는 공용 문서입니다. 스킬 폴더가 아니니 지우지 마세요.

ARIS 전체 설치에서 만들어지는 설정(`.aris/`)과 도구 스크립트는 가져오지 않았습니다. 외부 심사자(Codex 등) 연결이 없으면 심사 단계는 제한됩니다.
이 스킬들은 설명 파일에 `Bash(*)`(모든 셸 명령) 사용 권한이 적혀 있습니다. 같은 일을 하는 ARS의 `citation-check`, `deep-research`, `rebuttal-audit`과 겹치니 먼저 ARS를 써 보세요.

## 논문 작성 점검 스킬 10개 (scholarly-agent-skills에서 가져옴)

[hideshi/scholarly-agent-skills](https://github.com/hideshi/scholarly-agent-skills)의 영어판 스킬 중 10개를 `.claude/skills/`에 넣었습니다. 이 스킬들은 저장소 맨 위의 `scripts/`, `config/`, `rules/en/` 폴더를 읽으므로 지우거나 옮기지 마세요.

- `research-plan-workshop`: 질문을 주고받으며 연구 질문, 독자와 투고처, 완성의 기준을 한 장짜리 계획으로 정리합니다.
- `literature-search`: OpenAlex, arXiv, Crossref, Semantic Scholar에서 논문을 검색해 문헌 표를 만듭니다.
- `literature-gap-analysis`: 선행 연구가 도달한 지점과 내 주장의 새로움 사이의 빈틈을 찾습니다.
- `counter-argument-tdd`: 쓰기 전에 예상 반론을 먼저 나열하고 그 반론을 이겨 내도록 씁니다.
- `claim-evidence-gate`: 주장마다 근거(원자료, 데이터, 인용)가 있는지 점검합니다.
- `citation-traceability-audit`: 본문의 인용과 참고문헌이 일대일로 맞는지 점검하고 `references.md`를 만듭니다.
- `source-criticism-gate`: 출처의 신뢰도를 등급으로 평가합니다.
- `reviewer-readability-check`: 내부 코드나 시각 표시가 본문에 새어 나왔는지, 절 번호가 맞는지 점검합니다.
- `pre-submission-triage`: 투고 전 점검 결과를 고칠 것, 검토할 것, 괜찮은 것으로 나눕니다.
- `prose-style-guide`: 독자가 논증을 따라가기 쉬운 영어 학술 문체를 안내합니다.

**문헌 검색에는 본인 연락처 이메일이 필요합니다.** 환경 변수 `SCHOLARLY_CONTACT_EMAIL`에 넣어서 쓰세요. 이 저장소는 공개이므로 `config/literature_providers.json`의 `contact_email`에는 **절대 이메일을 적지 마세요.**
`source-criticism-gate`는 허용 목록에 없는 출처를 모두 거절합니다. `config/trusted_domains.json`에 본인이 믿는 학술 도메인을 추가해야 쓸 만합니다.
클라우드 세션은 문헌 검색 서비스 접속이 막혀 있어서 `literature-search`가 동작하지 않습니다. 내 컴퓨터에서 쓰거나 환경 설정에서 해당 사이트를 허용해야 합니다.
논문 쓰기를 돕는 도구이며, 내용과 출처에 대한 책임은 저자에게 있습니다(원본 `DISCLAIMER.md`).

## 논문 한 편에서 읽을 목록 만들기 (citation-snowball)

[Andy-LZH/citation-snowball](https://github.com/Andy-LZH/citation-snowball)(MIT, v1.4.0)이 `.claude/skills/citation-snowball/`에 들어 있습니다. 마음에 든 논문 하나(arXiv 번호, DOI, 제목)를 주면 그 논문이 비교한 기준 논문, 그 분야가 기대는 기초 논문, 영향력 있는 후속 논문, 최근 모델을 한 장의 읽을 목록으로 만들고 BibTeX도 만듭니다.

- 예시: "arXiv 1706.03762에서 시작해서 읽을 논문 목록 만들어줘", "2020년 이후 인용 100회 이상만"
- 결과 예시: `reading-maps/attention-is-all-you-need-reading-map.md`, `.bib`, 실행 기록 `...-run-notes.md`
- 쓰려면 Semantic Scholar, arXiv, OpenAlex, Hugging Face 접속이 필요합니다. 클라우드 환경 설정의 허용 사이트에 이미 추가했습니다.
- Semantic Scholar 무료 API 키(`S2_API_KEY`)가 없으면 한 번에 5~20분 걸립니다.
- 인용이 아주 많은 논문(수십만 회)은 최신 인용 3000건 위주로 훑기 때문에 2018~2022년 대표 후속 논문이 빠질 수 있습니다.

## 체계적 문헌고찰 한 편 쓰기 (literature-review)

[pinshuai/literature-review-skill](https://github.com/pinshuai/literature-review-skill)(MIT)의 스킬이 `.claude/skills/literature-review/`에 들어 있습니다. 연구 질문 설정, 여러 데이터베이스 검색, 선별, 자료 추출, 주제별 종합, 모든 DOI 검증, PDF 변환의 7단계로 문헌고찰 한 편을 씁니다. 최소 30~50편이라는 기준이 있고 원고 틀(`assets/review_template.md`)도 있습니다.

- 사용: "○○ 주제로 문헌고찰 해줘", `/literature-review`
- 원본이 작성자 컴퓨터 경로의 `paper-search` 스킬을 먼저 쓰도록 되어 있습니다. 그 스킬은 설치하지 않았으므로 웹 검색으로 대신합니다.
- DOI 검증(`scripts/verify_citations.py`)은 doi.org와 api.crossref.org 접속이 필요합니다. `msahn1204` 클라우드 환경에 허용해 두었고, 진짜 DOI는 통과하고 없는 DOI는 실패하는 것을 확인했습니다.
- PDF 변환은 pandoc과 xelatex이 필요합니다. 클라우드 환경에는 pandoc만 있습니다.
- ARS의 `deep-research`·`lit-review`, `citation-audit`과 겹칩니다.

## 한글 문서(HWP/HWPX) 읽기 (hwp-to-markdown)

[iyulab/unhwp](https://github.com/iyulab/unhwp)(MIT, 러스트 라이브러리)의 파이썬 패키지 `unhwp`를 쓰는 스킬이 `.claude/skills/hwp-to-markdown/`에 있습니다. `.hwp`나 `.hwpx` 파일을 첨부하고 "이 한글 문서 읽고 요약해줘"라고 하면 마크다운, 텍스트, 표(CSV), 이미지로 바꿔서 읽습니다. 클라우드 세션을 시작할 때 `pip install unhwp`가 자동으로 실행됩니다.
- 시험한 것: unhwp 저장소의 HWPX 예시 파일 하나. HWP 5.0 파일과 큰 문서는 시험하지 못했습니다.
- 배포용 문서(본문이 암호화된 HWP)는 변환하지 않습니다.
- 이 저장소는 공개라서 변환한 비공개 문서의 내용을 커밋하지 마세요.

## 논문 한 편을 깊이 풀어 쓴 노트 만들기 (paper-wiki)

[Geek96/paper-research-skill](https://github.com/Geek96/paper-research-skill)(MIT) 중 `paper-wiki` 스킬만 `.claude/skills/paper-wiki/`에 넣었습니다. 논문 PDF를 주면 요약이 아니라 장별로 풀어 쓴 노트와, 처음 보는 사람도 이해하도록 쓴 개념 항목(직관을 먼저 설명)을 마크다운으로 만들고, 논문이 10편쯤 쌓이면 논문 간 비교(종합)를 제안합니다. 논문 유형은 서베이, 방법, 벤치마크, 분석, 프레임워크, 기술 보고서 등 7가지입니다.

- 예시: "이 논문 PDF를 deep dive 해줘", "wiki에 추가해줘" (한국어로 쓰려면 "한국어로"라고 말하세요. 원본 설정은 영어와 중국어 중심입니다)
- Obsidian 연결 없이 쓰면 로컬 폴더에 마크다운 파일로 저장합니다. 저장하기 전에 주제 이름(폴더명)을 물어봅니다.
- 같은 저장소의 나머지 4개(paper-research, paper-fetch, paper-zotero, paper-version)는 Zotero API 키와 MCP 서버 3개가 있어야 해서 넣지 않았습니다.
- 시험해 보지는 않았습니다. 클라우드 세션의 결과물은 세션이 끝나면 사라지니 저장소에 커밋하거나 내려받으세요. 이 저장소는 공개이므로 비공개 논문의 노트는 커밋하지 마세요.

## 참고

- 라이선스: ARS와 scientific-figure-making은 CC BY-NC 4.0 (비상업적 이용만 가능), playback-notes는 MIT, knowledge-work-plugins 스킬은 Apache 2.0, grill-me, humanizer, humanize-korean, sepia는 MIT, privacy-kr은 Apache 2.0, ARIS 스킬, scholarly-agent-skills, citation-snowball, literature-review, unhwp, paper-wiki는 MIT
- 한국어 문서: https://github.com/Imbad0202/academic-research-skills/blob/main/README.ko-KR.md
