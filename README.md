# MineTogether Agent

Linux, macOS, Windows 기기를 MineTogether Agent로 등록합니다. Agent는 일반 사용자 프로세스로 실행됩니다. Minecraft 서버는 기본적으로 Docker 컨테이너에서 실행하며, 지원 플랫폼에서는 네이티브 실행을 선택할 수 있습니다.

## 빠른 설치

Docker Engine이 설치되어 있고, 설치할 사용자로 `docker info`가 성공하는 기기의 대화형 터미널에서 실행하세요. `sudo`는 필요하지 않습니다.

```sh
curl -fsSL https://raw.githubusercontent.com/pineple/minetogether-agent/main/install.sh | sh
```

설치 중 Minecraft EULA 동의와 대시보드에서 발급한 기기 등록 코드를 입력합니다. 게임 주소는 기기의 LAN 주소를 자동으로 감지합니다. Agent를 처음 실행하면 선택 설정 파일이 만들어집니다.

위 설치 명령은 Linux amd64의 systemd 사용자 서비스에 적용됩니다. 설치 후 대시보드에서 기기 연결 상태를 확인할 수 있습니다.

## macOS 및 Windows

[GitHub Releases](https://github.com/pineple/minetogether-agent/releases/latest)에서 기기에 맞는 패키지를 받아 압축을 풉니다. Docker Desktop을 먼저 실행하세요. Windows는 Linux 컨테이너 모드가 필요합니다. 디스크 공간과 Minecraft에 필요한 메모리를 Docker Desktop에 충분히 할당하세요.

### macOS

Apple Silicon은 `minetogether-agent-darwin-arm64.tar.gz`, Intel Mac은 `minetogether-agent-darwin-amd64.tar.gz`를 사용합니다. 압축을 푼 폴더에서 실행합니다. [Minecraft EULA](https://www.minecraft.net/eula)에 동의한 경우에만 동의 파일을 만드세요.

```sh
state="${XDG_STATE_HOME:-$HOME/.local/state}/minetogether/agent/state"
mkdir -p "$state"
touch "$state/eula-accepted"
printf '기기 등록 코드: '
read -r agent_code
NODE_AGENT_PROVIDER=personal NODE_AGENT_ENROLLMENT_CODE="$agent_code" ./minetogether-agent worker
unset agent_code
```

### Windows

`minetogether-agent-windows-amd64.zip`을 풉니다. 압축을 푼 폴더에서 PowerShell을 열고 실행합니다. Minecraft EULA에 동의한 경우에만 동의 파일을 만드세요.

```powershell
$state = Join-Path $env:LOCALAPPDATA 'MineTogether/agent/state'
New-Item -ItemType Directory -Force $state | Out-Null
New-Item -ItemType File -Force (Join-Path $state 'eula-accepted') | Out-Null
$env:NODE_AGENT_PROVIDER = 'personal'
$env:NODE_AGENT_ENROLLMENT_CODE = Read-Host '기기 등록 코드'
try {
    .\minetogether-agent.exe worker
} finally {
    Remove-Item Env:NODE_AGENT_ENROLLMENT_CODE -ErrorAction SilentlyContinue
}
```

두 플랫폼 모두 첫 실행에서만 대시보드 등록 코드가 필요합니다. 다음부터는 같은 사용자로 `NODE_AGENT_PROVIDER=personal`을 설정해 `worker`를 실행하면 저장한 등록 정보를 사용합니다. Agent가 실행 중인 터미널을 유지하세요.

## Linux 설정 변경

설정 파일을 수정하고 Agent를 재시작하면 적용됩니다. 환경 설정을 바꾸려고 설치 명령을 다시 실행할 필요는 없습니다.

```sh
nano "${XDG_CONFIG_HOME:-$HOME/.config}/minetogether/.env"
systemctl --user restart minetogether-agent
```

## 네이티브 실행

개인 Agent는 기본적으로 Minecraft 서버를 Docker로 실행합니다. Linux amd64, macOS, Windows x64에서는 `NODE_AGENT_RUNTIME=native`로 호스트 프로세스 실행을 선택할 수 있습니다. OS별 Agent 설정 파일에 값을 추가하고 Agent를 재시작하세요.

```sh
# Linux
printf 'NODE_AGENT_RUNTIME=native\n' >> "${XDG_CONFIG_HOME:-$HOME/.config}/minetogether/.env"
systemctl --user restart minetogether-agent

# macOS
mkdir -p "$HOME/Library/Application Support/minetogether"
printf 'NODE_AGENT_RUNTIME=native\n' >> "$HOME/Library/Application Support/minetogether/.env"
```

macOS에서는 Agent 앱을 재시작하세요. Windows에서는 PowerShell에서 아래처럼 설정한 뒤 트레이 앱을 재시작합니다.

```powershell
$config = Join-Path $env:APPDATA 'minetogether\.env'
New-Item -ItemType Directory -Force (Split-Path $config) | Out-Null
Add-Content -Path $config -Value 'NODE_AGENT_RUNTIME=native'
```

네이티브 모드는 현재 로그인한 사용자 권한으로 서버와 모드 코드를 실행합니다. Docker 격리는 적용되지 않습니다. 설정을 생략하면 Docker를 사용합니다.

외부 접속용 주소는 `MINECRAFT_PUBLIC_HOST`에 공인 IP 또는 도메인으로 지정합니다. `auto`는 기기의 LAN 주소를 사용합니다.

## 상태와 로그

```sh
systemctl --user status minetogether-agent
journalctl --user -u minetogether-agent -f
```

## 업데이트 또는 재등록

실행 중인 월드가 모두 중지된 뒤 설치 명령을 다시 실행하세요. 등록을 새로 해야 한다면 `--re-enroll`을 전달합니다.

```sh
curl -fsSL https://raw.githubusercontent.com/pineple/minetogether-agent/main/install.sh | sh -s -- --re-enroll
```

## Desktop GUI

Download the GUI archive from Releases and extract it before opening the app.

| Platform | Archive | Open |
| --- | --- | --- |
| Apple Silicon (macOS 13+) | `minetogether-desktop-darwin-arm64.zip` | MineTogether Agent.app |
| Intel (macOS 13+) | `minetogether-desktop-darwin-amd64.zip` | MineTogether Agent.app |
| Windows x64 | `minetogether-desktop-windows-amd64.zip` | MineTogether.exe |

기본 실행은 Docker Desktop을 사용합니다. Docker 없이 실행하려면 위의 네이티브 실행 설정을 적용하세요. 메뉴 막대 또는 트레이 아이콘에서 **등록 코드 입력**을 선택해 대시보드 코드를 입력합니다. 기존 기기 등록은 재사용됩니다. Windows 패키지의 두 실행 파일은 같은 폴더에 두세요. 패키지에는 .NET 런타임이 포함됩니다.

The macOS app uses an ad hoc signature and is not notarized. The Windows executables have no Authenticode signature.
