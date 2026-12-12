# Z3 (z3-solver)

- 추천일: 2026-12-13
- 상태: NOMINATED (연구 보관, 즉시 도입 아님)
- 공식 GitHub/README: https://github.com/Z3Prover/z3
- 라이선스: MIT — https://github.com/Z3Prover/z3/blob/z3-5.5.0/LICENSE.txt (태그 원문 조회)
- 확인 안정 릴리스: z3-5.5.0 (2026-12-05 UTC, GitHub latest 및 npm 5.5.0 확인) — https://github.com/Z3Prover/z3/releases/tag/z3-5.5.0 ; https://www.npmjs.com/package/z3-solver
- 유지보수: 공식 commits API 최신 확인 2026-12-12 UTC, https://github.com/Z3Prover/z3/commit/67ab3505fd1c54cd2bdfae9f8aa3c93e6d5a3a11 (Lean split algebra; JS 전용 수정은 아님).
- 공식 API/환경: https://z3prover.github.io/api/html/js/index.html ; https://github.com/Z3Prover/z3/blob/z3-5.5.0/src/api/js/PUBLISHED_README.md ; 태그 package.json Node >=16, TypeScript 바인딩 및 WASM, async-mutex 의존성. 실제 배포 패키지/로컬 환경 설치 및 실행 미검증.

## 선정 근거 및 적용 방향
공개 V3 소스의 evidence.ts eachWorld는 관련 인원 P, 시간 슬롯 T, 장소 L에 대해 최악 L^(P*T)개 세계를 순회하고, entailedPositions는 만족 세계 전부를 순회한다. 예를 들어 4명·4시각·4장소라면 최악 4^16=4,294,967,296개 세계(가상 규모 계산, 실제 성능 측정 아님). auditEvidence는 증거 쌍마다 이 검사를 반복한다. 현재 소규모 퍼즐은 전수 탐색 검증을 유지하는 것이 합리적이다. 복잡한 새 증거 조합 및 순서 추론 콘텐츠를 제작할 때만 독립적인 SMT 검증기로 검토한다.
- 사람×시각의 장소를 제한된 정수 변수로 표현하고 at/notAt/together/count 등 기존 구조화된 주장과 단서를 제약식으로 변환.
- 전제가 SAT이고 전제+결론의 부정이 UNSAT이면 논리적 함의로 판정. 전제 자체가 UNSAT이면 문제 오류로 분리.
- 정답 유일성은 첫 해를 구한 뒤 플레이어 답안에 해당하는 변수만 차단하고 두 번째 해 존재 여부를 검사한다. 가능한 세계의 유일성과 답안의 유일성을 혼동하지 않는다.
- 기존 fast-check는 경계 입력 생성, Zod는 데이터 구조 검증, Z3는 제약의 충족 가능성과 반례 검증으로 역할이 다르다. 게임 런타임과 엔진은 바꾸지 않고 Node 콘텐츠 제작 CLI의 오프라인 검증에 한정한다.
- 공개 코드: https://github.com/mlender-ai/detective-academy/blob/30c70c24a3357a1d7ea87e065e5e8f03cdea5304/src/engine/evidence.ts ; https://github.com/mlender-ai/detective-academy/blob/30c70c24a3357a1d7ea87e065e5e8f03cdea5304/src/engine/puzzleValidator.ts

## 난이도·비용·검증
중간, 증거 규칙 일부와 순서 퍼즐의 PoC 1~2일 추정(전체 규칙 변환 제외). 라이선스/API 사용료 없음, 로컬 CPU·메모리 및 WASM 초기화 비용 발생. main 및 V3 package.json/package-lock.json에서 z3-solver 미확인, 기존 연구 문서 4개에 중복 없음. 공개 두 브랜치의 전체 트리에서 project.godot 미확인; Node 기반 별도 검증 도구이므로 게임 엔진과 분리 가능. 실제 Godot 연동·로컬 Node/TypeScript 호환성, 패키지 공급망/무결성, 실제 속도는 미검증.
최소 검증: 공개 기존 증거/순서 퍼즐과 의도적으로 모순·복수 정답을 만든 fixture에 대해 기존 전수 탐색과 결과 일치를 확인하고 가상 규모를 단계적으로 늘려 실행 시간/메모리를 비교. 제한 시간을 두고 unknown/timeout은 통과가 아니라 미검증 처리. 반례를 사람이 읽을 수 있는 증거 설명으로 출력. Node worker 정리(killThreads), WASM 초기화 및 병렬 실행 제한 확인. 브라우저는 SharedArrayBuffer/특수 헤더가 필요하므로 게임 번들에 포함하지 않는다.
한계: 제약식 변환 오류, 자연어 단서의 모호함, 재미·난이도는 자동으로 해결되지 않는다. 현재 문제 규모에서 전수 탐색이 충분히 빠르면 도입 보류. 복잡한 다인·다시각 사건 제작 또는 외부 문제 생성 파이프라인 확장 시점에 검토. 설치·실행·벤치마크 미수행.
