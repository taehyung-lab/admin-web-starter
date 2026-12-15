# 프로젝트 작업 기준

공통 작업 절차는 [agent-workflow-kit](https://github.com/taehyung-lab/agent-workflow-kit#개인이-여러-프로젝트에서-쓰기)을 전역에 설치해 사용한다. 이 저장소의 구조·검사·권한은 아래 기준을 따른다.

## 프로젝트 지도

저장소가 관리하는 근거의 위치와 한 줄 설명만 둔다. 작업 상태는 작업 기록이, 역할 선택은 description이 맡아 관리한다. 이 문서와 프로젝트 전용 스킬은 저장소가 관리한다.

- 제품 원문·사용자 결정·결정권자: `docs/product/` — 화면별 제품 정책(기본값·문구·권한·업무 규칙) 문서 자리, 지금은 비어 있음. 예시 기능(상품)의 값은 스타터의 예시이며 제품 결정이 아니다. 결정권자: 미확인
- 코드 진입·상태 관리 위치·외부 계약: 구조는 `README.md` 「구조」. 키트 연결의 유일한 진입은 `src/app/web-kit.ts`(세션 저장소·재발급·공개 경로·운영 헤더·QueryClient·결과 코드 표, orval mutator `apiRequest`). API 명세는 `openapi/`이고 `pnpm api:generate`로 `src/api/generated`(commit 대상)를 만든다. 지금 명세는 예시이고 실제 서버 명세는 미확인.
- 실행·검사 명령·관찰 환경·시험 데이터: `package.json` scripts(`check` = typecheck + lint + test + build, 브라우저 검사 `test:e2e`), CI `.github/workflows/check.yml`, 환경 변수 `.env.example`, mock 시험 데이터 `src/mocks/db.ts`. 실서버 관찰 환경: 미확인
- 권한·보호 대상·작업 한도·질문 통로: git 원격 미확인. 그 밖은 미확인
