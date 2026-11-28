# LDtk (Level Designer Toolkit)

- 추천일: 2026-11-29
- 상태: NOMINATED
- 공식 GitHub/README/라이선스: https://github.com/deepnight/ldtk (MIT)
- 확인 릴리스: v1.5.3, https://github.com/deepnight/ldtk/releases (최신 표시, 1월 15일; 연도는 페이지에서 확인되지 않음)
- 유지보수: 공식 저장소 7,375 commits 표시, 최근 업데이트는 https://fossatlas.com/en/project/deepnight-ldtk 에서 2026-11-16으로 보고됨(제3자 자료). 최신 커밋 날짜는 공식 페이지에서 미확인.
- JSON 문서: https://ldtk.io/docs/game-dev/json-overview/

## 적용 방향
2D 레벨 제작 도구로만 도입 추천. 기존 React/TypeScript 쿼터뷰 렌더러와 추리 엔진은 유지한다. 방의 이동 가능 격자(IntGrid), 문, 조사 대상, NPC 위치를 편집기에서 배치하고 JSON을 기존 방 데이터로 변환하는 작은 오프라인 어댑터를 만든다. 기존 흑백 스프라이트와 투영 방식은 유지한다. main 및 feat/v3-studio-rnd package.json에 직접 의존성 없음, 기본 브랜치 ldtk 검색 결과 없음, 연구 인덱스 및 후보 경로 중복 없음. 다른 브랜치와 로컬 편집 도구는 미확인.

## 검증 및 비용
난이도 중간, 2~3일 추정, API/라이선스 비용 없음. 데스크톱 편집기와 JSON 출력이므로 런타임 의존성 추가 불필요. macOS 실제 설치 및 arm64 실행은 미검증. 작은 방 하나에 문 2개, 조사 대상 3개, 장애물과 이동 격자를 배치하고 JSON 변환 후 기존 렌더러에서 깊이 정렬, 이동 가능 여부, 조사 대상 ID, 1비트 색상 규칙을 확인한다. 기존 방 제작 시간과 비교해 개선이 있을 때만 확대한다. LDtk 자체는 쿼터뷰 렌더러나 스토리 엔진이 아니며 투영 및 깊이 정렬은 기존 코드가 담당한다. 다음 신규 사건 공간 제작 단계에 적합. 설치/실행 미수행.
