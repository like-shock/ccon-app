# PS5 PIN 없는 등록 프로토콜 조사 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** PIN 없는 신규 등록을 구현할 수 있도록 통신 규격·독립된 검증 자료·실기 근거를 확정한다.

**Architecture:** PSN 인증·본인 콘솔 조회는 공통 Swift, 등록용 제어·전송은 기존 Rust 엔진에 둔다. 이번 계획은 그 경계와 검증 계약을 확정하는 조사다. 조사 완료 후 #18–#21의 실행 계획을 작성한다.

**Tech Stack:** 기존 프로토콜 문서, chiaki-ng의 동작·실기 관찰, 비밀값 없는 JSON 검증 자료. 제품 의존성은 추가하지 않는다.

**Spec:** [승인 설계 §8](../specs/2026-12-01-ps5-lan-remote-play-design.md). 선행: [검색·깨우기 계획](2026-12-01-ps5-lan-discovery.md)의 [#16](https://github.com/like-shock/ccon-app/issues/16). 실행 이슈 [#17](https://github.com/like-shock/ccon-app/issues/17), 상위 [#2](https://github.com/like-shock/ccon-app/issues/2).

## Global Constraints

- [프로토콜 작성 규칙](../../protocol/README.md)을 따른다. 통신 사실·필드·순서·시간·출처를 기록한다. 참고 구현의 코드·제어 흐름을 엔진에 옮기지 않는다.
- 이미 등록된 키로 연결하는 것과 PIN 없이 새 자격을 얻는 것을 구분한다. 기존 Con·chiaki 키가 없는 상태로 신규 등록을 확인한다.
- 등록을 위한 PSN 통신은 범위에 포함한다. 외부 영상 재생·라우터 자동 설정은 포함하지 않는다.
- 실제 계정 토큰·등록 키·원본 캡처를 저장소에 넣지 않는다. 합성 입력의 기대값은 독립 계산·프로토콜 근거로 정하며 구현 출력에 맞춰 바꾸지 않는다.
- 미확정 사실을 `Uncertain`, Con의 추가 정책을 `Con`으로 표시한다. #17이 끝나기 전 #18–#21의 제품 코드를 작성하지 않는다.

## Review Focus

- 클라우드 토큰을 Remote Play 토큰으로 취급: Task 1에서 승인 scope·갱신·계정 분리 fixture를 확보한다.
- 동일 이름을 소유·대상 확인으로 사용: Task 1에서 다중 콘솔·다른 계정·등록 응답 MAC 불일치를 고정한다.
- 기존 등록 재사용을 신규 PIN 없는 등록으로 보고: Task 1의 실기 전후 등록 상태를 기록한다.
- 실패·취소 후 PSN 자원이 남는 오류: Task 1에서 각 단계별 정리 메시지·소유·한 번의 완료 조건을 기록한다.
- 등록용 연결에만 유효한 키를 LAN용으로 저장: Task 1에서 신규 자격의 직접 LAN 재접속 근거를 확보한다.

---

## 파일과 산출물

| 경로 | 내용 |
|---|---|
| 새 `docs/protocol/05-psn-registration.md` | 인증·장치 식별·등록 교환·자격·정리의 통신 규격. 구현의 함수·타입·파일 이름은 넣지 않음 |
| 수정 `docs/protocol/README.md`, `QUESTIONS.md` | 새 규격 연결과 남은 불확실성 |
| 새 `docs/research/2026-12-01-ps5-pinless-evidence.md` | 고정 출처 URL·버전, 조사 방법, 실기 조건·결과. 참고 구현 경로는 이 문서에만 기록 |
| 새 `docs/protocol/fixtures/psn-registration.json` | 합성 입력·예상 메시지·예상 자격과 출처를 가진 독립 검증 자료 |
| 새 `docs/superpowers/plans/2026-12-01-ps5-pinless-implementation.md` | 조사 완료 시 작성하는 #18–#21의 상세 실행 계획. 아직 이 파일은 없음 |

검증 자료의 최상위 필드는 `schemaVersion: 1`, `cases: [...]`다. 각 case는 `id: String`, `requirement: String`, `source: String`, `input: Object`, `expected: Object`를 가진다. `input`과 `expected`의 실제 wire 필드와 값은 규격을 확인한 뒤 정한다. 출처와 검증 방법을 추적할 수 없는 값은 통과 기준으로 쓰지 않는다.

## Task 1 — 규격·검증 자료 확정 · #17

**Files:** 위 산출물 전체. 제품 코드와 제품 의존성은 변경하지 않는다.

**Interfaces:** 입력은 승인 설계 §8.3, 기존 LAN 등록 결과 `ConsoleRegistrationResult`, PSN 계정의 정규화된 decimal ID다. 출력 규격은 인증된 계정·선택한 PSN 장치·대상 LAN MAC을 연결하고, 성공 시 LAN에 사용할 등록 키·RP 키·MAC·target·이름을 정의해야 한다. timeout·cancel·원격 거부·대상 불일치는 성공 자격을 반환하지 않는다. Swift↔Rust 함수명·콜백과 소유권은 이 근거가 갖춰진 뒤 후속 계획에서 확정한다.

- [ ] **Step 1 — 조사 완료 기준을 먼저 고정한다.** #17에 다섯 검증 묶음을 기록한다: 인증 승인·갱신, 본인 장치와 LAN 대상 확인, 신규 자격 획득, 실패·취소 정리, 직접 LAN 재접속. 각 묶음은 출처·합성 입력·예상 결과·실기 확인 여부를 요구한다. 성공·401 갱신·갱신 거부·다중 후보·MAC 불일치·취소·60초 초과·늦은 콜백을 가짜 서버 시나리오로 포함한다. 아직 규격이 없는 사례는 실행 실패가 아니라 자료 부재로 기록한다.
- [ ] **Step 2 — 현재 근거의 빈 곳을 확인한다.** 기존 `04-registration.md`, `01-session.md`와 승인 설계의 고정 chiaki-ng 출처를 대조한다. 엔드포인트·scope·세션·알림·필요한 네트워크 교환·등록 응답·종료 조건 각각의 확인/미확인을 evidence 문서에 기록한다. 참고 버전 `43728af2e639fecb8a7af1cd68c29820a40de973`과 실제 검증 앱 버전이 다르면 차이를 남긴다.
- [ ] **Step 3 — 통신 사실과 실기 근거를 작성한다.** 본인 PS5에서 참고 앱으로 PIN 없는 신규 등록을 수행하고 그 자격의 LAN 재접속을 확인한다. 사용 중인 등록을 지워야 한다면 별도 시험 프로필·백업을 우선하며 삭제는 사용자 확인 후 수행한다. 기능 간 데이터 전달·인증·암호화·메시지 순서·실패 정리를 문서화한다. 규격과 합성 검증 자료는 참고 구현의 코드 형태를 포함하지 않는다. 실제 비밀값은 evidence에 기록하지 않는다.
- [ ] **Step 4 — 자료를 검증하고 후속 계획을 고정한다.** `python3 -m json.tool docs/protocol/fixtures/psn-registration.json >/dev/null`, `git diff --check`. 기대: JSON 파싱·문서 검사 성공. 이어 모든 case의 출처와 기대값 도출을 대조하고 실제 신규 등록→LAN 재접속 결과를 확인한다. JSON 파싱만으로 통신 검증 통과를 주장하지 않는다. #18–#21의 정확한 파일·함수·test assertion·실행 명령을 새 구현 계획에 작성하고 검토한다. 독립적으로 완료 가능한 전송 기능이 더 드러나면 하위 이슈를 추가한다.
- [ ] **Step 5 — 근거와 커밋을 연결한다.** `docs: specify PIN-less PS5 registration and test vectors (#17)`. 확인된 규격·독립 검증 자료·참고 앱 실기·후속 계획이 모두 있어야 #17을 닫는다. Con 자체 신규 등록은 #20, 화면부터 LAN 재생까지는 #21에서 검증하므로 #17과 순환 의존하지 않는다. 자료나 참고 앱 실기가 없으면 #17을 열어 두고 이미 완료한 수동 LAN 기능은 유지한다.

## 조사 후 진행할 실제 이슈

아래 이슈는 생성했지만 아직 실행 가능한 상세 계획이 아니다. #17 결과를 반영한 테스트 계약을 먼저 작성·고정한다. 공통 불변 조건은 지금 고정하고, 미확인 wire 값·엔드포인트·scope를 추측하지 않는다.

| 이슈·선행 | 소유 동작과 고정할 검증 |
|---|---|
| [#18 Remote Play 인증](https://github.com/like-shock/ccon-app/issues/18) ← #17 | 공통 Swift 인증과 계정별 토큰. 승인·갱신·갱신 거부·계정 전환 취소. 클라우드 토큰과 분리하고 저장된 LAN 재생에 갱신을 요구하지 않음 |
| [#19 PSN 콘솔과 LAN 대상](https://github.com/like-shock/ccon-app/issues/19) ← #18, #14 | 본인 계정 목록만 조회. 같은 이름·다른 MAC·여러 후보에서 임의 선택 금지. 선택한 대상과 응답 MAC 대조 |
| [#20 등록용 연결·자격](https://github.com/like-shock/ccon-app/issues/20) ← #18, #17 | 기존 Rust 엔진 확장. 독립 fixture·가짜 서버, 실제 신규 PIN 없는 자격, 취소·정리 한 번. 로그인 대기 제외 통신 전체 60초 |
| [#21 자동 등록 연동](https://github.com/like-shock/ccon-app/issues/21) ← #19, #20, #11, #13 | 계정별 사용 설정, 중복 등록 억제, 응답 대상 확인, 저장 실패 보존. 실패 시 같은 IP의 PIN 등록 제공. 신규 등록·재시작·LAN 재생 실기 |

후속 계획의 자동화 assertion에는 `savedRecords` 변경 0회(대상 불일치·취소·저장 실패), 계정 전환 후 이전 토큰 사용 0회, 한 작업당 결과 완료·정리 1회, 로그인 대기를 뺀 60초 제한을 포함한다. 모든 자동 테스트가 통과해도 [실기 안내](../../testing/ps5-lan-validation.md)의 PIN 없는 신규 등록·저장·재접속이 끝나기 전 #21과 상위 #2를 닫지 않는다.

## 문서 자체 검토

이 계획은 부족한 PSN 규격을 이미 구현 가능한 것으로 취급하지 않는다. #17의 참고 앱 실기와 #20–#21의 Con 실기를 구분했다. 확인되지 않은 통신 사실에 의존하는 실행 계획은 #17 산출물로 남겼다. 이번 문서 작성 중 참고 앱·PS5 실기·제품 테스트는 수행하지 않았다.
