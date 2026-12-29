<p align="center"><img src="assets/logo.svg" width="128" alt="Activity Cleaner for Instagram logo"></p>

# Activity Cleaner for Instagram

[English](README.md) | 한국어

인스타그램에 남긴 **댓글, 스토리 답장, 좋아요**를 여러 개씩 묶어 정리하는 데스크톱 프로그램입니다. Playwright로 브라우저를 조작하고, 화면은 CustomTkinter로 만들었습니다.

> [!WARNING]
> - 삭제하거나 취소한 항목은 **되돌릴 수 없습니다.**
> - 인스타그램은 허가받지 않은 자동화를 약관으로 금지합니다. 사용하면 **계정이 일시 제한되거나 정지될 수 있으며**, 책임은 사용자에게 있습니다.
> - Instagram 및 Meta와 관련 없는 비공식 도구입니다.

## 주요 기능

- 댓글 삭제, 스토리 답장 삭제, 좋아요 취소 (여러 대상을 한 번에 선택 가능)
- 한 번에 처리할 개수, 배치 간격, 대상별 최대 개수 설정
- 작업 중 중지
- 한국어 / English / 日本語 화면 전환
- 비밀번호를 다루지 않음: 열린 브라우저에서 직접 로그인

## 설치

**Windows:** [Releases](https://github.com/PCS0206/Instagram_tools/releases/latest)에서 `ActivityCleaner.exe`를 내려받으면 파이썬 없이 실행할 수 있습니다. 설치된 Edge나 Chrome을 사용합니다. 소스로 실행하려면 아래를 따르세요.

Windows, macOS, Linux를 지원하며 Python 3이 필요합니다.

### Windows

```bash
git clone https://github.com/PCS0206/Instagram_tools.git
cd Instagram_tools
pip install -r requirements.txt
playwright install chromium
```

### macOS / Linux

```bash
git clone https://github.com/PCS0206/Instagram_tools.git
cd Instagram_tools
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/playwright install chromium
```

### macOS / Linux에서 추가로 필요한 것

- macOS(Homebrew Python): `brew install python-tk`
- Ubuntu / Debian: `sudo apt install python3-tk python3-venv`, 그리고 `.venv/bin/playwright install-deps chromium`

Playwright의 Chromium을 실행할 수 없으면 설치된 Edge, Chrome 순서로 대신 사용합니다.

## 실행

Windows: `run.bat`을 더블클릭하거나 다음 명령을 실행합니다.

```bash
python app.py
```

macOS / Linux:

```bash
sh run.sh
```

## 사용법

1. **브라우저 열기 / 로그인**을 누르고, 로그인되어 있지 않으면 직접 로그인합니다.
2. 삭제 대상을 선택합니다. 기본값은 댓글입니다.
3. 필요하면 설정을 바꿉니다.
4. **시작**을 누르고 확인 창에서 승인합니다.
5. 멈추려면 **중지**를 누릅니다. 이미 실행 단계에 들어간 배치는 처리될 수 있습니다.

## 설정

| 항목 | 기본값 | 설명 |
|---|---|---|
| 한 번에 처리할 개수 | 20 | 한 배치에서 선택하는 항목 수 |
| 배치 간격(초) | 8 | 배치 사이의 대기 시간 |
| 대상별 최대 개수 | 0 | 이번 실행에서 대상마다 처리할 상한 (0 = 무제한) |

로그에 표시되는 개수는 **삭제를 요청한 개수**입니다. 실제 반영 여부는 인스타그램의 '내 활동'에서 확인하세요.

## 생성되는 파일

| 경로 | 내용 |
|---|---|
| `profile/` | 브라우저 프로필과 **로그인 세션** |
| `debug/` | 문제가 생겼을 때 저장하는 화면 캡처(`page.png`)와 HTML(`page.html`) |
| `config.json` | 선택한 화면 언어 |

`profile/`과 `debug/`에는 계정 정보가 들어 있을 수 있습니다. **공유하거나 Git에 올리지 마세요.**

## 문제 해결

- **'선택' 버튼을 찾지 못했다고 나올 때:** 로그인 상태와 남은 항목이 있는지 확인하세요.
- **선택할 항목이 없다고 나올 때:** 모두 처리되었거나, 인스타그램 화면 구조가 바뀌었을 수 있습니다. 작업이 정상적으로 끝날 때도 `debug/` 파일이 저장될 수 있습니다.
- **버튼을 계속 찾지 못할 때:** 인스타그램 계정의 표시 언어를 한국어, 영어, 일본어 중 하나로 설정하세요.

## 라이선스

[MIT](LICENSE)
