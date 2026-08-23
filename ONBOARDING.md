## 환경

| | 버전 |
|---|---|
| Python | 3.10 이상 |
| Java | 17 |
| Node / npm | 24 / 11 |

Gradle, Spring Boot, React 및 Vite는 저장소에 고정돼 있으므로 따로 설치하지 않아도 됩니다.

## 구조

```mermaid
  flowchart LR
      tracker["tracker<br/>판독 및 원장에 기록"]
      export["export.json<br/>배포용 데이터"]
      api["api<br/>데이터 가공, 판정"]
      endpoint["/api/brands<br/>브랜드 비교 API"]
      web["web<br/>비교 화면"]

      tracker --> export --> api --> endpoint --> web
```

| 레이어 | 역할 |
|---|---|
| [`tracker/`](tracker/) | 공개 앱 화면에서 확인된 할인 정보를 기록하고 화면용 데이터로 내보냅니다 |
| [`api/`](api/) | 앱별 할인 데이터를 같은 브랜드 기준으로 묶어 대표 할인 정보를 결정합니다 |
| [`web/`](web/) | 브랜드별, 앱별 할인 정보를 사용자 화면으로 보여줍니다 |

세 디렉터리는 개별적으로 빌드됩니다.

## 실행

저장소에는 이미 판독된 할인 데이터가 존재합니다. 앱을 조작해 새 데이터를 수집하는 자동화는 이 저장소에 포함하지 않습니다.

### 1. api 실행

```bash
cd api
DISCOUNT_EXPORT_PATH=file:../tracker/data/export.json ./gradlew bootRun
```

브랜드 API는 `http://localhost:8080/api/brands` 에서 확인합니다.

`DISCOUNT_EXPORT_PATH`는 저장소의 `tracker/data/export.json`을 API 입력으로 사용하도록 지정합니다. 이 값을 생략하면 스키마 예시 데이터 6건만 조회됩니다.

### 2. web 실행

```bash
cd web
npm install
npm run dev
```

화면은 `http://localhost:5173`에서 확인합니다.

기본 설정의 web은 로컬 api가 아니라 운영 서버를 호출하므로 로컬 api를 화면에서 보려면
`src/api.js`의 `API_BASE`를 `http://localhost:8080`으로 바꿔야합니다. 

위 변경은 로컬 변경용이므로 절대 커밋하면 안됩니다.

### 3. tracker 검증

```bash
cd tracker
pip install pyyaml pytest
python -m pytest -q
```

tracker는 저장된 판독 데이터와 계약을 검증합니다. 

새 관측을 원장에 추가하거나 `export.json`을 다시 생성하는 작업은 일반 실행 절차가 아니므로, 수행 전 오케스트레이션 계약 (`docs/ORCHESTRATION.md`)을 따릅니다.

## 테스트 스크립트

```bash
cd tracker && python -m pytest -q
cd api     && ./gradlew test
cd web     && npm run build
```