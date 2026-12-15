**[English](Proposal)**

문서 **기술 제안서** · 버전 **0.4 초안** · 개정일 **2026-12-15** · 상태 **검토용**

# AgentGW (Agent Gateway)

> 에이전트 AAA를 서비스 공통으로 처리하는 오픈소스 게이트웨이와, 그 게이트웨이가 구현하는 인터페이스 **ACI(Agent Connect Interface)**를 다룹니다. ACI는 AI 에이전트가 사용자를 대신해 쇼핑·예약 같은 서비스를 쓸 때 필요한 인증·권한·과금(AAA)을, MCP 위에 이미 업계 표준으로 쓰이는 규격들을 묶어 하나의 연결 규약으로 정의합니다.

## 01. 요약

피클 같은 에이전트 서비스는 사용자가 에이전트에게 일을 맡기길 원한다는 걸 보여줬습니다. 지금은 에이전트가 사람 화면을 대신 조작하거나 긁는 방식이라, 서비스 제공자는 부하·사기·책임 문제로 차단하고 있습니다.

**ACI는 차단 대신 정식 통로를 여는 규약입니다.** 새 프로토콜을 만들지 않고 다음을 묶습니다.

- **연결:** MCP (도구 호출 표준)
- **인증:** 에이전트 신원은 HTTP 메시지 서명(RFC 9421), 사용자 인증은 OAuth 2.1
- **권한:** 작업별 권한 범위 + 금액·횟수 한도(RFC 9396) + 위임 체인(RFC 8693) + 고위험 작업 재승인(CIBA)
- **과금:** 호출 과금 기록 + 결제 어댑터(AP2·ACP·카드사 에이전트 토큰·국내 PG)
- **감사:** 모든 변경 작업에 서명된 영수증, 해시 체인으로 삭제·끼워넣기 탐지

서비스 제공자는 기존 API 앞에 **AgentGW**를 붙여 단계적으로(식별 → 조회 → 거래 → 정산) 도입합니다.

> **v0.4에서 달라진 점:** 레퍼런스 구현의 이름을 **AgentGW**로 정하고 MIT 라이선스로 배포합니다. ACI는 인터페이스 규격으로 남고, 프로토콜 식별자는 바뀌지 않았습니다. 자세한 내용은 [변경 이력](#23-변경-이력)을 보세요.

> **v0.3에서 달라진 점:** 전체 구성과 요청 처리 흐름 도식([17장](#17-소프트웨어-스택과-처리-흐름)), [설치 가이드](#18-설치-가이드)와 [연동 가이드](#19-연동-가이드)를 더했고, 키 디렉터리 응답 서명, 결과 불명 실패의 재실행 금지, 위임 단위 한도 계산, 선택 설치형 관리 콘솔을 반영했습니다.

> **v0.2에서 달라진 점:** 도구와 권한 범위의 연결(매니페스트 `tools`), 요청 본문 서명과 재전송 방지, 변경 작업의 멱등성 키, 표준 오류 응답, 권한 회수, 에이전트 등록·신뢰 규칙, 영수증 검증 키와 해시 체인, 보안 위협 모델, 게이트웨이 구조(FastAPI + Rust)를 더했습니다. 자세한 내용은 [변경 이력](#23-변경-이력)에 있습니다.

> **확인 필요:** 이 문서에 인용한 외부 표준의 현황은 2026년 중반 기준입니다. 확정 전에 각 표준의 최신 버전과 진행 상황을 다시 확인해야 합니다.

## 02. 배경과 문제

### 피클이 연 문

에이전트 서비스는 사용자 대신 검색하고, 비교하고, 예약하고, 결제합니다. 사용자에게는 편리하지만, 지금 방식은 서비스 제공자 입장에서 세 가지가 보이지 않습니다. **누가**(어떤 사용자, 어떤 에이전트) 요청하는지, **무엇을 해도 되는지**, **그 대가를 누가 내는지**입니다. 그래서 서비스 제공자는 우선 막고 있습니다.

### 같은 길을 먼저 걸은 금융

| 단계 | 금융 (2010년대) | AI 에이전트 (지금) |
|---|---|---|
| 문을 연 쪽 | 핀테크 앱의 스크래핑 | 피클 등 에이전트의 대리 접근 |
| 반응 | 은행 차단, 보안·책임 논란 | 서비스 제공자 피로감과 차단 |
| 정리 | 오픈뱅킹 → 마이데이터: 표준 API, 동의 범위, 호출 수수료, 감독 | **ACI: MCP + 인증·권한·과금 표준 묶음** |

금융은 결국 스크래핑을 금지하고 표준 API만 허용하는 쪽으로 갔습니다. 에이전트도 같은 흐름일 가능성이 높고, 그렇다면 규칙을 일찍 같이 만드는 쪽이 유리합니다.

### 왜 공통 규약인가

연결 방식은 MCP로 모였지만, 인증·권한·과금은 아직 서비스마다 제각각입니다. 결제만 해도 Google AP2, OpenAI·Stripe ACP, Visa·Mastercard 에이전트 토큰, Coinbase x402가 경쟁합니다. 서비스 제공자가 이걸 하나하나 붙이기는 어렵고, 에이전트 운영사도 서비스마다 다른 방식을 감당하기 어렵습니다. ACI는 이 조합을 **하나의 프로파일**로 고정해 양쪽의 연동 비용을 줄입니다.

## 03. 설계 원칙

| 원칙 | 의미 |
|---|---|
| 새로 만들지 않는다 | MCP의 확장 프로파일로 정의하고, 각 층은 이미 쓰이는 IETF·OpenID·업계 규격을 그대로 씁니다. ACI가 새로 정의하는 건 매니페스트, 권한 범위 이름, 영수증 형식, 오류 코드뿐입니다. |
| MCP처럼 쉽게 | MCP 서버를 이미 만든 곳은 설정 몇 줄과 게이트웨이로 붙일 수 있어야 합니다. 공식 SDK와 레퍼런스 게이트웨이를 함께 냅니다. |
| 단계적 도입 | 식별만 해도 의미가 있게 설계합니다. 결제까지 한 번에 요구하지 않습니다. |
| 결제 중립 | 특정 결제 규약에 묶이지 않습니다. 결제는 어댑터로 받고, ACI는 "무엇을 승인했는가"만 표준화합니다. |
| 사용자 주권 | 권한은 사용자가 주고, 언제든 회수할 수 있습니다. 위험한 작업일수록 사용자가 직접 승인합니다. |
| 사후 증명 가능 | 모든 변경 작업은 누가, 무엇으로, 어떤 승인에 근거해 했는지 양쪽이 증명할 수 있어야 합니다. |
| 기본 거부, 실패 시 차단 | 매니페스트에 선언하지 않은 도구는 열지 않습니다. 게이트웨이가 서명·토큰·한도를 확인할 수 없으면(키 조회 실패 등) 요청을 통과시키지 않고 거부합니다. |

## 04. 계층 구조

ACI는 여섯 층으로 이뤄집니다. 가운데 연결 층이 MCP이고, 나머지 층은 MCP 호출 앞뒤에서 동작합니다.

- **발견 (Discovery)**: 서비스가 에이전트에게 열어 둔 도구, 필요한 인증 수준, 요금, 한도를 선언합니다.<br>`/.well-known/aci.json` `RFC 9728` `RFC 8414`
- **연결 (Transport)**: 도구 목록 조회와 호출. 기존 MCP 서버를 그대로 씁니다.<br>`MCP` `Streamable HTTP` `A2A (에이전트 간, 선택)`
- **인증 (Authentication)**: 요청한 **에이전트**가 누구인지(서명), 그리고 대신하는 **사용자**가 누구인지(OAuth)를 따로 확인합니다.<br>`RFC 9421 메시지 서명` `RFC 9530 Content-Digest` `Web Bot Auth` `OAuth 2.1 + PKCE` `Client ID Metadata Document`
- **권한 (Authorization)**: 작업별 권한 범위, 금액·횟수·기간 한도, 하위 에이전트로 넘길 때의 권한 축소, 고위험 작업 재승인.<br>`aci:* scopes` `RFC 9396 RAR` `RFC 8693 토큰 교환` `RFC 9449 DPoP` `OpenID CIBA` `RFC 9470 단계 상향` `RFC 7009 폐기`
- **과금 (Accounting)**: 호출 단위 과금 기록과 거래 결제. 결제 규약은 어댑터로 받습니다.<br>`ACI 사용량 기록` `AP2` `ACP` `카드사 에이전트 토큰` `국내 PG` `x402 (선택)`
- **감사 (Audit)**: 변경 작업마다 양쪽이 보관하는 서명 영수증. 분쟁·환불·정산의 근거가 됩니다.<br>`ACI Receipt (JWS)` `RFC 7515` `해시 체인`

*각 층의 칩은 채택하는 표준입니다. ACI가 새로 정의하는 것은 매니페스트, `aci:*` 권한 범위, 영수증 형식, 오류 코드입니다.*

## 05. 발견: 서비스 매니페스트

서비스는 `/.well-known/aci.json`에 매니페스트를 둡니다. 에이전트는 이 파일 하나로 MCP 주소, 인가 서버, 권한 범위별 위험도와 요금, 요청량 한도, 약관을 알 수 있습니다. 인가 서버 정보는 MCP 인증 규격이 쓰는 RFC 9728 리소스 메타데이터를 가리키므로 중복 정의하지 않습니다.

```json
{
  "aci_version": "0.2",
  "service": { "name": "예시레스토랑", "operator": "example.co.kr" },
  "mcp": {
    "endpoint": "https://api.example.co.kr/mcp",
    "transport": "streamable-http"
  },
  "identity": {
    "agent_auth": ["http-message-signatures"],
    "signature": {
      "alg": ["ed25519"],
      "required_components": ["@method", "@authority", "@path", "signature-agent", "content-digest"],
      "max_age_s": 60
    },
    "registered_agents_only": true,
    "agent_registration": "https://example.co.kr/aci/agents"
  },
  "authorization": {
    "resource_metadata": "https://api.example.co.kr/.well-known/oauth-protected-resource",
    "scopes": {
      "aci:read":     { "risk": "low" },
      "aci:reserve":  { "risk": "medium", "consent": "per-session" },
      "aci:purchase": { "risk": "high",   "consent": "per-transaction", "step_up": "ciba" },
      "aci:cancel":   { "risk": "medium", "consent": "per-transaction" }
    }
  },
  "tools": {
    "reservation.search": { "scope": "aci:read" },
    "reservation.update": { "scope": "aci:reserve",  "mutating": true },
    "reservation.create": { "scope": "aci:purchase", "mutating": true,
                            "amount": { "value": "/deposit", "currency": "KRW" } },
    "reservation.cancel": { "scope": "aci:cancel",   "mutating": true }
  },
  "accounting": {
    "metering": { "unit": "tool_call", "price_krw": { "aci:read": 0, "aci:reserve": 50 } },
    "payment_adapters": ["ap2", "acp", "kr-pg"]
  },
  "receipts": {
    "format": "jws",
    "alg": "EdDSA",
    "jwks_uri": "https://api.example.co.kr/.well-known/aci-receipt-keys.json",
    "retention_days": 1825
  },
  "limits": { "rpm_per_agent": 600, "rpm_per_user": 30 },
  "terms": "https://example.co.kr/aci-terms"
}
```

*예시 값입니다. 필드 이름과 필수 여부는 v0.5에서 확정합니다.*

### 도구와 권한 범위 연결

v0.1에는 어떤 MCP 도구가 어떤 권한 범위를 요구하는지 적을 곳이 없어, 게이트웨이가 호출을 검사할 근거가 없었습니다. v0.2는 `tools` 항목을 둡니다.

- `scope`: 이 도구를 부르는 데 필요한 권한 범위입니다. `tools`에 없는 도구는 게이트웨이가 열지 않습니다(기본 거부). `tools/list` 응답도 토큰 범위로 부를 수 있는 도구만 보여 줍니다.
- `mutating`: 상태를 바꾸는 도구입니다. 멱등성 키와 서명 영수증의 대상이 됩니다.
- `amount`: 인자에서 금액을 꺼내는 JSON Pointer(RFC 6901)입니다. 게이트웨이는 이 값을 토큰의 금액 한도와 비교하고 영수증에 적습니다.

MCP 도구 주석(`readOnlyHint`, `destructiveHint` 등)은 서버가 스스로 밝히는 힌트일 뿐이므로 권한 판단의 근거로 쓰지 않습니다. 근거는 서비스가 게시한 매니페스트입니다.

게이트웨이는 도구 인자를 그 도구의 입력 스키마로 검증하고, 선언되지 않은 인자는 거부합니다. 그러지 않으면 에이전트가 `user_id`나 `price`처럼 서비스가 열 생각이 없던 파라미터를 끼워 넣을 수 있습니다. 같은 이유로 MCP의 도구 외 기능(`resources/*`, `prompts/*` 등)도 매니페스트에서 권한 범위를 지정한 것만 엽니다.

### 버전과 캐시

에이전트는 요청에 `ACI-Version: 0.2` 헤더를 실어 사용하는 규격 버전을 밝힙니다. 게이트웨이가 지원하지 않는 버전이면 지원 버전 목록과 함께 거절합니다. v1.0 전까지는 버전 간 호환을 보장하지 않습니다. 매니페스트는 HTTPS로만 제공하고 `Cache-Control`로 캐시 기간을 밝힙니다. 에이전트는 이를 따르되 최대 24시간마다 다시 읽습니다.

## 06. 인증: 에이전트와 사용자

ACI는 신원을 둘로 나눕니다. 서비스는 둘 다 알아야 차단, 요청량 제한, 과금, 책임 판단을 할 수 있습니다.

| 구분 | 확인 대상 | 방식 |
|---|---|---|
| 에이전트 신원 | 어떤 운영사의 어떤 에이전트가 보냈는가 | 모든 요청에 HTTP 메시지 서명(RFC 9421). 공개키는 운영사 도메인의 키 디렉터리에 게시(Web Bot Auth 방식). OAuth 클라이언트 등록은 Client ID Metadata Document로 대체해 사전 등록 없이 연결 |
| 사용자 신원 | 누구를 대신하는가 | OAuth 2.1 인가 코드 + PKCE. 서비스의 기존 회원 로그인을 그대로 사용. 본인확인이 필요한 작업은 인가 서버에서 본인인증(PASS 등)으로 단계 상향 |

```http
POST /mcp HTTP/1.1
Host: api.example.co.kr
ACI-Version: 0.2
Authorization: DPoP eyJhbGciOiJFUzI1NiIs...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIs...
Idempotency-Key: "7c0f3a52-1d2e-4c55-9f1e-5b8a2d7e0c11"
Content-Type: application/json
Content-Digest: sha-256=:X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=:
Signature-Agent: "https://agent.example/.well-known/http-message-signatures-directory"
Signature-Input: sig1=("@method" "@authority" "@path" "signature-agent" "content-digest");\
  created=1765180800;expires=1765180860;nonce="b3k2pqx9";\
  keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U";alg="ed25519";tag="web-bot-auth"
Signature: sig1=:jdq0SqOwHdyHr9+r5jw3iYZH6aNGKijYp/EstF4RQTQdi5N5YYKrD+mCT1HA1nZDsi6nJKuHxUi/5Syv3rLGBA==:
```

*에이전트 서명(Signature-*)과 사용자 토큰(Authorization, DPoP)이 한 요청에 함께 실립니다. v0.2부터 본문 다이제스트(Content-Digest)도 서명 대상입니다.*

### 요청 서명 규칙

| 항목 | 규칙 | 이유 |
|---|---|---|
| 서명 대상 | `@method`, `@authority`, `@path`, `signature-agent`는 필수. 본문이 있으면 `content-digest`(RFC 9530)도 필수이고, 게이트웨이는 본문 다이제스트를 직접 다시 계산해 대조합니다. `Authorization`·`DPoP` 헤더가 있으면 이것도 서명 대상입니다. | v0.1은 본문을 서명하지 않아 `tools/call` 인자(금액 등)를 중간에서 바꿔도 서명이 유효했습니다. 사용자 토큰을 서명에 묶지 않으면, 가로챈 에이전트 서명에 다른 사람의 토큰을 붙여 재사용할 수 있습니다. |
| 대상 서비스 고정 | 게이트웨이는 `@authority`를 요청의 Host 헤더가 아니라 자기 공개 주소로 계산합니다. | 다른 서비스에 보낸 서명된 요청을 가져와 이 서비스에 다시 보내는 공격 차단 |
| 유효 시간 | `created`는 게이트웨이 시각 기준 ±60초 안이어야 합니다. `expires`를 권장합니다. | 오래된 서명의 재사용 차단 |
| 재전송 방지 | 모든 요청에 `nonce` 필수. 게이트웨이는 유효 시간 동안 nonce를 기억하고, 같은 값이 다시 오면 거부합니다. | 서명된 결제 요청을 그대로 다시 보내는 공격 차단 |
| 알고리즘 | 필수 구현은 Ed25519. `keyid`는 공개키의 JWK 지문(RFC 7638)입니다. | Web Bot Auth 관례와 일치, 키 식별자 충돌 방지 |

### 에이전트 등록과 신뢰

서명은 "어느 운영사의 키인가"만 증명할 뿐, 그 운영사를 믿어도 되는지는 알려 주지 않습니다. v0.2는 다음을 정합니다.

- **등록:** `registered_agents_only`인 서비스는 허용한 운영사의 키 디렉터리 주소 목록을 운영합니다. 운영사는 `agent_registration` 주소에서 사업자 정보, 연락처, 개인정보 처리 국가, 키 디렉터리 주소를 등록하고 약관에 동의합니다. 도메인 소유는 키 디렉터리를 그 도메인에 게시하는 것으로 증명합니다.
- **키 디렉터리 조회:** 게이트웨이는 HTTPS 주소만 조회하고, 사설·루프백 대역 주소는 거부하며(SSRF 방지), 응답 크기(64KiB)와 시간(3초)을 제한하고, 최대 1시간 캐시합니다. 조회에 실패하면 캐시된 키를 쓰고, 캐시도 없으면 거부합니다.
- **디렉터리 응답 서명:** 키 디렉터리 응답에는 디렉터리에 실린 키마다 그 키로 만든 서명(`"@authority";req`, `tag="http-message-signatures-directory"`, 만료 시각 필수)을 붙입니다. 게이트웨이는 응답 서명이 검증된 키만 받아들이고, 캐시도 서명 만료 시각을 넘기지 않습니다. 디렉터리를 올린 호스트나 중간 캐시가 운영사가 갖고 있지 않은 키를 끼워 넣는 일을 막기 위해서입니다(Web Bot Auth 디렉터리 초안).
- **키 교체와 폐기:** 운영사는 새 키를 디렉터리에 먼저 게시하고, 전환한 뒤, 이전 키를 내립니다. 키가 유출되면 디렉터리에서 즉시 내리고 작업반이 운영하는 공동 폐기 목록에 올립니다.
- **공동 등록부(검토):** 서비스마다 따로 심사하는 비용을 줄이기 위해 작업반이 검증한 운영사 등록부를 두는 방안을 v0.5까지 검토합니다.

### 사용자 식별자

서비스는 에이전트 운영사마다 다른 사용자 식별자(OpenID Connect의 pairwise 식별자)를 발급할 것을 권장합니다. 운영사끼리 식별자를 맞춰 보며 한 사용자를 여러 서비스에 걸쳐 추적하는 일을 막기 위해서입니다.

## 07. 권한: 범위·한도·위임

### 표준 권한 범위

| 범위 | 허용 작업 | 위험도 | 사용자 승인 |
|---|---|---|---|
| `aci:read` | 검색, 재고·가격·예약 가능 시간 조회 | 낮음 | 최초 연결 시 1회 |
| `aci:reserve` | 예약 생성·변경 (결제 없음) | 중간 | 세션 단위 |
| `aci:purchase` | 결제가 따르는 주문·예약금 | 높음 | 거래마다 재승인 |
| `aci:cancel` | 취소·환불 요청 | 중간 | 거래마다 |
| `aci:profile` | 배송지·연락처 등 회원 정보 읽기 | 중간 | 항목별 동의 |

서비스는 업종에 맞게 하위 범위(예: `aci:reserve:table`)를 추가할 수 있지만, 위 다섯 개의 의미는 바꿀 수 없습니다. 그래야 에이전트가 서비스마다 다른 동의 화면을 만들지 않아도 됩니다.

매니페스트의 `consent` 값은 다음 넷 중 하나입니다. v0.1에서 "세션 단위"의 뜻이 정해져 있지 않아 v0.2에서 정의합니다.

| 값 | 뜻 |
|---|---|
| `once` | 최초 연결 때 한 번 동의하면 회수 전까지 유지 |
| `per-session` | 동의 한 번이 하나의 인가(리프레시 토큰 포함)에 묶이고, 최대 24시간 유지 |
| `per-transaction` | 호출마다 사용자 재승인(CIBA 또는 서비스 승인 화면) |
| `per-item` | 회원 정보 항목별로 동의(`aci:profile`) |

### 금액·횟수·기간 한도

범위만으로는 "5만 원까지, 이번 주에, 한 번만" 같은 조건을 표현할 수 없습니다. ACI는 RFC 9396 Rich Authorization Requests로 한도를 토큰에 싣습니다.

```bash
"authorization_details": [{
  "type": "aci_purchase",
  "actions": ["reserve", "pay_deposit"],
  "merchant": "example.co.kr",
  "max_amount": { "currency": "KRW", "value": 50000 },
  "valid_until": "2026-12-24T23:59:59+09:00",
  "max_uses": 1
}]
```

한도는 게이트웨이가 집행합니다. 매니페스트 `tools`의 `amount` 경로로 호출 인자에서 금액을 꺼내 `max_amount`와 비교하고, 토큰(`jti`)별로 사용 횟수를 기록해 `max_uses`를 넘으면 거부합니다. 게이트웨이를 여러 대 띄우면 이 사용 기록을 공유 저장소에 둬야 합니다.

### 위임 체인

사용자 → 에이전트 → 하위 에이전트로 일이 넘어갈 때는 RFC 8693 토큰 교환으로 새 토큰을 받고, 권한은 **같거나 좁게만** 줄 수 있습니다. 토큰의 `act` 클레임에 위임 경로가 남아 서비스가 끝까지 추적할 수 있습니다. 토큰은 DPoP(RFC 9449)로 에이전트 키에 묶어, 탈취돼도 다른 곳에서 쓸 수 없게 합니다.

```json
{
  "sub": "user-8f2c",
  "aud": "https://api.example.co.kr/mcp",
  "scope": "aci:read aci:reserve",
  "act": {
    "sub": "agent:planner@agent.example",
    "act": { "sub": "agent:booking@agent.example" }
  },
  "cnf": { "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I" },
  "exp": 1765184400
}
```

### 고위험 작업 재승인

`aci:purchase`처럼 위험도가 높은 작업은 토큰이 있어도 실행 직전에 사용자에게 다시 묻습니다. OpenID CIBA로 사용자 휴대폰에 "예시레스토랑 예약금 30,000원 결제를 승인할까요?" 같은 푸시를 보내고, 승인이 와야 진행합니다. MCP의 elicitation(사용자 확인 요청)과 함께 쓸 수 있습니다.

- **승인 문구는 서비스가 만듭니다.** 푸시에 표시할 가맹점, 상품, 금액, 취소 조건은 서비스가 자기 데이터로 채웁니다(CIBA `binding_message`). 에이전트가 보낸 설명을 그대로 보여 주면, 외부 문서의 지시에 속은(프롬프트 주입) 에이전트가 낸 요청을 사용자가 정상 요청으로 오인할 수 있습니다.
- **재승인 요청 신호:** 토큰은 유효하지만 재승인이 필요하면 게이트웨이는 RFC 9470 단계 상향 응답(`401`, `error="insufficient_user_authentication"`)을 돌려줍니다. CIBA를 지원하지 않는 에이전트에는 MCP elicitation의 URL 방식으로 서비스 승인 화면 주소를 넘깁니다.

### 권한 회수

사용자는 서비스의 계정 화면("연결된 에이전트")과 에이전트 앱 양쪽에서 언제든 권한을 회수할 수 있어야 합니다. 회수는 RFC 7009 토큰 폐기로 처리합니다. 접근 토큰 수명은 15분 이하로 하고, 회수 즉시 리프레시 토큰을 폐기해 늦어도 접근 토큰 만료 시점에는 회수가 반영되게 합니다. 즉시 반영이 필요한 서비스는 OpenID Shared Signals(CAEP)로 게이트웨이에 회수 이벤트를 보냅니다.

## 08. 과금과 결제

ACI는 돈이 오가는 경우를 셋으로 나눕니다.

| 유형 | 누가 누구에게 | 방식 |
|---|---|---|
| 호출 과금 | 에이전트 운영사 → 서비스 | 매니페스트의 요금표대로 게이트웨이가 호출마다 사용량을 기록하고, 월 단위로 정산합니다. 조회는 무료, 예약은 건당 소액처럼 서비스가 정합니다. |
| 거래 결제 | 사용자 → 서비스 | ACI는 "무엇을 얼마에 승인했는가"를 표준화하고, 실제 결제는 어댑터로 처리합니다. AP2의 의도·장바구니 승인 증명, ACP 결제 토큰, 카드사 에이전트 토큰, 국내 PG를 모두 같은 승인 기록에 연결합니다. |
| 성과 수수료 | 서비스 → 에이전트 운영사 | 에이전트가 만든 예약·주문에 대한 수수료. 영수증의 거래 기록을 근거로 정산합니다. 제휴 마케팅과 같은 구조입니다. |

API 호출 하나하나를 바로 결제하는 방식(x402처럼 HTTP 402 응답으로 소액결제)은 선택 사항으로 둡니다. 국내에서는 사업자 간 월 정산이 더 현실적이기 때문입니다.

### 사용량 기록과 대조

월 정산이 다툼 없이 끝나려면 양쪽이 같은 형식으로 기록해야 합니다. 게이트웨이는 `tools/call`마다 다음 항목을 남깁니다.

| 필드 | 내용 |
|---|---|
| `id`, `ts` | 기록 ID, 처리 시각 |
| `agent`, `user` | 에이전트 키 디렉터리 출처, 사용자 식별자(pairwise) |
| `tool`, `scope` | 호출한 도구와 그 권한 범위 |
| `unit`, `price_krw` | 과금 단위와 단가 |
| `status` | `ok`, `tool_error`, `upstream_error`, `denied` |

과금은 `ok`와 `tool_error`(입력 오류 등 에이전트 책임)만 대상으로 하고, 서비스 장애(`upstream_error`)와 게이트웨이 거부(`denied`)는 과금하지 않습니다. 서비스는 월별 명세를 JWS로 서명해 제공하고, 운영사는 자기 기록과 대조합니다. 차이가 약관에서 정한 비율을 넘으면 기록 단위로 이의를 제기합니다.

## 09. 감사: 서명 영수증

상태를 바꾸는 모든 도구 호출(예약, 결제, 취소)에 게이트웨이가 JWS로 서명한 영수증을 돌려줍니다. 에이전트와 서비스가 같은 영수증을 보관하므로, 분쟁이 나면 누가 무엇을 어떤 승인에 근거해 했는지 양쪽 모두 증명할 수 있습니다.

```bash
// 보호 헤더
{ "alg": "EdDSA", "kid": "gw-2026-12", "typ": "aci-receipt+jwt" }
// 본문
{
  "rid": "rcpt_01JF6Q8Z3K",
  "iss": "https://api.example.co.kr",
  "iat": 1765181000,
  "user": "user-8f2c",
  "agent": "agent:planner@agent.example",
  "delegation": ["agent:planner@agent.example", "agent:booking@agent.example"],
  "tool": "reservation.create",
  "args_sha256": "9c1e5b0f...",
  "approval": { "type": "ciba", "ref": "auth_req_77d1" },
  "mandate_ref": "ap2:cart:7d1a...",
  "amount": { "currency": "KRW", "value": 30000 },
  "result": "confirmed",
  "idempotency_key": "7c0f3a52-1d2e-4c55-9f1e-5b8a2d7e0c11",
  "billing": { "unit": "tool_call", "price_krw": 50 },
  "prev": "u3H0n6rB0m3kq9d2JZbqf1pQm8l5c0J0qM0m3cPq7xA"
}
```

*영수증에는 요청 원문 대신 해시를 넣어 개인정보 노출을 줄입니다. `args_sha256`은 인자를 정규화(RFC 8785 JCS)한 뒤 계산합니다.*

- **검증 키 공개:** 게이트웨이의 영수증 서명 공개키는 매니페스트 `receipts.jwks_uri`에 게시합니다. 키를 교체한 뒤에도 보존 기간 동안 옛 공개키를 함께 게시해 과거 영수증을 검증할 수 있게 합니다.
- **해시 체인:** `prev`는 직전 영수증 JWS의 SHA-256입니다. 게이트웨이가 발급 순서대로 영수증을 엮기 때문에, 중간 영수증을 지우거나 나중에 끼워 넣으면 체인이 끊겨 드러납니다.
- **거부 기록:** 한도 초과나 재승인 거절로 막힌 변경 작업도 `result: "denied"` 영수증을 남깁니다. "에이전트가 시도했지만 막혔다"는 사실도 분쟁의 근거가 됩니다.
- **보존 기간:** 전자상거래법상 계약·청약철회 기록과 대금결제·재화공급 기록은 5년, 소비자 불만·분쟁처리 기록은 3년 보존 대상입니다. 영수증 기본 보존 기간은 5년(`retention_days: 1825`)으로 합니다.

## 10. 신뢰성: 멱등성·오류·장애

### 멱등성 키

에이전트는 네트워크가 끊기면 같은 요청을 다시 보냅니다. 결제가 두 번 나가지 않도록, 변경 작업(`mutating` 도구) 요청에는 `Idempotency-Key` 헤더(IETF 초안)가 필수입니다. 같은 키로 다시 오면 게이트웨이는 서비스를 다시 부르지 않고 처음 결과와 영수증을 그대로 돌려줍니다. 같은 키에 인자가 다르면(`args_sha256` 불일치) 거부합니다. 키는 24시간 보관합니다.

### 표준 오류 응답

인증·권한 오류는 MCP 인증 규격과 같이 HTTP 상태 코드와 `WWW-Authenticate` 헤더로 알리고, 도구 실행 오류는 MCP 결과의 `isError`로 알립니다. 본문은 `{"error": "<코드>", "message": "…"}` 형식입니다.

| 상황 | HTTP | ACI 오류 코드 | 함께 주는 정보 |
|---|---|---|---|
| 서명 없음·불일치·만료, 본문 다이제스트 불일치 | 401 | `aci_signature_invalid` | 세부 사유 |
| nonce 재사용 | 401 | `aci_signature_replay` |  |
| 등록되지 않은 에이전트 | 403 | `aci_agent_not_allowed` | 등록 안내 주소 |
| 토큰 없음·만료·무효 | 401 | `aci_token_invalid` | `WWW-Authenticate: Bearer resource_metadata="…"` |
| 권한 범위 부족 | 403 | `aci_insufficient_scope` | `error="insufficient_scope", scope="…"` |
| 재승인 필요 | 401 | `aci_step_up_required` | RFC 9470 `insufficient_user_authentication` |
| 금액·횟수 한도 초과 | 403 | `aci_limit_exceeded` | 남은 한도 |
| 요청량 초과 | 429 | `aci_rate_limited` | `Retry-After` |
| 멱등성 키 누락·충돌 | 400 / 422 | `aci_idempotency_error` |  |
| 지원하지 않는 ACI 버전 | 400 | `aci_version_unsupported` | 지원 버전 목록 |
| 서비스 장애·시간 초과 | 502 / 504 | `aci_upstream_error` |  |

### 장애 시 동작

게이트웨이는 확인할 수 없는 요청을 통과시키지 않습니다(fail-closed). 키 디렉터리나 인가 서버 공개키를 가져오지 못하면 캐시된 키로 검증하고, 캐시가 없으면 거부합니다. 서비스가 응답하지 않을 때 변경 작업은 자동 재시도하지 않고, 에이전트가 같은 멱등성 키로 재시도하게 합니다.

## 11. 호출 흐름 예시

사용자가 에이전트에게 "크리스마스이브 저녁 2인 예약하고 예약금 내 줘"라고 맡긴 경우입니다.

```mermaid
sequenceDiagram
  actor U as 사용자
  participant A as 에이전트
  participant G as AgentGW
  participant AS as 인가 서버
  participant S as 서비스 API
  A->>G: GET /.well-known/aci.json
  G-->>A: 매니페스트 (MCP 주소, 권한 범위, 요금)
  A->>AS: OAuth 2.1 + PKCE (aci:read aci:reserve aci:purchase)
  AS->>U: 로그인·동의 화면
  U-->>AS: 동의 (예약금 5만원 한도, 1회)
  AS-->>A: 접근 토큰 (DPoP 바인딩)
  A->>G: MCP tools/call reservation.search (서명 + 토큰)
  G->>G: 에이전트 서명·권한·한도 확인
  G->>S: 내부 API 호출
  S-->>G: 예약 가능 시간
  G-->>A: 결과 + 사용량 기록
  A->>G: tools/call reservation.create (예약금 3만원, Idempotency-Key, 본문 다이제스트 서명)
  G->>G: 서명·nonce·다이제스트, 권한 범위·금액 한도 확인
  G->>AS: 고위험 작업, CIBA 재승인 요청 (승인 문구는 서비스 데이터로 생성)
  AS->>U: 푸시 알림 "예시레스토랑 12/24 19:00 2인, 예약금 30,000원 결제 승인?"
  U-->>AS: 승인
  G->>S: 예약·결제 실행 (결제 어댑터)
  S-->>G: 확정
  G-->>A: 결과 + 서명 영수증 (prev로 직전 영수증과 연결)
```

## 12. 보안 위협 모델

ACI가 막아야 할 대표 위협과 대응입니다. 에이전트 특유의 위협은 프롬프트 주입처럼 **정상 에이전트가 속아서** 잘못된 요청을 내는 경우라서, 서명·토큰만으로는 막을 수 없고 한도와 사용자 재승인이 함께 있어야 합니다.

| 위협 | 예 | 대응 |
|---|---|---|
| 에이전트 사칭 | 다른 운영사 이름으로 요청 | 요청 서명, 등록된 키 디렉터리만 허용 |
| 요청 변조 | 중간에서 결제 금액 바꿔치기 | Content-Digest 서명, TLS |
| 재전송 | 서명된 결제 요청을 다시 보냄 | `created`·`expires`·`nonce`, 멱등성 키, `max_uses` |
| 토큰 탈취 | 로그·메모리에서 토큰 유출 | DPoP로 에이전트 키에 묶기, 15분 이하 수명, 즉시 회수 |
| 위임 중 권한 확대 | 하위 에이전트가 원래보다 넓은 권한 요청 | 토큰 교환 시 같거나 좁은 범위만, `act` 체인 검사 |
| 프롬프트 주입 | 웹페이지 속 지시로 에이전트가 고액 결제 시도 | RAR 금액 한도, 서비스가 만든 문구로 재승인, 거부 영수증 |
| SSRF | 악성 `Signature-Agent` 주소로 게이트웨이 내부망 조회 유도 | HTTPS만, 사설 대역 차단, 크기·시간 제한, 등록 목록 우선 확인 |
| 영수증 위변조·삭제 | 한쪽이 불리한 기록을 지움 | JWS 서명, 해시 체인, 양쪽 보관 |
| 과다 호출 | 오작동한 에이전트의 폭주 | 에이전트·사용자별 요청량 제한, 운영사 단위 차단 |

## 13. 준수 레벨

서비스 제공자가 한 번에 다 할 필요가 없도록 네 단계로 나눕니다. 각 레벨은 아래 레벨을 포함합니다.

#### ACI L1: 식별

막기에서 선별 허용으로 바뀌는 단계입니다.

- 에이전트 서명 검증(본문 다이제스트 포함)
- 재전송 방지
- 미식별 트래픽 차단
- 매니페스트 게시

#### ACI L2: 조회

화면을 긁을 이유를 없앱니다.

- MCP 조회 도구, 도구-범위 매핑
- OAuth 2.1, `aci:read`
- 표준 오류 응답
- 요청량 제한, 호출 과금

#### ACI L3: 거래

예약과 결제를 엽니다.

- RAR 한도, DPoP
- CIBA 재승인
- 멱등성 키
- 결제 어댑터, 서명 영수증(해시 체인)

#### ACI L4: 위임·정산

생태계로 확장합니다.

- 토큰 교환 위임 체인
- 정산 명세·대조, 성과 수수료
- 분쟁·환불 API
- 권한 회수 즉시 반영

## 14. 이해관계자별 효익

| 대상 | 지금의 문제 | ACI로 얻는 것 |
|---|---|---|
| 서비스 제공자 | 스크래핑 부하, 봇과 사기 구분 불가, 책임 불명확, 고객 접점·광고 수익 상실 | 구조화된 통로로 부하 감소, 신원 확인된 에이전트만 허용, 영수증으로 책임 명확화, 호출 과금과 새 매출 채널, 회원 계정과 브랜드 유지 |
| 에이전트 운영사 | 서비스마다 차단·우회 대응, 화면 바뀔 때마다 고장 | 안정적인 정식 API, 서비스가 늘어도 같은 연동 방식, 합법적 지위 |
| 사용자 | 아이디·비밀번호를 에이전트에 맡기는 불안, 잘못된 결제 시 구제 어려움 | 비밀번호 대신 범위가 제한된 토큰, 결제 전 직접 승인, 언제든 권한 회수, 영수증 기반 환불 |
| 정책·감독 | 새 서비스 유형에 맞는 규율 수단 부재 | 마이데이터와 같은 동의·인증·감사 틀을 그대로 적용할 기반 |

## 15. 국내 법·제도 고려

아래는 설계 시 검토해야 할 쟁점이며, 확정 전에 법률 검토가 필요합니다.

| 법령 | 쟁점 | ACI 설계 대응 |
|---|---|---|
| 전자상거래법 | 에이전트가 낸 주문을 사용자의 청약 의사로 볼 수 있는가, 청약 철회·확인 절차 | 거래마다 사용자 재승인(CIBA)과 승인 내용을 영수증에 기록. 재승인 화면에 상품·금액·취소 조건을 서비스가 직접 표시(청약 확인) |
| 전자상거래법 (기록 보존) | 계약·결제 기록(5년), 분쟁처리 기록(3년) 보존 의무를 누가, 어떤 형식으로 지는가 | 서명 영수증을 보존 기록으로 사용, 기본 보존 5년. 서비스와 에이전트 운영사가 각자 보관 |
| 전자금융거래법 | 접근매체(비밀번호·토큰)를 제3자인 에이전트가 쓰는 것의 허용 범위, 사고 책임 배분 | 비밀번호 공유 금지, 범위·한도가 제한되고 키에 묶인 토큰만 사용, 결제는 PG·카드사 토큰을 통해 처리 |
| 개인정보보호법 | 서비스가 에이전트 운영사에 회원 정보를 넘기는 것이 제3자 제공인지, 전송요구권과의 관계 | `aci:profile` 항목별 동의, 최소 수집, 영수증에 원문 대신 해시, 운영사별 pairwise 사용자 식별자 |
| 개인정보보호법 (국외 이전) | 에이전트 운영사가 해외 사업자이거나 해외에서 처리하면, 회원 정보 제공이 국외 이전 규정의 적용을 받을 수 있음 | 운영사 등록 시 처리 국가를 받고, `aci:profile` 동의 화면에 이전받는 자와 국가를 표시 |
| 본인확인 | 본인확인이 필요한 업종(의료 예약, 금융 상품 등) | 인가 서버에서 본인인증으로 단계 상향, 에이전트는 결과만 전달받음 |

## 16. 레퍼런스 구현: AgentGW

MCP가 빠르게 퍼진 이유는 스펙과 함께 바로 쓸 수 있는 SDK가 있었기 때문입니다. 그래서 규격 문서와 함께 다음을 **AgentGW**라는 이름의 MIT 라이선스 오픈소스로 냅니다([github.com/r2d209git/AgentGW](https://github.com/r2d209git/AgentGW)). ACI는 인터페이스이고, AgentGW는 그 인터페이스를 구현해 실제로 동작하는 게이트웨이입니다.

| 구성 요소 | 역할 |
|---|---|
| AgentGW | 기존 API나 MCP 서버 앞에 붙는 프록시입니다. 에이전트 서명 검증, 토큰·권한·한도 검사, 요청량 제한, 사용량 기록, 재승인 연동, 영수증 서명을 맡습니다. 서비스는 비즈니스 로직만 유지하면 됩니다. |
| 서비스용 SDK | 매니페스트 생성, 기존 REST API를 MCP 도구로 감싸는 어댑터, 결제 어댑터 인터페이스 |
| 에이전트용 SDK | 매니페스트 읽기, 요청 서명, OAuth·토큰 교환, 영수증 검증과 보관 |
| 적합성 테스트 | 레벨별 자동 점검 도구. 통과한 서비스와 에이전트에 ACI 레벨 표시를 부여 |

### 게이트웨이 구조

게이트웨이는 모든 에이전트 요청의 길목에 있으므로, 붙이기 쉬워야 하고 느려지지 않아야 합니다. 그래서 두 부분으로 나눕니다.

```bash
에이전트 ──HTTPS──▶ ┌──────────── AgentGW ─────────────┐ ──▶ 기존 서비스
                    │ 인터페이스 (Python · FastAPI)            │     (REST API 또는
                    │  매니페스트·메타데이터 게시, MCP 처리,     │      MCP 서버)
                    │  설정·정책, 상위 서비스 호출, 사용량 기록  │
                    │        │ 함수 호출 (PyO3)                 │
                    │ 핵심 엔진 (Rust · agentgw_core)              │
                    │  서명 베이스 구성·Ed25519 검증, JWS 서명·  │
                    │  검증, JWK 지문, 본문 다이제스트, 정규화   │
                    │  해시, 요청량 제한, nonce 캐시            │
                    └──────────────────────────────────────────┘
```

- **인터페이스(FastAPI):** 서비스마다 달라지는 부분입니다. 설정 파일 하나로 도구, 권한 범위, 요금, 상위 서비스 주소를 정합니다.
- **핵심 엔진(Rust):** 요청마다 반드시 거치는 암호 연산과 상태 관리입니다. 파이썬 확장 모듈로 묶어 네트워크 왕복 없이 부르고, 연산 중에는 파이썬 인터프리터 잠금(GIL)을 풀어 동시 처리량을 확보합니다. 같은 엔진을 에이전트용 SDK에도 씁니다.
- **상위 서비스 연결 두 방식:** 이미 MCP 서버가 있으면 그 앞에서 요청을 검사해 넘기고(통과 방식), REST API만 있으면 게이트웨이가 설정의 도구-API 매핑대로 MCP 서버 역할을 대신합니다(변환 방식). 상위 서비스에는 사용자의 토큰이나 에이전트 서명 대신 확인된 신원(`X-ACI-User`, `X-ACI-Agent`, `X-ACI-Scopes`)만 넘깁니다.
- **성능 목표:** 키·토큰 캐시가 적중했을 때 게이트웨이가 더하는 지연은 p99 10ms 이하입니다.
- **운영 도구:** 지표·이벤트 수집과 설정 관리자(검증·적용·이력·감사·되돌리기)는 게이트웨이에 기본으로 들어 있습니다. 화면이 필요하면 관리 콘솔 플러그인을 따로 설치해 별도 포트로 붙입니다([설치 가이드](#18-설치-가이드)).
- **여러 대로 늘릴 때:** 요청량 제한, nonce, 멱등성 키, 한도 사용 기록을 Redis 같은 공유 저장소로 옮깁니다. 영수증 해시 체인은 인스턴스마다 따로 둡니다.

## 17. 소프트웨어 스택과 처리 흐름

레퍼런스 구현이 어떤 부품으로 이루어지고 요청 하나가 어떤 길을 지나는지를 그림으로 정리합니다. 서비스 운영자, 에이전트 운영사, 보안 담당자가 같은 그림을 보며 이야기하는 것이 목적입니다.

### 한눈에 보는 구성

![ACI 소프트웨어 스택과 배치](images/ko-figure-1.svg)

*그림 1. 기본 설치는 게이트웨이 하나입니다. 관리 콘솔은 필요할 때만 설치해 붙이는 플러그인입니다.*

| 구성 요소 | 설치 | 언어 | 하는 일 |
|---|---|---|---|
| agentgw | 필수 | Python 3.12 · FastAPI | • 요청 처리: 공개 리스너, 요청 파이프라인, 정책·트랜잭션, 상위 서비스 연결<br>• 기록: 사용량, 영수증<br>• 운영: 설정 관리자, 지표·이벤트 수집, 플러그인 규격 |
| agentgw_core | 필수 (게이트웨이에 포함) | Rust (PyO3 확장) | • 검증: 요청 서명, 토큰, DPoP, 디렉터리 응답 서명<br>• 계산: 본문 다이제스트, JSON 정규화<br>• 제어: 요청량 제한, nonce 캐시<br>• 같은 엔진을 에이전트용 SDK도 씁니다. |
| 상태 저장소 | 필수 (둘 중 하나) | 메모리 또는 Redis | 요청량, nonce, 멱등 키, 금액 한도 사용량을 둡니다. 메모리는 프로세스 1개 전용이고, 여러 대로 늘릴 때는 Redis를 씁니다. |
| 기록 DB | 필수 (자동 생성) | SQLite | 사용량 기록, 영수증 해시 체인, 설정 변경 감사, 경보 이벤트를 둡니다. |
| agentgw-admin | 선택 | Python + React | 관리 콘솔입니다. 관측 화면, 설정 조회·추가·수정·되돌리기, Prometheus `/metrics`를 제공하고, 별도 포트에서만 열립니다. |

### 요청 한 건이 지나는 길

![요청 한 건의 처리 단계](images/ko-figure-2.svg)

*그림 2. 앞 단계에서 거부되면 뒤 단계는 실행되지 않습니다. 서비스는 10단계까지 통과한 요청만 받습니다.*

- **싸고 빠른 검사를 먼저 합니다:** 주소·서명·요청량처럼 계산이 적은 검사를 앞에 둡니다. 그래서 위조 요청과 과다 요청은 토큰을 검증하기 전에 걸러집니다.
- **거래 단계는 변경 작업만 거칩니다:** 예약·결제·취소 같은 도구는 멱등 키, 금액 한도, 재승인을 차례로 통과해야 하고, 결과마다 서명 영수증이 남습니다. 요청이 막힌 경우에도 "거부" 영수증이 남습니다.
- **결과가 불명확하면 다시 실행하지 않습니다:** 서비스가 요청을 받았는지 알 수 없는 실패(타임아웃, 연결 끊김, 5xx)는 실행됐을 수도 있다고 봅니다. 이때는 한도를 돌려주지 않고, 같은 멱등 키로 재시도해도 다시 실행하지 않습니다. 이중 결제를 막기 위해서입니다.
- **설정 변경도 같은 원칙을 따릅니다:** 관리 콘솔에서 바꾼 설정은 검증을 통과해야 적용되고, 처리 중인 요청은 바뀌기 전 설정으로 끝까지 처리됩니다. 모든 변경은 이력과 감사 기록으로 남고 되돌릴 수 있습니다.

## 18. 설치 가이드

대상은 기존 서비스 앞에 AgentGW를 두려는 **서비스 운영자**입니다. 게이트웨이만 설치해도 ACI의 모든 기능(L1~L3)이 동작합니다. 관리 콘솔은 원할 때 덧붙입니다.

- **준비물:** Linux 서버, Python 3.12, Rust 툴체인(소스에서 빌드할 때), 공개 HTTPS 주소, 그리고 앞단에서 TLS를 종료할 로드밸런서나 리버스 프록시
- **미리 정할 것:** 공개할 도구와 권한 범위, 상위 서비스 주소(REST 또는 MCP), 토큰을 발급할 인가 서버, 허용할 에이전트 운영사
- **여러 대로 운영할 때:** Redis 1대(단일 또는 Sentinel)가 필요합니다. Redis Cluster는 아직 지원하지 않습니다.

### 기본 설치: 게이트웨이만

1. **설치합니다.** 저장소 루트에서 Rust 핵심 엔진을 빌드한 뒤 게이트웨이를 설치합니다.

   ```bash
   python3.12 -m venv .venv
   .venv/bin/pip install maturin
   (cd core/agentgw-core-py && VIRTUAL_ENV=$PWD/../../.venv ../../.venv/bin/maturin develop --release)
   .venv/bin/pip install -e gateway            # Redis를 쓸 때: -e 'gateway[redis]'
   ```
2. **영수증 서명 키를 만듭니다.** 게이트웨이가 발급하는 영수증에 서명할 Ed25519 개인키입니다. 공개키는 `/.well-known/aci-receipt-keys.json`으로 자동 공개됩니다.

   ```bash
   mkdir -p keys
   .venv/bin/python -c "import agentgw_core; print(agentgw_core.generate_ed25519_jwk())" > keys/receipt.jwk.json
   chmod 600 keys/receipt.jwk.json
   ```
3. **`gateway.yaml`을 씁니다.** 아래는 REST API 하나를 도구 두 개로 여는 최소 설정입니다. 전체 항목은 `examples/restaurant/gateway.yaml`과 `gateway/README.md`에 있습니다.

   ```yaml
   public_base_url: "https://aci.myshop.example"   # 에이전트가 접속할 공개 주소
   service: { name: "마이숍", operator: "myshop.example" }
   upstream: { type: rest, base_url: "http://10.0.0.12:8080", timeout_s: 10 }
   authorization:
     issuer: "https://login.myshop.example"
     jwks_uri: "https://login.myshop.example/jwks.json"
     scopes:
       "aci:read":     { risk: low }
       "aci:purchase": { risk: high, consent: per-transaction }
   agents:
     registered_only: true
     allowed_directories:
       - "https://agent.example/.well-known/http-message-signatures-directory"
   metering:  { db_path: "var/agentgw.db", price_krw: { "aci:read": 0, "aci:purchase": 50 } }
   receipts:  { signing_key_file: "keys/receipt.jwk.json" }
   state:     { backend: memory }                  # 여러 대: { backend: redis, redis_url: "redis://..." }
   tools:
     product.search:
       scope: "aci:read"
       input_schema: { type: object, properties: { q: { type: string } }, required: [q] }
       rest: { method: GET, path: "/products" }
     order.create:
       scope: "aci:purchase"
       mutating: true                              # 멱등 키·한도·영수증 적용
       amount: { value: "/total", currency_const: "KRW" }
       input_schema:
         type: object
         properties: { product_id: { type: string }, total: { type: integer, minimum: 0 } }
         required: [product_id, total]
       rest: { method: POST, path: "/orders" }
   ```
4. **실행합니다.** 게이트웨이는 내부 포트에서 요청을 받고, 공개 HTTPS는 앞단 프록시가 받아서 넘겨 줍니다.

   ```bash
   .venv/bin/python -m agentgw --config gateway.yaml --host 127.0.0.1 --port 8000
   ```
5. **동작을 확인합니다.** 아래 세 주소가 모두 응답하면 에이전트를 붙일 준비가 끝난 것입니다.

   ```bash
   curl -s https://aci.myshop.example/healthz
   curl -s https://aci.myshop.example/.well-known/aci.json            # 매니페스트: 도구·범위·요금
   curl -s https://aci.myshop.example/.well-known/oauth-protected-resource/mcp
   ```

### 운영 전 점검

| 항목 | 권장 설정 | 이유 |
|---|---|---|
| 개발용 옵션 | `dev:` 블록 삭제 | http 디렉터리 허용과 사설 IP 허용은 데모 전용입니다. |
| 상위 서비스 접근 | 게이트웨이 IP에서 오는 요청만 허용 | 게이트웨이를 거치지 않은 호출은 서명·한도 검사를 받지 않습니다. |
| 프로세스 수 | 메모리 저장소면 1개, 늘릴 때는 Redis로 전환 | 메모리 저장소로 여러 프로세스를 띄우면 게이트웨이가 시작을 거부합니다. |
| 변경 작업 토큰 | `require_dpop: true` | 토큰이 유출돼도 에이전트 키가 없으면 쓸 수 없습니다. |
| 디렉터리 응답 서명 | `directory.require_signed_response: true`(기본값) | 운영사가 갖고 있지 않은 키가 디렉터리에 끼어드는 것을 막습니다. |
| 감사 기록 외부 보관 | Prometheus나 로그 시스템에 `agentgw_config_audit_head` 지표와 `config_change` 이벤트 보관 | DB 쓰기 권한을 가진 사람이 감사 기록을 고치거나 끝부분을 지우면, 바깥에 남겨 둔 마지막 기록 위치와 대조해야 찾아낼 수 있습니다. |
| 백업 | `var/agentgw.db`와 `config_history` 디렉터리 | 영수증 체인과 설정 감사 기록은 분쟁·감사에 대응할 자료입니다(기본 5년 보존). |

### 선택 설치: 관리 콘솔 플러그인

콘솔이 없어도 게이트웨이는 그대로 동작합니다.

- 플러그인을 설치만 하고 설정에 적지 않으면 불러오지 않습니다.
- 설정에 적었는데 설치하지 않았으면, 설치 방법을 안내하고 시작을 멈춥니다.

1. **플러그인을 설치합니다.** 화면은 빌드된 상태로 패키지에 들어 있어서 Node.js가 필요 없습니다.

   ```bash
   .venv/bin/pip install -e plugins/agentgw-admin      # 배포판: pip install 'agentgw[admin]'
   ```
2. **접속 토큰을 만듭니다.** 토큰은 한 번만 출력되고, 설정에는 해시값만 들어갑니다. 조회만 하는 사람은 `viewer`, 설정을 바꾸는 사람은 `editor`로 만듭니다.

   ```bash
   .venv/bin/python -m agentgw_admin token --name platform --role editor
   ```
3. **설정에 플러그인을 적고 게이트웨이를 다시 시작합니다.**

   ```yaml
   plugins:
     admin:
       bind: "127.0.0.1:9101"                       # 공개 포트와 분리. 외부 주소면 tls 필수
       tokens:
         - { name: "platform", role: editor, sha256: "<2단계 출력값>" }
   config_history: { dir: "var/config-history", keep: 50 }
   ```
4. **접속합니다.**

      - 브라우저에서 `http://127.0.0.1:9101/admin/`을 열고 토큰을 입력합니다.
      - 원격에서 볼 때는 SSH 터널이나 사내망 TLS 주소를 씁니다.
      - Prometheus는 같은 포트의 `/metrics`를 viewer 토큰으로 수집합니다.

### 한 번에 체험하기

예시 레스토랑 데모는 가짜 서비스, 에이전트 키 디렉터리, 인가 서버를 모두 띄운 뒤 15단계를 자동으로 실행합니다.

- 정상 흐름: 발견, 토큰 발급, 조회, 결제 재승인, 영수증 발급, 같은 키 재시도
- 거부 흐름: 한도 초과, 사용자 거부, 탈취한 토큰 사용, 서명 없는 디렉터리 등

```bash
bash examples/restaurant/run_demo.sh            # 게이트웨이만
bash examples/restaurant/run_demo.sh --admin    # 콘솔(:9101)까지 띄우고 유지, 토큰은 var/admin-tokens.txt
```

## 19. 연동 가이드

ACI에는 네 당사자가 연결됩니다. 각자 무엇을 준비하고 무엇을 받는지 정리합니다.

| 당사자 | 준비할 것 | 받는 것 |
|---|---|---|
| 서비스(상위 API) | 도구-API 매핑, 멱등 키 처리, 게이트웨이 외 접근 차단 | 검증된 신원 헤더, 서명 영수증, 사용량 기록 |
| 에이전트 운영사 | 서명 키, 서명된 키 디렉터리, 인가 서버 등록 | 매니페스트, 도구 호출 결과, 영수증 |
| 인가 서버 | JWT 접근 토큰 발급(DPoP·RAR), CIBA 재승인 | 게이트웨이의 재승인 요청 |
| 운영·관제 | Prometheus, 경보 채널 | 지표, 이벤트, 설정 감사 기록 |

### A. 서비스 연결 (서비스 운영자)

**연결 방식을 고릅니다.**

- **변환 방식**(`upstream.type: rest`): REST API만 있을 때 씁니다. 게이트웨이가 MCP 서버 역할을 대신합니다.
- **통과 방식**(`upstream.type: mcp`): 이미 MCP 서버가 있을 때 씁니다. 게이트웨이는 앞에서 검사만 하고 요청을 넘깁니다.

| 변환 방식 설정 | 뜻 |
|---|---|
| `rest: { method, path }` | 도구를 부를 API입니다. `{reservation_id}`처럼 경로에 인자를 넣을 수 있습니다. 나머지 인자는 GET이면 쿼리로, 그 밖의 메서드면 JSON 본문으로 갑니다. |
| `input_schema` | 인자 형식입니다. 정의하지 않은 필드는 거부됩니다(중첩 객체 포함). |
| `mutating: true` | 상태를 바꾸는 도구입니다. 멱등 키, 금액 한도, 재승인, 영수증이 적용됩니다. |
| `amount` | 결제 금액이 들어 있는 인자 위치(JSON Pointer)와 통화입니다. 게이트웨이가 이 값을 토큰의 금액 한도와 비교합니다. |
| `approval_message` | 재승인 때 사용자 휴대폰에 보일 문구 틀입니다. 에이전트가 보낸 설명을 쓰지 않고, 검증된 인자로 게이트웨이가 문구를 만듭니다. |

**서비스가 받는 요청**에는 사용자 토큰이나 에이전트 서명이 들어 있지 않습니다. 대신 게이트웨이가 확인한 결과만 헤더로 전달됩니다.

| 헤더 | 내용 | 서비스가 할 일 |
|---|---|---|
| `X-ACI-User` | 토큰의 사용자 식별자(sub) | 회원 계정과 연결 |
| `X-ACI-Agent` | 에이전트 키 디렉터리 주소 | 운영사별 통계·정책 |
| `X-ACI-Scopes` | 이번 호출에 쓰인 권한 범위 | 추가 권한 확인(선택) |
| `X-ACI-Request-Id` | 게이트웨이 요청 번호 | 로그 대조 |
| `Idempotency-Key` | 변경 작업의 멱등 키(에이전트·사용자별로 해시한 값) | **같은 키는 한 번만 처리**합니다. 게이트웨이도 중복을 막지만, 결과 불명 상황에서는 이것이 마지막 방어선입니다. |

**응답 상태 코드의 뜻**도 정해져 있습니다.

- **400·404·409·422:** "요청을 거절했고 아무것도 바뀌지 않았다"로 봅니다. 과금 대상인 도구 오류로 처리합니다.
- **5xx와 타임아웃:** "실행됐을 수도 있다"로 봅니다. 그래서 서비스가 실패를 5xx로 돌려줄 때는, 실제로 아무것도 바뀌지 않았는지 확인할 수 있는 조회 API를 함께 두는 것이 좋습니다.

### B. 에이전트 연결 (에이전트 운영사)

1. **서명 키를 만들고 키 디렉터리를 게시합니다.**

      - Ed25519 키의 공개키를 운영사 도메인의 `/.well-known/http-message-signatures-directory`에 JWKS로 올립니다.
      - **응답마다 디렉터리 서명**을 붙입니다. 키마다 서명 한 개, 만료 시각 필수, 유효 기간은 최대 24시간입니다.

   ```bash
   sig_input, sig = agentgw_core.sign_directory_response(
       "agent.example", private_jwks_json, created=now, expires=now + 3600)
   # 응답 헤더: Content-Type: application/http-message-signatures-directory+json
   #           Signature-Input: sig_input   Signature: sig
   ```
2. **서비스에 등록합니다.** 서비스 매니페스트의 `agent_registration` 주소에서 운영사 정보와 디렉터리 주소를 등록합니다. 서비스는 이 주소를 `allowed_directories`에 넣습니다.
3. **매니페스트를 읽고 토큰을 받습니다.**

      - `/.well-known/aci.json`에서 도구, 권한 범위, 요금을 확인합니다.
      - 인가 서버에서 OAuth 2.1 + PKCE로 사용자 동의를 받습니다.
      - 변경 작업에 쓸 토큰은 DPoP로 에이전트 키에 묶어서 받고, 금액 한도(`authorization_details`)도 함께 받습니다.
4. **요청마다 서명합니다.** MCP 요청(`POST /mcp`)에 다음 헤더를 붙입니다.

   ```yaml
   Signature-Agent: "https://agent.example/.well-known/http-message-signatures-directory"
   Content-Digest:  sha-256=:...:
   Authorization:   DPoP eyJ...            DPoP: eyJ...   (변경 작업)
   Idempotency-Key: "booking-7f3a"         (변경 작업, 재시도 때 같은 값)
   Signature-Input: sig1=("@method" "@authority" "@path" "content-digest" "authorization" "dpop"
                    "signature-agent");created=...;expires=...;nonce="...";keyid="<JWK 지문>";tag="web-bot-auth"
   Signature:       sig1=:...:
   ```
5. **영수증을 보관합니다.** 변경 작업 응답에 담긴 영수증(JWS)을 `/.well-known/aci-receipt-keys.json`의 공개키로 검증합니다. 그다음 사용자에게 보여 주거나 분쟁에 대비해 보관합니다.

**오류 대응표:** 에이전트는 아래 규칙에 따라 재시도 여부를 정합니다.

| 응답 | 뜻 | 에이전트가 할 일 |
|---|---|---|
| 401 `aci_signature_invalid` / `aci_signature_replay` | 서명·디렉터리 문제 / nonce 재사용 | 서명 구성, 시계, 디렉터리 서명을 점검하고 새 nonce로 다시 서명 |
| 401 `aci_token_invalid` | 토큰 만료, 대상 불일치, DPoP 오류 | 토큰을 갱신하고 DPoP 증명을 다시 생성 |
| 401 `aci_step_up_required` | 재승인 시간 초과 | 사용자에게 알리고 나중에 다시 시도 |
| 403 `aci_insufficient_scope` | 권한 범위 부족 | 필요한 범위로 사용자 동의를 다시 받기 |
| 403 `aci_limit_exceeded` / `aci_step_up_denied` | 금액 한도 초과 / 사용자가 거부 | **재시도하지 않습니다.** 사용자에게 결과를 전달합니다(거부 영수증 포함). |
| 409 / 422 `aci_idempotency_error` | 같은 키 처리 중 / 같은 키에 다른 내용 | 409면 잠시 뒤 같은 키로 재시도. 422면 내용이 바뀐 새 요청이므로 새 키 사용 |
| 429 `aci_rate_limited` | 요청량 한도 또는 재승인 요청 한도 초과 | `Retry-After`만큼 기다린 뒤 재시도 |
| 502 / 504 `aci_upstream_outcome_unknown` | 서비스가 실행했는지 알 수 없음 | **같은 키로만** 재시도합니다(같은 결과가 돌아옴). 새 키로 다시 보내면 이중 실행 위험이 있습니다. |
| 503 `aci_unavailable` | 게이트웨이 상태 저장소 장애 | 잠시 뒤 같은 키로 재시도 |

### C. 인가 서버 연결

- **접근 토큰:** RFC 9068 JWT(`typ: at+jwt`)를 씁니다.

      - `aud`에는 게이트웨이의 MCP 주소를 넣고, `scope`, `sub`, `exp`, `jti`도 넣습니다.
      - 변경 작업용 토큰에는 `cnf.jkt`(에이전트 DPoP 키 지문)를 추가합니다.
- **금액 한도:** `authorization_details`에 `{"type": "aci_purchase", "max_amount": {"currency": "KRW", "value": 50000}, "max_uses": 1, "valid_until": ...}` 형식으로 넣습니다. 사용량은 위임(grant) 단위로 세므로, 토큰을 다시 발급받아도 한도가 초기화되지 않습니다.
- **재승인(CIBA):** 게이트웨이가 백채널 인증 엔드포인트에 `login_hint`(사용자)와 `binding_message`(서비스가 만든 문구)를 보내고 결과를 폴링합니다. 알림 폭주를 막기 위해 다음 제한을 둡니다.

      - 사용자당 진행 중인 요청은 1건까지
      - 분당 5건까지
      - 연속 3번 거부되면 10분간 요청을 보내지 않음
- **검증 키:** 토큰 서명 공개키 위치를 게이트웨이 설정 `authorization.jwks_uri`(또는 파일)에 적습니다.

### D. 운영·관제 연결

- **지표:** Prometheus가 수집할 주소는 둘 중 하나입니다. 주요 지표는 다음과 같습니다.

      - 콘솔 플러그인을 쓰면 그 포트의 `/metrics`
      - 플러그인 없이 쓰면 `observability.metrics_bind`로 연 전용 포트

      - 요청 수·지연: `agentgw_requests_total`, `agentgw_request_duration_seconds`
      - 거부 사유: `agentgw_denials_total`
      - 결과 불명: `agentgw_upstream_requests_total{outcome="unknown"}`
      - 경보: `agentgw_alarms_total`
- **경보로 걸어 둘 것:**

      - 결과 불명 증가: 서비스 장애일 수 있고, 실제 처리 여부를 대사해야 합니다.
      - 영수증 발급 실패
      - 상태 저장소 오류
      - 디렉터리 서명 실패 급증
- **감사:**

      - 콘솔의 영수증 화면에서 영수증 체인을 검증할 수 있습니다.
      - 변경 이력 화면에서 누가 언제 무엇을 바꿨는지 보고, 이전 버전으로 되돌릴 수 있습니다.
      - 사용자 식별자는 화면과 이벤트에 해시로만 나타납니다.

## 20. 로드맵과 거버넌스

아래 일정은 제안입니다.

- **2027 1분기**: 규격 v0.2 공개, 게이트웨이 프로토타입(L1·L2 + 서명 영수증), 에이전트용 SDK 초판
- **2027 2분기**: 예약 업종 시범 운영: 에이전트 운영사 2~3곳, 서비스 제공자 3~5곳. 결제 위험이 낮고 차단 갈등이 큰 영역부터 시작
- **2027 3분기**: 규격 v0.5, L3(거래·결제) 시범, 국내 PG 어댑터
- **2027 4분기**: 규격 v1.0, 쇼핑 업종 확대, TTA 단체표준 제안, MCP 확장으로 Agentic AI Foundation에 제안

### 거버넌스

- 초기에는 공개 저장소에서 규격과 레퍼런스 구현을 함께 관리합니다.
- 에이전트 운영사와 서비스 제공자가 같은 비율로 참여하는 작업반을 둡니다. 한쪽만 있으면 채택이 멈춥니다.
- 안정화되면 국내 표준(TTA)과 국제 표준(MCP 생태계)으로 각각 이관합니다.

## 21. 미해결 과제

| 과제 | 내용 | 대응 방향 |
|---|---|---|
| 결제 표준 경쟁 | AP2·ACP·카드사 규약 중 무엇이 남을지 불확실 | 어댑터 구조로 특정 규약에 묶이지 않음, 승인 기록만 표준화 |
| 참여 유인 | 초기에 서비스 제공자가 열 이유가 약함 | L1만으로 사기·부하 감소 효과를 보여주고, 성과 수수료 모델 제시 |
| 고객 접점 | 서비스가 에이전트의 하청이 될 거란 우려 | 회원 계정 유지, 데이터 범위는 서비스가 결정, 브랜드 노출 필드 |
| 키 탈취 | 에이전트 키나 토큰이 털리면 대규모 오남용 | 짧은 토큰 수명, DPoP 바인딩, 키 폐기 목록, 이상 거래 시 자동 재승인 |
| 법적 불확실성 | 에이전트 주문의 법적 효력과 책임 배분 | 감독기관과 시범 운영 중 해석 정리, 필요 시 규제 샌드박스 활용 |
| 에이전트 신뢰 체계 | 서비스마다 운영사를 따로 심사하면 비용이 크고 진입 장벽이 됨 | 작업반의 공동 등록부·폐기 목록 검토(v0.5) |
| 초안 표준의 변화 | Web Bot Auth, Client ID Metadata Document, 멱등성 키, RateLimit 헤더가 아직 초안이라 바뀔 수 있음 | ACI 버전마다 채택한 초안 버전을 고정, 적합성 테스트에 반영 |
| 다중 인스턴스 상태 | 게이트웨이를 여러 대 띄우면 한도·nonce·멱등성 상태가 갈라짐 | 공유 저장소 인터페이스 표준화, 레퍼런스 구현에 Redis 어댑터 |

## 22. 참고 표준

| 표준 | ACI에서의 쓰임 | 성숙도 |
|---|---|---|
| MCP | 연결 층 (도구 호출, 인증 규격, elicitation) | 사실상 표준 |
| OAuth 2.1 | 사용자 인가 | 널리 사용 |
| RFC 9728 / 8414 / 8707 | 리소스·인가 서버 메타데이터, 토큰 대상 지정 | RFC |
| Client ID Metadata Document | 사전 등록 없는 OAuth 클라이언트 (MCP 인증 규격에서 채택) | 초안 |
| RFC 9421 HTTP Message Signatures | 에이전트 요청 서명 | RFC |
| Web Bot Auth | 에이전트 키 디렉터리, 서명 관례 | IETF 초안 |
| RFC 9396 RAR | 금액·횟수·기간 한도 | RFC |
| RFC 8693 Token Exchange | 위임 체인과 권한 축소 | RFC |
| RFC 9449 DPoP | 토큰을 에이전트 키에 묶기 | RFC |
| OpenID CIBA | 고위험 작업 재승인 | 최종 규격 |
| AP2 (Google) | 구매 의도·장바구니 승인 증명 | 경쟁 중 |
| ACP (OpenAI·Stripe) | 에이전트 결제 흐름, 결제 토큰 | 경쟁 중 |
| Visa Intelligent Commerce, Mastercard Agent Pay | 카드사 에이전트 토큰 | 경쟁 중 |
| x402 (Coinbase) | 호출당 소액결제 (선택) | 초기 |
| A2A | 에이전트 간 통신 (선택) | 확산 중 |
| RFC 9530 Digest Fields | 요청 본문 다이제스트(Content-Digest) | RFC |
| RFC 9068 JWT Access Token | 게이트웨이가 검증하는 접근 토큰 형식 | RFC |
| RFC 9470 Step-Up Authentication | 재승인 필요 신호 | RFC |
| RFC 7009 Token Revocation | 권한 회수 | RFC |
| RFC 7638 / 6901 / 8785 | JWK 지문(keyid), JSON Pointer(금액 경로), JSON 정규화(인자 해시) | RFC |
| Idempotency-Key 헤더 | 변경 작업 중복 실행 방지 | IETF 초안 |
| RateLimit 헤더 | 요청량 한도 안내 | IETF 초안 |
| OpenID Shared Signals (CAEP) | 권한 회수 즉시 전파 (선택) | 확산 중 |

## 23. 변경 이력

| 버전 | 날짜 | 변경 |
|---|---|---|
| 0.4 | 2026-12-15 | 레퍼런스 구현의 이름을 **AgentGW**(Agent Gateway)로 정했습니다. ACI는 인터페이스 규격으로 남고, AgentGW는 이를 구현한 실동작 게이트웨이 소스입니다. 구현 식별자를 바꿨습니다(패키지 `agentgw`, `agentgw_admin`, `agentgw_core`, 지표 `agentgw_*`). 프로토콜 식별자(`aci:*` 스코프, `/.well-known/aci.json`, `aci_*` 오류 코드, `ACI-Version`)는 그대로입니다. MIT 라이선스로 배포합니다. |
| 0.3 | 2026-12-14 | • 신설: 소프트웨어 스택과 처리 흐름(구성도·요청 처리 단계 도식), 설치 가이드, 연동 가이드(서비스·에이전트 운영사·인가 서버·관제)<br>• 인증: 키 디렉터리 응답 서명(디렉터리에 실린 키마다 서명, 만료 시각 필수, 캐시는 서명 만료까지)<br>• 신뢰성: 결과 불명 실패(타임아웃·연결 끊김·5xx)는 한도를 유지하고 같은 멱등 키로 재실행하지 않음, 서비스에도 멱등 키 전달<br>• 권한: 금액 한도 사용량을 토큰이 아닌 위임(grant) 단위로 계산, 재승인 알림 폭주 방지<br>• 레퍼런스 구현: 관측(지표·이벤트), 설정 관리자(검증·적용·이력·감사·되돌리기), 선택 설치형 관리 콘솔 플러그인 |
| 0.2 | 2026-12-08 | • 매니페스트: `tools`(도구-범위 매핑, 금액 경로), `identity.signature`, `agent_registration`, `receipts`(검증 키, 보존 기간) 추가, `ACI-Version` 헤더<br>• 인증: 본문 다이제스트·사용자 토큰 헤더 서명 필수, 대상 서비스 고정, 유효 시간·nonce 재전송 방지, keyid는 JWK 지문, 에이전트 등록·키 디렉터리 조회 규칙(SSRF 방지)·키 교체, pairwise 사용자 식별자<br>• 권한: 동의 방식 값 정의, 게이트웨이의 한도 집행, 재승인 문구는 서비스가 생성, RFC 9470 단계 상향, 권한 회수<br>• 과금: 사용량 기록 필드와 과금 대상, 월 명세 대조<br>• 감사: 영수증 `iss`·`kid`·`prev`(해시 체인)·멱등성 키, 검증 키 공개, 거부 기록, 보존 기간<br>• 신설: 신뢰성(멱등성 키, 표준 오류 코드, 장애 시 동작), 보안 위협 모델, 변경 이력<br>• 준수 레벨, 국내 법·제도(기록 보존, 국외 이전), 레퍼런스 구현(게이트웨이 구조: FastAPI + Rust), 미해결 과제, 참고 표준 보강 |
| 0.1 | 2026-12-08 | 최초 초안 |

---

*AgentGW / Agent Connect Interface 기술 제안서 v0.4 초안 · 2026-12-15 · MIT 라이선스 · 외부 표준 현황은 2026년 중반 기준이며 확정 전 재확인이 필요합니다.*
