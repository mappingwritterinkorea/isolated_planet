# 홀로섬 MCP 서버

홀로섬(https://holosum.kr)이 만든 MCP 서버를 소개하는 저장소입니다. 클로드나 챗GPT 같은 AI 앱에 연결하면, 부동산 중개와 집합건물 관리에서 자주 부딪히는 계산을 AI가 대신 물어 가며 처리해 줍니다. 서버 코드는 이 저장소에 없고, 여기에는 클로드 코드 플러그인과 연결법, 도구 설명이 있습니다.

> 모든 결과는 참고용입니다. 법률 자문이나 세무 자문이 아니며, 최종 판단과 책임은 이용자에게 있습니다.

## 홀로섬은 무엇인가요

홀로섬은 집합건물 관리단, 임대 관리, 부동산 중개, 지도를 다루는 서비스입니다. 중개보수 한도, 지분적립형 분양, 청약 가점, 임대료 상한, 관리단집회 의결 정족수처럼 법령에 따라 정해지는 계산을 화면과 AI 도구로 제공합니다. 계산 방법과 수치 기준은 서버 안에만 두고, AI에는 결과와 근거 조문만 돌려줍니다.

## 지금 쓸 수 있는 MCP

| 번호 | 이름 | 주소 | 상태 | 도구 |
|---|---|---|---|---|
| 1 | 중개보수 묶음 | `https://holosum.kr/mcp` | 열려 있음 | 중개보수 계산기, 분양권 중개보수 계산기, 중개보수 분쟁 보고서 양식, 지분적립형 계산기, 청약 가점 계산기, 전월세 전환 상한, 차임 · 보증금 증액 상한, 상가 임대차 보호 범위, 재개발 · 재건축 입주권 판정, 홀로섬 소개 |
| 2 | 집합건물 의결 | `https://holosum.kr/mcp/building-vote` | 열려 있음 | 안건별 정족수 표, 등기부 올리기, 안건 정족수 계산 |

도구마다 입력과 출력은 [TOOLS.md](TOOLS.md)에 있습니다.

### 준비 중인 MCP

아래 도구는 만드는 중이며 아직 연결할 수 없습니다. 열리면 이 저장소에 알립니다.

| 번호 | 이름 | 하는 일 |
|---|---|---|
| 1 | 선거회계 | 선거 캠프의 회계 업무를 AI와 함께 정리합니다. |
| 2 | 호텔 회원권 가치환산 | 호텔 회원권의 가치를 한 화면에서 종합해 보여 줍니다. |
| 3 | 소규모 유지보수비 추정 | 소규모 건물의 한 해 유지보수비 범위를 추정합니다. |
| 4 | 안양 도시개발 추정지도 | 안양의 도시개발 예상 구역을 지도로 보여 줍니다. |

묶음 대신 일부 도구만 연결하고 싶으면 아래 주소나 플러그인을 쓸 수 있습니다.

| 번호 | 주소 | 도구 | 클로드 코드 플러그인 |
|---|---|---|---|
| 1 | `https://holosum.kr/mcp/brokerage-fee` | 중개보수 계산기, 분양권 중개보수 계산기, 분쟁 보고서 양식 | `holosum-brokerage-fee@holosum-mcp` |
| 2 | `https://holosum.kr/mcp/equity-share` | 지분적립형 계산기 | `holosum-equity-share@holosum-mcp` |
| 3 | `https://holosum.kr/mcp/subscription-score` | 청약 가점 계산기 | `holosum-subscription-score@holosum-mcp` |
| 4 | `https://holosum.kr/mcp/rent-cap` | 전월세 전환 상한, 증액 상한 | `holosum-rent-cap@holosum-mcp` |
| 5 | `https://holosum.kr/mcp/shop-lease-scope` | 상가 임대차 보호 범위 | `holosum-shop-lease-scope@holosum-mcp` |
| 6 | `https://holosum.kr/mcp/building-vote` | 안건별 정족수 표, 등기부 올리기, 안건 정족수 계산 | `holosum-building-vote@holosum-mcp` |

## 연결하는 방법

방법은 둘입니다. 클로드 코드에서는 플러그인으로 설치하는 길이 가장 쉽고, 다른 AI 앱에서는 주소를 직접 넣습니다. 어느 쪽이든 개인 열쇠가 필요하며, 처음 연결할 때 나오는 동의 화면에서 이메일 인증으로 받습니다.

### 클로드 코드 플러그인(열쇠가 필요합니다)

이 저장소는 클로드 코드 플러그인 마켓이기도 합니다. 클로드 코드에서 아래 두 줄을 차례로 입력하세요.

```
/plugin marketplace add mappingwritterinkorea/isolated_planet
/plugin install holosum@holosum-mcp
```

터미널에서는 `claude plugin marketplace add mappingwritterinkorea/isolated_planet`, `claude plugin install holosum@holosum-mcp`로도 됩니다.

- 플러그인은 처음 쓸 때 이메일 인증으로 열쇠를 받습니다. 설치한 뒤 홀로섬 도구를 처음 부르면 `/mcp` 화면에서 홀로섬이 인증이 필요하다고 표시됩니다. 그 항목을 골라 나오는 동의 화면에서 이메일 인증을 마치면 열쇠가 저절로 저장되고, 이후에는 다시 묻지 않습니다.
- `holosum` 플러그인은 `https://holosum.kr/mcp` 묶음에 연결합니다. 서비스 하나만 쓰려면 위 표의 플러그인 이름으로 `/plugin install`을 합니다.
- 받은 열쇠를 직접 넣으려면 환경 변수 `HOLOSUM_MCP_KEY`에 넣고 클로드 코드를 다시 엽니다. 서비스별 플러그인이 `Authorization: Bearer` 머리글로 보냅니다.
- 열쇠를 지우고 싶으면 `/mcp`에서 홀로섬의 인증을 해제하거나 플러그인을 삭제하세요.

### 클로드(웹 · 앱)

1. 클로드 설정에서 커넥터 추가 화면을 엽니다.
2. 직접 추가(맞춤 커넥터)를 고르고 이름에 `홀로섬`, 주소에 `https://holosum.kr/mcp`를 넣습니다.
3. 동의 화면이 나오면 이메일 인증을 거쳐 개인 열쇠를 받습니다.
4. 대화창의 도구 목록에 홀로섬이 보이면 연결이 끝난 것입니다.

### 챗GPT

1. 설정의 앱(또는 커넥터) 화면에서 새 MCP 서버를 추가합니다. 개발자 모드를 켜야 보이는 경우가 있습니다.
2. 주소에 `https://holosum.kr/mcp`를 넣고 인증이 필요하면 안내대로 진행합니다.
3. 대화창에서 홀로섬 도구를 고르고 질문합니다.

두 앱 모두 메뉴 이름이 업데이트에 따라 바뀔 수 있습니다.

## 무료로 쓰는 횟수와 열쇠

| 번호 | 구분 | 내용 |
|---|---|---|
| 1 | 개인 열쇠 | 모든 MCP에 필요합니다. 처음 연결할 때 동의 화면에서 이메일 인증으로 받습니다(플러그인 · 클로드 · 챗GPT 모두 같습니다). |
| 2 | 사용 한도 | 열쇠마다 분당 60번, 하루 2,000번이 기본입니다. 운영 상황에 따라 숫자가 바뀔 수 있습니다. |
| 3 | 열쇠 받는 곳 | AI 앱에서 서버를 연결할 때 나오는 동의 화면(이메일 인증)에서 받습니다. 직접 받으려면 `https://holosum.kr/mcp/key/email/send`에 이메일을 보내 인증번호를 받은 뒤 `https://holosum.kr/mcp/key/email/confirm`에 이메일과 인증번호를 보냅니다. |
| 4 | 열쇠를 쓰는 법 | 요청 머리글에 `Authorization: Bearer <열쇠>`를 넣습니다. 열쇠는 본인만 보관하세요. |

한도를 더 늘리고 싶으면 `ceopark@holosum.kr`로 문의하세요.

## 이렇게 물어보세요

- "이 계약서(파일 첨부)로 중개보수가 제대로 청구됐는지 봐 줘."
- "분양권을 사고팔 때 중개보수는 어떻게 따져?"
- "지분적립형 분양을 받으면 회차마다 얼마씩 내게 돼?"
- "나는 청약 가점이 몇 점이야? 부양가족은 셋이야."
- "보증금을 월세로 바꿀 때 월차임 상한이 어떻게 돼?"
- "상가 보증금과 월세를 합치면 상가임대차보호법이 다 적용되는지 알려 줘."
- (의결 MCP) "관리단집회에서 공용부분을 변경하려면 정족수가 어떻게 돼? 우리 건물 등기부로 찬성 호실을 넣어 가결인지 봐 줘."

AI가 빠진 정보를 되물으면 그대로 답해 주세요. 도구가 모자란 사실을 `questions`로 돌려주면 AI가 사용자에게 묻고 다시 부릅니다.

## 개인정보

처리방침 전문은 https://holosum.kr/privacy 입니다. 요약은 [PRIVACY.md](PRIVACY.md)에 있습니다.

## 문의

`ceopark@holosum.kr`

---

## English

**Holosum MCP server** (https://holosum.kr). Connect Claude or ChatGPT to Korean real-estate calculators: brokerage fee reference for disputes, pre-sale rights brokerage fee, equity-share housing, subscription score, rent conversion and increase caps, commercial lease coverage, and redevelopment entitlement (Seoul and Gyeonggi). A second endpoint for condominium owners' meeting quorum is also open.

| Endpoint | Status |
|---|---|
| `https://holosum.kr/mcp` (bundle) | open |
| `https://holosum.kr/mcp/building-vote` | open |

- In Claude Code, install the plugin (a key is required; you get it with email verification on first use): `/plugin marketplace add mappingwritterinkorea/isolated_planet`, then `/plugin install holosum@holosum-mcp`.
- In other AI apps, add the URL as a custom connector. A personal key is required for every endpoint. You receive it on first connection through the consent screen with email verification (plugin, Claude and ChatGPT alike), with a default limit of 60 calls per minute and 2,000 per day per key.
- Results are for reference only and are not legal advice. The calculation method stays on the server; clients receive results and legal basis only.
- Privacy policy: https://holosum.kr/privacy · Contact: ceopark@holosum.kr
