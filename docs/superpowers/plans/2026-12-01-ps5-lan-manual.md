# PS5 수동 IP 등록과 LAN 재생 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mac에서 검색 없이 PS5의 IP와 PIN으로 등록하고, 저장된 자격으로 LAN 재생·재접속한다.

**Architecture:** 기존 Rust 등록·세션과 Mac 미디어 경로를 재사용한다. 공통 Swift가 입력·계정·저장·작업 수명을 관리하고 Mac은 화면과 장치를 담당한다. 이 계획의 실기 완료 후 [검색·깨우기 계획](2026-12-01-ps5-lan-discovery.md)을 실행한다.

**Tech Stack:** Swift 6 도구 체인, SwiftPM의 기존 Swift 5 언어 모드, Rust, CConEngine/CConPlatform, SwiftUI, Keychain.

**Spec:** [승인 설계](../specs/2026-12-01-ps5-lan-remote-play-design.md). 추적: [상위 #2](https://github.com/like-shock/ccon-app/issues/2), [계획 #3](https://github.com/like-shock/ccon-app/issues/3).

## Global Constraints

- 기존 Rust 엔진 유지. Mac의 PS5 LAN 연결만 활성화하며 다른 플랫폼과 클라우드 재생을 유지한다.
- 최초 수동 주소는 IPv4 한 개. URL·포트·호스트명·IPv6·브로드캐스트·멀티캐스트 주소 입력은 받지 않는다.
- 최초 재생 검증: H.264, 1080p, 60fps 요청. 테스트 중 업스케일링·프레임 생성은 끈다.
- PIN 등록 통신 전체 30초. LAN 연결 전체 45초이며 로그인 암호 입력 대기는 제외한다. PSN 토큰 만료는 저장된 LAN 재생을 막지 않는다.
- [AGENTS.md](../../../AGENTS.md)의 테스트 작성·기준 고정 단계와 구현 단계를 분리한다. 등록 키·토큰은 기존 Keychain에 보관하고 8자리 등록 PIN은 새 저장에 포함하지 않는다.

## Review Focus

- 취소 직후 늦은 성공 콜백: 새 등록이나 현재 계정의 저장 정보를 바꾸지 않는다. Task 7·9에서 고정한다.
- 같은 MAC의 다른 계정·소유 미확인 이전 데이터: 기존 키를 덮어쓰거나 현재 계정으로 추정하지 않는다. Task 8에서 고정한다.
- Keychain 쓰기 실패: 메모리만 등록 완료로 바뀌지 않는다. Task 8·9에서 고정한다.
- 입력 PIN의 선행 0과 Unicode 숫자: ASCII 8자리만 허용하고 선행 0은 전송에 유지한다. Task 9에서 고정한다.
- 테스트 앱 출력 경로와 재서명: 설치 앱·기존 helper를 덮어쓰거나 인증 검사를 없애지 않는다. Task 2·3에서 고정한다.

---

## 실행 규칙

각 Task는 해당 이슈 하나를 완료할 수 있는 변경이다. 테스트 파일의 작성·필요한 기존 테스트 수정·테스트 fixture 준비는 Step 1에서 끝내고 테스트 전용 커밋을 이슈에 기록한다. Step 2에서 미구현 실패를 확인한 뒤 Step 3에서는 제품 코드만 바꾼다. 기존 테스트의 변경이 필요한 이유도 Step 1에 기록한다.

새 API가 없어 컴파일이 안 되는 상태, 실행된 동작 검증 실패, 도구·라이브러리 부재는 서로 구분한다. API를 추가한 뒤 고정 테스트가 실제로 실행되는 것을 확인한다. 환경 오류를 미구현 동작 실패로 기록하지 않는다. 기존 회귀 테스트의 기대값을 구현 단계에서 수정하지 않는다.

Swift 검증 명령의 기본값은 `swift test --scratch-path work/sole-review-build --filter <Suite>`다. 제품 기능을 위한 새로운 테스트 파일은 본 계획에서 이름을 정한다. 계획 문서에 있는 코드는 테스트 계약이며 아직 작성·실행된 테스트가 아니다.

시간 경계 테스트는 테스트용 시계를 전진시켜 수행한다. 실제 sleep으로 타이밍을 추정하지 않는다. 실기 조건이 남은 이슈는 자동 테스트가 통과해도 닫지 않는다.

아래 assertion의 `fixture`, `spy`, `before` 등은 Step 1에서 만드는 테스트 자료·관찰값이다. 제품 API가 아니며, 이름만 있는 구현 함수를 추가하라는 뜻이 아니다.

## 파일과 책임

| 영역 | 파일 |
|---|---|
| 빌드·서명 | `build.sh`, `Scripts/verify-release.sh`, `CredentialAgent/main.swift`, `docs/BUILD.md`, `CredentialAgent/README.md` |
| 순수 입력·식별 | `Sources/SoleCore/PSNIdentity.swift`, 새 `RemotePlayAccount.swift`, 새 `LANIPv4.swift` |
| 엔진 경계 | `Sources/SoleEngine/Registration.swift`, `RustEngine.swift`, `Credentials.swift`, 새 `ConsoleSessionDriver.swift` |
| 공통 동작 | `Sources/SoleLogic/AppModel.swift`, `PSNAuthorization.swift`, `StreamModel.swift`, `LibraryScreen.swift`, 새 `ConsoleRecords.swift`, `ManualRegistration.swift`, `OperationClock.swift` |
| Mac 화면 | `Sources/Sole/Model.swift`, `Design.swift`, `ConsoleViews.swift`, `RemotePlay.swift`; 새 문구는 `Tools/Translations/texts.json`과 `Tools/Translations/tr-ko.txt`를 통해 생성 |

큰 파일은 이 기능에 필요한 동작만 새 파일로 옮긴다. 전체 재구성은 하지 않는다. 내부 테스트 주입 지점은 `@testable`로 사용하고 제품 공개 API를 테스트 때문에 넓히지 않는다.

## Task 1 — Mac 빌드 도구와 정적 라이브러리 준비 · #4

**Files:** 수정 `docs/BUILD.md`. 기능 코드와 테스트 코드는 추가하지 않는다.

**Interfaces:** 입력은 기존 `Engine/build.sh aarch64-apple-darwin`과 `Platform/build.sh aarch64-apple-darwin`. 출력은 `work/engine-rust/aarch64-apple-darwin/libcon_engine.a`, `work/platform-rust/aarch64-apple-darwin/libcon_platform.a`, 생성된 C 헤더다.

- [ ] **Step 1 — 환경 검증 기준을 고정한다.** 이슈에 Swift·rustc·cargo·cmake 버전 확인, 두 정적 라이브러리 생성, 기존 Swift 테스트 결과를 완료 조건으로 기록한다. 환경 준비에는 동작을 흉내 내는 새 테스트를 만들지 않는다.
- [ ] **Step 2 — 현재 도구를 확인한다.** `xcrun swift --version`, `rustc --version`, `cargo --version`, `cmake --version`을 실행한다. mise가 설치를 시작하는 경우 결과·쓰기 제한을 별도 기록한다.
- [ ] **Step 3 — 부족한 도구를 준비한다.** 기존 관리 도구를 사용하고 실제 설치한 Rust 버전을 기록한다. cbindgen은 기존 빌드가 요구하는 `0.29.4`를 사용한다. 프로젝트 밖 설치에는 도구의 권한 절차를 따른다.
- [ ] **Step 4 — 기존 빌드와 기준 테스트를 실행한다.** 위 두 Mac 빌드 명령 후 `swift test --scratch-path work/sole-review-build`. 기대: 정적 라이브러리·헤더 존재, 테스트 결과 확보. 기존 실패는 별도 수정 이슈로 분리하고 관련 작업을 성공 처리하지 않는다.
- [ ] **Step 5 — 결과를 저장한다.** 버전·명령·결과를 #4에 기록하고 `docs: record Mac build prerequisites (#4)`로 문서만 커밋한다. `work/`나 서명 자료는 커밋하지 않는다.

## Task 2 — fork 개발 서명 · #5

**Files:** 수정 `build.sh`, `CredentialAgent/main.swift`, `CredentialAgent/README.md`; 새 `Tests/BuildTests/test_credential_signing.py`, `Tests/Fixtures/CredentialParent/main.swift`.

**Interfaces:** `CON_SIGNING_IDENTITY`는 기존의 인증서 선택 입력이다. helper의 부모 검증은 helper 자신의 유효한 서명 인증서와 `app.sole.desktop` 식별자를 사용한다. 외부 환경 변수나 요청 본문에서 허용 인증서·앱 식별자를 받지 않는다. 기존 `--credential-check-write`·`--credential-check-read`와 `probe` 항목을 검증에 사용한다.

- [ ] **Step 1 — 실제 서명 fixture와 테스트를 먼저 작성한다.** 임시 키체인·인증서로 같은 인증서/다른 인증서의 Swift 부모 fixture를 만들고 `test_same_signer_can_use_probe`, `test_direct_helper_is_denied`, `test_wrong_signer_is_denied`, `test_wrong_bundle_id_is_denied`, `test_rebuilt_app_reads_probe_with_unchanged_helper`를 고정한다. probe만 사용하며 사용자 항목을 읽지 않는다.

```python
self.assertEqual(same_signer_probe.returncode, 0)
self.assertNotEqual(wrong_signer_probe.returncode, 0)
self.assertEqual(helper_digest_after, helper_digest_before)
```

- [ ] **Step 2 — 실패를 기록한다.** `python3 -m unittest discover -s Tests/BuildTests -p 'test_credential_signing.py' -v`. 원본 인증서 고정 때문에 fork의 동일 인증서 부모가 거부되는 것을 확인한다. 테스트 인증서 생성 실패는 환경 실패로 분리한다.
- [ ] **Step 3 — 서명 검증을 변경한다.** `SecCodeCopySelf`의 인증서에서 부모 요구사항을 만들고 `build.sh`도 선택한 인증서로 helper를 검증한다. 새 helper를 만들 때만 적용한다. 기존 helper·인증서가 있으면 검증 실패나 소스 해시 변경을 무시하지 말고 이전 작업을 별도 이슈로 만든다. 인증 검사 삭제·ad-hoc 대체는 금지한다.
- [ ] **Step 4 — 고정 테스트와 실제 앱 probe를 실행한다.** 앱으로 probe를 쓰고 helper 바이트를 유지한 앱 재빌드 후 읽기·제거한다. 거부 사례가 모두 실패 상태를 반환하는지 확인한다. 기대: 사용자 데이터 변경 없이 허용/거부가 구분된다.
- [ ] **Step 5 — 결과와 커밋을 연결한다.** `fix: support fork signing without weakening credential checks (#5)`. 서명 fixture와 helper 검증 결과를 #5에 기록한다.

## Task 3 — 테스트 앱 출력 경로 · #6

**Files:** 수정 `build.sh`, `Scripts/verify-release.sh`, `docs/BUILD.md`; 새 `Tests/BuildTests/test_app_output.py`.

**Interfaces:** 두 스크립트 모두 `CON_APP_PATH`가 없으면 `Con.app`, 있으면 그 경로를 사용한다. 상대 경로는 저장소 루트 기준이다. `CON_BUILD_DIR`는 중간 산출물 경로로 유지한다. bundle ID와 Keychain 식별은 바꾸지 않는다.

- [ ] **Step 1 — 경로에 대한 외부 결과 테스트를 작성한다.** `test_default_output_is_unchanged`, `test_custom_path_with_spaces`, `test_existing_app_is_unchanged`, `test_unsafe_output_is_rejected_before_mutation`. 외부 빌드 도구만 fixture로 대체하고 파일 복사·출력 경로 결과를 검사한다.

```python
self.assertTrue((custom_app / "Contents/MacOS/Con").is_file())
self.assertEqual(existing_app_digest_after, existing_app_digest_before)
self.assertEqual(unsafe_path_fixture.mutated_paths, [])
```

- [ ] **Step 2 — 실패를 확인한다.** `python3 -m unittest discover -s Tests/BuildTests -p 'test_app_output.py' -v`. 현재는 사용자 지정 경로 대신 기본 앱을 건드려야 실패한다.
- [ ] **Step 3 — 출력 경로를 연결한다.** `/`, 저장소 루트, `.git`, 서명 디렉터리 및 이들로 해석되는 심볼릭 링크를 작업 전에 거부한다. 앱 경로는 `.app` 번들로 제한한다. 실제 실행 중인 대상 앱은 교체하지 않는다.
- [ ] **Step 4 — 결과를 검증한다.** `CON_APP_PATH='work/lan-review/Con LAN.app' ./build.sh`와 같은 환경의 `./Scripts/verify-release.sh`. 기존 `Con.app`이 있으면 전후 해시가 같아야 한다. 경로 분리는 설정·Keychain 격리와 다름을 문서화한다.
- [ ] **Step 5 — 커밋한다.** `build: support a separate Mac test app output (#6)`. 경로·검증 결과를 #6에 기록한다.

## Task 4 — Mac 콘솔 진입 정책 · #7

**Files:** 수정 `Sources/SoleLogic/AppModel.swift`, `LibraryScreen.swift`, `Sources/Sole/Model.swift`, `Design.swift`, `ConsoleViews.swift`; 테스트 `Tests/SoleLogicTests/AppModelTests.swift`, `LibraryScreenTests.swift`, `Tests/SoleTests/SoleModelTests.swift`.

**Interfaces:** `AppModel.init(..., consolesEnabled: Bool = false)`와 읽기 전용 `AppModel.consolesEnabled`. Mac의 `SoleModel`만 `true`를 전달한다. `AppModel.discoveryEnabled: Bool`은 이 단계에서 기본 false이며 사용자의 변경만 `con.lan.discoveryEnabled`에 저장한다. 기존 `Destination.consolesShown = false`는 다른 플랫폼의 호환 경로에 유지하고 Mac·공통 모델은 새 옵션을 따른다.

- [ ] **Step 1 — 테스트를 먼저 수정·추가한다.** `testConsolesEnabledControlsDestinationAndMenu`: true 모델은 콘솔 목적지와 메뉴를 제공, false 모델은 cloud를 유지하고 검색 호출 0회. `testMacEnablesConsoles`: Mac 모델이 true. `testManualModeDoesNotStartDiscovery`: 검색을 끄면 콘솔 화면 진입에도 검색 0회, 켜면 시작, 화면 이탈 시 중지. 기존 상수 의존 기대값 수정은 승인된 노출 정책 변경으로 기록한다.

```swift
XCTAssertTrue(macModel.consolesEnabled)
XCTAssertFalse(defaultModel.consolesEnabled)
XCTAssertEqual(searchDisabledSpy.startCount, 0)
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter 'AppModelTests|LibraryScreenTests|SoleModelTests'`. 새 옵션이 없다는 컴파일 실패와 이후 실제 정책 실패를 구분한다.
- [ ] **Step 3 — 모델과 Mac 진입점을 연결한다.** 넓은 창 탭과 좁은 창 메뉴 모두 모델 옵션을 사용한다. 콘솔 화면에 검색 켜기/끄기를 연결하고 `consolesEnabled && destination == .consoles && discoveryEnabled`일 때만 검색한다.
- [ ] **Step 4 — 같은 테스트와 `PortabilityTests`를 실행한다.** 기대: Mac 진입 가능, 기본 공통 모델과 다른 플랫폼은 숨김 유지. 각 플랫폼 컴파일은 SDK가 있을 때 실행하고 없으면 미실행을 기록한다.
- [ ] **Step 5 — 커밋한다.** `feat: expose console navigation on Mac only (#7)`.

## Task 5 — 등록용 계정 ID · #8

**Files:** 수정 `Sources/SoleCore/PSNIdentity.swift`; 새 `Sources/SoleCore/RemotePlayAccount.swift`, `Tests/SoleCoreTests/RemotePlayAccountTests.swift`.

**Interfaces:** `PSNIdentity.registrationAccountIDBytes(_ decimal: String) -> [UInt8]?`. `RemotePlayAccount: Sendable, Equatable`는 `init?(decimalID: String)`, `decimalID: String`, `wireID: [UInt8]`를 제공한다. 기존 `accountIDBytes`는 이 작업에서 바꾸지 않는다.

- [ ] **Step 1 — 알려진 값을 고정한다.** 다음 기대값은 등록 프로토콜 문서에서 왔다. `0`, 음수, 64-bit 범위 초과, Unicode 숫자는 nil이어야 한다.

```swift
let account = RemotePlayAccount(decimalID: "1234567890123456789")!
XCTAssertEqual(account.wireID, [0x15, 0x81, 0xe9, 0x7d, 0xf4, 0x10, 0x22, 0x11])
XCTAssertEqual(Data(account.wireID).base64EncodedString(), "FYHpffQQIhE=")
XCTAssertNil(RemotePlayAccount(decimalID: "18446744073709551616"))
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter RemotePlayAccountTests`. 새 타입 부재를 기록하고 구현 후 같은 테스트를 실행한다.
- [ ] **Step 3 — 등록 전용 변환을 구현한다.** 정규화된 UInt64를 little-endian 8바이트로 바꾼다. 네트워크 응답이나 현재 구현 결과로 기대값을 생성하지 않는다.
- [ ] **Step 4 — 고정 테스트와 `PSNIdentityTests`를 실행한다.** 기대: 알려진 값 일치, 기존 JWT·계정 해석 유지.
- [ ] **Step 5 — 커밋한다.** `fix: encode Remote Play account IDs explicitly (#8)`. 실기 확인은 #12에서 수행한다.

## Task 6 — IPv4 입력 · #9

**Files:** 새 `Sources/SoleCore/LANIPv4.swift`, `Tests/SoleCoreTests/LANIPv4Tests.swift`.

**Interfaces:** `LANIPv4: Sendable, Hashable`의 `init?(_ text: String, broadcastAddresses: Set<String> = [])`와 `text: String`. 입력 앞뒤 공백은 제거한다. 주소 목록은 호출부가 CConPlatform에서 받은 현재 인터페이스 브로드캐스트 목록이다.

- [ ] **Step 1 — 허용/거부 사례를 고정한다.** `" 192.168.1.25 "`는 `"192.168.1.25"`; URL, 포트, IPv6, hostname, 옥텟 >255, `01.2.3.4`, `0.0.0.0`, `255.255.255.255`, `224.0.0.1`은 nil. `192.168.0.255`는 목록에 없으면 허용하고 목록에 있으면 거부한다.

```swift
XCTAssertEqual(LANIPv4(" 192.168.1.25 ")?.text, "192.168.1.25")
XCTAssertNil(LANIPv4("192.168.1.25:9295"))
XCTAssertNil(LANIPv4("192.168.0.255", broadcastAddresses: ["192.168.0.255"]))
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter LANIPv4Tests`.
- [ ] **Step 3 — 값 타입을 구현한다.** DNS 조회·소켓을 사용하지 않는다. 임의의 `.0`·`.255` 주소를 서브넷 정보 없이 일괄 차단하지 않는다.
- [ ] **Step 4 — 고정 테스트와 `PortabilityTests`를 실행한다.** 기대: 플랫폼 의존 없이 동일한 정규화·검증 결과.
- [ ] **Step 5 — 커밋한다.** `feat: validate manual PS5 IPv4 addresses (#9)`.

## Task 7 — 등록 결과와 취소 · #10

**Files:** 수정 `Sources/SoleEngine/Registration.swift`, `RustEngine.swift`; 새 `Tests/SoleEngineTests/RegistrationTests.swift`; 필요 시 기존 `RustEngineTests.swift`의 등록 결과 테스트를 Step 1에서 조정한다.

**Interfaces:** `ConsoleRegistrationResult`는 `credentials: RemotePlayCredentials`, `name: String?`를 가진다. MAC은 `credentials.serverMAC`에 있다. `RegistrationFailure: Error, Equatable`는 `status: UInt32`, `httpStatus: UInt32?`, `applicationReason: UInt32?`를 가진다. `RemotePlayRegistration.registerResult(host: String, targetValue: UInt32, psnAccountID: [UInt8], pin: String) async throws -> ConsoleRegistrationResult`와 `cancel()`을 제공한다. 기존 UInt32 PIN API는 호환 wrapper로 둔다.

- [ ] **Step 1 — 결과·수명 테스트를 작성한다.** `testCopiesRegistrationMetadata`, `testPreservesRejectionCodes`, `testCancelBeforeStart`, `testCancelDuringCallbackCompletesOnce`, `testZeroPaddedPINIsPreserved`. C 호출 adapter를 테스트에서 제어하되 성공 응답을 즉석에서 기대값으로 만들지 않는다. 고정 MAC·키·이름, HTTP 403·app reason `0x80108b02`로 검사한다.

```swift
XCTAssertEqual(failure.httpStatus, 403)
XCTAssertEqual(failure.applicationReason, 0x80108b02)
XCTAssertEqual(spy.requestPIN, "00123456")
XCTAssertEqual(spy.freeCount, 1)
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter RegistrationTests`. 기존 변환이 원인 코드를 버리는 동작도 확인한다.
- [ ] **Step 3 — wrapper를 구현한다.** `con_registration_cancel`을 사용하고 핸들 초기화와 취소 경합을 직렬화한다. 콜백 반환 전 메타데이터를 복사한다. callback context와 continuation·핸들은 한 번만 완료·해제한다. 원문 오류 대신 정의한 코드만 UI에 전달한다.
- [ ] **Step 4 — 고정 Swift 테스트와 기존 Rust 등록/C API 테스트를 실행한다.** `cargo test --manifest-path Engine/Cargo.toml --test registration --test c_api`. 기존 C ABI를 바꾸지 않으면 헤더 변경을 만들지 않는다.
- [ ] **Step 5 — 커밋한다.** `fix: preserve console registration results and cancellation (#10)`.

## Task 8 — 콘솔·계정별 저장 · #11

**Files:** 새 `Sources/SoleLogic/ConsoleRecords.swift`, `Tests/SoleLogicTests/ConsoleRecordsTests.swift`; 수정 `StreamModel.swift`, `Sources/SoleEngine/Credentials.swift`; 기존 `StreamModelTests.swift`·`EngineLinkTests.swift`의 저장 기대값은 Step 1에서 검토한다.

**Interfaces:** `RegisteredConsole`을 새 파일로 옮기고 기존 생성자·JSON 필드를 유지한다. `ownerAccountID: String?`, `manualAddress: String?`, `lastDiscoveredAddress: String?`, `psnDeviceID: String?`를 추가한다. `registrationID: String`은 정규화한 MAC+계정, 소유 미확인 데이터는 별도 legacy 식별자를 사용한다. `ConsoleRecords.merging(_ existing: [RegisteredConsole], with incoming: RegisteredConsole) -> [RegisteredConsole]`과 `StreamModel.remember(_:) -> Bool`을 사용한다.

- [ ] **Step 1 — 저장 계약을 고정한다.** `testReadsLegacyRecordsWithoutAssigningAccount`, `testSameMACDifferentAccountsKeepKeys`, `testWriteFailureDoesNotChangeMemory`, `testAddressesSurviveRestart`, `testRegistrationPINIsNotEncoded`. 기존 JSON의 키와 `hostID` 보존, 새 JSON의 `consolePIN` 부재, 저장 실패 전후 배열 동일을 확인한다. 이전 데이터를 읽을 때 `consolePIN`은 소비하되 재저장·자동 로그인에 쓰지 않는다.

```swift
XCTAssertNil(decodedLegacy.ownerAccountID)
XCTAssertEqual(afterFailedSave, before)
XCTAssertNil(encodedCredentialObject["consolePIN"])
```

- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter 'ConsoleRecordsTests|EngineLinkTests|StreamModelTests'`. 현재 메모리가 저장 전에 바뀌는 사례를 확인한다.
- [ ] **Step 3 — 확장과 저장 순서를 구현한다.** 후보 배열을 만든 뒤 `device.saveConsoles` 성공 시에만 메모리를 교체한다. 새 키의 병합은 MAC+계정으로 한다. legacy 항목은 대상 지정 PIN 재등록 성공 시에만 소유가 확인된다. 같은 MAC의 다른 계정 항목은 남긴다.
- [ ] **Step 4 — 고정 테스트를 실행한다.** 기대: 이전 항목 읽기와 원본 값 보존, 저장 실패 rollback, 다른 계정 키 독립. Keychain 실제 읽기·쓰기는 #12의 실기 과정에서 확인한다.
- [ ] **Step 5 — 커밋한다.** `feat: persist account-scoped console records and LAN addresses (#11)`.

## Task 9 — IP+PIN 등록 화면과 동작 · #12

**Files:** 새 `Sources/SoleLogic/ManualRegistration.swift`, `OperationClock.swift`, `Tests/SoleLogicTests/ManualRegistrationTests.swift`; 수정 `AppModel.swift`, `PSNAuthorization.swift`, `StreamModel.swift`, `StreamSession.swift`, `Sources/Sole/ConsoleViews.swift`. 프로토콜 fixture는 `AccountPageTests.swift`, `AppModelTests.swift`, `TrophyWatchTests.swift`, `LibraryScreenTests.swift`에서 Step 1에 조정한다.

**Interfaces:** `PSNAuthorization.remotePlayAccount() async throws -> RemotePlayAccount`; `StreamPlayer.accountProvider`와 `StreamModel.accountProvider`를 `(() async throws -> RemotePlayAccount)?`로 바꾼다. `StreamModel.register(address: String, pin: String, replacingLegacyID: String? = nil) async`, `cancelRegistration()`. 내부 `ConsoleRegistering`은 Task 7의 `registerResult`·`cancel` 계약이며 `RemotePlayRegistration`을 이 프로토콜에 연결한다. `registrationFactory: () -> any ConsoleRegistering`으로 주입한다. `@MainActor` 프로토콜 `OperationClock`은 `now: Duration`, `sleep(for: Duration) async throws`를 제공한다.

- [ ] **Step 1 — 전체 동작 테스트를 작성한다.** `testRegistersWithoutDiscovery`, `testRejectsMalformedPINBeforeNetwork`, `testPINWithLeadingZeros`, `testRegistrationTimesOutAt30Seconds`, `testAccountChangeDiscardsLateSuccess`, `testCancellationDoesNotSave`, `testDuplicateClickStartsOneRequest`, `testSaveFailureKeepsOldRecord`. PIN `"00123456"` 보존, `"１２３４５６７８"`·`"12a345678"` 거부, 검색 횟수 0, 저장 실패 시 기존 배열 동일을 고정한다. 시계·등록 서비스는 고정 응답과 수동 완료 신호를 갖는 fixture로 만든다.

```swift
XCTAssertEqual(spy.requestPIN, "00123456")
XCTAssertEqual(spy.discoveryStartCount, 0)
XCTAssertEqual(cancelledFixture.saveCount, 0)
XCTAssertEqual(accountSwitchedFixture.saveCount, 0)
```

- [ ] **Step 2 — Red를 기록하고 테스트 기준을 커밋한다.** `swift test --scratch-path work/sole-review-build --filter ManualRegistrationTests`. 새 accountProvider 계약에 필요한 기존 fixture 수정은 이 단계 전에 끝낸다.
- [ ] **Step 3 — 제품 코드와 화면을 연결한다.** 입력 검증 → 계정 확인 → 등록 통신 → 저장 순서를 구현한다. 30초는 계정 인증 완료 후 시작한다. 계정 전환·로그아웃·취소·종료 시 세대를 바꿔 이전 결과를 무시한다. IP 등록은 PS5 target으로 실행하고 검색 결과를 만들도록 강제하지 않는다. 기존 검색 대상 등록 진입점도 이 공통 경로를 사용한다.
- [ ] **Step 4 — 자동 테스트와 실제 등록을 검증한다.** 고정 테스트, 기존 인증·모델 테스트 후 [실기 안내](../../testing/ps5-lan-validation.md)의 수동 등록 중 등록·저장·오류 재시도를 실행한다. 재생·재시작 검증은 #13에서 끝낸다. 새 문구는 기존 `loc()`·번역 생성기를 사용하며 테스트는 언어 설정을 고정한다.
- [ ] **Step 5 — 커밋과 실제 결과를 기록한다.** `feat: register a PS5 by IPv4 and PIN on Mac (#12)`. 실기 등록을 하지 못하면 이슈는 열어 둔다.

## Task 10 — 저장 주소로 LAN 재생 · #13

**Files:** 새 `Sources/SoleEngine/ConsoleSessionDriver.swift`, `Tests/SoleLogicTests/LANConnectionTests.swift`; 수정 `Sources/SoleEngine/Session.swift`, `Sources/SoleLogic/StreamModel.swift`, `StreamSession.swift`, `Sources/Sole/ConsoleViews.swift`.

**Interfaces:** `StreamModel.connect(registeredID: String, addressOverride: String? = nil) async`. `ConsoleSessionDriver`는 기존 `RemotePlaySession`의 `start`, `stop`, `submitLoginPIN`, `requestKeyframe`, `setControllerState`, `roundTrip`, `hiddenPictures` 메서드 계약을 그대로 가진다. `RemotePlaySession`이 이를 구현한다. 내부 `sessionFactory`는 기존 콘솔용 initializer와 같은 입력·콜백을 받아 `any ConsoleSessionDriver`를 반환한다. 테스트 factory는 네트워크를 열지 않고 요청 host/profile과 callback을 기록한다.

- [ ] **Step 1 — 연결·정리 테스트를 고정한다.** `testConnectsSavedAddressWithoutDiscoveryOrAuth`, `testExplicitAddressWins`, `testCredentialsMatchSelectedAccount`, `testFreshSessionOnReconnect`, `testConnectionTimesOutAt45Seconds`, `testLoginPINWaitPausesDeadline`, `testLateEventAfterCancelIsIgnored`, `testDisconnectReleasesMediaAndInput`. factory가 받은 해상도=1080·fps=60, 미디어 hevc=false, accountProvider 호출=0, 발견 목록=[]에서도 연결하는지 검사한다. 이전 8자리 PIN이 세션 로그인 암호로 전달되지 않는지 검사한다.

```swift
XCTAssertEqual(spy.profile.resolution, 1080)
XCTAssertEqual(spy.profile.fps, 60)
XCTAssertFalse(deviceSpy.hevc)
XCTAssertEqual(spy.accountProviderCalls, 0)
XCTAssertEqual(cancelledFixture.sessionStopCount, 1)
```

  테스트 고정 전에 `Engine/src/stream.rs`, `Engine/src/session/control.rs`, 기존 `Engine/tests/stream*.rs`에서 재생 중 무수신 종료 기준을 확인해 #13에 시간·복구 행동을 기록한다. 기준이 없거나 결함이 있으면 독립 수정 이슈를 생성하고 #13 완료의 선행 조건으로 연결한다. 구현·실기 실패를 본 뒤 기대 시간을 바꾸지 않는다.
- [ ] **Step 2 — Red를 기록한다.** `swift test --scratch-path work/sole-review-build --filter LANConnectionTests`. 현재는 `DiscoveredConsole` 없이 연결하는 API가 없음을 기록한다.
- [ ] **Step 3 — 저장 항목 연결과 종료를 구현한다.** 명시 주소 → 같은 MAC의 현재 검색 주소 → 저장 주소 순으로 고른다. owner가 확인된 선택 항목의 키만 사용한다. `model.account == nil`만으로 기존 등록의 재생을 비활성화하지 않는다. 45초 연결 제한과 PIN 대기 중 정지/재개, 세대 확인을 적용한다. 종료 시 미디어·입력·피드백을 정리한다.
- [ ] **Step 4 — 고정 테스트와 실기를 수행한다.** 기존 `StreamModelTests`·`RustEngineTests`·클라우드 관련 테스트를 실행하고 실기 안내의 재실행, 30분 재생, 재접속 5회, 네트워크 단절·복구를 확인한다. 무수신 상태도 Step 1에서 고정한 종료·복구 기준으로 검증한다. 실기 실패 상태로 다음 검색 구현을 시작하지 않는다.
- [ ] **Step 5 — 커밋하고 결과를 기록한다.** `feat: connect saved PS5 consoles over LAN (#13)`. 실기·회귀 결과가 모두 기록된 뒤에만 #13을 완료 처리한다.

## 문서 자체 검토

Task 1–4는 빌드·서명·Mac 진입, Task 5–9는 등록과 저장, Task 10은 재생과 실기를 담당한다. 설계의 자동 검색·깨우기·PIN 없는 등록은 별도 계획과 실제 이슈 #14–#21에 연결되어 있다. 외부 게임 재생은 구현하지 않는다.

등록 30초와 연결 45초, MAC+계정 저장, 계정 전환 취소, IPv4 입력, 이전 데이터, 서명 보존은 각각 테스트 Task에 연결했다. 내부 시계·등록 서비스·세션 factory의 계약은 후속 계획에서도 유지한다. 이번 문서 작성 중 제품 코드·테스트·도구 설치·실기 검증은 수행하지 않았다.
