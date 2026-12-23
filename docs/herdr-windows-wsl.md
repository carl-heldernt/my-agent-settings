# 方案 B｜Windows 11 安裝 Herdr App 並連接 WSL 2

在 Windows 操作 Herdr 桌面介面，在 Ubuntu 執行 Git、Codex、Antigravity（agy）和 Claude Code。保留 Windows 的 `This computer`，另外加入一台叫做 `wsl` 的 Machine。連線走本機 `wsl.exe`，不需要 SSH Server、開放連接埠或 WSLg。

實測環境為 Windows 11 x64、Ubuntu 24.04（WSL 2）及 Herdr Core 0.1.23。Windows 端的 `--via` 需要 Core 0.1.20 或更新版本。本文不依賴本專案的 Herdr Skill、Hooks 或 Codex Rules。

| 執行位置 | 用途 |
|---|---|
| Windows PowerShell | 安裝桌面版、註冊 Machine、從 Windows 測試連線 |
| Ubuntu Bash | 安裝 Linux Core、確認 Agent、設定 Linger |
| Herdr App | 建立 WSL Space，在同一目錄開啟多個 Agent |

## 1. 確認家用電腦的 WSL 環境

**Windows PowerShell**

```powershell
wsl.exe --list --verbose
```

確認目標發行版的 VERSION 是 `2`。以下以 `Ubuntu-24.04` 為例。若清單顯示 `Ubuntu`，後續請用清單中的名稱。已安裝可直接跳到下一個步驟。

全新電腦可先在系統管理員 PowerShell 執行以下指令，依提示重新開機，首次進入 Ubuntu 時建立 Linux 使用者與密碼。後續 Windows 操作使用一般帳號。

```powershell
wsl.exe --list --online
wsl.exe --install -d Ubuntu-24.04
```

**一般 Windows PowerShell**，進入指定的發行版。

```powershell
wsl.exe -d Ubuntu-24.04
```

**Ubuntu Bash**，確認身分及預設工作目錄。若帳號是 root，先改用平常開發的 Linux 帳號。

```bash
whoami
echo "$HOME"
cd ~
pwd
```

## 2. 在 WSL 安裝 Herdr Core

**Ubuntu Bash**，以下使用官方安裝腳本。可先開啟文末的官方連結查看腳本內容。若缺少 curl，先執行 `sudo apt update && sudo apt install -y curl`。

```bash
curl -fsSL https://releases.herdr.dev/core/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
command -v hc
hc --version
```

若新開的 Bash 找不到 `hc`，檢查 `~/.profile` 是否把 `$HOME/.local/bin` 加入 PATH，重新登入後再確認。此處的 `export` 只對目前 Shell 生效。

確認已有的 CLI。只需安裝自己要用的 Agent，沒有安裝的項目可略過。

```bash
for tool in codex agy claude; do
  if command -v "$tool"; then "$tool" --version; fi
done
```

若要新裝 Codex，建議使用 Linux Standalone Installer，避免依賴 NVM 初始化。

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
"$HOME/.local/bin/codex" --version
```

首次使用請在家用電腦的 WSL 內分別完成各 CLI 登入。請勿複製其他電腦的 Token、憑證或公司專案資料。

## 3. 在 Windows 安裝 Herdr App

**一般 Windows PowerShell**，開新視窗執行。官方安裝程式採使用者層級，並在缺少 Windows Core 時一併安裝。不要在 WSL Bash 執行這段。

```powershell
powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"
```

關閉並重開 Windows Terminal，讓新視窗讀到更新的使用者 PATH。

```powershell
Get-Command herdr-app, hc
hc --version
```

預設安裝在 `%LOCALAPPDATA%\Programs\herdr-app` 與 `%LOCALAPPDATA%\Programs\herdr-core`。這裡的 `hc` 是 Windows 版本，第 2 步安裝的是 Linux 版本。

## 4. 從 Windows 註冊 WSL Machine

**Windows PowerShell**，先確認是否已經有同名 Machine。若 `wsl` 已指向正確的發行版並顯示 connected，直接進入第 5 步。若同名項目指向其他發行版，請改用新名稱，並同步調整後續的 `--on` 參數。

```powershell
wsl.exe --list --verbose
hc machine ls
```

只有第一次關聯需要執行下列指令。將 `Ubuntu-24.04` 換成實際發行版名稱。保留單引號及最後的 `-e sh -c`。

```powershell
hc machine add --via 'wsl.exe -d Ubuntu-24.04 -e sh -c' --name wsl
hc machine ls
```

成功時會看到類似 `wsl  connected  wsl.exe -d Ubuntu-24.04 -e sh -c · hc 0.1.23`。其中 `wsl` 是 Herdr 內的別名，`Ubuntu-24.04` 才是 Windows 註冊的發行版。

### 如果看到 stops at logout

若已顯示 connected，代表連線成功。要讓使用者服務在最後一個登入結束後繼續運行，可在 **Ubuntu Bash** 確認登入者後執行一次。

```bash
whoami
sudo loginctl enable-linger -- "$(id -un)"
loginctl show-user "$(id -un)" -p Linger
```

預期為 `Linger=yes`。約一分鐘後在 Windows 重跑 `hc machine ls`。這會影響該帳號的所有 systemd 使用者服務。若要還原，執行 `sudo loginctl disable-linger -- "$(id -un)"`。

Linger 無法保證 WSL 持續運行。`wsl --shutdown`、終止發行版或重開 Windows 都會中斷原程序。長任務請先保存進度。

## 5. 驗證 Windows 到 WSL 的執行路徑

**Windows PowerShell**

```powershell
hc run --on wsl whoami
hc run --on wsl pwd
hc run --on wsl uname -a
hc run --on wsl bash -ic 'command -v codex; command -v agy; command -v claude'
```

確認使用者是家中 Linux 帳號，核心顯示 Linux / WSL2。工作目錄可能是 Linux 家目錄，也可能沿用 Windows 掛載路徑。再單獨測試已安裝的 CLI，確認沒有互動式 Bash 也能找到它們。

```powershell
hc run --on wsl codex --version
hc run --on wsl agy --version
hc run --on wsl claude --version
```

## 6. 建立第一個 Space

1. 在 Windows 開始功能表啟動 Herdr。第一次開啟時，確認 Add your other machines 已列出連線中的 `wsl`。不必再加 SSH 主機。
2. Files 和 Changes 面板依需要開啟，完成精靈後按 **Open a space**。
3. 在左側 **wsl** 旁按 **＋**，或選它下方的 **New space there**。不要選 This computer。
4. 在新開的 Bash 切換至家中實際的 Workspace。以下範例使用 GitHub 目錄，若尚未建立，可先執行 `mkdir -p ~/workspace/GitHub`。

```bash
cd ~/workspace/GitHub
pwd
echo "$HC_TERMINAL_ID"
command -v hc
```

確認上方路徑和 Files 面板指向同一工作目錄。若起點是 `/mnt/c/Users/...`，那是 Windows 家目錄的掛載位置，直接用 `cd` 切換即可。

5. 保留 Bash 分頁，按上方分頁列的 **＋ → Codex**。再按同一個 **＋** 開啟已安裝的 Antigravity 或 Claude Code。左側 Machine 的加號會新增 Space。
6. 回 Bash 分頁執行以下指令。各分頁應有不同 ID，並列在同一個 Space。ID 每次可能不同。

```bash
hc ls --table
```

**驗收完成**：Windows 顯示 `wsl connected`，遠端命令回傳正確 Linux 帳號，GUI 分頁位於預期專案且能啟動 Agent。到這裡即可日常使用。

## 7. 選用：確認 Codex 能參與跨 Agent 協作

在 WSL Bash 執行 `hc get t16`，將 `t16` 換成剛查到的 Codex ID。實測 GUI 的 Codex 選單會帶入 `--no-daemon`。若從 Herdr 的 Bash 手動啟動，使用 `codex --no-daemon`。

請 Codex 分別執行 `printenv HC_TERMINAL_ID` 和 `hc ls --table`。前者應與該分頁 ID 相同。後者可能需要沙箱外的單次命令核准。若有其他 Agent 回報，對方也可能需要獨立核准。

| 症狀 | 處理 |
|---|---|
| Windows 找不到 hc 或不支援 --via | 重開終端機，用 `Get-Command hc` 確認路徑，檢查 Windows Core 版本。 |
| Windows 可進入 Ubuntu，但連線到錯誤環境 | 比對 `wsl.exe --list --verbose`、`hc machine ls` 和 `hc run --on wsl whoami`。 |
| Bash 找得到 Codex，直接啟動卻出現 os error 2 | 在 WSL 用 `type -a codex` 檢查 NVM 路徑。可使用第 2 步的 Standalone 版本，確認新版本正常後再決定是否移除舊版。 |
| HC_TERMINAL_ID 空白 | 確認在 Herdr 內，重新從 GUI 選 Codex 或使用 `codex --no-daemon`。 |
| 只有 Codex 報 cannot open core start lock 或 EPERM | 先在同一 Space 的 Bash 執行 `hc ls --table`。若成功，請 Codex 對該查詢申請一次沙箱外執行。不要放寬整個沙箱、修改 Socket 權限或授權全部 hc 指令。 |

## 參考資料

- [Microsoft WSL 安裝](https://learn.microsoft.com/windows/wsl/install) 與 [systemd 說明](https://learn.microsoft.com/windows/wsl/systemd)
- [Herdr App 下載](https://herdr.dev/download/) 與 [Windows 安裝腳本](https://releases.herdr.dev/app/install.ps1)
- [Herdr Core](https://herdr.dev/core/) 與 [Linux 安裝腳本](https://releases.herdr.dev/core/install.sh)
- [Herdr Core 版本紀錄及 Windows --via 範例](https://github.com/herdrdev/herdr-core/blob/master/CHANGELOG.md)
- [Machine 與 Linger](https://github.com/herdrdev/herdr-core/blob/master/docs/machines.md)
- [Codex CLI 安裝](https://learn.chatgpt.com/docs/codex/cli)
