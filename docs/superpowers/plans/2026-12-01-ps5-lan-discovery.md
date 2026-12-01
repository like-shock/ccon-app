# PS5 LAN 검색과 깨우기 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 수동 등록된 PS5를 검색 결과와 합치고, IP 변경·검색 실패·대기 모드를 처리한다.

**Architecture:** 기존 Rust UDP 검색과 `con_wake`를 사용한다. Swift에서 콘솔 식별·검색 상태·작업 수명을 관리한다. Mac 네트워크 변경 감시는 Mac 모듈에 둔다.

**Tech Stack:** Rust discovery, CConEngine/CConPlatform, SoleEngine, SoleLogic, SwiftUI, Mac Network.framework.

**Spec:** [승인 설계](../specs/2026-12-01-ps5-lan-remote-play-design.md). 선행: [수동 LAN 계획](2026-12-01-ps5-lan-manual.md)의 [#13 실기 완료](https://github.com/like-shock/ccon-app/issues/13). 상위 [#2](https://github.com/like-shock/ccon-app/issues/2).

## Global Constraints

- [AGENTS.md](../../../AGENTS.md)에 따라 각 이슈의 테스트를 먼저 작성·검토·고정하고 테스트 전용 커밋 후 제품 코드만 수정한다.
- 이름으로 콘솔을 합치지 않는다. 정규화한 MAC과 계정별 등록을 유지하며 검색 결과는 소유 증명이 아니다.
- 검색 무응답이 수동 연결을 막지 않는다. 무응답만으로 전원 꺼짐이나 로컬 네트워크 권한 거부를 단정하지 않는다.
- 검색은 첫 10초 뒤에도 화면이 열린 동안 유지한다. 깨우기는 전체 30초 안에 성공·실패·취소로 끝낸다.
- PIN 없는 등록과 외부 게임 재생은 여기서 구현하지 않는다. 다음 작업은 [PSN 프로토콜 조사](2026-12-01-ps5-pinless-protocol.md)다.

## Review Focus

- 이름이 같은 다른 MAC을 합치는 오류: Task 1의 이름 충돌 테스트로 고정한다.
- 검색 결과가 사라지면서 저장 주소나 진행 중 연결을 지우는 오류: Task 1의 빈 갱신 테스트로 고정한다.
- 검색 재시작 뒤 이전 콜백이 새 목록을 바꾸는 오류: Task 2의 세대·핸들 테스트로 고정한다.
- 검색 무응답을 권한 거부로 표시하는 오류: Task 2의 시작 오류·10초 무응답 테스트로 구분한다.
- 다른 PS5의 ready 응답이나 취소 후 응답으로 연결하는 오류: Task 3의 대상 확인·취소 테스트로 고정한다.

---

## 파일과 책임

| 영역 | 파일 |
|---|---|
| 식별·목록 | 새 `Sources/SoleCore/ConsoleIdentity.swift`, 새 `Sources/SoleLogic/ConsoleCatalog.swift`; 앞 계획의 `ConsoleRecords.swift` |
| 검색 수명 | `Sources/SoleEngine/Discovery.swift`, 새 `Sources/SoleLogic/ConsoleSearch.swift`, 기존 `StreamModel.swift`, `AppModel.swift` |
| 깨우기 | 새 `Sources/SoleEngine/ConsoleWake.swift`, 새 `Sources/SoleLogic/ConsoleWakeCoordinator.swift` |
| Mac 연결 | 새 `Sources/Sole/LANPathMonitor.swift`, 기존 `Model.swift`, `ConsoleViews.swift`, `build.sh`의 Info.plist 생성 부분 |
| 테스트 | 새 `Tests/SoleCoreTests/ConsoleIdentityTests.swift`, `Tests/SoleLogicTests/ConsoleCatalogTests.swift`, `ConsoleSearchTests.swift`, `ConsoleWakeTests.swift`, `Tests/SoleEngineTests/DiscoveryTests.swift` |

시간 테스트는 앞 계획의 `OperationClock`을 사용한다. 테스트용 검색기는 시작·중지 횟수와 수동 콜백을 제공한다. 이미 작성한 등록·연결 세대, `RegisteredConsole`, `StreamModel.remember(_:)` 계약을 유지한다.

## Task 1 — 검색 결과 병합 · #14

**Files:** 위 식별·목록 파일, `Sources/SoleLogic/StreamModel.swift`, `Sources/Sole/ConsoleViews.swift`; `ConsoleIdentityTests.swift`, `ConsoleCatalogTests.swift`.

**Interfaces:** `ConsoleIdentity.normalizedMAC(_ text: String) -> String?`와 `normalizedMAC(_ bytes: [UInt8]) -> String?`는 6바이트 MAC을 소문자 12자리 hex로 만든다. `ConsoleCatalog.merge(records: [RegisteredConsole], discovered: [DiscoveredConsole]) -> ConsoleCatalog.Snapshot`; Snapshot은 `records: [RegisteredConsole]`, `unregistered: [DiscoveredConsole]`를 가진다. MAC을 확인할 수 없는 발견 항목은 저장 항목에 합치지 않는다.

- [ ] **Step 1 — 병합 테스트를 고정한다.** `testNormalizesMAC`, `testManualAndDiscoveredConsoleMerge`, `testSameNameDifferentMACStaysSeparate`, `testAccountsKeepDistinctKeys`, `testEmptyUpdatePreservesSavedAddressAndActiveAttempt`. 등록 MAC `aabbccddeeff`, 기존 IP `192.168.1.20`, 새 IP `192.168.1.21`로 `lastDiscoveredAddress`만 갱신하고 키·계정·`manualAddress`를 유지한다. Snapshot은 저장 전 후보일 뿐이다.

```swift
XCTAssertEqual(ConsoleIdentity.normalizedMAC("AA:BB:CC:DD:EE:FF"), "aabbccddeeff")
XCTAssertEqual(ConsoleIdentity.normalizedMAC([0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff]), "aabbccddeeff")
XCTAssertNil(ConsoleIdentity.normalizedMAC("AA:BB:CC:DD:EE"))
// 고정 fixture로 만든 병합 결과
XCTAssertEqual(merged.records.count, 2) // 같은 MAC, 서로 다른 두 계정
XCTAssertEqual(merged.records.map(\.credentials), original.records.map(\.credentials))
XCTAssertEqual(merged.records.first?.lastDiscoveredAddress, "192.168.1.21")
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter 'ConsoleIdentityTests|ConsoleCatalogTests'`. 새 API 컴파일 실패와 기존 중복 목록 동작을 구분한다.
- [ ] **Step 3 — 순수 병합과 화면을 연결한다.** 등록 MAC과 발견 hostID만 대응한다. 저장 성공 후에만 후보를 채택한다. 사라진 발견 항목은 미등록 목록에서 제거하되 저장 주소·등록 키·진행 중 대상은 유지한다. 명시적으로 입력한 접속 주소는 현재 검색 주소보다 우선한다. 등록된 계정별 항목을 선택할 수 있게 표시한다.
- [ ] **Step 4 — 고정 테스트와 실기를 수행한다.** 같은 PS5의 IP를 변경한 뒤 재검색한다. 기대: 콘솔 중복 없음, 키 재등록 없이 새 IP 연결. 검색을 끄고 저장 주소 연결도 확인한다. 이전 IP가 다른 MAC의 장치로 바뀌면 그 항목을 합치지 않는다.
- [ ] **Step 5 — 결과와 커밋을 기록한다.** `feat: merge discovered and registered PS5 consoles (#14)`. 실기 IP 변경을 하지 못하면 #14를 열어 둔다.

## Task 2 — 검색 상태와 네트워크 변경 · #15

**Files:** 위 검색 수명·Mac 연결 파일, `DiscoveryTests.swift`, `ConsoleSearchTests.swift`; 기존 `AppModelTests.swift`의 검색 정책 테스트는 테스트 단계에서 갱신한다.

**Interfaces:** 기존 `ConsoleDiscovery.start()`를 `start() throws`로 바꾸고 C 오류를 `EngineError`로 전달한다. `ConsoleSearchState: Equatable`는 `stopped`, `searching`, `found`, `noResponse`, `startFailed`를 가진다. `StreamModel.searchState`는 읽기 전용이며 기존 `startDiscovery()`·`stopDiscovery()` 계약은 유지한다. 새 `StreamModel.networkDidChange()`가 이전 검색기를 정리하고 검색 의도가 켜져 있을 때만 재시작한다. Mac `LANPathMonitor.init(onChange: @escaping @MainActor () -> Void)`, `start()`, `stop()`은 `NWPathMonitor`를 감싼다.

- [ ] **Step 1 — 상태와 수명 테스트를 고정한다.** `testStartFailureIsNotEmptyResult`, `testNoResponseAfterTenSecondsKeepsSearching`, `testLateCallbackFromOldSearchIsIgnored`, `testNetworkChangeRestartsOnlyWhenEnabled`, `testLeavingScreenStopsSearch`, `testSavedOptOutIsPreserved`. 시계 9초에는 searching, 10초에는 noResponse, stop 호출은 0회여야 한다. 실패한 start는 startFailed이며 수동 연결 동작은 남는다. restart당 이전 핸들 stop은 1회, 이전 generation의 callback은 반영하지 않는다.

```swift
XCTAssertEqual(fixtureAt9Seconds.model.searchState, .searching)
XCTAssertEqual(fixtureAt10Seconds.model.searchState, .noResponse)
XCTAssertEqual(fixtureAt10Seconds.discovery.stopCount, 0)
XCTAssertEqual(startFailureFixture.model.searchState, .startFailed)
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter 'DiscoveryTests|ConsoleSearchTests|AppModelTests'`. 현재 검색 시작 실패가 전달되지 않는 사례를 확인한다.
- [ ] **Step 3 — 검색 상태를 구현한다.** 핸들 상태와 검색 의도를 분리한다. 최초 검색 기본값은 이 단계에서 true로 바꾸되 `con.lan.discoveryEnabled`에 저장된 선택을 우선한다. 콘솔 화면 이탈·검색 끄기·종료는 검색 의도를 해제한다. Mac 경로 변경은 기존 세대를 무효화하고 인터페이스 브로드캐스트 목록을 다시 읽는다. 오류는 `네트워크 검색을 시작하지 못했습니다`, 10초 무응답은 `PS5를 찾지 못했습니다`와 재검색·IP 입력 행동을 표시한다. 로컬 네트워크 권한 설명을 Info.plist 생성 부분과 번역에 추가한다. 검증 가능한 거부 신호가 없으면 원인은 미확인으로 둔다.
- [ ] **Step 4 — 고정 테스트와 Mac 권한 실기를 확인한다.** 허용·거부, Wi-Fi 재연결, 콘솔 화면 재진입을 실행한다. 기대: 무한 로딩 없음, 중복 검색기 없음, 검색 실패 중 수동 연결 제공. OS가 반환한 실제 오류와 표시한 화면을 #15에 기록한다. `PortabilityTests`로 공통 모듈의 Network.framework 의존 유입을 확인한다.
- [ ] **Step 5 — 커밋한다.** `fix: report LAN search failures and restart on network changes (#15)`.

## Task 3 — 저장 주소로 깨우고 연결 · #16

**Files:** 위 깨우기 파일, `Sources/SoleEngine/Discovery.swift`, `Sources/SoleLogic/StreamModel.swift`, `Sources/Sole/ConsoleViews.swift`; `ConsoleWakeTests.swift`와 `DiscoveryTests.swift`.

**Interfaces:** `ConsoleWake.send(address: String, credentials: RemotePlayCredentials) throws`는 `con_wake(address, 0, kind, regist_key)`를 호출한다. 검색 핸들을 받지 않는다. `ConsoleDiscovery.start(address: String) throws`는 같은 검색기의 지정 IP 조사 모드이며 `ConDiscoveryConfig.destination`을 사용하고 extra destinations는 비운다. `ConsoleWakeCoordinator.waitUntilReady(address: String, expectedMAC: [UInt8], credentials: RemotePlayCredentials) async throws -> DiscoveredConsole`, `cancel()`. 내부 테스트 주입은 wake 전송 함수, 지정 주소 검색기, `OperationClock` 세 가지다. `StreamModel.wakeAndConnect(registeredID: String) async`는 성공 후 앞 계획의 `connect(registeredID:addressOverride:)`를 한 번 호출한다.

- [ ] **Step 1 — 시간·대상·정리 테스트를 고정한다.** `testReadyDoesNotSendWake`, `testWakeWorksWithBroadcastSearchOff`, `testWrongMACNeverConnects`, `testWakeStopsAfterThirtySeconds`, `testCancellationDiscardsReady`, `testNetworkChangeInvalidatesWake`. 최초 500ms 지정 IP 조사에서 같은 MAC의 ready이면 wake 0회. standby이면 즉시 첫 전송, 무응답이면 500ms 뒤 첫 전송. 미완료 상태에서 시작 시각 기준 5초·10초에만 재전송하며 총 3회 이하. ready 확인 즉시 probe 종료·연결 1회; 30초에는 probe 종료·연결 0회·실패여야 한다.

```swift
XCTAssertEqual(alreadyReadyFixture.wakeCount, 0)
XCTAssertEqual(wrongMACFixture.connectCount, 0)
XCTAssertEqual(timedOutAt30SecondsFixture.probeStopCount, 1)
XCTAssertEqual(cancelledFixture.connectCount, 0)
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter 'ConsoleWakeTests|DiscoveryTests'`. con_wake를 부르는 기존 Swift 경로가 없음을 기록한다.
- [ ] **Step 3 — wake와 지정 IP 조사를 연결한다.** 조사 period 500ms, initial delay 0, broadcast 없음. 대상 IP와 정규화 MAC을 모두 확인한다. 잘못된 등록 키·전송 오류는 원인별로 종료하고 무응답을 성공으로 처리하지 않는다. 30초 제한은 최초 조사부터 계산하며 계정 전환·취소·네트워크 변경·종료에서 이전 세대를 무효화한다. 핸들 해제는 한 번이다.
- [ ] **Step 4 — 고정 테스트와 실기를 수행한다.** [실기 안내](../../testing/ps5-lan-validation.md)의 대기 모드 깨우기·LAN 연결을 검색 끈 상태에서 3회 실행한다. ready 콘솔은 불필요한 전송 없이 연결하는지 확인한다. 제한 실패 뒤 일반 IP 연결·재시도가 가능해야 한다.
- [ ] **Step 5 — 커밋하고 단계 결과를 기록한다.** `feat: wake a registered PS5 by its LAN address (#16)`. #14–#16의 실기가 끝난 뒤 PSN 등록 조사를 시작한다.

## 문서 자체 검토

식별·저장 계약은 수동 LAN 계획을 유지했다. 검색 10초는 안내 시점이며 검색 중지 시간이 아니다. wake 30초는 별도 제한이다. 빈 결과·권한 안내·네트워크 재시작·검색 없는 wake·다른 MAC·늦은 응답을 각각 테스트에 연결했다. 이 문서 작성 중 제품 코드·테스트·실기는 실행하지 않았다.
