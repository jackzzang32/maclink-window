# MacLink Connector 1.4.4-win.4

Windows 10/11 x64 · [fivebellhyun / MacLink](https://github.com/fivebellhyun/MacLink) 기반 비공식 비상업용 시험판입니다. 이번 버전은 등록 창이 있는 Windows 커넥터입니다.

[**설치 파일과 전체 소스 ZIP 받기**](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Codex-Repaired-win4.zip) · [설치 EXE만 받기](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Setup-win4.exe)

1. 일반 사용자로 Python 3.12 x64가 설치된 PC에서 기존 커넥터를 종료합니다. ZIP을 모두 풀고 **MacLink-Setup.exe**를 실행하세요.
2. 설치 후 **예**를 눌러 프로그램을 열고, 처음이거나 인증이 거절된 PC는 **등록 시작**을 누릅니다. 본인 Google 계정으로 로그인하고 PC에 표시된 6자리 확인 코드를 웹에 입력한 뒤 **이 Mac 연결**을 누르세요.
3. 필요한 제어와 소리를 선택하세요. 자동 연결을 원하면 **Windows 로그인 후 선택한 권한으로 자동 연결**을 체크해 승인합니다. **연결 시작**을 누르고 온라인 표시를 확인하세요.

이 설치본은 기존 GUI 버전의 등록 경로를 유지합니다. 이전 명령줄 시험판과는 설정 위치가 다릅니다. 다른 버전이 동시에 실행되지 않게 해 주세요. Windows 설치 파일은 Linux에서 교차 빌드했으며 서명되지 않았습니다. 실제 Windows와 Google 로그인은 검증 전입니다.

[한국어 설치·제거 안내](win4/README.md) · [수정 내용 및 시험 결과](win4/docs/REPORT.ko.md) · [SHA-256](SHA256SUMS.txt) · [라이선스](LICENSE.md)

![MacLink 등록 창의 Linux Tk 미리보기](win4/docs/registration-preview.png)

---

## 이전 실험판 1.4.4-win.3

Windows 10/11 x64용 비공식 시험판입니다. [fivebellhyun / MacLink](https://github.com/fivebellhyun/MacLink)를 기반으로 만들었습니다. 비상업용으로만 사용하세요.

[**Windows ZIP 받기**](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Windows-win3.zip) · [설치 및 제거](INSTALL-win3.ko.md) · [수정 사항과 시험 결과](docs/WIN3.ko.md) · [SHA-256](SHA256SUMS.txt)

1. Python 3.12 x64와 Python Launcher를 설치하고 기존 커넥터를 종료하세요.
2. ZIP을 계속 보관할 새 폴더에 모두 풀어 주세요. 새 등록이나 인증 거절 시 **Register-Windows.cmd**를 실행하세요. 정상 등록된 PC는 **Start-Windows.cmd**로 실행하세요.
3. 등록할 때 Google 계정과 PC 이름을 확인하고 창에 나온 6자리 확인 코드를 브라우저에 입력한 뒤 **이 Mac 연결**을 누르세요.
4. 원하는 공유 권한을 선택하세요. Windows 로그인 후 자동으로 접속을 대기하려면 마지막 자동 연결 질문에 **예**를 선택하세요. 트레이에서 **입력 진단**, **로그인 시 자동 연결 해제**, **공유 중지 및 종료**를 사용할 수 있습니다.

ZIP에는 설치용 EXE도 포함됩니다. 위 방법으로 실행한 경우 별도 설치가 필요 없습니다. 설치 파일은 Linux에서 Windows x64 대상으로 교차 빌드했으며 서명과 실제 Windows 구동 검증은 마치지 않았습니다. 보안 차단을 해제하지 마세요.

- [Windows·macOS·웹 전체 소스와 빌드 스크립트](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Complete-win3.zip)
- [선택 도구 · 큰 ZIP을 24MiB씩 나누는 오프라인 HTML](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Split.zip) — 압축을 푼 뒤 HTML을 열어 사용합니다. 파일을 외부로 전송하지 않습니다.

---

## 이전 버전 1.4.4-win.2

Windows 10/11 x64용 비공식 시험판입니다. 원작은 [fivebellhyun / MacLink](https://github.com/fivebellhyun/MacLink)이며 비상업적 이용만 허용됩니다.

[**Windows 패키지 ZIP 받기**](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Windows-win2.zip) · [설치 EXE 없이 소스만 받기](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Windows-Source.zip)

GitHub에 로그인한 뒤 위 링크를 사용하세요. 직접 다운로드가 열리지 않으면 위 파일 목록에서 원하는 ZIP을 선택하고 **Download raw file**을 누르세요.

1. [Python 3.12 x64](https://www.python.org/downloads/release/python-31210/)와 Python Launcher를 설치합니다.
2. Windows 패키지를 새 폴더에 모두 풀고 기존 커넥터를 종료합니다.
3. [해시](SHA256SUMS.txt)를 확인하고 MacLink-Windows-Setup.exe를 실행합니다. 시작 메뉴에서 MacLink Windows를 선택합니다.
4. 본인의 Google 계정으로만 등록하고 원하는 공유 항목을 선택합니다. 트레이에서 언제든지 종료할 수 있습니다.

설치 파일은 Linux에서 교차 빌드했으며 서명되지 않았습니다. Windows 실기 검증 전입니다. 시스템에서 차단되면 보안 기능을 끄지 마세요. 소스 실행판에는 별도 README가 있습니다.

[설치 및 제거 방법](INSTALL.ko.md) · [변경 사항](docs/ANALYSIS.ko.md) · [테스트 보고서](docs/TESTS.ko.md) · [라이선스](LICENSE.md)

## 전체 소스와 별도 빌드

- [Windows·macOS·웹 전체 소스, 설치 EXE, 빌드 스크립트](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Complete-win2.zip)
- [로컬에서 빌드한 웹 결과물](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Web-build.zip)

Windows 사용자는 상단의 Windows 패키지 하나만 받으면 됩니다. 웹 빌드는 운영 서버에 배포하지 않았습니다.
