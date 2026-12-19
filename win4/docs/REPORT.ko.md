# 1.4.4-win.4 보수 내역과 시험 결과

## 기준

올려주신 MacLink-Codex-Source.zip의 56개 파일을 별도 브랜치 feature/repair-codex-source의 커밋 ea5fa3e에 보존하고 그 사본에서 개발했다. 원본 ZIP의 SHA-256은 `c7cdb91072105b4e854b00f68cebce301c3df4d35d7fc5ba5b51bc39f8219af5`이다. [fivebellhyun/MacLink main의 ae609f0](https://github.com/fivebellhyun/MacLink/tree/ae609f0b4da34cb4dbbdd3df361e923fbc0ec5ec)에서 등록, 웹 제어, 에이전트 요청, 코덱과 의존성 규격을 확인했다. 원래 Windows GUI와 설정 경로를 유지했다. macOS 빌드는 별도 macOS 폴더의 원작 1.4.4 소스에 연결했다. 외부 웹 서비스 배포, DB 변경 및 원본 병합은 하지 않았다.

## 코드로 확인한 문제와 조치

| 위치 | 확인한 문제 | 변경 |
|---|---|---|
| maclink.py, input_channel.py | 동일 이름의 채널이 기존 채널을 대체할 수 있었다. 채널이 닫히면 누른 키만 풀고 제어 채널을 다시 열지 않았다. | 원본 웹이 생성하는 순서 보장 control 채널 하나만 수락한다. 지연된 이전 채널의 이벤트를 무시한다. 채널 종료·개통 지연·통신 정체 시 승인된 세션에서 recover를 요청한다. 로컬 연결 중지는 end를 보낸다. |
| windows_backend.py | 허용 여부가 항상 참이었다. 중복 순번을 무시해도 성공 건수가 증가했다. | 현재 입력 데스크톱과 사용자가 허용한 권한을 확인한다. 조회 전용과 원격 제어 모드까지 세션 식별에 포함한다. 클릭, 우클릭 드래그, 휠, 키, UTF-16 입력, 순서 공백 및 중지 시 해제 경로를 점검했다. |
| windows_setup.py, windows_tray.py | 인증 거절로 작업이 종료돼도 GUI가 일반 대기 상태로 돌아갔다. 이전 자동 실행은 새 기기의 권한을 구분하지 않았다. | HTTP 401/403이면 UI를 다시 보여주고 재등록을 안내한다. 제어 및 소리의 초기값은 꺼짐이다. 현재 사용자와 기기 등록, 실행 경로, 공유 권한에 맞는 자동 연결 동의가 있어야 한다. 등록 키 변경 및 권한 변경 시 재승인이 필요하다. 창이 비정상 종료되면 작업 프로세스도 공유를 멈춘다. |
| app_runtime.py, bounded_log.py | 부모가 작업 로그를 계속 열어 두어 Windows에서 이름 변경이 막힐 수 있었다. 큰 UTF-8 메시지의 바이트 경계 처리에 오차가 있었다. | 작업 프로세스가 connector.log를 단독 관리한다. 파일당 5 MiB, 이전 파일 3개를 보관한다. UI 오류용 window.log도 같은 한도를 적용한다. 24시간 지난 원자적 쓰기 임시 파일만 정리한다. 입력 통계는 수치와 채널 상태만 저장한다. |
| capture.py, media.py, network.py | 250ms 초과 프레임을 집계만 했다. 세션마다 캡처 실행기가 추가됐다. | DXGI와 MSS 대체 경로를 사용한다. 캡처 스레드 하나와 대기 작업 한 개, DXGI 버퍼 최대 두 개로 제한한다. 250ms 넘은 프레임과 권한이 변경된 프레임은 버린다. 정지 화면에도 FPS 제한을 적용하고 주기적으로 다시 캡처한다. |
| windows_audio.py, media.py | 읽기를 마친 후 권한 세대를 확인해 이전 소리가 섞일 가능성이 있었다. 출력 장치가 분리되면 재시도에 제약이 있었다. | WASAPI 재생 장치만 선택한다. 읽기 전후 세대와 권한을 대조한다. 영상·오디오 시계 시작점 통일, Opus와 Ultra PCM 유지, 100ms 분량 큐, 150ms 경과 샘플 폐기, 음소거 시 캡처 및 송신 중단, 장치별 재시도를 적용한다. |
| requirements-windows.txt, windows.lock | 첨부본은 원작의 WebRTC 전송 의존성을 고정하지 않았다. cffi 상한이 현재 cryptography 요구 사항과 충돌했다. | 원작의 aiortc, pyOpenSSL, cryptography, aioice, pylibsrtp, pyee 버전을 맞췄다. 설치본은 Python 3.12 x64 휠을 해시로 검증한다. |

사용자 계정 승인과 웹 세션 확인은 기존 방식을 따른다. HTTPS 에이전트 요청은 리디렉션을 거부하며 WebRTC의 DTLS-SRTP와 SCTP를 유지한다. 기본 ICE 경로는 직접 연결을 우선하며 기존 웹에서 제공하는 TURN 후보를 사용한다. 추가 중계 서버를 만들지 않았다. 서버 확인이 17초 이상 오래되면 영상·입력·소리를 차단한다. 기존 피어를 최장 30초간 유지해도 권한 시간은 늘어나지 않는다. RTCP 측정 손실률 5% 이상 또는 RTT 350ms 이상이 두 번 이어지면 요청한 화질 내에서 해상도·FPS 상한을 낮춘다. 양호한 표본 여섯 개가 모여야 한 단계 복구한다.

## 실제 수행한 검사

Linux x86-64에서 Python 3.12를 사용했다. GUI 조작 검사는 별도 Linux 가상 디스플레이와 시스템 Python 3.13의 Tk 8.6을 사용했다. 등록과 트레이, Windows API 호출은 테스트용으로 대체했다.

- 첫 실행에서 테스트 환경의 NumPy가 없어 3개가 실패했고 첨부본에 lib/quality.ts가 없어 선택 검사 1개가 실패했다. NumPy 설치와 원본의 동일한 웹 화질 계약 파일 복원 후 다시 확인했다.
- 기본 71개, 선택 16개, 실제 Tk 위젯을 조작한 GUI 5개로 **총 92개 통과**. 모의 401·403 응답, 등록 취소, 승인 후 저장, 자동 연결 허용과 차단, 창 재표시, 설치·제거 흐름, 로그, 버퍼, 순서와 권한을 확인했다.
- [반복 시험 CSV](loopback.csv)는 약 73초간 로컬 암호화 WebRTC 세션 20회 기록이다. 제어 채널을 19회 강제 종료하고 새 세대의 영상, Opus, PCM 및 제어 응답을 받았다. 마지막에는 로컬 중지를 확인했다. 각 중간 회차의 수거 검사 후 이전 호스트 피어 0개, RTP 손실 0개였다. 프로세스 CPU 24.2~47.0%, RSS 99.42~132.30 MiB, 데이터 채널 왕복 시간 0.36~2.13ms였다. 합성 영상과 음원, 가상 입력을 썼다. 실제 인터넷 속도나 Windows 성능을 뜻하지 않는다.
- Windows x64 설치용 휠 32개의 SHA-256과 Python 3.12 대상 의존성 조건을 검사했다. macOS 스크립트는 셸 구문 및 도움말을 확인했다. Windows x64 설치 EXE는 Zig로 교차 빌드한다. 설치 프로그램은 Python 인터프리터를 포함하지 않는다.

## 재현과 장시간 시험 계획

가상환경에서 아래 명령을 사용한다. GUI 검사는 로컬 디스플레이가 필요하다. CSV 이름은 매 실행마다 새 파일로 지정한다.

```sh
python -m unittest discover -s tests
python -m unittest discover -s tests_optional
python -m unittest discover -s tests_gui
python tools/soak.py --cycles 20 --seconds 3 --interval 2 --csv local20.csv
python tools/soak.py --hours 1 --seconds 3600 --interval 5 --csv local1h.csv
python tools/soak.py --hours 6 --seconds 600 --interval 5 --csv local6h.csv
python tools/soak.py --hours 24 --seconds 900 --interval 10 --csv local24h.csv
```

1시간 연속 스트리밍, 6시간 10분 간격 재접속, 24시간 15분 간격 재접속으로 나눠 CPU, RSS, 스레드, 이전 피어, 송수신 바이트, 손실, 영상·음성 도착 수, 제어 응답을 비교한다. 같은 시간대의 유휴 RSS 추세와 반복 종료 후 남은 객체를 검사한다. Windows 실기에서도 100%·150%·200% 배율, 일반 권한 메모장, 우클릭·드래그, 잠금 후 해제, 오디오 장치 변경, 로그인 후 자동 시작 및 해제, 실제 P2P·TURN 전환을 별도 확인한다.

## 미실시 사항과 한계

실제 Windows 10/11 설치·제거, PyInstaller 앱 생성, Windows 트레이·로그인, 실제 Google 승인, DXGI·WASAPI·SendInput 장치, 실제 외부 네트워크·TURN, 1·6·24시간 시험과 macOS 앱·DMG 생성은 수행하지 않았다. 코드에서 확인한 문제가 특정 PC의 장애 원인인지, 장시간 메모리 누수가 없는지는 확정할 수 없다. 포커스, 권한 수준, 드라이버 및 회선 문제도 가능하다. 화면은 주 모니터로 한정된다. 잠금·UAC 및 높은 권한 앱의 입력 제한을 우회하지 않는다. 네이티브 드라이버가 무한 정지하면 재시작이 필요할 수 있다. 로컬 등록 키는 Windows 사용자 프로필 접근 권한에 의존한다. config.json 및 임시 승인 파일을 공유하지 않는다.
