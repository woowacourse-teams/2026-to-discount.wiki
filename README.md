# to-discount

## 프로젝트 목적

같은 브랜드가 플랫폼마다 다른 할인을 걸어두는데, 사용자는 4개의 플랫폼을 오가며
어떤 플랫폼의 쿠폰이 가장 할인이 큰지 직접 비교해야 합니다.

주요 4개 배달 플랫폼인 배민, 쿠팡이츠, 요기요 및 땡겨요의 **브랜드 단위 할인**을 한 화면에서 비교하여 이 문제를 해결합니다.



```
배달앱 화면  →  tracker  →  export.json  →  api  →  /api/brands  →  web
             판독·원장        파일 드롭            가공·판정            화면
```

| 디렉터리 | 역할 | 기술 |
|---|---|---|
| [`tracker/`](tracker/) | 앱 화면을 판독해 원장에 쌓고 `export.json` 생성 | Python |
| [`api/`](api/) | 별칭 정규화, 확정/보류 판정, 만료 제외, 정렬 | Spring Boot |
| [`web/`](web/) | 플랫폼 별 브랜드 쿠폰 비교 화면 | React + Vite |


## 문서

| 문서 | 내용 |
|---|---|
| [온보딩](https://github.com/woowacourse-teams/2026-to-discount/blob/main/ONBOARDING.md) | 개발 환경 구성과 실행 방법 |
| [오케스트레이션 계약](https://github.com/woowacourse-teams/2026-to-discount/blob/main/docs/ORCHESTRATION.md) | 각 레이어가 연결될 때 지켜야 하는 데이터 흐름, 배포 순서 및 변경 규칙 |
| [기술 선택과 근거](https://github.com/woowacourse-teams/2026-to-discount/blob/main/docs/TECH-CHOICES.md) | 기술 스택 선택과 이유, 한계와 다른 대안들을 기록 |
| [컨벤션](https://github.com/woowacourse-teams/2026-to-discount/blob/main/docs/CONVENTIONS.md) | 커밋, 주석, 문서, 데이터 규칙 |
| [의사결정기록](https://github.com/woowacourse-teams/2026-to-discount/tree/main/docs/decisions) | 되돌리기 어려운 설계 판단의 배경, 근거와 재검토 조건 |

## 저장소 안내

| 문서 | 내용 |
|:---:|:---:|
| 데이터 구조 | `tracker/data/export.json`과 `tracker/schema.py` |
| 레이어 간 데이터 흐름, 배포 규칙 | `docs/ORCHESTRATION.md` |
| 레이어 별 세부 계약과 의사결정기록 | 각 모노레포의 `docs/` |

### 배포

운영 배포는 이 저장소의 루트 `.github/workflows/`에서 자동으로 실행됩니다.

- `api/**` 변경 → API 빌드, 재시작, 헬스체크
- `tracker/data/export.json` 변경 → 서버 데이터 교체, `/api/reload` 재호출

두 워크플로는 self-hosted 러너 `turbom-v0-2026-to-discount`에서 실행됩니다.

## 저장소 변경 이력

- 세 저장소를 `git filter-repo`로 합쳤습니다.

## 서비스 운영 및 수집 원칙

배달의민족, 쿠팡이츠, 요기요 및 땡겨요와 **제휴 관계가 없으며** 각 사의 공식
서비스가 아닙니다. 

로그인 없이 누구나 보는 화면만 수집하고, 자동 접근을 거부하는 곳은 우회하지 않습니다.