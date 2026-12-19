# MacLink Windows 1.4.4-win.3

Windows 10/11 x64 주 모니터를 본인의 MacLink 계정에 공유하는 비공식 커넥터입니다. 원작은 [fivebellhyun / MacLink](https://github.com/fivebellhyun/MacLink/tree/ae609f0b4da34cb4dbbdd3df361e923fbc0ec5ec)입니다. 원작 라이선스에 따라 비상업용으로만 사용하세요. 재배포 시 LICENSE.md와 THIRD_PARTY_NOTICES.md를 유지하세요.

**시험판**입니다. Windows 설치 파일은 Linux에서 교차 빌드했습니다. 실제 Windows에서 설치, Google 로그인, 장치 권한과 실시간 제어는 검증 전입니다. 원본 사이트나 운영 DB를 변경할 필요가 없습니다.

## ZIP을 받아 바로 실행하기

1. 이전 커넥터가 켜져 있다면 트레이에서 종료하세요. Python 3.12 x64와 Python Launcher가 설치된 PC에서 ZIP을 **계속 보관할 새 폴더**에 모두 풉니다. 폴더를 옮기면 로그인 시 시작 경로가 바뀝니다. 기존 .venv를 복사하지 마세요.
2. 처음 등록하거나 `error revoked`가 뜬 경우 **Register-Windows.cmd**를 두 번 클릭하세요. 확장자가 숨겨져 있으면 **Register-Windows**로 보입니다. 이미 정상 등록된 PC는 **Start-Windows.cmd**를 사용하세요. 처음에는 인터넷에서 필수 패키지를 설치하므로 잠시 기다리세요.
3. 기존 등록 교체 확인이 나오면 **예**를 누릅니다. 브라우저에서 본인 Google 계정과 기기 이름을 확인합니다. 검은 창에 표시된 **6자리 등록 코드**를 브라우저의 **확인 코드** 칸에 입력하고 **이 Mac 연결**을 선택합니다. 기존 사이트에서는 Windows 기기에도 같은 문구가 나옵니다. 본인이 요청한 경우에만 승인하고 등록 코드는 공유하지 마세요.
4. Windows 창으로 돌아가 **화면 공유**에 동의하고 키보드·마우스 제어와 시스템 소리를 각각 선택합니다. 마지막 **Windows 로그인 후 자동 연결할까요?**에 **예**를 누르면 다음 로그인부터 선택한 권한으로 실행됩니다. **아니요**를 누르면 자동 연결을 끄고 현재 한 번만 공유합니다.
5. 검은 창에 `MacLink: online idle`이 나타나면 이 창을 열어 두세요. 다른 기기에서 [MacLink](https://www.maclink.cloud/)에 같은 Google 계정으로 로그인하고 **내 기기**에서 이 PC를 선택합니다. 원격 제어를 허용했다면 화면 안을 한 번 클릭하세요.

소스 실행과 설치본 실행 중 한 가지만 선택하세요. 위 과정을 마쳤으면 설치 파일을 추가로 실행할 필요가 없습니다.

## 설치 프로그램 사용하기

1. python.org의 [Python 3.12.10 64비트](https://www.python.org/downloads/release/python-31210/) 또는 호환되는 정식 CPython 3.12 x64를 설치합니다. 표준 Windows 설치 프로그램에서 pip와 Python Launcher를 선택하세요. 스토어 전용 설치나 임베디드 배포판은 별도 등록이 없어 설치 프로그램이 찾지 못할 수 있습니다.
2. 받은 ZIP 파일의 압축을 로컬 폴더에 모두 풉니다. 기존 시험판이 실행 중이면 종료하세요. 기존 등록 파일은 그대로 두세요.
3. 일반 사용자로 MacLink-Windows-Setup.exe를 실행합니다. 서명되지 않은 x64 설치 파일이므로 출처와 SHA-256을 확인하세요. 보안 정책이 실행을 차단하면 보안 기능을 해제하지 마세요. 아래의 소스 실행 경로를 사용할 수 있습니다.
4. 설치를 승인하면 현재 사용자 전용 폴더에 가상환경을 만들고 PyPI에서 해시가 고정된 패키지 32개를 설치합니다. 인터넷이 필요합니다. 설치 완료 후 새 등록을 시작할지 묻습니다. 재등록은 **예**를 선택하세요. 정상 등록을 유지하려면 **아니요**를 선택하세요.
5. 기존 설정으로 다시 실행하려면 시작 메뉴에서 **MacLink Windows**를 선택합니다. 처음에는 브라우저에서 Google 계정에 로그인하고 본인 PC의 콘솔에 표시되는 6자리 코드를 입력해 승인하세요. 웹에 Mac 또는 MacBook으로 표시될 수 있습니다. 등록 코드와 기기 키는 타인에게 전달하지 마세요.
6. 화면 공유, 마우스·키보드 제어, 시스템 재생 소리를 각각 확인합니다. 허용하는 항목만 **예**를 선택합니다. 로그인 후 자동 연결도 별도로 동의해야 합니다. 기본값은 거부입니다. 제어 허용 시 동일 계정의 접속자는 사용자 권한으로 PC를 조작할 수 있습니다.
7. 콘솔에 online이 나오면 다른 기기에서 [MacLink](https://www.maclink.cloud/)에 같은 계정으로 로그인하고 내 기기에서 연결합니다. 제어를 허용하지 않았다면 보기 전용을 선택하세요. 화면이 표시된 뒤 원격 화면 내부를 클릭해 입력 포커스를 얻습니다. 재연결 후 다시 클릭하세요.

## 사용과 진단

- 트레이 아이콘의 빨간 표시와 메뉴에서 활성 연결, 원격 제어 또는 보기 전용 상태를 확인합니다. **공유 중지 및 종료** 또는 Ctrl+C를 사용하면 로컬 입력·전송을 중단하고 서버에 종료를 요청합니다. 네트워크 장애로 종료 요청이 전달되지 않으면 웹에서 세션을 종료하세요.
- 자동 연결은 이 PC의 같은 Windows 사용자로 로그인한 뒤 시작합니다. 콘솔과 트레이가 표시되며 다른 기기에서 같은 Google 계정으로 접속해야 합니다. 로그인 화면과 UAC 제어는 지원하지 않습니다. **로그인 시 자동 연결 해제**로 다음 로그인의 자동 시작을 끕니다. 현재 연결까지 끝내려면 **공유 중지 및 종료**를 선택하세요. 권한을 바꾸려면 종료 후 수동으로 다시 실행하세요.
- 트레이에서 **연결 로그 열기**를 선택합니다. 로그는 %LOCALAPPDATA%\MacLinkWindows\connector.log에 저장됩니다. 입력 내용이나 화면은 기록하지 않습니다. network 뒤의 수치는 순서대로 영상 RTT(ms), 손실률(%), 영상 전송률(kbit/s), 너비 상한, FPS 상한, 생성 프레임 수, 폐기·변환 실패 수입니다. 측정 전 RTT/손실은 -1입니다.
- 트레이에서 **입력 진단**을 열면 현재 제어 채널의 상태, 최근 브라우저 확인 요청, 입력 수신·처리·실패 횟수가 나옵니다. 숫자를 갱신하려면 창을 다시 여세요. 수신이 0이면 웹의 제어 모드와 화면 클릭 여부를 확인하세요. 처리 횟수가 늘어도 대상 앱이 반응하지 않으면 일반 권한의 메모장에서 확인하세요.
- 입력이 되지 않으면 원격 제어 승인과 브라우저 포커스부터 확인합니다. input_rejected는 권한·순서·형식 거절, input_error는 주입 실패, sequence_gap은 순서 누락, channel_closed와 channel_timeout은 채널 종료와 응답 지연입니다. 관리자로 실행한 프로그램과 UAC 창에는 Windows가 입력을 막을 수 있습니다. 보안 데스크톱은 지원하지 않습니다. Ctrl이 Windows 키처럼 동작하면 웹 설정에서 Ctrl을 Control로 매핑하세요.
- 시스템 소리는 기본 스테레오 출력장치의 WASAPI 루프백만 사용합니다. 소리를 허용한 뒤 브라우저에서도 켜세요. 재생 장치가 바뀌면 재시작이 필요할 수 있습니다. 마이크는 열지 않습니다.
- `error revoked`는 서버가 기기 인증을 거절한 경우에 나타납니다. 프로그램 폴더를 지워도 이전 키는 %LOCALAPPDATA%\MacLinkWindows\config.json에 남습니다. 새 승인이 끝나야 로컬 키를 교체합니다. 원격 기기는 자동으로 삭제하지 않습니다. 새 키도 거절되면 내 기기 목록과 Google 계정을 확인하세요. 인증 거절 시 자동 연결은 해제됩니다.
- 소스 실행본은 Register-Windows.cmd 또는 `Start-Windows.cmd --register`로 재등록할 수 있습니다. 설치본은 실행 중인 커넥터를 종료하고 아래 명령을 사용합니다.

```bat
"%LOCALAPPDATA%\Programs\MacLinkWindows\venv\Scripts\python.exe" -X utf8 "%LOCALAPPDATA%\Programs\MacLinkWindows\host\windows.py" --register
```

## 업데이트와 제거

1. 트레이에서 **로그인 시 자동 연결 해제**를 선택하고 공유를 중지합니다.
2. Windows 설정 → 앱 → 설치된 앱 또는 앱 및 기능 → MacLink Windows → 제거를 선택합니다. CPython 3.12는 커넥터 제거가 끝날 때까지 유지하세요.
3. 설치 프로그램은 %LOCALAPPDATA%\Programs\MacLinkWindows 아래의 전용 가상환경·호스트와 등록한 바로 가기, 시작 항목을 제거합니다. 이 전용 폴더에는 다른 파일을 넣지 마세요. 새 설치 파일을 실행하면 이전 등록을 이어 쓸 수 있습니다.
4. 사용자 데이터 %LOCALAPPDATA%\MacLinkWindows의 config.json, 설정 및 로그는 남습니다. 완전한 접근 해제는 웹에서 기기를 폐기하고, 필요할 때만 이 폴더를 직접 삭제하세요. 소스 실행본만 사용했다면 시작 항목을 해제하고 압축을 푼 폴더를 정리합니다.

## 소스 실행과 빌드

- Windows 소스 폴더에서 Check-Windows.cmd를 먼저 실행합니다. 실제 주 모니터 한 장을 메모리에서 변환하고 캡처 방식과 재생 장치 유무를 확인합니다. 저장·전송·입력 주입은 없습니다. Start-Windows.cmd로 콘솔을 실행합니다. 설치 EXE 없이 동작하며 .venv와 인터넷이 필요합니다.
- Windows에서 Build-Windows.cmd를 실행하면 별도 빌드 환경에 ziglang 0.13.0을 설치하고 build\MacLink-Windows-Setup.exe를 만듭니다. Linux에서 재현하려면 Python 3.12 가상환경에 ziglang==0.13.0을 설치하고 python scripts/build_windows.py를 실행합니다.
- macOS 13 이상에서 원본 메뉴 막대 앱은 bash Build-macOS.sh로 빌드합니다. Python 3.12와 Xcode 명령행 도구가 필요합니다. 산출물은 upstream/dist 아래에 생성됩니다. 원본 macOS 안내는 upstream/README.ko.md에 있습니다.
- 웹은 upstream/MackLink_Web에서 Node 24, pnpm 11.25.0으로 pnpm install --frozen-lockfile --ignore-scripts, pnpm test, pnpm typecheck, pnpm build 순으로 검증합니다. 로컬 빌드로 운영 사이트는 바뀌지 않습니다.
- 전체 패키지의 docs/WIN3.ko.md, docs/ANALYSIS.ko.md, docs/TESTS.ko.md에 상세 분석, 변경 내역, 시험 결과와 한계를 기록했습니다. Windows 설치본에는 실행 파일과 호스트 소스가 포함됩니다.
