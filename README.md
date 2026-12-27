# YT Browser Releases

YT Browser의 OS별 공식 배포 바이너리 저장소입니다.  
최신 설치 파일은 **[Latest Release](https://github.com/YongjoPark/YTBrowser-releases/releases/latest)** 페이지의 **Assets**에서 다운로드할 수 있습니다.

---

## OS별 설치 파일 안내

| 운영체제 | 파일명 | 설치 및 참고 사항 |
|---|---|---|
| **Android** | `YTBrowser.apk` | APK 실행 후 설치 *(최초 1회 '이 출처의 앱 설치 허용' 필요)* |
| **Windows (x64)** | `YT.Browser-Setup-X.Y.Z.exe` | 설치 프로그램 실행 *(SmartScreen 경고 시 `추가 정보 → 실행`)* |
| **macOS (Apple Silicon M1~M4)** | `YT.Browser-X.Y.Z-arm64.dmg` | `.dmg`를 열어 `YT Browser`를 `응용 프로그램` 폴더로 드래그 |
| **macOS (Intel x64)** | `YT.Browser-X.Y.Z.dmg` | `.dmg`를 열어 `YT Browser`를 `응용 프로그램` 폴더로 드래그 |
| **Linux (Ubuntu · Debian)** | `ytbrowser-X.Y.Z-amd64.deb` | `sudo apt install ./ytbrowser-*-amd64.deb` |
| **Linux (Red Hat · Fedora · Rocky)** | `ytbrowser-X.Y.Z-x86_64.rpm` | `sudo dnf install ./ytbrowser-*-x86_64.rpm` |
| **Linux (기타 전체 배포판 공용)** | `ytbrowser-X.Y.Z-x86_64.AppImage` | `chmod +x ytbrowser-*.AppImage` 후 실행 *(Ubuntu 22.04+는 `libfuse2` 필요)* |

### 앱 내 업데이트
`v1.1.6` 이상이 설치되어 있으면 앱 실행 시 이 저장소의 최신 릴리즈를 자동으로 확인합니다.  
새 버전이 감지되면 상단 **`⚙` 설정 버튼에 알림 표시**가 켜지며, **설정 → `앱 버전 · 업데이트`**에서 사용자가 원할 때 다운로드 및 설치를 진행할 수 있습니다.

---

## 오픈소스 라이선스 고지 (Third-Party Open Source Notices)

이 배포 바이너리에는 아래 오픈소스 소프트웨어 및 구성 요소가 포함되어 있습니다. 각 프로젝트의 원저작권과 라이선스를 준수합니다.

- **Electron** — MIT License ([github.com/electron/electron](https://github.com/electron/electron))
- **yt-dlp** — The Unlicense ([github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp))
- **FFmpeg** — LGPL v2.1+ / GPL v2+ ([ffmpeg.org/legal.html](https://ffmpeg.org/legal.html))  
  - Desktop 정적 바이너리 출처: **ffmpeg-static** ([github.com/eugeneware/ffmpeg-static](https://github.com/eugeneware/ffmpeg-static))
- **youtubedl-android** — GPL-3.0 License ([github.com/yausername/youtubedl-android](https://github.com/yausername/youtubedl-android))
- **AndroidX WebKit / Core** — Apache License 2.0 ([developer.android.com/jetpack/androidx](https://developer.android.com/jetpack/androidx))
