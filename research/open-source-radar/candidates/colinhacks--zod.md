# Zod

- 추천일: 2026-12-02
- 상태: NOMINATED
- 공식 GitHub/README: https://github.com/colinhacks/zod
- 라이선스: MIT — https://github.com/colinhacks/zod/blob/main/LICENSE
- 확인 버전: v4.6.7 (2026-10-12, 최신 안정 릴리스로 표시) — https://github.com/colinhacks/zod/releases/tag/v4.6.7
- 유지보수 근거: 4.6.x 연속 수정 릴리스와 4.6.6의 검증/배포 절차 개선 — https://github.com/colinhacks/zod/releases/tag/v4.6.6 ; 현재 공식 저장소 3,286 commits 표시. 최신 개별 개발 커밋 날짜는 공식 커밋/활동 페이지에서 확인하지 못했다.
- 환경/문서: https://zod.dev/ (Node 및 현대 브라우저, TypeScript 5.5 이상 테스트, strict 필요), https://zod.dev/api?id=discriminated-unions

## 적용 방향
AI 또는 별도 편집 도구에서 만든 신규 문제/사건 JSON을 가져오는 콘텐츠 제작 단계의 런타임 스키마 검증기로 도입 추천. 공개 V3의 TypeScript 타입은 다양한 규칙과 장면을 표현하며 기존 puzzleValidator는 전수 탐색으로 정답 유일성을 검사한다. 외부 입력을 받기 시작할 때 컴파일 타임 타입만으로는 누락 필드, 잘못된 kind, 범위 밖 수치 등을 차단할 수 없으므로 Zod의 strictObject, discriminatedUnion, safeParse 및 오류 경로를 이용해 구조 검사 후 기존 정답/참조 무결성 검사를 실행한다. 기존 문제 데이터나 추론 엔진을 교체하지 않는다. fast-check의 속성 기반 테스트와 LDtk의 공간 편집 기능과는 별개다. 초기에는 개발/콘텐츠 제작 CLI에만 적용하고 게임 런타임 번들에는 추가하지 않는다.

## 적합성 및 검증
공개 main 및 feat/v3-studio-rnd package.json에 직접 의존성 없음, 기본 브랜치 zod 검색 결과 없음, 연구 인덱스/후보 경로 중복 없음. 개발 브랜치 tsconfig strict=true, TypeScript ^7.0.2는 공식 최소 테스트 버전 이상이나 구체 버전과의 설치/컴파일은 미검증. 로컬 및 간접 의존성 전체 미확인.
난이도 낮음~중간, 문제 유형 1개 및 사건 장면 1개를 대상으로 1~2일 추정(전체 스키마 전환 제외), 라이선스/API 비용 없음. 유효 샘플과 누락 필드, 미지원 종류, 잘못된 숫자/참조 ID, 복수 정답 fixture를 입력하여 구조 오류와 논리 오류를 구분해 거부하는지 확인한다. 오류에 파일/필드 경로를 표시하고 기존 테스트와 결과 일치 확인. 자연어 단서의 의미와 유일성은 기존 검증기 및 사람 검수 필요. 콘텐츠 JSON import/제작 자동화 착수 시 검토.
공급망 주의: 공식 v4.6.6 릴리스에 따르면 2026-09-21 악성 Git 커밋은 같은 날 되돌렸고 npm에는 게시되지 않았다고 보고됐다. 도입 전 공식 npm 배포본의 provenance/무결성, 최신 보안 공지, 잠금 파일을 확인하고 Git HEAD를 직접 설치하지 않는다. 이번 조사에서 패키지 설치, 실행, provenance 자체 검증은 수행하지 않았다.
