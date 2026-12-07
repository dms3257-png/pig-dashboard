# pig-dashboard 작업 규칙

수안푸드(냉동 돈육 수입) 수입 시황 대시보드. 이 파일의 규칙은 이 저장소에서 일할 때 항상 따른다.

## 규칙

1. **GitHub에 직접 올려 배포한다.**
   - 고친 파일은 `main`에 커밋·푸시한다. Render가 `main` 커밋을 받으면 자동으로 배포한다.
   - 푸시 전에 아래 "시험 방법"대로 시험을 통과시킨다.
   - 푸시 후 Render 커넥터로 배포가 `live`인지, 서버 로그에 `수안푸드 vX.Y.Z 실행`이 찍히고 오류가 없는지 확인한 뒤 결과를 알린다.
   - 사용자에게 파일을 옮기라고 하지 않는다. 확인할 버전 문구만 알려 준다.
2. **서버·화면 구조와 시험 방법은 아래 "구조"와 "시험 방법"을 따른다.**
3. **화면에 이모지를 쓰지 않는다.** 서버가 보내는 문구에 이모지가 있으면 화면에서 지운다(`noEmo`).
4. **정확한 자료만 쓴다.**
   - 못 받은 값을 고정값·추정값·예전 값으로 채우지 않는다.
   - 못 받았으면 화면에 "수집 실패 + 이유"를 보여 준다. 판정 근거라면 그 항목을 점수에서 빼고 이유를 남긴다.
   - 사진·엑셀에서 읽은 숫자는 저장 전에 사람이 확인·수정할 수 있게 한다.

## 구조

- 앱 파일은 모두 `pig-dashboard/` 폴더에 있다(Render Root Directory). 저장소 맨 위 파일은 배포되지 않는다.
- `pig-dashboard/server.js`: Express 서버 한 파일.
  - 시세 수집: 네이버 환율, Yahoo 선물, KAMIS, EU 지육가, 관세청, 뉴스.
  - 수입 타이밍 판정: `analyzeImportTiming`, 기준은 `TIMING_CFG`.
    - 주 근거: 원/달러·원/유로·CME 린호그·월별 돈육 수입량.
    - 보조 근거: 항목마다 ±1, 합계 ±2 상한.
  - Gemini AI: 모델 순서는 `GEMINI_CHAINS`.
  - 로그인 잠금: `TEAM_USERS`가 있으면 `/api/*` 전체가 로그인 필요.
  - 함께 보기 DB: Postgres `team_shared` 표. `k='items'`는 품목 전략 주간회의 자료, `k='imports'`는 월별 수입량, `k='lc'`는 무역 탭 신용장개설현황(`/api/lc`). 이전 저장본은 `team_shared_hist`에 보관.
  - 원본 파일: `team_files` 표, `k`는 `'items'`(품목 전략) 또는 `'lc'`(신용장 엑셀).
- `pig-dashboard/public/index.html`: 화면 전체(한 파일).
  - PC(641px 이상)는 흰 바탕, 휴대폰은 어두운 바탕.
  - 첫 화면은 로그인 화면이다. 마지막에 본 탭을 기억한다.
  - 무역 탭: 엑셀 읽기·원가·마진 계산은 화면에서 한다(`LC-PURE-START`~`LC-PURE-END` 구간, 시험에서 떼어 돌림). 원가 = 단가(외화/kg) × (매매기준율 + 은행 결제 차이) + 부대비용. 판매가는 직접 입력 → 판매가 규칙(`rules`: 기본 품목 이름 + 함께 있는 글자) → 품목 전략 주간 시세표 순서. 회사 판매가는 코드에 넣지 않고 화면에서 규칙으로 저장한다.
  - 무역 탭은 대략 버는 돈이 목적: 맨 위에 주력 품목(물량 큰 순서로 70%까지, 최대 5개) 기준 대략 이익(가운데 값). 도착 때 판매가 변동 ±%(`cfg.saleLo`·`saleHi`)를 넣을 수 있다. 신용장별 표는 접어 둔다.
  - 무역 계산을 바꾸면 세 가지로 확인한다: 단위 시험, 따로 만든 Python 계산과 글자 비교, 실제 화면 숫자와 Python 비교.
- `pig-dashboard/public/sw.js`·manifest·icons: 설치형 앱(PWA). `package.json`의 dependencies에 `pg`가 필요하다.
- **판 번호**: 바꿀 때마다 올린다.
  - 서버: 첫 줄 `// server.js - 수안푸드 지육가 대시보드 vX.Y.Z`와 바뀐 점 한 줄, `/health`·`/api/version`의 version, 실행 로그를 모두 같은 번호로.
  - 화면: 맨 아래 `화면 vNNN`.
- **Render**: 웹 서비스 `pig-dashboard`(Singapore), Postgres `SUAN FOOD`(Singapore, 같은 지역이라 Internal URL로 연결).
  - 환경변수: `DATABASE_URL`, `TEAM_USERS`(`이름:비밀번호`, 8자 이상), `GEMINI_API_KEY` 등.
  - 환경변수 **값은 읽지도, 채팅으로 받지도 않는다.** 사용자가 Render에 직접 넣는다.
- 이 저장소는 **공개 저장소**다. 회사 자료(주간 시세표 엑셀, 수입량 표 숫자, 비밀번호, 키)를 커밋하지 않는다.

## 시험 방법

npm 설치와 외부 네트워크가 막힌 환경을 기준으로 한다.

- **대체 모듈**: `NODE_PATH`로 최소 대체 모듈을 쓴다.
  - `express`·`cors`·`cheerio`·`iconv-lite`: 최소 대체본. express는 대소문자를 가리지 않는 경로 매칭까지 흉내 낸다.
  - `pg`: `Pool.query`를 psql(`\bind`)로 실제 SQL에 보내는 대체본.
- **로컬 Postgres 16**: `/usr/lib/postgresql/16/bin`의 `initdb`·`pg_ctl`을 `postgres` 사용자로 실행한다. 쉬는 사이 꺼질 수 있으니 시험 전에 켜져 있는지 확인한다.
- **서버 시험**: `require('pig-dashboard/server.js')`의 `app`과 `_test`로 한다.
  - `global.fetch`를 막거나 가짜 Gemini 응답으로 바꾼다.
  - `histCache`·`aCache`·`kamisCutsState`에 시험 값을 넣는다.
  - 로그인 잠금, 함께 보기 저장·충돌·되돌리기, 수입량 읽기·저장, 판정 점수를 확인한다.
- **화면 시험**: Playwright(설치돼 있음, 따로 설치하지 않음)로 `/pig`를 연다.
  - 시세 API는 시험 응답을 쓰고, `/api/team`·`/api/shared`·`/api/imports`·`/api/timing`은 실제 서버 코드로 처리한다.
  - PC 1440px와 휴대폰 390px 둘 다 확인한다: 가로 넘침 0, 콘솔 오류 0, 화면 캡처로 눈 확인.
- 시험용 자료에도 회사 실제 숫자를 저장소에 넣지 않는다.
