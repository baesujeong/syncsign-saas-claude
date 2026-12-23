# HANDOFF — 화면 관리 · 편성일정 · 대시보드 · 매장 관리 · 비디오월 (백엔드 인수인계)

이 문서는 **화면 관리(`#panels`)** · **편성일정(`#schedule`)** · **대시보드(`#dash`)** 화면을 백엔드 개발자가 인수받아
실제 API를 연결할 때 필요한 최소 정보를 정리한 것입니다.
프론트 프레임워크 없이 동작하는 **정적 프로토타입**이며, 실제 API 명세는 아직 없습니다(임의 생성 금지).
서버 연동이 필요한 지점은 코드에 `TODO(API)` 로 표시되어 있습니다.

---

## 1. 기술 구조

- **빌드/번들러/npm/TypeScript 없음.** `.html`을 브라우저로 직접 열어 실행하는 순수 정적 프로토타입.
- 화면 로직은 각 `<script>`가 **IIFE**로 격리되고, 화면 간 연동은 **`window.__*` 전역 함수**로만 노출.
- 상태 관리 라이브러리 없음 — **모듈 스코프 변수 + 명령형 `render*()` 함수**로 DOM을 직접 갱신.
- 데이터는 전부 **인메모리 Mock** (페이지 새로고침 시 초기화). 영속성/네트워크 계층 없음.

## 2. 주요 파일 및 역할

| 파일 | 역할 |
|---|---|
| `app/prototype.html` | 앱 셸 · 좌측 네비 · **라우팅(`showPage`)** · 로그인/온보딩 · 대시보드/사용자/매장/콘텐츠/재생목록/템플릿 렌더. 공용 헬퍼(`openModal`·`attachSearchUX`·`IC`·`toast` 등)가 일부 **중복 정의**되어 있음 |
| `app/mod-panels.js` | **화면 관리 + 편성일정 + 비디오월** 로직 + 공용 Mock 데이터/헬퍼 (이번 정리 대상) |
| `app/mod-products.js` | 콘텐츠·재생목록·템플릿·상품 (본 작업 범위 아님) |
| `app/styles.css` | 전 화면 공용 스타일 |
| `app/i18n.js` | 다국어 문자열 |

### 지정 화면별 관련 파일
- **화면 관리 / 편성일정** → `app/mod-panels.js`(주), `app/prototype.html`(셸·라우팅·`#screen-schedule` DOM), `app/styles.css`(스타일).
- 이 둘의 실제 코드는 **거의 전부 `mod-panels.js` 한 파일**에 있습니다.

## 3. 주요 데이터 모델

`mod-panels.js` 상단 주석의 JSDoc `@typedef`와 동일합니다.

```
Panel   개별 화면  { id, store, name, status:'on'|'off', unsch, wall:string|null, stb:{sn}|null, content, schedN, tags[] }
Store   매장       { id, name, region }
Region  지역       { id, name, storeIds[] }
Group   그룹       { id, name, ids[](panel id) }
Wall    비디오월   { id, name, store, cells[], tiles, cm, content }
Scope   송출 범위  { type:'all'|'store'|'group'|'unassigned'|'panel', id? }
Block   편성표 일정 { id, gid, day:0~6(월~일), s, e:시각, content, type:'normal'|'urgent', sd, ed }
Program 편성표     { id, name, broadcast:boolean, scopes:Scope[], blocks:Block[] }
```

- **Scope(송출 범위)** = "전체/매장/그룹/미지정/개별화면" 중 하나. 편성표는 여러 Scope를 가지며,
  실제 적용 화면은 `scopeIds()`로 **중복 제거한 고유 panel id 집합**으로 계산합니다(클라이언트 계산).
- **Program.broadcast** = "송출하기" 실행 여부. 목록 상태값은 `broadcast` + 편성 기간으로 파생
  (`-`=미송출 / 송출 중 / 종료). `progStatus()` 참고. **예약 상태 없음** — 송출은 [송출하기]를 누른 순간 시작된다(§17 「예약 송출 없음」).
- **송출 대상 없이 등록 가능(2026-12-17)** — `scopes=[]`로 편성표를 저장할 수 있다(목록 송출 대상 `미지정`, 상태 `-`). 송출 대상 선택 Modal의 [적용]도 0개에서 활성.
  [송출하기]만 대상(실제 화면 1개 이상)이 필요하다. **송출 중** 편성표의 대상을 모두 해제하면 확인 후 `broadcast=false`(미송출)로 전환한다 — 대상 없는 '송출 중' 상태는 두지 않는다.
- **한 화면은 송출 중 편성표 하나에서만 송출(2026-12-22)** — 다른 편성표가 송출 중인 화면도 선택할 수 있고, 송출 반영 시점에 확인 후 기존 편성표의 `scopes`에서 그 화면만 빼고 옮긴다. §22 참고.

## 4. Mock 데이터 위치 & API로 교체할 데이터

| Mock 위치 (`mod-panels.js`) | 성격 | 교체 방향 |
|---|---|---|
| 상단 `[MOCK DATA]` 블록 (`REGIONS/STORES/PANELS/GROUPS/WALLS` 생성, `CONTENTS`) | **서버 데이터** | `TODO(API)`: GET stores / panels / groups / walls / contents 로 대체 |
| `seedPrograms()` | **서버 데이터** | `TODO(API)`: GET programs(편성표 목록) |
| `panelSched`(구 화면별 편성) | 제거됨(죽은 코드) | — |

> **화면에서 직접 관리하는 데이터**(서버 아님): 필터/정렬/선택 상태(`flt`, `checked`, `progQ/progFilter/progSort`, `progChecked`), 편집 중 임시 상태(`curProg`, 블록 편집 `sel`), 최근 조회(`RECENT`). 이들은 UI 로컬 상태이므로 API 대상 아님.

## 5. API 연동이 필요한 위치 (코드 `TODO(API)` 마커)

| 위치(함수) | 동작 | 필요한 서버 연동 |
|---|---|---|
| `[MOCK DATA]` 블록 | 초기 데이터 | 목록 조회(GET) |
| `seedPrograms()` | 편성표 목록 | 목록 조회(GET) |
| `commitProgram(broadcast, plan)` | 편성표 저장/송출 | 신규 POST · 수정 PUT · `broadcast=true`면 송출 API. **`progSnapshot()` 반환값이 서버로 보낼 payload 형태**. `plan.moved`가 있으면 아래 `runMove`와 같은 요청으로 처리 |
| `runMove(plan, send, commit)` | 다른 편성표에서 송출 중인 화면 옮기기 반영 | **한 요청·한 트랜잭션**: 이 편성표 저장·송출 + 기존 편성표 송출 대상 제외(+ 남는 화면 없으면 송출 중단). 확인 시점의 기존 편성표 버전(`progSig` 자리)을 함께 보내 바뀌었으면 충돌(409 등)로 거절. 실패·거절 시 기존 편성표 변경 없음. §22 |
| `progRowMenu`/`updateProgBulk`의 삭제 | 편성표 삭제 | DELETE |
| `p.broadcast=false` (⋯ "송출 중단") | 송출 중단 | 송출 중단 API |
| `openTargetDrawer` [송출 화면 변경] | 목록에서 송출 대상 즉시 변경 | PUT(scopes). 송출 중 편성표의 대상을 모두 해제하면 송출 중단도 함께 처리(`broadcast=false`). 송출 중 편성표에 다른 편성표의 송출 화면이 들어오면 `moveCheck` 확인 후 `runMove`와 같은 방식으로 처리 |
| `deletePanel` | 화면 삭제 | DELETE |
| `renamePanel` | 화면 이름 변경 | PUT |
| `openStbModal`(연결/재연결) | 셋탑 연결 | 연결 코드 검증/등록 API — **이번 출시 버전은 미사용**(`STB_CODE_PAIRING=false`, 아래 참고) |
| `detachStb` | 셋탑 연결 해제 | PUT/DELETE |
| `openPanelDrawer` 설정 탭(`#loc-save`) | 화면 위치(날씨 기준) + 화면 음량 저장 | PUT — payload `{loc, volume, muted}`. `loc` = `{mode:'store'}` · `{mode:'store',store}` · `{mode:'manual',sido,dong}`, `volume` 0~100(기본 50), `muted` boolean. 화면 조회 응답에 세 값 포함. 음량은 온라인 셋탑에 즉시 푸시, 오프라인·미연결은 다음 연결 시 적용 |
| `WX_SIDO`/`WX_DONGS` (mod-panels.js) | 지역 → 동·읍·면 선택지 | 행정구역(법정동) 코드 조회 API (현재 데모용 일부 목록) |
| `storeAddr()` (mod-panels.js) | 매장 주소(날씨 기준 위치) | 매장 조회 응답의 주소 + 행정동 코드 (현재 mock 주소 생성) |
| `panelWeatherLoc()` (mod-panels.js) | 송출 시 날씨 조회 위치 | 셋탑/플레이어(또는 송출 서버)가 **화면 위치**로 날씨 API 조회 — 템플릿에는 위치 저장 안 함 |
| `window.__setTplWidgets` · 템플릿 `widgets` 메타 | 템플릿 포함 위젯 종류 | 템플릿 저장 시 포함 위젯 메타 저장·반환 (`wxLocPreflight` 판단에 사용) |
| `openInviteDrawer` (prototype.html) | 사용자 초대 | POST `{email, scope, role, perms}`. `perms`가 `null`이면 역할 기본 권한. §23 |
| 목록 행 ⋯ 「초대 메일 재발송」 · 초대 토스트 [재발송] (prototype.html) | 초대 메일 다시 보내기 | POST(사용자 id). 새 링크 발급 시 만료 기한도 갱신 |
| `openUserEdit` (prototype.html) | 사용자 정보·역할·페이지 권한 수정 | PUT `{name, scope, role, perms}`. §23 |
| `changeRole` (prototype.html) | 목록 일괄 역할 변경 | PUT(일괄). 새 역할로 바꾸고 `perms=null` |
| `setUserActive` (prototype.html) | 사용자 활성·비활성 전환(목록 상태 토글) | PUT `{status}` (`active` 또는 `inactive`). 비활성화하면 로그인 차단 + 로그인 중인 세션 종료 |
| `openStorePicker`(매장 지정) | 화면-매장 지정 | PUT |
| `openGroupModal` | 그룹 생성 | POST |
| `bindListEvents`의 `[data-fav]` 토글 | 화면 즐겨찾기 | 사용자별 즐겨찾기 저장 PUT/DELETE (현재 로컬 `p.fav`만 변경) |
| `mod-products.js` `bgUpload()` | 배경 콘텐츠 업로드 | 파일 업로드 POST → 자산 라이브러리 추가 (현재 샘플 이미지로 대체) |
| `mod-products.js` `renderBgLayer()` | 배경 콘텐츠 렌더 | 실제 자산 URL이면 `<img>`/`<video>`를 `object-fit:cover`로 렌더 (프로토타입은 자산 그라디언트로 대체, cover·비율 유지) |
| `mod-products.js` `renderGraphicLib()` 무료 이미지 탭 (`FREE_IMAGES`/`FREE_PROVIDERS`/`registerFreeAsset`) | 무료 이미지 목록 | 무료 이미지 API 연동(Pixabay·Pexels·공유마당 등, 프로바이더별 검색·페이지네이션). 현재는 그라디언트 mock. 프로바이더 추가/변경 쉽게 분리해 둠 |
| `mod-products.js` `renderGraphicLib()` 업로드 카드(`#gph-upload`) | 그래픽 업로드 | 파일 업로드 POST → 자산 라이브러리 추가 (현재 샘플 이미지로 대체) |
| `mod-products.js` 그래픽 `o.crop`(objectHtml/`exitCropMode`) | 이미지 크롭 | `crop={x,y,w,h}`(원본 대비 0~1 비율)을 실제 이미지에 적용해 렌더/내보내기. 프로토타입은 `background-size/position`으로 표현 |

> **API Response 소비처(어느 렌더 함수가 쓰는지):**
> `PANELS/STORES/GROUPS` → `renderList`·`renderRail`·`renderScope`·`openPanelDrawer` (화면 관리) 및
> `scopeIds`·`openScopePicker`·`openTargetDrawer` (편성일정 송출 대상).
> `PROGRAMS` → `renderSchedulePage`(목록)·`openProgramEditor`(편집기).

## 6. 주요 상태값

**화면 관리**: `PANELS/STORES/REGIONS/GROUPS/WALLS`(데이터), `flt`(필터), `checked`(선택), `view`/`page`(그리드·테이블/페이지), `RECENT`(최근 조회).
**편성일정**: `PROGRAMS`(편성표), `curProg`(편집 중 편성표 작업본), `progQ/progFilter/progSort`(목록), `progChecked`(선택), `pcalMode`('week'/'month'), `pcalSelGid`(선택 블록 그룹).

## 7. 주요 사용자 액션 & 데이터 흐름

**편성일정**
1. LNB `편성일정` → `showPage('schedule')` → `window.__renderSchedulePage(root)` → `renderSchedulePage` (목록).
2. `일정 등록`/행 클릭 → `openProgramEditor(prog)` (takeover 편집기, `#screen-schedule`).
3. 캘린더 빈 칸 클릭 → `openBlockSide()` (일정=Block 추가/수정). `송출 대상 → 화면 선택하기` → `openScopePicker()`.
4. `저장`/`송출하기` → `saveProgram(broadcast)` → (송출 반영이면 `moveCheck()` 확인 → `runMove()`) → `commitProgram()` → 목록 복귀.
5. 목록 `송출 대상` 셀 클릭 → `openTargetDrawer()` (실제 적용 화면 목록 · `송출 대상 변경`).

**화면 관리**
1. LNB `화면 관리` → `mountLegacy('panels')` → `renderAll()` (`renderStats/renderRail/renderScope/renderList`).
2. 카드/행 클릭 → `openPanelDrawer()` (상세: 개요/일정/정보/네트워크/스크린샷/로그 탭 — 조회 전용 데모).
3. `화면 추가` → `openAddPanelModal` → 셋탑 연결(`openStbModal`). ⋯ 메뉴 → 이름변경/재연결/해제/삭제/일정편집.
   - **화면 위치 · 날씨 위젯(2026-11)**: 날씨 위젯은 템플릿이 아니라 **송출되는 화면에 등록된 위치**로 날씨를 표시한다(같은 템플릿도 화면마다 그 지역 날씨).
     위치는 화면 상세 Drawer **[설정] 탭**(구 [위치] 탭, 탭 키 `location` 유지)에서 화면 단위로 저장 — 매장 주소 사용(기본값: 설치 매장 주소) / 직접 입력(지역 → 동·읍·면, 지역 변경 시 동·읍·면 초기화).
     `p.loc`이 없고 설치 매장도 없으면 '위치 미설정'(정보 탭 배지. 설정 탭 상단 빨간 경고는 시안에 따라 제거). 에디터 날씨 위젯 패널에는 위치 입력 대신 안내 + [화면 위치 설정 방법 보기] 모달(`openWxLocGuide` — 실제 화면을 단순화한 HTML/CSS 일러스트 모션 + 재생 위치 연동 3단계, 화면 UI가 크게 바뀌면 `wlmWorldHtml` 마크업도 맞춤).
     2026-12-16: 안내 일러스트도 [설정] 탭 기준으로 갱신 — 탭명 「설정」, 위치 아래 회색 띠 + 화면 음량(슬라이더·값 50) 표시, 2단계 문구 「화면 상세의 [설정] 탭으로 이동해주세요.」, 저장 단계 카메라는 하단 정렬(동·읍·면 값과 [저장] 버튼이 함께 보이게).
     날씨 위젯 템플릿을 위치 미설정 화면에 송출하면 `wxLocPreflight`가 안내 모달(그대로 송출 / 화면별 [위치 설정])을 띄운다 — 편성표 [송출하기]·목록 ⋯ [송출하기] 공통. 에디터 송출 모달도 화면별 날씨 위치·미설정 경고 표시.
   - **셋탑 연결 방식(2026-11, 이번 출시 버전)**: 연결 코드 방식이 아닌 **기존 방식** — CMS에서 화면을 등록해 두면, 셋탑 앱에서 계정으로 로그인한 뒤 화면 목록에서 해당 화면을 선택해 연결한다.
     `prototype.html`의 `STB_CODE_PAIRING=false`로 연결 코드 입력 UI를 모두 숨김(온보딩 4단계 · 화면 추가 모달 연결 코드 항목/안내 · ⋯ 메뉴 셋탑 연결하기/재연결 · 드로어 [셋탑 연결하기] · 토스트 [지금 연결]/[다시 연결]).
     코드는 삭제하지 않았으므로 코드 방식 도입 시 `true`로 바꾸면 복구된다. 서버 측에는 셋탑 로그인·화면 목록 조회·화면 선택(바인딩) API가 필요하다(셋탑 앱 영역).
4. `일정 편집` → `openSchedule([panelId])` → 그 화면을 대상으로 하는 새 편성표 편집(편성일정과 연결).

## 8. 현재 구현된 기능

- 화면 관리: 목록(그리드/테이블)·검색·필터·정렬·선택·상세 Drawer·셋탑 연결/해제·이름변경·삭제·매장 지정·그룹·**비디오월**.
- 편성일정: 편성표 목록(검색·상태 필터·정렬·선택·벌크)·캘린더 편집기(일정 다건 배치)·송출 대상 선택(대형 Modal, 지역→매장→화면 계층)·송출 대상 조회 Drawer·저장/송출·상태(미송출/송출 중/종료).

## 9. 실제 개발 시 수정해야 하는 부분

- `[MOCK DATA]` 생성 블록·`seedPrograms()` 제거 후 API 조회로 교체.
- `TODO(API)` 지점을 실제 요청/응답으로 연결 (본 프로토타입은 로컬 배열만 변경).
- 화면별 프레임워크(React 등)로 이관 시, 명령형 `render*()`를 컴포넌트+상태로 재구성.
- 인증/권한(`previewRole` 기반 데모)을 실제 세션/권한으로 대체.

## 10. 프로토타입 제한사항

- 캘린더는 **이번 주(6/29~7/5) 고정**, 날짜 이동(‹/›)은 토스트 안내만(미구현).
- 대량 목록은 클라이언트 필터+캡(매장 40개/지역, 송출 대상 Drawer 400개 표시 후 검색 유도).
- "실행 취소"는 로컬 배열 복원(서버 트랜잭션 아님).
- 새로고침 시 모든 데이터 초기화(영속성 없음).

## 11. 개발 시 주의해야 할 공용 코드 (건드릴 때 영향 범위 확인)

- **`SCHED`, `SB`, `wallSchedN`** — **비디오월 편성**이 사용. 편성일정과 무관하지만 같은 파일에 있음 → **수정/삭제 금지**.
- `IC` / `toast` / `popMenu` / `openModal` / `confirmDialog` — 전 화면 공용 UI 헬퍼.
- `scopeIds`/`scopeCount`/`scopeLabel`/`SCHEDULABLE` — 편성일정 전용이지만 `PANELS/STORES/GROUPS` 데이터에 의존.
- `prototype.html`의 `showPage` 라우팅, `styles.css` — 전 화면 공용.
- **비디오월(`renderWallsPage`·`openWallWizard` 등)은 본 화면 담당이 아니므로 수정하지 말 것.**

## 12. 이번 리팩토링에서 변경된 내용

- **죽은 코드 제거(약 400줄):** 편성표 모델로 교체되며 남은 구 편성일정 캘린더 takeover
  (`renderCal`·`openSide`·`renderScPanels`·`renderTargets`·`openExistingOverlay`·`multiConflictDialog`·`panelSched`·`copyBlock`·`syncCalEmpty`·`closeSide`·`noTargetToast`·`addPanelFromSchedule`) +
  구 스코프 상태(`scScopes`·`scTargets`·`scWall`·`scWallName`·`scEdit`·`calMode`·`scUnique`·`syncTargets`·`addScope`·`removeScope`) +
  미사용 상수(`IC_GRID`·`IC_LIST`·`progGridHtml`·`progView`) + 죽은 `SCHED` 데모 시드.
- **`deletePanel`의 죽은 `scTargets` 참조 제거** (삭제된 상태를 참조하던 1줄 — 제거하지 않으면 화면 삭제 시 오류).
- **문서화 주석 추가:** 파일 상단 모듈 헤더 + 데이터 모델 typedef + `[MOCK DATA]`/`TODO(API)` 마커.
- **UI·레이아웃·인터랙션·화면 흐름·기능 무변경.** 비디오월/타 화면 코드 무수정.
- 변경 파일: **`app/mod-panels.js`** (+ 신규 `HANDOFF.md`). `prototype.html`·`styles.css`·`mod-products.js`는 **변경 없음**.

## 13. 대시보드 (`#dash`)

### 파일/함수
- `app/prototype.html` — `renderDashboard(root)`(메인), `renderEmptyDashboard(root, ps)`(신규 가입 Empty State), `DASH_SCHED`(Mock).
- 데이터 소스는 **`app/mod-panels.js`** 의 `window.__panelStats()` · `__panelList(n)` · `__regionStats()`.
- 진입: LNB `대시보드` → `showPage('dash')` → `renderDashboard`.

### 데이터 구조 & 출처 (모두 서버 연동 대상)
| 데이터 | 출처(현재 Mock) | 형태 | 소비 위치 |
|---|---|---|---|
| `ps` | `__panelStats()` | `{ stores, panels, on, off, attention[] }` (+미사용 unsch/nostb/walls) | 상단 현황 카드 4종 · 확인 필요 화면 카드 |
| `myPanels` | `__panelList(5)` | `[{ id, name, store, status, stb, ago, content }]` | 화면 실시간 상태 카드(개인·소상공인) |
| `regions` | `__regionStats()` | `[{ name, stores, panels, on, issue }]` | 전체 매장 운영 현황 카드(프랜차이즈·기업) |
| `DASH_SCHED` | 하드코딩(prototype.html) | `[{ t, c, tg, st:'done'|'next'|'fail', why, g, e }]` | 오늘 일정/배포 현황 카드 |
| `plan` | 하드코딩(renderDashboard 내) | `{ name, lic, licMax, licPct, stor, storMax, storPct }` | 구독 플랜 카드 |

### API 연동이 필요한 위치 (`TODO(API)`)
- `__panelStats`/`__panelList`/`__regionStats` (mod-panels.js) → 서버 집계 조회(GET). **반환 필드 형태 유지 권장**(렌더가 그대로 소비).
- `DASH_SCHED` → "오늘 편성/송출 결과" 조회(GET). `data-retrysched` 재시도 → 재송출 API.
- `plan`(구독/과금) → 구독 정보 조회(GET).

### 주요 상태값 / 사용자 액션
- 상태값: `session.userType`(`'single'`|`'multi'` — **데모용 대시보드 유형 토글**, 실제 권한/플랜과 연동 시 제거 가능), `DASH_SCHED`(로컬).
- 액션: 현황 카드 클릭 → `showPage('panels')` + `__setPanelFilter(...)`(필터 적용) / 매장·플랜 카드 → 해당 페이지 이동 / `편성일정 열기` → `openPanelScheduleInline()` / 실패 일정 `재시도` → `DASH_SCHED[i].st='next'`(로컬).

### 제한사항
- 실시간 표기(`방금 동기화`)는 데모 문구(폴링/소켓 미구현).
- 신규 가입 Empty State(`renderEmptyDashboard`)는 매장/화면/콘텐츠/재생목록 **개수만** 서버에서 받아 진행률 표시.
- `session.userType` 토글은 프로토타입 데모 — 실제로는 사용자/조직 속성으로 대체.

## 14. 대시보드 작업 변경 내용 (문서화 pass)

- **죽은 코드 없음**(대시보드는 이미 정리된 상태) — 코드 삭제 없이 **주석/문서만 추가**.
- 추가: `prototype.html` 대시보드 영역에 `[MOCK DATA]`·`TODO(API)`·데이터 소스 주석, `mod-panels.js` `__panelStats/__panelList/__regionStats`에 `TODO(API)` 주석, 본 §13/§14.
- **UI·레이아웃·인터랙션·기능 무변경.** 대시보드 외 다른 화면/공용 로직 무수정(주석만 추가).
- 변경 파일: `app/prototype.html`(대시보드 영역 주석), `app/mod-panels.js`(데이터 소스 주석), `HANDOFF.md`.

## 15. 매장 관리 (`#stores`)

### 파일/함수 (모두 `app/prototype.html`)
- 렌더: `renderStoresPage(root)`(메인) → `drawStores()`(목록 tbody) · `drawStoresBulk()`(다중 선택 액션 바) · `callBadge(s)`(번호호출 배지).
- 필터: `storesFiltered()` — `sFlt`(검색어/지역/번호호출) 기준. 검색 UX는 공용 `attachSearchUX`.
- 액션: `openStoreModal()`(등록) · `openStoreDrawer(s, tab)`(상세/수정, `info`·`call` 탭) · `drawCallTab()`·`openCallRequestModal()`(번호호출 설정) · `deleteStores(list)`(삭제).
- 진입: LNB `매장 관리` → `showPage('stores')` → `renderStoresPage`.

### 데이터 구조 & 출처 (모두 서버 연동 대상)
| 데이터 | 출처(현재 Mock) | 형태 | 소비 위치 |
|---|---|---|---|
| `STORES` | 하드코딩(prototype.html) | `[{ id, name, region, addr, mgrs:[userId], panels:{on,total,last}, call:{on,method,requested?} }]` | 매장 목록·필터·상세 |
| `mgrs` | `USERS`(사용자 관리) 참조 | `userId[]` | 담당자 셀·담당자 지정 |
| `panels` | (현재 매장 데이터에 내장) | `{ on, total, last }` | 화면 수·마지막 연결 셀 — **실제로는 화면 데이터에서 집계** |
| `call.method` | 하드코딩 | `'manual'|'pos'|'kds'` | 번호호출 배지·설정 탭 |

### API 연동이 필요한 위치 (`TODO(API)`)
- 목록 조회 → 매장 GET(`STORES` 대체). `panels` 집계는 화면 데이터에서 산출.
- `openStoreModal` 저장 → 매장 등록 POST. (현재 `window.__syncStore`로 화면 모듈에 로컬 동기화)
- `deleteStores` → 매장 삭제 DELETE. 연결 화면 '미지정' 전환은 서버 처리(현재 `window.__unassignStores`).
- 담당자 지정(드로어/일괄) → 매장-담당자 PUT.
- 번호호출 설정(`drawCallTab`/`openCallRequestModal`) → 매장 번호호출 설정 PUT + 연동 API.

### 주요 상태값 / 사용자 액션
- 상태값: `sFlt`(검색/지역/번호호출 필터, 로컬) · `sChecked`(선택 매장 id Set, 로컬).
- 액션: 행 클릭 → `openStoreDrawer`(상세) / `등록` → `openStoreModal` / 체크 후 `담당자 지정`·`삭제` → 일괄 처리 / 번호호출 토글·요청 → 설정 탭.

### 제한사항 / 크로스모듈 주의
- **매장 데이터가 두 벌** 존재: `prototype.html`의 `STORES`(매장 관리 UI) ↔ `mod-panels.js`의 `STORES`(화면/편성/대시보드용). 등록·삭제 시 `window.__syncStore`/`__unassignStores`로 수동 동기화 → **서버 연동 시 단일 소스로 통합**하면 이 동기화는 불필요(§11 공용 코드 주의 참고).
- 매장 삭제 정책(2026-08): 매장 삭제 시 연결 화면은 삭제하지 않고 `'미지정'`으로 남김(편성 일정·셋탑 연결·태그 유지). `__unassignStores`가 처리.

## 16. 매장 관리 작업 변경 내용 (문서화 pass)

- **죽은 코드 없음**(매장 관리는 이미 정리된 상태 — 모든 함수 참조됨) — 코드 삭제 없이 **주석/문서만 추가**.
- 추가: `prototype.html` 매장 관리 영역에 `[MOCK DATA]`·`TODO(API)`·섹션 주석(STORES·renderStoresPage·openStoreModal·deleteStores), `mod-panels.js` `__syncStore`/`__unassignStores`에 `TODO(API)` 주석, 본 §15/§16.
- **UI·레이아웃·인터랙션·기능 무변경.** 매장 관리 외 다른 화면/공용 로직 무수정(주석만 추가).
- 변경 파일: `app/prototype.html`(매장 관리 영역 주석), `app/mod-panels.js`(`__syncStore`/`__unassignStores` 주석), `HANDOFF.md`.

## 17. 비디오월 (`#walls`)

여러 화면을 하나의 레이아웃으로 묶어 하나의 큰 화면처럼 운영. **일정은 비디오월 단위, 콘텐츠는 영역(타일)별**로 편성. 한 영역에 여러 매장의 화면을 함께 연결할 수 있다(§17-1).

### 파일/함수 (모두 `app/mod-panels.js`)
- 렌더: `renderWallsPage(root)`(그리드/리스트) · `wallsRefresh()` · `wallsFiltered()`(검색+송출 상태 필터+정렬).
- 상태 헬퍼: `wallStatus(w)`(편성일정 `progStatus`와 동일 모델) · `wallPeriodLabel(w)` · `wallTimeLabel(w)` · `wallSchedN(w)`.
- 카드/행 액션: 행·카드 클릭 → `openWallDrawer` / ⋯ 메뉴 → 레이아웃 편집·일정 편집(`openWallWizard`) · 이름 변경(`renameWall`) · 송출 중단/송출하기(`w.broadcast` 토글) · 삭제.
- 진입: LNB `비디오월` → `showPage('walls')` → `window.__renderWallsPage`.

### 데이터 구조 & 출처 (서버 연동 대상)
| 데이터 | 출처(현재 Mock) | 형태 | 소비 위치 |
|---|---|---|---|
| `WALLS` | 하드코딩(mod-panels.js) | `{ id, name, store, rows, cols, gw, gh, cells:[panelId], tiles:[{x,y,w,h,ps:[panelId]}], cm, content, orient, broadcast, sd, ed, stime, etime }` | 목록·카드·상세 |
| `broadcast`/`sd`/`ed` | 하드코딩 | boolean · 'YYYY-MM-DD' · null(무기한) | `wallStatus` 상태 판정 |
| `stime`/`etime` | 하드코딩 | '09:00' 등 | 시간 컬럼/칩 |
| `cells` | PANELS 참조 | panelId[] — 모든 영역의 `ps`를 펼친 목록 | 구성(화면 수)·`p.wall` 연결 |
| `tiles[].ps` | PANELS 참조 | 영역에 연결된 panelId[] (여러 매장 가능, 화면 하나는 한 영역에만) | 캔버스·영역별 콘텐츠 |
| `cm` | 위저드 3단계 | `{panelId: contentRef}` — 같은 영역 화면은 항상 같은 값(`syncAreaCm`) | 영역 콘텐츠·편성 블록 `b.cm` |
| `store` | 저장 시 계산 | 연결 화면이 한 매장뿐이면 그 storeId, 여러 매장이면 `null` (참고용) | 표시는 `wallStoreLabel(w)` 사용 |

### 상태값 (편성일정과 동일 모델)
- `broadcast=false` → **미송출(`-`)**. 아니면 종료일이 지났으면 **종료**, 그 외 → **송출 중**.
- 뱃지: 송출 중(`badge-blue`) / 종료(`badge-gray`) / 미송출(`-`). 필터 칩도 전체·송출 중·종료·미송출 4개.

### 예약 송출 없음 (2026-12, 비디오월·편성일정·상품 에디터 공통)
- 송출은 **[송출하기]를 눌러야만** 시작된다. 시작일이 되면 자동으로 송출되는 「예약」 상태·필터를 없앴다(`wallStatus`·`progStatus`·`WALL_FILTERS`·`PROG_FILTERS`).
- 편성 시작일이 오늘 이후인데 [송출하기]를 누르면 `confirmStartNow(sd,onGo)` 확인 다이얼로그(「오늘부터 송출할까요?」) → [오늘부터 송출] 시 시작일을 오늘(`PROG_NOW`)로 당기고 송출 중.
  - 비디오월: 더보기 메뉴는 `w.sd` + 월 편성 블록(`SCHED` 'W:id')의 `sd`를, 위저드 송출은 `scPd.sd`를 오늘로.
  - 편성표: `progStartToday(p)` — 가장 이른 시작일을 가진 블록만 오늘로(그 뒤에 시작하는 블록은 그대로).
- 상품 에디터 송출 모달(`openBroadcast`)의 「송출 시점: 지금 바로 / 편성 예약」 선택을 없애고 즉시 송출만 남김. 미사용 `.radio-row` CSS 삭제.
- 데모 시드: 예약이던 비디오월(여의도IFC점)·편성표(신규 오픈 편성)는 미송출로 바꿔 확인 다이얼로그를 볼 수 있게 함. 「전국 가맹점 통합 미디어월」 시작일은 오늘로.
- TODO(API): 송출 API는 `sd > 오늘` 요청을 받으면 `sd=오늘`로 저장(또는 400). 서버에 예약 송출 스케줄러를 두지 않는다.

### API 연동이 필요한 위치 (`TODO(API)`)
- 목록 조회 → 비디오월 GET(`WALLS` 대체). `cells`는 화면 데이터 참조.
- 송출 중단/송출하기 → 편성(송출) 상태 PUT(현재 `w.broadcast` 로컬 토글).
- 삭제 → 비디오월 DELETE(구성 해제, 묶인 화면은 `p.wall=null`로 개별 복귀 — 서버 처리).
- 레이아웃/일정 편집 → 위저드(`openWallWizard`) 저장 시 POST/PUT.

### 제한사항 / 공용 코드 주의
- `WALLS`/`cells`/`p.wall`은 **화면 관리와 공유**한다: 화면 관리 목록은 `p.wall`이 설정된 화면을 비디오월 카드로 접어 보여준다(`wallCardHtml`). 비디오월 삭제 시 `p.wall=null` 처리로 다시 개별 화면이 된다.
- `SCHED`/`SB`/`wallSchedN`은 비디오월 편성과 연결된 공용 코드 — 구조 변경 시 화면 관리·편성일정 영향 범위 먼저 확인(§11).

### 17-1. 위저드 2단계 — 여러 매장 화면 연결 (2026-12)
- 매장 드롭다운 제거 → 검색(`#wb-q`, 매장명·화면명, `.sd-hl` 하이라이트) + 매장별 아코디언 목록(`wbGroups`). 매장 그룹은 화살표·매장명 클릭으로 접기/펼치기만 하고 체크박스·일괄 선택은 없다. 체크박스는 개별 화면에만.
- 좌측 패널 300px(`.vwb-screen .wb-pool`). 매장명·화면명은 한 줄 말줄임(`.wb-trunc`), 실제로 잘린 경우에만 `title`로 전체 이름 표시.
- 목록 스타일(styles.css 하단 '비디오월 2단계' 블록): 패널 padding 16 · 요소 간격 12 / 검색 `.input` 40px / 배치 현황 40px 한 줄(「영역 N」 · 「화면 N개 연결」) / 그룹 헤더 44px(매장명 14·600, 화면 수 13·400) / 화면 행 48px 한 줄(padding 12·16, 체크박스·Dot·텍스트 간격 10, 화면명 14·500 — 해상도·방향은 목록에서 표시 안 함) / 영역 배지 20px·13·500. 글자는 프로젝트 규칙상 최소 13px.
- 좌측 하단 사용 방법 안내와 캔버스 하단 문구(기능 설명·작업 상태 요약)는 모두 제거. 영역별 연결 수는 각 칸과 좌측 배치 현황 줄에서 확인한다.
- 캔버스 칸 클릭 = 배치 대상 영역(`activeT`, `.vwb-tile.on` Primary 테두리). 좌측 체크 = 그 영역에 연결/해제. 드래그(화면→칸, 칸↔칸 묶음 교환)는 그대로.
- 칸은 화면 이름 대신 `화면 N개 연결`만 표시. 다른 영역에 연결된 화면은 `.pool-item.used` + 영역 배지, 체크 불가(클릭 시 해당 영역으로 이동), 드롭 시 차단 토스트.
- 영역 번호: 빈 격자 포함 위→아래, 왼→오른쪽 순. 마법사 `areaNo` · 정보 Drawer `wallAreaNo(w,t)` 동일 규칙.
- 3단계는 디자인 그대로, 행 단위만 화면 → 영역. 영역 콘텐츠는 `ps` 전부의 `cm`에 같이 저장.
- 기본 이름: 한 매장 `<매장> 미디어월` / 여러 매장 `<첫 매장> 외 N곳 미디어월` / 없음 `공통 미디어월`.
- `TODO(API)`: 저장 payload에 `tiles[].panelIds`로 전달, 매장 필드에 의존하지 말 것.

### 17-2. 화면 관리 — 비디오월 선택 시 화면 목록 (2026-12)
레일에서 비디오월을 고르면(`flt.wall`) 구성 화면이 개별 카드/행으로 나온다. 진입·검색·태그·상태 필터·정렬·그리드/리스트 전환·카드 클릭(화면 Drawer)·⋯ 메뉴는 그대로다.
- **영역 판정** `panelWallArea(p)` → `{w,t,no}`. `p.wall`이 가리키는 비디오월의 `tiles[].ps`에 화면 ID가 있으면 그 영역. 구성 화면은 항상 한 영역에 연결되므로 '미배치' 상태는 없다(`t=null`은 데이터 불일치 방어용, 배지 미표시). 다른 비디오월은 보지 않는다. 번호는 `wallAreaNo`(위저드·Drawer와 같은 규칙).
- **표시용 뷰 모델** `wallPanelView(p,a)`: 콘텐츠 = 영역 콘텐츠(`wallTileRef`), 편성 여부 = 비디오월 일정(`wallSchedN`). 원본 `p.content`·`p.unsch`는 건드리지 않아 상단 통계 값이 그대로다.
- **그리드 카드**: 레이아웃은 그대로. 미리보기 좌상단 연결 상태 → 화면명 → 매장 · 업데이트 시각 → 배지 줄에 영역 배지 하나(`areaBadge`: 기존 `badge-gray` 「영역 N」, 구 「비디오월 N×N」 배지 자리). 「비디오월 N×N」·「일정 N건」·「미편성」·「셋탑 미연결」 배지는 비디오월 선택 화면에서 뺐다(레이아웃·일정은 비디오월 단위라 카드마다 반복하지 않음, 셋탑 미연결은 미리보기에 이미 표시).
- **리스트**: 비디오월 선택 시 `#th-sched`(일정) 숨김, `#th-area`(영역, i18n `tbl.area`) 노출. 상태 열은 연결 상태만(온라인/오프라인/셋탑 미연결), 현재 콘텐츠 열은 영역 콘텐츠. 화면명 옆 레이아웃 배지 제거.
- 콘텐츠 검색은 화면에 보이는 콘텐츠 기준(비디오월 화면은 영역 콘텐츠).
- 상단 범위 표시(`#scope-chip`)·통계 카드·헤더는 변경 없음.
- 버그 수정: 리스트 스켈레톤(`panelsSkelShow`)이 `#ptable-wrap` 전체를 덮어써 `#ptbody`가 사라지고 리스트가 영원히 스켈레톤으로 남던 문제 → tbody만 덮도록 수정.
- `[MOCK DATA]` 여러 매장 통합 비디오월 시드 「서울 동부 통합 미디어월」(건대입구점·목동점·노원역점, 영역 3개).
- `[MOCK DATA]` 대규모 통합 비디오월 시드 「전국 가맹점 통합 미디어월」(2×2, 영역 4개에 화면 24·12·6·3대, 매장별로 번갈아 뽑은 미연결 화면, 오프라인 포함). 정보 Drawer 목록 확인용.
- `TODO(API)`: 영역 ID(`wall_area_id`)가 내려오면 번호 대신 ID로 매칭. 비디오월 화면의 `unsch`는 서버에서 비디오월 일정 기준으로 내려주는 것을 권장(현재 상태 필터 「온라인」이 화면 단위 `unsch`를 써서 일부 비디오월 화면이 빠짐).

### 17-3. 비디오월 정보 Drawer — 영역별 화면 정보 (2026-12)
`openWallDrawer(w)` (`.drawer.wd-drawer`). 데이터·조회 로직 변경 없음.
- **헤더**: 비디오월 이름 20/600 + 회색 채움 배지(격자 아이콘 「N×N 비디오월」) + 닫기. 매장·화면 수 보조 문구 없음.
- **미리보기**: 「미리보기」 섹션 제목, 검은 베젤 안에 영역 사이 3px 선, 각 영역 좌상단 「영역 N」 알약 라벨. 영역 콘텐츠(`wallTileContent`)의 배경만 표시(아이콘 없음, 썸네일도 동일). `TODO(API)`: 콘텐츠 썸네일 이미지 URL로 대체. 기존 안내 박스(sync-note)는 뺐다.
- **화면 정보**(섹션 제목 16/700, 구 「영역별 콘텐츠」): 영역마다 테두리 카드(`--border`, `--r-lg`, 카드 사이 8px).
  1. 카드 헤더(버튼 전체 클릭 → 펼치기/접기, 패딩 12/12/14): 1줄 「영역 N」 14/700 `--text` + 우측 chevron(접힘 ↓ / 펼침 ↑), 2줄 썸네일 72×40 · 콘텐츠명 14/600(말줄임 + `title`) · 「연결된 화면 N」 13 `--text-3`. 펼친 카드는 헤더 배경 `--sunken` + 아래 구분선, 접힌 카드는 hover 때만 `--sunken`.
  2. 연결 화면 목록(펼친 카드만, 패딩 8/12/12): 상태 Dot 8px(`.dot.on/.off`, `stb && status==='on'`이면 온라인) · 화면명 13/400 `--text` · 매장명 13/400 `--text-3` 우측 정렬. 행 32px, 구분선 없음, 말줄임 + `title`, 매장명 최대 45% 폭. 8행을 넘으면 카드 안에서 스크롤(`max-height:276px`).
  - 첫 영역만 펼친 채 열림(Drawer 로컬 `areaOpen`).
- **「수정」 텍스트 버튼**(화면 정보 제목 우측, 14/500 파랑): Drawer를 닫고 레이아웃 편집 위저드(`openWallWizard(w)`, 더보기 메뉴 「레이아웃 편집」과 동일)로 전환. 읽기 전용 권한에서는 `perm-lock`으로 숨김.
- **개별 화면 이동·삭제**(2026-12): 화면 행 hover·키보드 focus 시 매장명 자리에 「이동」(Neutral)·「삭제」(Red) 버튼. 「삭제」는 화면 데이터가 아니라 비디오월 영역 연결만 해제한다, 행 배경 `--bg`, 행 높이 32px 유지. 터치(`@media (hover:none)`)는 행 끝 ⋯ 메뉴로 같은 액션. 읽기 전용 권한은 `perm-lock`으로 숨김.
  - 「이동」 → 화면 이동 Dialog: 대상 화면(Dot · 화면명 · 매장명) + 영역 라디오 목록(영역 N · 화면 N개, 현재 영역 비활성). 콘텐츠명·안내 문구는 표시하지 않음. 영역을 고르면 「이동」 활성 → 즉시 이동(추가 확인 없음). `from.ps`에서 빼고 `to.ps`에 추가, `w.cm[pid]`=대상 영역 콘텐츠(`wallTileRef`, 빈 영역이면 비디오월 공통 콘텐츠). 대상 영역을 펼쳐 보여주고 토스트.
  - 「삭제」 → `confirmDialog`(「화면을 영역에서 삭제할까요?」, 본문에 「실제 매장 화면 정보는 삭제되지 않아요」, 위험 버튼 「삭제」). `from.ps`에서 빼고 `w.cm[pid]` 삭제, `p.wall=null`(화면·매장 데이터 유지). 영역의 마지막 화면이면 본문에 빈 영역이 된다는 안내 추가. 비디오월의 마지막 화면 1대는 해제 불가(토스트로 그룹 해제 안내).
  - 공통 후처리 `syncWall`: `w.cells` 재계산 → Drawer 영역 목록·개수 다시 그림 → `renderRail`/`renderList`(화면 관리)·`wallsRefresh`(비디오월 목록).
  - `TODO(API)`: `PATCH /walls/:id/areas`(화면 이동·연결 해제) 응답의 tiles/cm으로 교체. 영역의 모든 화면을 빼면 콘텐츠가 화면 단위(`cm`)로만 저장돼 있어 영역 콘텐츠가 비디오월 공통 콘텐츠로 돌아간다 → 영역 단위 콘텐츠 필드(`area.content_id`) 필요. 연결 해제된 화면의 `content`/편성 상태는 그대로 두므로 서버에서 개별 화면 편성으로 전환하는 규칙 필요.
- **간격**: 미리보기↔화면 정보 28 · 섹션 제목↔첫 카드 12 · 카드 사이 8.
- **하단**: ⋯(40×40) + 「일정 편집」(아이콘 없음).
- 별도 타이포 토큰이 없어 px 값 + 색 토큰(`--text`, `--text-3`)을 쓴다. UI 최소 글자 크기 13px.
- 스타일: `styles.css` 끝 「비디오월 정보 Drawer (.wd-drawer)」 블록.
- `TODO(API)`: 영역당 화면이 많으면 비디오월 상세 응답에 영역별 화면 요약(이름·매장명·연결 상태)을 포함하거나 영역 단위 페이지네이션 필요.

## 18. 비디오월 UI 개편 변경 내용

- 상태 모델을 **온라인 기반(정상/확인 필요) → 방송(송출) 기반(송출 중·종료·미송출)** 으로 전환(편성일정과 통일). `WALLS`에 `broadcast/sd/ed/stime/etime/orient` 추가 + `wallStatus`/`wallPeriodLabel`/`wallTimeLabel` 신설 + 상태 다양화 데모 시드.
- 필터 칩: 송출 상태별(카운트 포함). 리스트 컬럼: **이름·연결 화면(N개)·구성(N×M 배지 + 방향)·기간·시간·상태·⋯**(미리보기·콘텐츠·인라인 버튼 제거, 2026-12 매장 컬럼 → 연결 화면 수로 교체. 검색은 여전히 매장명도 매칭). 그리드 카드: 어두운 레이아웃 썸네일(N×M) + 상태 뱃지 + 이름 + 「연결된 화면 N개」(`w.cells.length`, 매장명은 카드·리스트 모두에서 뺌) + 기간/시간 칩 + ⋯.
- ⋯ 관리 메뉴 통일: 레이아웃 편집·일정 편집·이름 변경·송출 중단/송출하기·삭제. 인라인 [일정 편집]/[레이아웃] 버튼 및 관련 죽은 위임 핸들러 제거.
- **기능 무변경**(생성/편집/일정/이름/삭제 동일), 정보 구조·상태 표현만 개편. `wallCellsHtml`/`wallContentLabel`/`wallTileContent`는 화면 관리 카드·상세 드로어에서 계속 사용(유지).
- 변경 파일: `app/mod-panels.js`(데이터 모델·`renderWallsPage`·⋯메뉴·헤더 주석), `app/styles.css`(`.vw-*` 카드 스타일), `HANDOFF.md`.

## 상품 수정 — 송출 화면 반영 로딩 (`app/mod-products.js` `openDrawer` · `saveLive` · `waitScreenSync`)

- 대상: 수정하는 상품이 **송출 중인 메뉴판**(`liveBoards(p)` — 상품을 쓰는 메뉴판 중 `live>0`)에 포함된 경우만. 신규 등록·미송출 상품은 기존 저장 흐름 그대로.
- 흐름: [저장] → 버튼 `반영 중...` 텍스트(비활성, 로딩 아이콘은 안내 문구에만, 드로어 입력 잠금) + 안내 문구 → ① 저장 API 완료(데이터 반영) → ② **송출 화면 반영 확인 후에만** 성공 Toast `변경사항이 송출 화면에 반영되었습니다.` + 드로어 닫힘.
- 실패: 로딩 종료 → 드로어 하단 오류 안내 + 오류 Toast `변경사항 반영에 실패했습니다. 다시 시도해 주세요.` → [저장] 재활성(재시도 = 같은 payload 재저장).
- TODO(API)
  - `PUT /products/{id}` 응답에 `syncId`(+ 송출 화면 수) 포함.
  - `GET /products/{id}/sync/{syncId}` 폴링 또는 웹소켓 `product.synced` — `pending → done | failed`. 모든 송출 화면(STB) ack 시 `done`, 일부 미반영·타임아웃은 `failed`.
  - 메뉴판 송출 여부: mock `MENU_BOARDS[].live` → 상품 상세 응답의 `liveScreens`로 대체.
- 프로토타입 실패 재현: 콘솔 `window.__PROD_SYNC_FAIL=true`.

## 주문호출관리 시스템 로그인 — SaaS 전용 (`app/order-call-login.html`)

- 진입: 매장 관리 › 매장 상세 › [번호호출] › '수동 입력' 선택 시 노출되는 사이트 링크(`prototype.html` `drawCallTab` `#call-site`) → 새 탭.
- **매장에는 별도 계정·비밀번호가 없다.** (2026-11 변경) 기존 '매장 선택 → 매장 비밀번호' 방식 폐기 → 관리자 개인 계정 로그인 후 매장 선택.
- Step 01 관리자 계정 로그인: [Google로 계속하기](CMS 로그인과 같은 계정 연동, 요청 중 스피너·이메일 로그인 잠금, 미가입 Google 계정은 오류 Toast — 재현 `window.__OCL_GOOGLE_NOACCT=true`) / '또는 이메일로' 구분선 / 이메일 / 비밀번호(보기 토글) / [로그인](둘 다 입력 시 활성, Enter 제출, 요청 중 스피너·입력 잠금).
  - 오류 위치: 이메일 형식·비활성 계정 → 이메일 입력 아래 / 이메일·비밀번호 불일치(401) → 비밀번호 입력 아래.
  - 이메일 형식 오류 → `올바른 이메일 형식으로 입력해 주세요.` / 401 → `이메일 또는 비밀번호가 일치하지 않아요.`(CMS 로그인과 같은 문구) / 비활성 계정 → `비활성화된 계정이에요. 최고관리자에게 계정 상태를 확인해 주세요.` / 그 외 → 오류 Toast.
- Step 02 번호호출 매장 선택: 로그인 계정 카드(이름·역할 배지·이메일·[로그아웃]) / 매장 검색(이름·주소 부분 일치, 결과 1개면 Enter로 선택) / 매장 목록(라디오, 키보드 ↑↓) / [시작하기](매장 선택 전 비활성).
  - 매장 자동 선택 없음(1개뿐이어도 사용자가 직접 선택).
  - '수동 입력'을 쓰지 않는 매장은 `수동 입력 미사용`으로 비활성 노출(기존 규칙 유지).
  - 상태: 조회 중 스켈레톤 / 조회 실패 `매장 목록을 불러오지 못했어요` + [다시 시도] / 접근 가능한 매장 없음 `접근할 수 있는 매장이 없습니다. 관리자에게 매장 접근 권한을 확인해 주세요.` + [다른 계정으로 로그인] / 검색 결과 없음.
- 권한별 목록(서버 필터, 프론트는 받은 목록만 표시): 최고관리자 → 전체 매장 / 관리자·뷰어 → 계정에 연결된 매장(사용자 관리 '담당 매장' 범위 + 매장 관리 담당자 지정). 담당 범위가 '전체 매장'인 관리자는 전체.
  - ⚠️ 뷰어(매장 관리 권한 '없음')도 담당 매장에 한해 번호호출 사용 가능으로 가정 — 정책 확정 필요.
- 진입 이후 Step 03 주문호출 화면(아래 「주문호출 화면」) — 상단 바 연결 상태 · [매장 변경](재로그인 없이 Step 02) · [로그아웃].
- TODO(API)
  - `POST /auth/login {email,password}` — CMS 로그인과 같은 인증 → `{accessToken,user:{id,name,email,role}}`.
  - Google: CMS와 같은 OAuth(`GET /auth/google?redirect=<이 페이지>`) → 콜백에서 accessToken 발급. 미가입 계정 404.
  - `GET /order-call/stores` (Authorization) → `[{id,name,addr,manual}]`. 매장이 많으면 `?q=` 서버 검색으로 전환.
  - `POST /order-call/sessions {storeId}` → 403(권한 회수) 시 Toast 후 목록 재조회.
  - 프로토타입 목업: CMS 링크 클릭 시 localStorage `ss.callStores`(매장·담당자·지역·manual) / `ss.callUsers`(계정·역할·담당 범위) 전달 → API 연동 시 제거.
  - 재현: 목업 계정 비밀번호는 `demo1234` — 그 외 비밀번호·미가입 이메일은 401 · `window.__OCL_LOGIN_FAIL`(서버 오류) · `__OCL_STORES_FAIL`(목록 실패) · `__OCL_START_FORBIDDEN`(시작 403). 데모 계정 버튼(최고관리자/관리자/뷰어/매장 없음)은 프로토타입 전용.
  - 최종 도메인 확정 시 CMS의 표시 주소(복사 버튼은 2026-11 제거)(현재 기존 주소 유지) 교체.

## 주문호출 화면 — Step 03 (`app/order-call-login.html` `renderApp`, 2026-12)

프로세스: **[등록] → 준비중 → [준비완료] = 호출(매장 화면 60초 송출) → 60초 뒤 화면에서만 내림(0:00) → [재호출] / [픽업 완료]**.
기존 「번호 입력 → [호출하기] 즉시 송출」은 등록·호출 2단계로 바뀜. 레이아웃은 2026-12 시안(3열) 기준.

### 화면 구조
- 상단 바(56px): 로고 | 매장명 | `● 연결됨`(초록 점 + 텍스트, 끊기면 빨간 점 `연결 끊김` — 프로토타입은 `navigator.onLine`, TODO(API): 실시간 채널 상태) · 계정 · [매장 변경] · [로그아웃].
- 본문 3열(같은 폭, 간격 20): **주문 번호 입력 | 준비중 N | 준비 완료 N**. 카드 헤더 64px · 제목 20/700(`--text`) + 개수(파랑).
  - 주문 번호 입력: 패딩 24/20 · 입력(56px, placeholder `입력`) + 12px + [등록](56px, 전체 폭). 카드 높이는 내용만큼.
  - 준비중·준비 완료: 화면 높이를 채우고 각자 스크롤. 행 80px · 번호 32/800 · 버튼 48px.
- 1100px 이하: 입력 카드가 위 전체 폭(입력 + [등록] 한 줄), 아래 목록 2열. 640px 이하: 한 줄씩 쌓고 페이지 스크롤(목록 최대 70vh), 로고 숨김.
- 행
  - 준비중(등록 순): 번호 · [취소](=잘못 등록한 번호 삭제, 토스트 [되돌리기]) · [준비완료].
  - 준비 완료(호출 중 → 호출 종료, 각각 최근 호출 순): 번호 · 남은 시간(파랑) · 버튼.
    - 호출 중: 연파랑 배경 · `0:48` 카운트다운 · [픽업 완료].
    - 호출 종료: `0:00`(`--text-3`, 진행 중 파랑 카운트다운과 구분) · [재호출] · [픽업 완료].
  - 픽업 완료한 번호는 목록에서 빠진다(데이터는 `picked`로 보관). 실수 대비 토스트 [되돌리기].
- 목록 헤더 오른쪽 [전체 삭제](2026-12-15, `.oc-clear` 회색 채움 36px · `ocClearAll`): 준비중 전체 / 준비 완료(호출 중·호출 종료) 전체를 목록에서 삭제.
  - 확인창 없이 즉시 삭제(요청 중 버튼 스피너·중복 클릭 방지) → 토스트 「○○ 번호 N개를 모두 삭제했어요.」 + [되돌리기]. 호출 중이던 번호는 매장 화면에서도 내려간다.
  - 되돌리기: 삭제한 번호를 복구. 그 사이 같은 번호가 다시 등록됐으면 그 번호만 제외하고 오류 토스트로 알림. 호출 중이던 번호는 `calledAt` 그대로 복구(60초가 남아 있으면 다시 호출 중으로 표시).
  - 목록이 비었거나 그 목록에 처리 중인 번호가 있으면 비활성.

### 상태 모델
| 저장 status | 화면 | 조건 | 액션 |
|---|---|---|---|
| `waiting` | 준비중 | — | 준비완료(=첫 호출), 취소 |
| `called` | 준비 완료 · 호출 중 | `now - calledAt < 60초` | 픽업 완료 |
| `called` | 준비 완료 · 호출 종료(0:00) | 60초 지남 | 재호출, 픽업 완료 |
| `picked` | (목록에서 빠짐) | — | 없음(재호출 불가) |
- 호출 중/종료는 저장하지 않고 `calledAt`으로 계산(`ocState`) → 번호마다 타이머가 독립이고, 새로고침해도 남은 시간이 이어진다. 0.5초 tick은 표시 갱신만 한다.
- 재호출 = 같은 레코드의 `calledAt=now`, `callCount+1` (새 레코드 없음). 호출 횟수는 행 `aria-label`에만 노출(시안에 표시 자리 없음).
- 레코드: `{id,no,status,createdAt,calledAt,callCount,pickedAt}`.

### 예외 처리
- 등록: 숫자만(입력 중 숫자 외 문자 제거), 최대 4자리, Enter로 등록, 등록 후 입력 비우고 포커스 유지. 같은 번호가 준비중/호출 중/호출 종료로 있으면 막고 입력 아래 오류 + 해당 행 강조·스크롤. 픽업 완료된 번호는 다시 등록 가능(새 레코드).
- 중복 클릭: 번호별 요청 진행 중(`oc.pending`)이면 무시, 그 행 버튼 비활성 + 누른 버튼에 스피너. 실행 직전 상태 재확인(호출 중에 재호출 → 오류 토스트).
- 목록 조회 실패: 두 목록에 오류 + [다시 시도].
- 프로토타입 보관: 번호 = localStorage `ss.orderCall.<storeId>`(첫 진입 시 상태별 데모 번호 `ocSeed`), 세션 = sessionStorage `ss.ocSession`(새로고침 시 Step 03으로 복귀). 송출 시간 데모 단축: `window.__OCL_CALL_SEC=10`.

### TODO(API)
- `GET /order-call/stores/:id/numbers` → 목록 + `serverNow`(시계 오차 보정, `ocNow`).
- `POST /order-call/stores/:id/numbers {no}` → 409 = 중복(준비중·호출 중·호출 종료).
- `POST /order-call/numbers/:id/call` · `/recall` → 서버가 `calledAt`(서버 시각)·`callCount` 갱신 + 매장 화면 송출(푸시). 호출 중 recall은 409.
- `POST /order-call/numbers/:id/pickup` → 호출 중이면 화면에서 즉시 내림. `DELETE /order-call/numbers/:id`(준비중만). 되돌리기는 각각 복구 API 필요(또는 지연 커밋).
- 60초 송출 종료는 서버/디스플레이가 `calledAt` 기준으로 처리. 이 페이지는 남은 시간을 표시만 한다.
- 다른 기기·탭에서 바뀐 상태 반영(폴링 또는 실시간 구독)은 미구현.
- 전체 삭제: 일괄 삭제 API 필요(예: `DELETE /order-call/stores/:id/numbers?list=waiting|ready`). 호출 중 번호는 매장 화면에서 즉시 내림. 되돌리기는 복구 API(또는 지연 커밋) 필요.

### 미확정 정책 (기획 확인 필요)
- 준비 완료 [전체 삭제]가 레코드 삭제인지, 일괄 픽업 완료(`picked`, 이력 보관)인지 — 프로토타입은 목록에서 삭제.
- 픽업 완료 처리를 어떤 화면/주체가 하는지 — 지금은 준비완료 행의 [픽업 완료] 버튼(호출 중·호출 종료 모두 가능). 호출 중에 픽업 완료하면 화면에서 바로 내림.
- 픽업 완료 번호를 목록에서 언제 지우는지(영업 종료 시 초기화 / N분 후 자동 정리 등) — 지금은 계속 쌓이고 그룹을 접을 수 있음.
- 번호 형식(자릿수·문자 포함 여부) — 지금은 숫자 1~4자리.
- 호출 종료된 번호와 같은 번호를 새로 등록하려 할 때 — 지금은 막고 재호출을 안내.
- 재호출 횟수 제한 · 매장 화면에 동시에 보여줄 수 있는 최대 번호 수.

## 번호호출 위젯 — 매장 설정 안내 (`app/mod-products.js` `callStoreGuideHtml` · `openStoreCallSetup`, `app/prototype.html` `sCallGuide`)
- 에디터 위젯 패널 [대기/호출] 탭 상단에 항상 안내 노출: "매장 번호호출 설정이 필요해요." + [매장 번호호출 설정하기]. 위젯 추가는 막지 않는다.
- 에디터는 신규 템플릿 제작으로도 진입하므로 **매장 조회·추론·자동 선택을 하지 않는다**(템플릿↔매장 연결 전제 없음).
- 버튼 → 매장 관리를 **새 탭**으로 연다(편집 중 템플릿 유지). 프로토타입은 `prototype.html#stores-call`, 실서비스는 `/stores?guide=call` 같은 쿼리로 대체(TODO(API)).
- `#stores-call` 진입 시 목록 로딩 후 **번호호출 설정 방법 안내 모달**(`openCallSetupGuide`) 1회 자동 노출 — 날씨 위젯 '화면 위치 설정 방법' 모달과 같은 HTML/CSS 일러스트 모션(영상 파일 없음) + 3단계(매장 선택 → 번호호출 켜기 → 호출 방식 확인 후 등록). 배너의 [설정 방법 보기]로 다시 열 수 있다. 단계 시각은 `CALL_GUIDE_STEPS`, 매장 관리/번호호출 탭 UI가 바뀌면 `cgmWorldHtml` 마크업도 맞출 것.
- `#stores-call` 진입 시 매장 목록 상단 안내 배너(닫기 가능) → 행 클릭 시 매장 상세 Drawer가 **[번호호출] 탭**으로 열림. 배너 닫기·다른 메뉴 이동 시 해제(`showPage`).
- 최고관리자 등 다매장 사용자도 같은 흐름(목록에서 직접 매장 선택). 매장 편집 권한이 없으면 기존 Drawer 읽기 전용 처리 그대로.
- 함께 수정: `LoadUX.pageGate` 지연 재렌더가 다른 페이지로 이동한 뒤에도 대시보드로 덮어쓰던 문제 → `curPage===key`일 때만 재렌더(딥링크 진입 시 발생).

## 대기/호출 위젯 프리셋 패널 — 이미지 카드 (`app/mod-products.js` `CALL_LAYOUTS` · `CALL_FIXED`, `uploads/call-presets/`)
- 에디터 위젯 패널 [대기/호출] 탭: 카드 타이틀·설명 제거, 디자인 이미지만 2열 카드(`.wcall-lib` / `.wcall-card`, 높이 100 · 배경 #E8EAEE)로 노출. 이름은 `aria-label`·hover 툴팁으로만 제공.
- 기본 레이아웃 4종(기본 A~D = grid · ticket · feature · pickup): 카드는 이미지(`thumb`), 클릭 시 기존처럼 HTML 렌더 위젯 추가(Light/Dark 전환 유지).
- 브랜드 테마 8종(가로 A·B / 세로 A·B / 전체 A~D): 이미지 그대로 캔버스에 배치(테마 선택 없음). 기존 `brand-01`(call-theme-01.png)은 패널에서 제거.
- TODO(디자인): 브랜드 테마 이미지는 썸네일 해상도(약 270~570px) — 캔버스·송출용 고해상도 원본으로 교체 필요. 실서비스는 테마 목록·이미지를 서버(브랜드별 제공 테마)에서 조회(TODO(API)).
- 날씨 위젯 탭도 같은 이미지 카드로 변경(`WEATHER_STYLES[].thumb`, `uploads/weather-presets/weather-a.png` · `weather-b.png`). 타이틀·설명 제거, 상단 안내 문구는 유지. 클릭 시 기존 렌더 위젯 추가(위치는 화면 단위 관리 그대로).
- 메뉴·뉴스 탭도 타이틀·설명 제거, 같은 2열 카드(`.wcall-card`). 디자인 이미지가 없어 기존 축소 프리뷰(`stylePv` · `widgetInnerHtml`)를 카드 안에 표시 — 이미지 시안이 오면 날씨처럼 `thumb`로 교체. 이름은 `aria-label`·hover 툴팁. 4개 탭 모두 상단 안내 문구는 유지(대기/호출은 매장 설정 안내).
- 메뉴 위젯 상세 패널 [스타일] › 메뉴 스타일 카드(`.mn-style`)도 타입명 제거 — 미리보기만 노출, 선택 표시(파란 테두리)·`aria-pressed`·툴팁으로 구분.

## 대기/호출 위젯 — 번호 미송출 화면 설정 (`app/mod-products.js` `callIdleSecHtml` · `renderCallPanel`, `app/styles.css` `.cw-idle-*`)
- 브랜드 테마(`o.fixed`) 위젯 속성 패널에서만 [테마 스타일] 아래에 노출. 기본 레이아웃(Light/Dark)에는 없음.
- [테마 스타일] 섹션도 같은 형식: 타이틀 → 안내 문구 「해당 스타일은 색상, 스타일을 변경할 수 없어요.」(13, `--text-3`) → 미리보기. 안내 문구는 미리보기 아래가 아니라 타이틀 바로 아래.
- 의미: 대기·호출 번호가 하나도 없을 때 위젯 자리에 대신 재생할 콘텐츠(고객사 요청).
- 미선택: 16:9 점선 박스 「+ 콘텐츠 선택」. 선택 후: 16:9 썸네일 → 이름(14/600) → 「유형 · 길이」(13, `재생목록 · 00:58` / `동영상 · 00:30` / `이미지`) → [콘텐츠 변경] 전체 폭 버튼.
- 선택 모달: 기존 `openAssetPicker`(분할 영역과 같은 모달) 재사용. 새 옵션 `tabs:['lib','pl']`, `types:['image','video']`로 템플릿 탭·웹 URL 제외. 옵션을 안 주는 기존 호출(편성·비디오월·분할)은 동작 그대로.
- 저장 값: `o.idleRef` = `'L:<id>'`(이미지·동영상) | `'P:<id>'`(재생목록) | 없음. 실행취소·복제에 포함.
- 선택했던 콘텐츠가 삭제된 경우: 경고 썸네일 + 「콘텐츠를 찾을 수 없어요」 + [콘텐츠 변경].
- TODO(API): 템플릿 저장 시 위젯 속성으로 `idleRef` 저장. 셋탑은 번호 0개 → 이 콘텐츠 재생, 번호 발생 → 즉시 위젯으로 복귀. 재생목록은 끝나면 반복으로 가정(정책 확인 필요).
- 미정: 선택 해제(비우기) 동작은 시안에 없어 넣지 않음. 프리뷰·캔버스에서 미송출 상태를 보여주는 기능도 없음.

## 로그인 좌측 — 매장 메뉴보드 비주얼 (`app/prototype.html` `.auth-scene` · `app/styles.css` `.auth-brand` / `.auth-screen`)
- 좌측 패널 전체를 실제 매장 장면으로 채우고, 로고·헤드라인·설명·운영 지표는 그 위에 오버레이(하단 정렬). 하단 블랙 그라데이션 = 패널 하단 36.7%, 투명도 0→1(시안 실측), 설명·지표 라벨 #BEBEBE. 우측 로그인 영역은 변경 없음.
- 에셋(`uploads/login/`, Figma AI 생성 — 원본 Figma 파일 URlJcOw8r1vf1CC1wYrlrd):
  - `store-scene.jpg` 960×1280(1x) · `store-scene@2x.jpg` 1920×2560(2x, `srcset`/`sizes="max(44vw, 75vh)"`로 DPR에 따라 선택) — 카페 내부(블루·네이비·쿨그레이 톤, 브랜드 블루 #3B66F1과 조화), 벽걸이 디스플레이(화면은 꺼진 상태로 생성)
    ⚠️ 2x 파일은 생성 원본(960×1280)을 Lanczos 2배 + 언샤프 마스크로 만든 것 — 진짜 고해상 디테일은 아님. 생성 도구(Figma AI) 출력 상한이 960×1280.
  - `board-drinks.jpg` · `board-promo.jpg` 1536×864 — 디스플레이에 얹는 메뉴/프로모션 슬라이드 배경
- 디스플레이 콘텐츠는 HTML(`.auth-screen .slide`) — 메뉴·가격 텍스트가 선명하고 문구 교체가 쉬움. 2장 6초 간격 교차 전환(CSS 애니메이션). `prefers-reduced-motion`이면 첫 장 고정.
- 크롭: `.auth-scene`을 이미지 비율(3:4)로 두고 `width:max(100cqw,75cqh)`로 패널을 덮음(= object-fit:cover). 가로 중앙·세로 30% 기준이라 디스플레이가 잘리지 않음. 디스플레이 좌표는 이미지 기준 %(x283·y189·396×223 / 960×1280) — **이미지를 교체하면 좌표도 다시 측정**.
- 실패 처리: 장면 이미지 `onerror` → 장면 전체 숨김(네이비 배경 + 텍스트만). 모바일(≤1100px)은 패널이 숨겨지고 이미지는 `loading="lazy"`라 받지 않음.
- TODO(디자인): 장면 이미지 실제 해상도 960×1280 — 확정 시 AI 업스케일(Topaz/Real-ESRGAN 등) 또는 고해상 원본으로 `store-scene@2x.jpg`(1920×2560 이상)만 교체하면 됨(좌표·코드 변경 없음).

## 19. 송출 대상 선택 Modal — 듀얼 리스트 (`app/mod-panels.js` `openScopePicker`)

- **데이터·저장 형식 변경 없음.** 선택은 기존처럼 화면 ID Set(`selSet`)이고, [적용] 시 `selToScopes()`로 `scopes`에 반영된다(서버 payload 동일).
- 하단의 선택 항목 칩 나열을 제거하고 모달 한 장을 좌·우로 나눔(너비 1080px, 높이 고정, 좌·우 목록만 각각 스크롤):
  - 좌측 약 62%(`.scope-left`): 기존 선택 목록 — 전체/미지정/지역→매장→화면/그룹, 검색, 매장 단위·개별 선택, Indeterminate, 접기/펼치기, 화면 상태 점.
  - 우측 약 38%(`.scope-right`, `renderSel`): 선택된 화면 — 제목 줄에 `N개` + 오른쪽 끝 [전체 해제](텍스트 버튼 `#sr-clear`, 0개면 비활성, 실행 취소), 선택 화면만 검색, 매장별 그룹(선택 수, 일부면 `선택/전체`), 접기/펼치기(매장 3곳 이하면 기본 펼침).
    해제는 매장 그룹 ×(`data-sdrms`: 그 매장 선택 전체, 실행 취소)와 화면 ×(`data-sdrm`: 화면 1개)가 같은 아이콘 버튼(`.sd-rm`)이며 aria-label·title로 범위를 구분.
  - 검색창 2개(좌 `#scope-q` · 우 `#sd-q`)는 공통 `attachSearchUX` 사용(2026-12-17): 검색어가 있으면 입력창 우측 X(지우기) · Esc 초기화 · 280ms 디바운스.
  - 하단 고정 액션 바(`#scope-foot`): 선택 개수 · [취소] · [적용]. [적용]은 0개여도 활성(대상 없이 저장 허용, 2026-12-17). `state.live=true`로 열고 0개로 완료하면 `confirmSaveNoTarget()` 확인 얼럿을 먼저 띄운다(편집기 [저장]과 같은 얼럿: "송출 대상 없이 저장할까요?" · 취소/저장).
- 매장 행: 선택 개수 표시(일부 선택 = `선택 / 전체`). 매장명 뒤 '전체' 접미사·설명 문구 제거.
- 다른 편성표에서 송출 중인 화면(2026-12-22, §22): 선택을 막지 않는다. 하단 개수 옆에만 「다른 편성 송출 중 N개」를 표시한다(화면 행 태그는 2026-12-22 사용자 요청으로 제거).
  옵션 `state.selfId`(편집 중인 편성표 id, 자기 자신은 표시 제외) · `state.beforeApply(next, apply)`([적용] 전 확인 훅, 목록 Drawer에서 `moveCheck` 연결. [취소]하면 Modal과 선택 유지).
- 검색: 지역 구분 없는 매장 평면 목록 30곳씩 페이지. 일괄 선택은 결과 요약 줄 오른쪽 텍스트 버튼 [검색 결과 전체 선택/해제] 하나(페이지 단위 선택은 2026-12 제거). 검색어 없을 때 지역 내 매장은 40곳씩 [더 보기].
  - 검색 범위(2026-12-15): **매장명 · 화면명**만. 지역명·그룹명은 검색하지 않는다(검색 중에는 그룹 섹션 숨김). 안내 문구 「매장 · 화면명 검색」.
    | 규칙 | 내용 |
    |---|---|
    | 일치 기준별 섹션 | [매장 N] 매장명 일치(보조 줄 지역명, 강조 없음) → [화면 N] 화면명 일치 + 소속 매장 |
    | 유형 칩 | [전체 N][매장][화면] + 결과 개수(`.chip`, `data-qtype`). 한쪽만 결과가 있으면 칩 숨기고 전체 목록 |
    | 전체 탭 | 섹션마다 5개 미리보기 + [○○ 결과 N개 모두 보기](해당 칩으로 이동). 유형 탭은 매장 30곳씩 페이지 · 화면 30개씩 [더 보기] |
    | 중복 | 매장 결과와 화면 결과에 같은 화면이 겹쳐도 선택은 화면 ID 하나(`selSet`) → 체크 상태 동기화 |
    | 요약·일괄 선택 | 「화면 N개 · 중복 제외」 + [검색 결과 전체 선택/해제](탭과 무관하게 같은 문구) — 현재 탭 결과의 고유 화면 합집합(`qSelIds`) |
    | 강조 | 일치한 이름만 `.sd-hl` 강조 |
  - 검색어를 바꾸면 유형 칩은 [전체]로 초기화. TODO(API): 화면 수가 많으면 서버 검색(`q`)으로 전환하고 유형별 개수도 응답으로 받기.
- 텍스트 버튼(`.scope-textbtn`): 배경·테두리 없는 Primary 텍스트 — 보조 일괄 액션(검색 결과 전체 선택, 전체 해제)에만 사용.
- 좌·우 목록과 개수는 `sync()` 한 곳에서 함께 갱신. 화면 조회는 `PM`(id→화면 Map)으로 대량 선택 시에도 즉시 처리.
- 삭제된 CSS: `.scope-foot-sel/label/chips/empty/dup/act`, `.scope-chip-wrap`, `.scope-chip*`, `.scope-more`. `.scope-chip-nav`는 편집기 상단 대상 칩에서 계속 사용.
- 디자인 정리(2026-12): 좌측에 영역 제목 '화면 목록' 추가(우측 '선택된 화면'과 같은 규격), 중복 라벨 '전체 화면' 섹션 제목 제거.
  행 그리드를 [펼침][체크][상태 점][이름][개수]로 통일하고 계층당 24px 들여쓰기(`.slv1`·`.slv2`), 지역 머리에는 체크 폭 빈 칸(`.scope-ck-sp`)을 둬 이름 시작선을 맞춤.
  좌·우 개수 표기는 `cntHtml()` 하나로 통일. 스타일은 `styles.css` 맨 아래 '송출 대상 선택 Modal (openScopePicker)' 블록 한 곳에 모으고 흩어져 있던 이전 규칙(미사용 `.scope-row`·`.scope-tabs` 등 포함)은 삭제.
- 편성표 편집기 상단 송출 대상 요약(`renderProgTargets`): [아이콘] 송출 대상 · `N개 화면`(Primary) · [대상 변경] 한 줄, 높이 52px 고정. 대상 칩 나열·칩별 제외(×)를 없애고 상세 구성 확인·수정은 대상 선택 Modal로 일원화. 대상이 없으면 '선택한 화면 없음' + [화면 선택하기] + 안내 문구.
  삭제: `wireChipScroller`·`CHEV_L/R`·`scopeKey`, CSS `.sc-tg-scroller/chips/chip*`·`.scope-chip-nav`·`.sc-targets .chip*` 등.

## 20. 편성표 편집기 디자인 정리 (`#screen-schedule`, 2026-12)

- **기능·로직 변경 없음.** 마크업 변경은 2곳뿐: 캘린더 헤더 요일을 `<span class="w">`로 감쌈(`renderProgCal`), 송출 대상 요약에서 안내 문구를 버튼 앞으로 이동(버튼 오른쪽 끝 정렬).
- 스타일은 `styles.css` 맨 아래 '편성표 편집기 (#screen-schedule) — 디자인 정리' 블록 한 곳. 모든 규칙을 `#screen-schedule` 아래로 한정해 `.seg`·`.day-chip`·`.asset-field` 등 다른 화면(비디오월 위저드 등)과 공유하는 컴포넌트에 영향 없음.
- 기준값: 가로 여백 24px · 헤더 64px · 송출 대상 52px · 캘린더 툴바 컨트롤 32px · 패널 입력 36px · 페이지 액션 버튼 40px · 패널 필드 간격 24px · 라벨→입력 8px.
- 송출 대상 상세 Drawer(`openTargetDrawer`, 목록의 송출 대상 셀): 조회 전용. 편성표명 / 검색(화면명·매장명, 일치 글자 강조) / `화면 N` / 매장별 그룹(매장 1곳이어도 그룹, 접기·펼치기, 3곳 이하면 기본 펼침) / [송출 화면 변경](Primary 44px, 송출 대상 선택 Modal 열기). 매장 범위 칩과 화면 행의 매장명 반복은 제거. 선택 Modal 우측 목록과 같은 `.sd-*` 컴포넌트 사용(해제 ×는 없음).

## 21. 재생목록 에디터 — 라이브러리 탐색 (`#screen-pledit`, 2026-12)
구조: 데이터 유형 탭(템플릿·콘텐츠) → 검색 → 폴더 Dropdown → (콘텐츠만) 전체·이미지·동영상·URL 칩 → 목록. 전체 레이아웃·우측 재생 순서·시간 계산·저장은 그대로.

### 파일/함수
- `app/prototype.html` `drawPleLib()`(헤더 영역: 탭·검색 placeholder·폴더·칩·업로드 노출) / `drawPleItems()`(목록·Empty State). 검색·칩·폴더 변경은 좌측만 다시 그리고 `pleDraft.items`는 건드리지 않는다.
- 상태 `pleKind`('content'|'tpl'), `pleNav[kind]={q,folder}` — 유형별로 검색어·폴더를 따로 기억. `pleType`은 콘텐츠 유형 칩.
- **공용 폴더 Dropdown** `folderDdHtml(id,fs,cur)` / `folderDdOpen(anchor,fs,onPick)` (공통 폴더 엔진 옆). 에디터 그래픽 패널(`mod-products.js` `renderGraphicLib`)과 재생목록이 같은 함수를 쓴다. 메뉴는 `fFlat` 트리 순서 + `fIndent` 들여쓰기. 배경 설정 패널(`renderBgPanel`)은 아직 자체 마크업.
- 유형 탭은 에디터 그래픽 패널과 같은 `.wtabs.gph-tabs`.

### 데이터
- 템플릿: `MY_TPLS` + 폴더 `MY_FOLDERS`(템플릿 관리 '내 템플릿'). 콘텐츠: `LIB`(업로드 실패 제외) + 폴더 `LIB_FOLDERS`(콘텐츠 관리). 별도 재생목록용 폴더 없음.
- 폴더 조회 범위: 에디터와 같이 **선택 폴더에 직접 속한 항목만**(하위 폴더 항목 미포함). 관리 페이지 레일은 하위 포함(`fDescIds`)이라 다르다.
- 재생목록 항목: 콘텐츠는 `{c:<LIB id>}`, 템플릿은 `{c:'T:<템플릿 id>'}`. 해석은 `plItemOf(id)`(템플릿은 `type:'template'`, 기본 10초). 재생 순서 행 보조 문구 「템플릿」.
- `TODO(API)`: 템플릿·콘텐츠 목록/폴더 조회 GET(유형별 최초 1회 스켈레톤 `__pleKindSeen` 자리), 오류 시 공통 토스트(`toast(...,{err:true})`). 저장 payload 항목에 `kind`+`id`.

### UI 정리
- 즉시 업로드는 콘텐츠 탭에서만 보인다(템플릿 탭에서는 자리만 유지해 탭 위치 고정). 업로드 후 콘텐츠 폴더를 '전체 폴더'로 돌려 새 항목이 보이게 함. 업로드 로직은 기존 그대로.
- 라이브러리 하단 안내 문구(「콘텐츠를 오른쪽 목록으로 끌어다 놓거나…」) 제거 — 우측 Empty State와 중복.
- Empty State: 검색 결과 없음 `searchEmptyHtml`(초기화 버튼) / 빈 폴더 「이 폴더는 비어 있어요」 / 칩 조건 「조건에 맞는 항목이 없어요」 / 데이터 없음 「템플릿이 없어요」·「콘텐츠가 없어요」.

### 21-1. 디자인 정리 (2026-12)
- 스타일은 `styles.css` 맨 아래 '재생목록 에디터 (#screen-pledit) — 디자인 정리' 블록 한 곳. 모든 규칙을 `#screen-pledit` 아래로 한정해 `.wtabs`·`.chip`·`.bg-folder-dd`·`.dur-ctl` 원본(에디터 등 다른 화면)에는 영향 없음.
- 기준값: 헤더 64px(좌 16 · 우 24) · 헤더 버튼 36px · 섹션 제목(라이브러리·재생 순서) 15/700 · 유형 탭 40px · 검색 Input = 폴더 Dropdown 40px(`--ple-ctl-h`) · 유형 칩 28px · 라이브러리 좌우 16 · 카드 간격 12 · 재생 행 최소 64px(썸네일 64×36, 행 간격 8).
- 개수·총 재생 시간(`#ple-total`, 「항목 N개 · 재생시간 m:ss」)과 반복 재생 토글은 재생 순서 제목 줄 우측 한 곳에만(상단 헤더에는 이동·재생목록명·미리보기·저장만). 기존 제목 옆 요약(`#ple-count`)과 안내 문구(`#ple-hint`)는 제거.
- 재생 시간: 프리셋은 회색 바탕 세그먼트(`.dur-quick`, 「5초」…「30초」)로 묶고, 현재 값과 같은 프리셋에 `.on`(직접 입력·＋/−로 값이 바뀌어도 다시 그릴 때 동기화). 입력값은 굵게 표시하지 않아 강조는 선택 프리셋 하나뿐. 프리셋·입력·「초」를 `.dur-group` 하나로 묶음.
- 재생 행 텍스트는 2줄: 이름(14/600) / 유형·원본 길이(13, `--text-3`).
- 미리보기 모달(`#ple-preview` → `openModal`): 헤더 `.modal-head.pv-head` 한 줄(제목·총 재생시간 좌 / 배속 `.seg` 우 / 닫기 우상단), 폭 720px, 본문 `.pv-body`. 스타일은 `styles.css` 맨 아래 '재생목록 미리보기 모달' 블록(공용 `.modal-head` 원본은 그대로).

### 21-1a. 라이브러리 패널 상단 구성 (2026-12)
- 「라이브러리」 제목 줄을 없애고 템플릿/콘텐츠 탭(48px)을 패널 맨 위에 둔다.
- 탭 아래에 전체 너비 「업로드」 버튼(구 「＋ 즉시 업로드」, `btn-tonal` + `--blue-100` 배경, 40px). 콘텐츠 전용이라 템플릿 탭에서는 `hidden`(탭 아래라 탭 위치는 흔들리지 않음).
- 그 아래 순서는 그대로: 검색 → 폴더 → (콘텐츠만) 유형 칩 → 목록. 빈 상태 문구 「업로드로 추가해보세요.」

### 21-2. 폴더 선택 메뉴 — 트리형 표시 (2026-12)
재생목록 라이브러리(템플릿·콘텐츠)와 에디터 그래픽 패널이 함께 쓰는 `folderDdOpen(anchor,fs,onPick,opts)`의 메뉴를 관리 페이지 폴더 트리(`.fr-item`)와 같은 행으로 바꿨다(`.menu-pop.fd-pop`).
- 행: 폴더 아이콘 · 폴더명(14/600, 말줄임). 항목 수는 표시하지 않는다. 높이 36px, 뎁스마다 왼쪽 16px 들여쓰기(1뎁스 8 / 2뎁스 24 / 3뎁스 40). 선택 행 `--blue-50` 배경 + 파란 글자·아이콘, hover `--sunken`.
- 첫 행 「전체 콘텐츠」/「전체 템플릿」(에디터는 「전체 콘텐츠」). 드롭다운 버튼 라벨(「전체 폴더」/폴더명)은 그대로.
- `opts`: `cur`(선택 폴더) · `allLabel`. 조회 범위는 선택 폴더에 직접 속한 항목만(관리 페이지는 하위 폴더 포함).
- 메뉴 최대 높이 `min(340px,62vh)`(약 8.5행) — 폴더가 많으면 메뉴 안에서 스크롤, 마지막 행이 반쯤 잘려 스크롤이 있음을 알 수 있다. 선택 폴더가 아래쪽에 있으면 열 때 그 위치로 스크롤.
- 기존 `fIndent`(공백 + 「└」 들여쓰기 텍스트)는 쓰는 곳이 없어져 삭제.

## 화면 상세 Drawer — [설정] 탭: 화면 음량 (`app/mod-panels.js` `openPanelDrawer` · `app/styles.css` `.vol-*`)
- 탭 이름 [위치] → [설정]. 탭 안 순서: 화면 위치 설정 → 구분선 → 화면 음량. [취소]/[저장]은 두 섹션 공통.
- 섹션 구분: 드로어 좌우 끝까지 닿는 12px `--bg` 띠(`.set-divider`). 음량 숫자 칸(64×32)은 슬라이더 아래 줄 오른쪽 정렬.
- 위치 섹션: 상단 「위치가 설정되지 않은 화면이에요」 경고 제거, 매장 주소 없음 문구 「등록된 매장 주소가 없어요. 직접 입력으로 위치를 설정해주세요.」(시안 기준).
- 음량 UI: 스피커 버튼(음소거 토글) + 슬라이더(`.ui-slider`, 0~100) + 숫자 입력(`.slider-val`). 음소거 시 버튼 레드 톤, 숫자 칸 「음소거」, 슬라이더 회색. 음소거 중 슬라이더를 움직이거나 숫자를 입력하면 음소거 해제. 0에서 음소거 해제하면 50으로 복귀.
- 셋탑 상태(미연결·오프라인) 안내 문구는 두지 않음(사용자 결정). 상태 안내는 저장 토스트에서만.
- 저장 규칙: 위치를 한 번도 설정하지 않은 화면은 직접 입력을 비워둔 채로 음량만 저장 가능(위치는 미설정 유지). 지역만 고르고 동·읍·면을 비우면 기존처럼 오류.
- 저장 안내: 실제 적용 위치가 바뀌면 위치 안내, 음량만 바뀌면 「화면 음량을 저장했어요. 셋탑에 바로 적용돼요.」(미연결·오프라인은 「…셋탑이 연결되면 적용돼요.」).
- 뷰어 권한: 슬라이더·입력·버튼 모두 비활성, 푸터 숨김(기존 `ro-foot`).
- 미정: 기본 음량 50은 임시값(서버 기본값 확인). 음량 범위 0~100은 셋탑 플레이어 볼륨 API 범위에 맞춰 조정 필요.

## 22. 송출 중 화면의 편성 대상 변경 (`app/mod-panels.js` `moveCheck` · `runMove`, 2026-12-22)

**이전 상태**: 프로토타입에는 「다른 편성표가 송출 중인 화면은 선택 불가」 로직이 없었다. `openScopePicker`가 제외하는 화면은 `SCHEDULABLE`(비디오월 화면 제외)뿐이고, 같은 화면을 여러 편성표가 함께 송출하는 것도 막지 않았다. 그래서 막는 로직을 푸는 대신 아래 정책을 새로 넣었다.

**정책**
- 한 화면은 **송출 중**(`progStatus().k==='live'`) 편성표 하나에서만 송출한다. 미송출(`-`)·종료 편성표는 충돌로 보지 않는다.
- 다른 편성표가 송출 중인 화면도 선택할 수 있다. 실제 송출에 반영되는 시점에만 확인 얼럿을 띄운다.
  확인 시점: 편집기 [송출하기] · 송출 중 편성표 편집기 [저장] · 목록 ⋯ [송출하기] · 목록 Drawer [송출 화면 변경](송출 중 편성표).
- 미송출로 저장할 때는 옮기지 않는다(옮기면 그 화면이 아무 편성도 송출하지 않게 됨). 나중에 송출할 때 같은 확인을 거친다.
- [취소]: 아무것도 바꾸지 않는다. 편집기 입력·선택, 선택 Modal의 선택이 그대로 남는다.
- 확인([송출하기]·[변경]·[N개 화면 변경]): 기존 편성표의 `scopes`에서 그 화면만 빼고 이 편성표에 반영한다. 기존 편성표의 이름·일정(blocks)·콘텐츠·기간·반복·다른 송출 대상은 바꾸지 않는다.
- 기존 편성표에 남는 화면이 없으면 그 편성표는 `broadcast=false`(미송출)로 전환한다(대상 없는 '송출 중'을 두지 않는 §3 규칙과 같음). 완료 후 토스트로 알린다(「남은 화면이 없어 '편성표명' 송출을 중단했어요.」).
- 한 화면이 송출 중 편성표 여러 개에 함께 들어 있는 비정상 데이터는 그 편성표 모두에서 뺀다(얼럿 문구는 일반 경우와 같음).

**화면 문구** (2026-12-23 확정, 본문은 두 경로 공통 · 얼럿 클래스 `.mv-modal`: 폭 440 · 여백 28 · 제목 20px · 본문 15px/1.55 · 버튼 좌우 22px · 확인 버튼 빨간색 `btn-danger`)
| 호출 경로 | 선택한 화면 | 제목 | 본문 | 버튼 |
|---|---|---|---|---|
| 송출 화면 변경 | 여러 개 · 모두 송출 중 | 송출 화면을 변경할까요? | 선택한 **N개 화면**에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [N개 화면 변경] |
| 송출 화면 변경 | 여러 개 · 일부만 송출 중 | 송출 화면을 변경할까요? | 선택한 **N개 화면 중 M개 화면**에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [변경] |
| 송출 화면 변경 | 1개 | 송출 화면을 변경할까요? | 선택한 화면에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [변경] |
| [송출하기] 클릭 | 여러 개 · 모두 송출 중 | 기존 일정을 변경하고 송출할까요? | 선택한 **N개 화면**에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [송출하기] |
| [송출하기] 클릭 | 여러 개 · 일부만 송출 중 | 기존 일정을 변경하고 송출할까요? | 선택한 **N개 화면 중 M개 화면**에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [송출하기] |
| [송출하기] 클릭 | 1개 | 기존 일정을 변경하고 송출할까요? | 선택한 화면에 다른 일정이 송출 중이에요.<br>변경하면 기존 일정에서 즉시 제외되고, 새 일정이 송출돼요. | [취소] [송출하기] |
- N = 선택한 전체 화면 수, M = 그중 다른 편성표가 송출 중인 화면 수(개수 부분은 굵게, `.mv-em`). 두 문장 사이는 줄바꿈.
- [송출하기] 클릭 = 편집기 [송출하기]·목록 ⋯ [송출하기]. 송출 화면 변경 = 목록 Drawer [송출 화면 변경]·송출 중 편성표 편집기 [저장]. `moveCheck`의 `send`로 구분한다.
- 신규·기존 편성표 모두 '새 일정'으로 쓴다.
- 확인하는 동안 기존 편성표가 바뀌어 다시 띄우는 얼럿은 본문 앞에 「확인하는 동안 다른 편성일정이 변경돼 대상 화면을 다시 계산했어요.」(`.mv-notice`)를 붙인다.
- 화면 이름은 쓰지 않고 개수만 쓴다. 편집기 상단 요약에 「다른 편성일정에서 송출 중인 화면 N개 포함」, 완료 토스트 끝에 「다른 편성일정에서 N개 화면을 옮겨 왔어요.」.
- `confirmDialog`에 선택 옵션 `cls`·`width`를 추가했다(기본값이면 다른 확인 얼럿은 그대로).

**함수**
| 함수 | 역할 |
|---|---|
| `liveOwners(selfId)` | 화면 id → 그 화면을 송출 중인 다른 편성표 목록 |
| `movedIds(prog)` | 이 편성표 화면 중 다른 편성표가 송출 중인 화면 |
| `progMovePlan(prog)` | 옮기기 계획 계산(데이터 변경 없음): `total`, `moved`, `changes[{prog, ids, scopes, sig, emptied}]` |
| `scopesWithout(scopes, drop)` | 기존 편성표 scopes에서 화면만 뺀 결과. 겹치지 않는 범위는 그대로, 겹치는 매장·그룹·미지정은 남은 개별 화면으로, 전체는 미지정·매장 단위로 풀어 쓴다 |
| `moveCheck(prog, send, commit, recheck)` | 옮길 화면이 없으면 바로 `commit(plan)`, 있으면 확인 얼럿. `send`: [송출하기] 클릭이면 `true`, 송출 화면 변경이면 `false`(문구 구분) |
| `runMove(plan, send, commit)` | 얼럿 확인 후 반영(아래) |
| `progCommitData(broadcast)` | 저장·송출 후 상태가 반영된 편성표 계산(`commitProgram`에서 분리, [저장] 전 송출 중 여부 판단에 같이 사용) |

**반영 순서(`runMove`)** — 기존 편성표에서 먼저 지우고 새 편성표 등록에 실패하는 경우를 만들지 않는다.
1. 반영 직전에 계획을 다시 계산한다. 확인 시점과 다르면(기존 편성표 삭제·수정·송출 중단, 다른 사용자의 변경) 아무것도 바꾸지 않고 새 계획으로 다시 확인받는다(「확인하는 동안 다른 편성일정이 변경돼 대상 화면을 다시 계산했어요.」). 다시 계산했더니 옮길 화면이 없으면 그대로 반영한다.
2. 실패·거절이면 아무것도 바꾸지 않는다(편집기와 입력 유지).
3. 기존 편성표 제외와 이 편성표 commit을 한 번에 실행하고, 도중에 오류가 나면 기존 편성표와 `PROGRAMS`를 원래대로 되돌린다.
- TODO(API): 서버는 「이 편성표 저장·송출 + 기존 편성표 송출 대상 제외」를 **한 요청·한 트랜잭션**으로 처리한다. 확인 시점의 기존 편성표 버전(`progSig` 자리, 서버 수정 시각 등)을 함께 보내 그 사이 바뀌었으면 충돌로 거절한다. 같은 화면을 두 사용자가 동시에 옮기는 경우도 이 버전 확인으로 막는다. 두 번의 요청(제외 → 등록)으로 나누지 않는다.

**예외 데모(1회용 딥링크, `prototype.html` `__runDemo` → `window.__schedDemo`)** — `[MOCK DEMO]`, 연동 시 제거하고 서버 응답으로 같은 분기를 탄다.
| 해시 | 상황 | 결과 |
|---|---|---|
| `#demo-sched-fail` | 저장 실패 | 에러 토스트 「변경 내용을 저장하지 못했어요. 기존 편성일정은 바뀌지 않았어요. 잠시 후 다시 시도해주세요.」, 변경 없음 |
| `#demo-sched-locked` | 기존 편성표에서 제외할 수 없음(서버 거절) | 에러 토스트 「'편성표명'에서 화면을 제외할 수 없어 변경하지 않았어요. …」, 변경 없음 |
| `#demo-sched-conflict` | 얼럿을 연 뒤 다른 사용자가 기존 편성표에서 화면 1개를 먼저 뺌 | 다시 계산한 얼럿 → 확인 시 반영 |

**확인 필요**
- 전체·매장·그룹 범위에서 화면 1개를 빼면 남은 화면을 매장·개별 화면 범위로 풀어 저장한다. 이후 그 매장·그룹에 새로 등록되는 화면은 기존 편성표에 자동으로 포함되지 않는다. 범위를 유지하려면 `excludeIds` 같은 제외 목록이 필요하다(데이터 구조 결정).
- 충돌 기준을 「같은 화면을 송출 중인 편성표」로 잡았다. 요일·시간대가 겹치지 않는 두 편성표가 한 화면을 나눠 쓰는 운영을 허용할지 정해야 한다.
- 미송출 편성표에 들어 있는 화면은 충돌로 보지 않는다. 미송출 편성표를 나중에 송출할 때 확인한다.
- 시드 데이터: 「신제품 런칭 캠페인」(전체, 송출 중)이 「여름 시즌 프로모션」·「주말 브런치 편성」과 화면이 겹친다. 새 정책에서는 비정상 중복이라, 시드 그대로면 어떤 화면을 골라도 「다른 편성 송출 중」으로 세고 송출할 때 확인 얼럿이 뜬다.

## 23. 사용자 초대·수정 Drawer (`app/prototype.html` `openInviteDrawer` · `openUserEdit` · `mountRolePerm`, 2026-12-23)

초대·정보 수정 모달을 Drawer로 바꾸고 페이지별 권한 설정을 추가했다. 역할 카드와 권한 표는 두 Drawer가 같은 코드(`rolePermHtml` · `mountRolePerm`)를 쓴다. 입력칸은 공용 필드(`.f-row` · `.input` · `.select`), 역할·권한 영역은 시안 치수·색(`styles.css` `.ud-*`).

- **초대**: 이메일 → 담당 매장 → 역할(기본 선택: 관리자) → 권한 설정 표 → [초대 보내기].
- **수정**(목록 행 ⋯ → 수정): 이름 → 이메일(변경 불가) → 담당 매장 → 역할 → 권한 설정 표 → [저장]. 최고관리자는 역할·권한 영역이 없고, 본인은 역할·권한이 잠긴다.
- **권한 표**: 페이지 9개 × 없음 `0` / 보기 `1` / 편집 `2`. 순서는 `UD_PAGES`(시안), 이름은 `PERM_PAGES`. 대시보드·내 정보·문의하기는 권한 대상이 아니라 표에 없다.
- **역할 선택**: 그 역할의 기본 권한(`ROLE_PERMS`)이 표에 채워진다. 직접 바꾼 권한이 있으면 확인 얼럿 후 덮어쓴다. 목록의 일괄 역할 변경(`changeRole`)도 같은 기준으로 확인한다.
- **저장 값**: `USERS[].perms`. 역할 기본 권한에서 바꾼 것이 있으면 전체 권한 맵, 없으면 `null`. `null`이면 이후 [역할 및 권한]의 기본 권한 변경을 따라가고, 맵이 있으면 그대로 유지된다.
- **적용**: 초대받은 사용자가 가입하면 `memberSession.perms`로 이어지고 `canSee`·`canEdit`가 이 값으로 메뉴 노출과 페이지 단위 읽기 전용을 판정한다(`sessionPerms`).
- **목록 행 ⋯ 메뉴**: 수정·삭제. 초대 대기 사용자는 그 사이에 「초대 메일 재발송」이 추가된다. 최고관리자는 삭제할 수 없어 수정만 나온다. 초대 메일 미리보기는 `#invite-email` 딥링크로만 연다.
- **목록 상태 열**: 활성·비활성은 공용 토글(`.switch`)로 바로 바꾼다(확인 얼럿 없음, 토스트로 안내). 초대 대기는 배지만 표시하고 토글이 없다. 최고관리자와 본인은 비활성화할 수 없고 누르면 이유를 토스트로 알린다. 보기 권한이면 토글 대신 활성·비활성 배지를 보여준다.
- 담당 매장 선택지에 없는 기존 값(「부산 전체」)을 가진 사용자를 저장하면 「전체 매장」으로 바뀌던 문제를 고쳤다(`scopeOptions`).

**확인 필요**
- 뷰어 기본 권한은 매장 관리·사용자 관리가 「없음」이다. 역할 카드의 「모든 화면은 보기만 가능하고」와 맞지 않아 둘 중 하나를 정해야 한다.
- 사용자 관리 「편집」 권한이 있으면 자기보다 높은 권한을 다른 사용자에게 줄 수 있다. 제한할지 정해야 한다.
- 이미 로그인한 사용자에게 바뀐 권한을 적용하는 시점(즉시 / 다음 로그인).
- 권한 판정은 페이지 단위라, 화면 관리에서 여는 일정 편집처럼 다른 페이지로 이어지는 편집은 연 페이지의 권한으로 판정된다. 서버에서 기능별로 다시 검사해야 한다.
