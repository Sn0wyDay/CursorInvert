# CursorInvert

마우스 왼쪽 또는 오른쪽 버튼을 누르는 동안 현재 커서의 색을 반전하는 개인용 데스크톱 도구입니다. 두 버튼을 함께 누르면 마지막 버튼을 놓을 때 복원됩니다.

## macOS · Apple Silicon

1. [CursorInvert-macOS-arm64.zip](CursorInvert-macOS-arm64.zip)을 내려받아 압축을 풉니다.
2. `CursorInvert.app`을 엽니다. 메뉴 막대의 커서 아이콘에서 기능을 켜고 끄거나 종료할 수 있습니다.
3. 소스를 다시 빌드하려면 Xcode 또는 Command Line Tools가 있는 Mac에서 `./build.sh`를 실행한 뒤 `open build/CursorInvert.app`으로 엽니다.

macOS 14 이상을 빌드 대상으로 설정했습니다. 다른 앱 위에서 원래 커서를 숨기는 데 macOS 비공개 API를 사용합니다. Apple Silicon에서 빌드와 픽셀·핫스폿 계산을 확인했습니다. Finder와 브라우저에서 커서가 겹치지 않는지와 실제 클릭 위치는 검증이 남아 있습니다.

## Windows · 64비트

1. [CursorInvert-Windows.zip](CursorInvert-Windows.zip)을 내려받아 압축을 풉니다.
2. Windows 10(1703 이상) 또는 11에서 `Start.cmd`를 실행합니다. 처음 실행할 때 Windows의 .NET Framework C# 컴파일러로 `CursorInvert.exe`를 빌드합니다.
3. 작업 표시줄 알림 영역에서 CursorInvert 아이콘을 우클릭해 기능을 켜거나 끄고 종료할 수 있습니다. 빌드만 하려면 `Build.cmd`를 실행합니다.

Windows 패키지에는 소스 및 빌드·실행 스크립트가 들어 있습니다. 사전 빌드된 EXE는 들어 있지 않으며 Windows 빌드와 GUI 동작은 미검증입니다. 화면 배경에 따라 색이 바뀌는 일부 커서는 원래 모습으로 표시됩니다.

각 ZIP의 `README.md`에서 세부 제한과 검증 절차를 확인할 수 있습니다.
