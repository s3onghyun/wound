# Contributing

Issues and pull requests are welcome. Wound is one Swift package with no dependencies, so a Mac with Xcode or the Command Line Tools is all you need.

## Find something to work on

- Small, start-ready tasks: [open `good first issue` issues](https://github.com/s3onghyun/wound/issues?q=is%3Aopen+label%3A%22good+first+issue%22). Each one lists the files to touch, the commands to run, when it is done and its size.
- For something without an issue, open one first unless it is a typo-size fix.

**Claiming:** comment on the issue that you would like to take it. A maintainer assigns it to you; please wait for the assignment before opening a pull request. If an issue is already assigned, pick another one.

## Set up

Requirements: macOS 14 or later and the Swift 6 toolchain from Xcode or the Command Line Tools.

```sh
git clone https://github.com/<you>/wound && cd wound
swift build
swift test                  # the full test suite
swift run Wound --self-test # movement checks only, no test framework needed
```

To run the app itself, see [README → Run from source](README.md#run-from-source).

With only the Command Line Tools and no Xcode, `swift test` needs the extra framework flags shown in [README → Tests](README.md#tests).

## Make a change

1. Fork the repository and create a branch.
2. Keep the change small and focused on one issue. No new dependencies.
3. Add or update a test in `Tests/WoundTests/` or a check in `Sources/Wound/MovementModelChecks.swift` for any behaviour change, and run `swift test`.
4. A new interface string goes into both `Resources/en.lproj/Localizable.strings` and `Resources/ko.lproj/Localizable.strings`; `swift test` fails when one is missing.
5. Update `README.md` when you change how the app is used or run.
6. Open a pull request that says what changed, why, and how you tested it, and links the issue (`Fixes #<number>`).

The tests also guard the Mac App Store build: shipped code must not call `Bundle.module`, and must not use an Apple required-reason API that `Resources/MAS/PrivacyInfo.xcprivacy` does not declare.

## What CI does

Every push and pull request, including one from a fork, runs `.github/workflows/ci.yml` on `macos-15` with read-only permissions and no secrets: `swift build -c release --product Wound`, then `swift test`. For a first-time contributor, a maintainer approves the workflow run before it starts. The release workflow runs only on version tags and manual runs.

---

## 기여하기 (한국어)

이슈와 PR 환영합니다. Wound는 의존성 없는 Swift 패키지 하나라서 Xcode 또는 Command Line Tools가 설치된 Mac만 있으면 됩니다.

- **할 일 찾기**: [`good first issue` 이슈](https://github.com/s3onghyun/wound/issues?q=is%3Aopen+label%3A%22good+first+issue%22)에 고칠 파일, 실행 명령, 완료 조건, 규모가 적혀 있습니다. 이슈가 없는 변경은 오타 수준이 아니면 이슈부터 열어 주세요.
- **맡기**: 이슈에 맡겠다고 댓글을 달고, 할당된 뒤에 PR을 열어 주세요. 이미 할당된 이슈는 피해 주세요.
- **준비**: macOS 14 이상, Swift 6 툴체인. `swift build`, `swift test`(전체 테스트), `swift run Wound --self-test`(무브먼트 검사만). 앱 실행은 [README → Run from source](README.md#run-from-source). Xcode 없이 Command Line Tools만 있으면 [README → Tests](README.md#tests)의 플래그를 붙입니다.
- **변경**: 이슈 하나에 작은 변경, 새 의존성 금지. 동작이 바뀌면 `Tests/WoundTests/`나 `MovementModelChecks.swift`에 검사를 더하고 `swift test`를 돌립니다. 새 UI 문구는 `en.lproj`와 `ko.lproj`의 `Localizable.strings` 양쪽에 넣습니다(빠지면 테스트 실패). PR에는 무엇을·왜·어떻게 확인했는지와 `Fixes #<번호>`를 적어 주세요.
- **CI**: 모든 push와 PR에서 `macos-15`로 `swift build -c release --product Wound`와 `swift test`를 돌립니다(읽기 전용, 시크릿 없음). 첫 기여는 메인테이너가 실행을 승인한 뒤 시작됩니다.
