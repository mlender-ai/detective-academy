# Pixelorama

- 추천일: 2026-12-05
- 상태: NOMINATED
- 공식 GitHub/README: https://github.com/Orama-Interactive/Pixelorama
- 라이선스: MIT — https://github.com/Orama-Interactive/Pixelorama/blob/master/LICENSE
- 확인 안정 버전: v1.2.4 (2026-11-03, f3cb9ab). 공식 릴리스 목록 https://github.com/Orama-Interactive/Pixelorama/releases?after=v0.8.3 에 최신으로 표시. 개별 릴리스 페이지 직접 조회 실패, 공식 Actions에서 동일 버전의 안정 빌드 성공 및 2026-11-04 v1.2.5-dev 버전 변경 후 검사 성공 확인: https://github.com/Orama-Interactive/Pixelorama/actions/ . 개별 최신 커밋 날짜 미확인.
- 공식 문서: https://pixelorama.org/user_manual/save_and_export/ ; https://pixelorama.org/user_manual/cli/ ; https://github.com/Orama-Interactive/Pixelorama-Docs/blob/master/docs/user_manual/installation.md
- 환경/코드: https://github.com/Orama-Interactive/Pixelorama/blob/master/export_presets.cfg 에 macOS universal 설정 및 arm64 최소 macOS 11 명시. 독립형 편집기이므로 게임 엔진 버전과 무관하게 PNG 스프라이트시트를 교환할 수 있다. 실제 Mac 실행/다운로드 파일 검증 미수행.

## 선정 근거 및 적용 방향
공개 main 및 feat/v3-studio-rnd의 package.json, DESIGN.md, src/art/pixel.tsx, THIRD-PARTY-NOTICES를 읽었다. V3는 1비트 도트 규칙을 따르며 코드로 격자 그림을 구성하고 2배 크기로 표시한다. 신규 캐릭터 표정, 걷기/대기 동작, 조사 가능한 소품 및 사건별 짧은 애니메이션은 독립적인 시각 편집기에서 레이어·프레임·어니언 스킨·제한 팔레트로 직접 제작하고 PNG 및 프레임 메타데이터를 출력하는 방식이 효율적일 수 있다. 공식 CLI의 spritesheet/json export를 활용해 반복 내보내기를 줄이는 방향을 추천한다. 기존 배경 생성 코드, 추론 엔진, 레벨 배치용 LDtk 후보와 역할을 분리하고 게임 런타임에는 편집기 의존성을 추가하지 않는다. 공개 기본 브랜치의 pixelorama 및 .pxo 검색 결과 없음, 기존 연구 인덱스 및 후보 경로 중복 없음. 접근 가능한 V3 루트 project.godot는 404로 최신 Godot 개발 소스/버전 및 로컬 편집 도구 도입 여부 미확인. 공개 자료의 V3 화풍이 현재 로컬 디자인과 같다고 가정하지 않고 도입 시 승인된 현재 팔레트와 크기를 재확인한다.

## 비용·검증·도입 시점
난이도 낮음, 첫 에셋 제작 및 내보내기 검증 0.5~1일 추정(전체 캐릭터 제작 제외). GitHub 배포본 무료, 별도 API 비용 없음. 다음 캐릭터 움직임 또는 신규 사건의 2D 에셋 제작 시 검토.
- 작은 캐릭터의 대기/걷기 4~8프레임 및 조사 소품 하나를 별도 프로젝트에서 제작. 원본 .pxo, PNG 시트, 프레임 순서/크기 메타데이터 보관. 공식 CLI의 반복 export 출력과 수동 출력의 픽셀 일치 검증.
- 현재 승인된 색상·격자 기준으로 팔레트 위반, 의도하지 않은 반투명 픽셀, 정수 배율 및 nearest-neighbor 샘플링, 프레임 발 위치/기준점 일치, 움직임 가독성을 검증. 기존 방식 대비 제작·수정 시간을 비교하고 실제 품질 개선 시에만 도입.
- 한계: 자체 그림을 자동 생성하거나 캐릭터 이동/충돌/렌더링 성능을 직접 개선하지 않는다. v1.2.4부터 저장한 .pxo를 구버전에서 못 열 수 있어 안정 버전 고정 및 원본 백업 필요. 공식 이슈 목록에 macOS 실행 문제 보고가 있으므로 해당 장비 실행 확인을 선행하고 보안 설정을 일괄 해제하지 않는다: https://github.com/Orama-Interactive/Pixelorama/issues/1609 . 실제 설치·실행 및 작업 시간 측정은 미수행.
