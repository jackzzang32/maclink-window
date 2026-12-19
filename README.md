# MacLink Connector 1.4.4-win.4

Windows 10·11 x64용 비공식 시험판입니다. [fivebellhyun의 MacLink](https://github.com/fivebellhyun/MacLink)를 기반으로 만들었습니다. 비상업용으로만 사용하세요.

## 다운로드

**[Windows 설치 파일 받기 (.exe)](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Setup-win4.exe)**

소스와 빌드 스크립트도 필요하면 [설치 파일과 소스가 든 ZIP](https://github.com/jackzzang32/maclink-window/raw/refs/heads/downloads-win2/MacLink-Codex-Repaired-win4.zip)을 받으세요. 두 파일 중 하나만 받으면 됩니다. 직접 다운로드가 열리지 않으면 위 파일 목록에서 파일을 선택한 뒤 **Download raw file**을 누르세요.

## 처음 연결할 때

1. [Python 3.12 x64](https://www.python.org/downloads/release/python-31210/)와 인터넷 연결이 필요합니다. 기존 커넥터를 종료하고 **MacLink-Setup-win4.exe**를 실행하세요. ZIP을 받았다면 압축을 모두 풀고 **MacLink-Setup.exe**를 실행하세요.
2. 설치 후 **예**를 눌러 창을 엽니다. 처음 등록하거나 인증이 거절된 경우 **등록 시작**을 누르세요. 브라우저에서 본인 Google 계정으로 로그인하고 앱의 6자리 코드를 입력한 뒤 **이 Mac 연결**을 누릅니다.
3. 필요한 제어와 소리 권한을 선택합니다. 자동 연결을 원하면 **Windows 로그인 후 선택한 권한으로 자동 연결**을 체크하고 승인하세요. **연결 시작**을 누른 뒤 온라인 표시를 확인합니다.

기존 GUI 버전의 등록 정보는 유지됩니다. 이전 명령줄 버전은 설정 위치가 다르므로 동시에 실행하지 마세요. 설치 파일은 Linux에서 교차 빌드했으며 서명되지 않았습니다. 실제 Windows 설치와 Google 로그인은 검증 전입니다.

[설치·제거 안내](win4/README.md) · [수정 내용과 시험 결과](win4/docs/REPORT.ko.md) · [SHA-256](SHA256SUMS.txt) · [라이선스](LICENSE.md) · [외부 구성 요소 고지](THIRD_PARTY_NOTICES.md)

![Linux 시험 화면에서 확인한 MacLink 등록 창](win4/docs/registration-preview.png)

<details>
<summary>이전 버전 자료 찾기</summary>

[정리 전 파일 목록](https://github.com/jackzzang32/maclink-window/tree/37c0a85c01aadc3647b4b738a36b591184ea5a73)에서 win.2와 win.3 설치 파일, 전체 소스, 웹 빌드와 시험 기록을 볼 수 있습니다. 이전 버전을 받으려면 해당 목록에서 파일 이름을 선택한 뒤 **Download raw file**을 누르세요.

</details>
