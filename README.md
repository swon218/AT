<h1 align="center">
  <img src="docs/readme/atlas.svg" alt="ATLAS Trading System" width="100%">
</h1>

<p align="center">
  <strong>국내 주식 종목 탐색부터 AI 분석, 전략 검증, 여러 증권사의 자산 관리까지</strong><br>
  ATLAS는 관심 종목을 조사하고 직접 세운 매매 조건을 과거 데이터로 검증할 수 있는 웹 트레이딩 플랫폼입니다.
</p>

<p align="center">
  <a href="#사용-예시">사용 예시</a> ·
  <a href="#주요-기능">주요 기능</a> ·
  <a href="#시스템-구조">시스템 구조</a> ·
  <a href="#로컬-실행">로컬 실행</a> ·
  <a href="#개발-문서">개발 문서</a>
</p>

![ATLAS 실험실에서 예시전자의 일봉과 거래량을 보며 진입 조건과 익절·손절 기준을 설정하는 화면](docs/readme/strategy-lab.png)

<p align="center"><sub>실험실 · 예시 종목과 샘플 일봉을 사용한 화면</sub></p>

## 사용 예시

> **RSI가 30 이하이고 종가가 20일 이동평균선 아래인 종목을 찾아보자. 과거에 같은 조건으로 매수했다면 결과는 어땠을까?**

1. **조건 검색**에서 코스피와 코스닥을 선택하고 `RSI(14) ≤ 30`과 `종가 < SMA(20)`을 **모두 충족(AND)** 으로 연결합니다. 결과에서 종목별 지표 값과 기준일을 확인합니다.
2. **AI로 이어가기**를 누르면 검색 조건이 채팅 초안에 담깁니다. “검색된 종목 중 한 곳을 골라 최근 뉴스와 공시를 구분해서 정리해 줘”처럼 질문을 덧붙여 전송합니다.
3. **실험실**에서 관심 종목을 선택하고 같은 진입 조건에 익절·손절 기준을 추가합니다. 기간을 바꾸면서 평가자산 곡선, 완료 거래 승률, 개별 거래의 청산 사유를 비교합니다.

<details>
<summary><strong>PC와 모바일에서 조건 검색 화면 보기</strong></summary>

![밝은 테마의 PC 및 모바일 조건 검색 화면에서 시장과 지표를 선택하는 모습](docs/readme/screener.png)

</details>

## 주요 기능

| 화면 | 할 수 있는 일 |
| --- | --- |
| **대시보드** | 시장 지수와 환율, 종목 순위, 주요 뉴스, 보유 종목과 최근 주문을 한눈에 확인합니다. |
| **조건 검색** | 실험실과 같은 일봉 데이터로 RSI, 볼린저 밴드, 이동평균, 거래량 조건을 조합합니다. |
| **뉴스·공시와 기업 분석** | 종목 관련 뉴스와 DART 공시를 살펴보고 실적·재무, 사업 내용, 주주·배당 정보를 확인합니다. |
| **AI 에이전트** | 질문에 따라 뉴스, 일봉 지표, 시세, 기업 공시·재무, 알림 설계를 담당하는 에이전트가 조사합니다. 답변에서 근거와 자료의 기준 시점을 확인할 수 있습니다. |
| **실험실** | 매매 조건을 전략으로 저장하고 과거 일봉으로 백테스트합니다. 거래 내역과 검증 결과를 JSON으로 내보낼 수 있습니다. |
| **종목 알림** | 관심 종목의 알림 조건을 설정하고 카카오 메시지 수신 상태를 확인합니다. |
| **자산 현황과 주식 주문** | 연결한 증권사별 보유 수량, 평균 단가, 평가금액과 수익률을 비교하고 차트 옆에서 주문과 미체결 내역을 관리합니다. |

**연동 증권사** · 키움증권 · 토스증권 · NH투자증권 · KB증권<br>
시세와 계좌 조회, 주문 가능 여부는 증권사별 API 설정과 계좌 권한에 따라 달라집니다.

> [!IMPORTANT]
> **주식 주문** 화면에서는 계좌 연결과 주문 권한 설정에 따라 실제 주문이 전송될 수 있습니다.
>
> **자동매매 에이전트** 화면은 브라우저에서 가상 자금으로 매매를 시뮬레이션합니다. 화면을 벗어나면 실행이 멈춥니다.
>
> **실험실**은 일봉 종가로 조건을 판단하고 다음 거래일 시가에 매수한다고 가정합니다. 수수료·매도세·슬리피지는 계산에서 제외합니다.

## 시스템 구조

```mermaid
flowchart TD
    UI["웹 화면 · React + Vite"] --> API["API 서버 · Node.js + Fastify"]
    UI -->|로그인| DB["Supabase · Auth + PostgreSQL"]
    API -->|계정과 설정| DB
    API -->|시세와 주문| Brokers["증권사 API"]
    API -->|뉴스와 공시| Sources["Naver · OpenDART"]
    API -->|질문과 조건 검색| AI["FastAPI · LangGraph"]
    AI -->|질문 분석| LLM["OpenAI"]
    AI -->|조건 검색| Daily[("SQLite · 일봉")]
    API -->|실험실 차트| Daily
    Collector["Python · FinanceDataReader"] -->|일봉 수집| Daily
```

| 코드 | 역할 |
| --- | --- |
| [src/](src/) | React 화면, Lightweight Charts 차트, [백테스트 계산](src/utils/backtest.js) |
| [server/](server/) | 증권사 연동, 사용자 인증 확인, 시세·주문·알림·AI 요청 처리 |
| [ai_agent/](ai_agent/) | [조사 흐름](ai_agent/graph.py), [담당별 도구와 권한](ai_agent/roles.py), 조건 검색 엔진 |
| [lab/](lab/) | 과거 일봉 수집, 품질 검사, SQLite 저장과 조회 |
| [shared/](shared/) | 조건 검색 스키마, 지표 정의, 알림 규칙 등 공통 코드 |

## 로컬 실행

**Node.js 24와 npm**을 기준으로 안내합니다. 기본 설정으로 웹 화면과 API 서버를 실행할 수 있습니다. 로그인, 시세 조회, 조건 검색, AI 답변 등은 아래의 기능별 설정이 필요합니다.

### 1. 프로젝트 준비

```sh
git clone https://github.com/swon218/AT.git
cd AT
npm ci
```

처음 실행할 때만 [환경변수 예시](.env.example)를 같은 폴더에 `.env`라는 이름으로 복사합니다. 기존 `.env`가 있다면 그대로 사용하세요.

```powershell
# Windows PowerShell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

```sh
# macOS / Linux
cp -n .env.example .env
```

### 2. API와 웹 실행

프로젝트 루트에서 터미널 두 개를 열어 각각 실행합니다.

| 터미널 | 명령 | 확인 주소 |
| --- | --- | --- |
| 1 · API 서버 | `npm run dev:api` | [http://127.0.0.1:3000/api/health](http://127.0.0.1:3000/api/health) |
| 2 · 웹 화면 | `npm run dev:web` | [http://127.0.0.1:5173](http://127.0.0.1:5173) |

로컬에서는 `VITE_API_BASE_URL`을 비워 두면 Vite가 `/api` 요청을 API 서버로 전달합니다. [웹을 통한 API 상태 확인](http://127.0.0.1:5173/api/health)에서 `"ok": true`가 보이면 두 서버가 연결된 것입니다. 응답의 `*Configured` 항목은 각 서비스에 필요한 설정값이 있는지 표시합니다.

<details>
<summary><strong>기능별 추가 설정</strong></summary>

| 기능 | 필요한 설정 |
| --- | --- |
| 로그인과 개인 설정 | 브라우저용 `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`와 서버용 Supabase 설정을 준비합니다. 개인 증권사 키를 저장하려면 `ATLAS_CREDENTIAL_ENCRYPTION_KEY`도 필요합니다. [서버 설정](server/config.js) |
| 증권사 연동 | [환경변수 예시](.env.example)의 증권사별 키와 계좌 설정을 확인합니다. 로컬 확인 중에는 `*_ORDERS_ENABLED` 및 `ATLAS_TRADING_*_ENABLED`의 기본값 `false`를 유지하세요. |
| 뉴스와 기업 분석 | 네이버 검색 API의 `client_id`, `client_secret`과 [OpenDART 키](server/config.js) `OpenDart_api_key`를 서버에 설정합니다. |
| 실험실 | [수집기 의존성](lab/requirements.txt)을 설치하고 일봉 DB를 준비합니다. 예시 파일의 `LAB_PYTHON`, `LAB_DB_PATH`는 Linux 서버 경로이므로 로컬 Python과 SQLite 파일 경로에 맞춥니다. [수집·저장 안내](deploy/LAB_VPS_SETUP.md) |
| 조건 검색과 AI | API 서버의 `AI_INTERNAL_URL`을 [Python 서비스](ai_agent/app.py) 주소로 지정합니다. 두 서비스는 같은 일봉 DB와 `AI_INTERNAL_SECRET`을 사용합니다. AI 대화에는 OpenAI 키와 [대화 저장용 SQL](deploy/AI_AGENT_SUPABASE.sql) 설정도 필요합니다. [Python 의존성](ai_agent/requirements.lock) |

`VITE_`로 시작하는 값은 브라우저에 포함됩니다. 증권사 비밀 키, OpenAI 키, Supabase 서버용 비밀 키는 서버에만 설정하고 `.env`는 커밋하지 마세요.

</details>

<details>
<summary><strong>테스트와 빌드</strong></summary>

```sh
npm run test:assets       # 증권사별 자산 집계
npm run test:strategies   # 전략 저장과 검증
npm run test:agent        # AI 채팅 화면
npm run test:server       # 서버 테스트
npm run build             # 프런트엔드 빌드
```

전체 명령은 [package.json](package.json), Python 테스트 환경은 [Linux 검증 워크플로](.github/workflows/sqlite-linux.yml)에서 확인할 수 있습니다.

</details>

## 개발 문서

- **전략과 데이터** · [지표 계산 방식](deploy/INDICATOR_CALCULATIONS.md) · [백테스트 가정](src/utils/backtestPresentation.js) · [일봉 품질 관리](deploy/LAB_QUALITY_SETUP.md)
- **AI와 알림** · [에이전트 구성](shared/agentArchitecture.json) · [도구 목록](shared/agentToolCatalog.json) · [AI 품질 평가](docs/AI_EVALUATION.md)
- **주문과 시뮬레이션** · [미체결 주문](deploy/OPEN_ORDERS.md) · [브라우저 모의매매](deploy/BROWSER_TRADING.md)

<details>
<summary><strong>작업 및 배포 기준</strong></summary>

- 개발·커밋·푸시 기준은 `main`입니다. 기존 Windows 작업 디렉터리는 `D:\AT`입니다.
- 미완료 실험실 일봉 전환(`118aa19`, `ac85f2a`)은 역적용했고, 선별 배포 브랜치의 대시보드 변경(`9bccfca`)은 `main`에 통합했습니다. 과거 커밋 기록은 보존합니다.
- `codex/dashboard-orders-only`와 해당 worktree, 기존의 ‘main을 배포하지 말라’는 선별 배포 문서는 과거 기록입니다. 현재 기준은 [main 복구 및 배포 지침](deploy/MAIN_RESTORE_HERMES.md)입니다.
- 실험실은 전환 전 코드와 기존 21시·03시(KST) 수집 방식을 유지합니다. 운영 DB의 과거 품질 문제는 코드 복구와 별도로 확인해야 합니다.
- `main` 푸시 후 Vercel의 Production 자동 배포 결과를 확인합니다. VPS 코드 적용은 서버 변경 여부에 따라 별도로 진행합니다.

</details>
