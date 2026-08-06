# 온보딩

## 환경

| | 버전 |
|---|---|
| Python | 3.10 이상 |
| Java | 17 |
| Node / npm | 24 / 11 |

Gradle·Spring Boot·React·Vite는 저장소에 고정돼 있다. 따로 설치하지 않는다.

## 구조

```
tracker  →  export.json  →  api  →  /api/brands  →  web
판독·원장    파일 드롭      가공·판정              화면
```

| 파트 | 역할 |
|---|---|
| [`tracker/`](tracker/) | 판독 계약·데이터 모델·원장 |
| [`api/`](api/) | 별칭 정규화 · 확정/보류 · 만료 제외 · 정렬 |
| [`web/`](web/) | 브랜드 카드 교차 비교 화면 |

세 디렉터리는 따로 빌드된다.

## 실행

수집은 돌리지 않는다. 판독 데이터가 저장소에 들어 있다.

### 1. api

```bash
cd api
DISCOUNT_EXPORT_PATH=file:../tracker/data/export.json ./gradlew bootRun
```

http://localhost:8080/api/brands — 브랜드 83개.

`DISCOUNT_EXPORT_PATH`를 빼면 스키마 예시 6건만 뜬다.

### 2. web

```bash
cd web
npm install
npm run dev
```

http://localhost:5173

**web은 로컬 api가 아니라 운영 서버를 부른다.** 로컬 api를 화면에서 보려면
`src/api.js`의 `API_BASE`를 `http://localhost:8080`으로 바꾼다. 커밋하지
않는다.

### 3. tracker

```bash
cd tracker
pip install pyyaml pytest
python -m pytest -q
```

새 데이터를 만드는 코드는 이 저장소에 없다. 원장에 관측을 추가할 때는
`ingest.py`를 쓴다. **`export_data.py`는 돌리지 않는다** — 종료된 할인이
되살아난다.

## 테스트

```bash
cd tracker && python -m pytest -q   # 67 passed
cd api     && ./gradlew test        # 75 passed
cd web     && npm run build         # ✓ built
```

## 더 볼 것

| 문서 | 내용 |
|---|---|
| [`docs/ORCHESTRATION.md`](docs/ORCHESTRATION.md) | 층 간 계약, 실제 사고 사례 |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | 커밋·주석·문서·데이터 규칙 |
| [`docs/decisions/`](docs/decisions/) | 되돌리기 어려운 판단과 근거 |

<details><summary><h3>초안</h3></summary>

# 온보딩 — 개발 환경 구성 및 실행

처음 받은 사람이 **각 파트를 띄우고 눈으로 확인**하는 데까지만 다룬다.
왜 이 기술을 골랐는지, 무엇을 버렸는지는 위키에 따로 있다.

## 구성

세 파트가 한 방향으로 흐른다.

```
tracker  →  export.json  →  api  →  /api/brands  →  web
판독·원장    파일 드롭      가공·판정              화면
```

| 파트 | 역할 | 스택 |
|---|---|---|
| [`tracker/`](tracker/) | 앱 화면 판독 → 원장 → `export.json` | Python |
| [`api/`](api/) | 별칭 정규화 · 확정/보류 · 만료 제외 · 정렬 | Java + Spring Boot |
| [`web/`](web/) | 브랜드 카드 교차 비교 화면 | React + Vite |

세 디렉터리는 **독립적으로 빌드된다.** npm workspaces나 Gradle 멀티모듈
같은 연결 설정이 없다 — 한 저장소에 모여 있을 뿐이다.

## 요구 버전

**고정된 것과 관측된 것을 구분해서 적는다.** 고정 = 저장소 파일에 선언돼
있어 안 맞으면 빌드가 거부한다. 관측 = 선언이 없고, 현재 개발 환경에서
돌아가는 것을 확인한 값이다.

| 대상 | 버전 | 근거 |
|---|---|---|
| Java | **17** | 고정 — `api/build.gradle` toolchain |
| Spring Boot | **3.3.5** | 고정 — `api/build.gradle` |
| Gradle | **9.5.1** | 고정 — wrapper (`./gradlew`가 알아서 받는다) |
| React | **^18.3.1** | 고정 — `web/package.json` |
| Vite | **^5.4.11** | 고정 — `web/package.json` |
| Python | **3.10 이상** | **관측** — 선언 파일 없음. 아래 참고 |
| Node / npm | **24.15.0 / 11.12.1** | **관측** — `engines` 선언 없음 |

> **Python 3.10은 문법이 강제하는 하한이다.** `tracker/`엔
> `pyproject.toml`·`.python-version`·`requirements.txt`가 없다. 3.10이
> 필요한 실제 이유는 `check_deploy.py`의 `-> str | None`(PEP 604) 한 곳뿐이고,
> 나머지 코드는 3.9에서도 돈다. **3.9로 깔면 대부분 동작하다가 그 파일에서만
> 터진다** — 버전을 저장소에 못 박는 건 아직 안 된 일이다.
>
> Spring Framework는 직접 선언하지 않는다. Boot 3.3.5가 6.1.x를 끌어온다.

외부 의존성은 tracker가 `PyYAML`·`pytest` 둘, api는 Gradle이 받고, web은
npm이 받는다.

## 1. tracker — 원장과 판독 규칙

**마스터 데이터는 이미 저장소에 들어 있다.** `tracker/data/log.jsonl`
(원장 226건)과 `tracker/data/export.json`(내보낸 137건)이 커밋돼 있어,
받자마자 API를 띄울 수 있다.

> ### ⚠️ 판독 구현은 이 저장소에 없다
>
> 앱 화면을 실제로 여닫는 자동화(`capture/` — ADB 조작, 앱별 진입 경로,
> 실측 좌표)는 싣지 않았다([ADR-001](docs/decisions/ADR-001-monorepo-consolidation.md)).
> **새 원장을 만드는 건 이 저장소만으로는 불가능하다.** 실제로 수집을
> 돌릴 사람은 별도로 받아야 한다.
>
> 여기 있는 것은 그 자동화가 무엇을 지켜야 하는지 정한 계약
> (`parse/CONTRACT.md`), 데이터 모델(`schema.py`), 그 규칙이 만든 결과
> (`data/`), 그리고 검증(`tests/`)이다.

```bash
cd tracker
pip install pyyaml pytest
python -m pytest -q
```

확인: `67 passed`

> ### ⚠️ `export_data.py`를 그냥 돌리지 말 것
>
> 원장에 "이 프로모션은 끝났다"를 적을 자리가 없어서, 원장으로
> `export.json`을 재생성하면 **이미 종료된 프로모션 20건이 되살아난다.**
> 원장에 새 관측을 넣을 때는 `ingest.py`를 쓴다
> (`docs/ORCHESTRATION.md` §4).

## 2. api — 서버 띄우기

```bash
cd api
./gradlew test          # 75 passed
./gradlew bootRun
```

기본 포트 **8080**. 확인:

```bash
curl -s http://localhost:8080/api/brands | head -c 200
```

> ### 브랜드가 6개뿐이고 `[샘플]`이라고 뜬다면 정상이다
>
> 기본 데이터 경로가 `classpath:data/export.json`인데, 이건 **스키마 예시
> 픽스처**다(브랜드 6건). 실데이터를 보려면 경로를 넘겨야 한다.
>
> ```bash
> DISCOUNT_EXPORT_PATH=file:../tracker/data/export.json ./gradlew bootRun
> ```
>
> 그러면 브랜드 83개가 나온다(2026-08-06 기준. **만료 판정이 요청 시점이라
> 날짜가 지나면 줄어든다** — `docs/ORCHESTRATION.md` §7).
> 배경은 [api ADR-009](api/docs/decisions/ADR-009-synthetic-fixture-over-production-snapshot.md).

## 3. web — 화면 띄우기

```bash
cd web
npm install
npm run dev
```

http://localhost:5173

> ### ⚠️ 로컬 web은 로컬 api를 부르지 않는다
>
> `src/api.js`의 백엔드 주소가 **운영 서버로 하드코딩**돼 있다
> (`https://bebeggars.duckdns.org`). vite 프록시도 환경변수도 없다.
> 의도된 설계다 — 상대경로+프록시와 `VITE_API_BASE_URL` 둘 다 빌드
> 모드에 따라 조용히 실패해서 걷어냈다
> ([web ADR-001](web/docs/decisions/ADR-001-fixed-backend-origin.md)).
>
> **로컬 API 변경을 화면에서 확인하려면** `src/api.js`의 `API_BASE`를
> 일시적으로 `http://localhost:8080`으로 바꿔야 한다. 커밋하지 말 것.

빌드 확인:

```bash
npm run build     # ✓ built
```

## 실행 순서 요약

| # | 하는 일 | 전제 |
|---|---|---|
| 0 | 저장소 클론 | — |
| 1 | ~~원장 생성~~ → **저장소에 포함된 마스터 데이터 사용** | 판독 구현이 없어 신규 수집 불가 |
| 2 | api 실행 (`DISCOUNT_EXPORT_PATH`로 tracker 데이터 지정) | Java 17 |
| 3 | web 실행 | Node 24. 단 **운영 API를 부른다** |

## 환경 재현 확인 결과

아래는 2026-08-06에 실제로 실행해 확인한 값이다.

| 확인 | 명령 | 결과 |
|---|---|---|
| tracker 테스트 | `python -m pytest -q` | **67 passed** |
| api 테스트 | `./gradlew test` | **75 passed**, 실패 0 |
| web 빌드 | `npm run build` | **성공** (JS 163KB / gzip 54KB) |
| api 응답(픽스처) | 기본 실행 | 브랜드 6건, `[샘플]` 표시 |
| api 응답(실데이터) | `DISCOUNT_EXPORT_PATH` 지정 | 브랜드 **83**, 오퍼 **126** |

확인 당시 런타임: Python 3.14.5 · Java 17.0.12 · Node 24.15.0 · npm 11.12.1

## 더 볼 것

| 문서 | 내용 |
|---|---|
| [`docs/ORCHESTRATION.md`](docs/ORCHESTRATION.md) | 층을 가로지를 때 지켜야 하는 것, 실제로 사고 났던 지점 |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | 커밋·주석·문서·데이터 규칙 |
| [`docs/decisions/`](docs/decisions/) | 되돌리기 어려운 판단과 근거 |

## 아직 안 된 것 (알고 있는 것)

- **버전이 저장소에 안 박혀 있다** — `tracker/pyproject.toml`,
  `web/package.json`의 `engines`가 없다. 위 표의 "관측" 항목이 그것이다.
- **배포 워크플로가 수동 트리거뿐이다** — self-hosted 러너가 이 저장소에
  등록돼 있지 않다. 운영 배포는 아직 원래 세 저장소에서 돈다.

</details>
