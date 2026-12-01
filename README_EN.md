# 🚀 Unattended Software Installer for Windows 10 and 11

<div align="center">

| 🇪🇸 [Español](README.md) | 🇬🇧 [English](README_EN.md) | 🇦🇸 [Bable / Asturianu](README_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Chestnut, clogs, and mushroom" width="720" />

*Chestnut, clogs, and mushroom — symbols of the Asturian land and craft*

</div>

This project provides a silent, unattended installation system designed to quickly set up a new or freshly formatted computer running Windows 10 or Windows 11.

---

## 🌐 Idiomas / Languages / Llingües

The documentation is available in three languages:

| Language | README | Didactic guide |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

**Bable** (also called *asturianu*) is the traditional language of Asturias. The Bable versions use the region's own terms for the elements in the image: **castaña** (chestnut), **zuecos** (clogs), and **champiñón** (mushroom).

---

## 📦 Included Software

The script automates the download and installation of the following essential tools:

| Software | Method | Description |
| :--- | :--- | :--- |
| **Google Chrome** | WinGet (`Google.Chrome`) | Google's web browser |
| **7-Zip** | WinGet (`7zip.7zip`) | High-performance file compressor and decompressor |
| **Adobe Acrobat Reader (64-bit)** | WinGet (`Adobe.Acrobat.Reader.64-bit`) | Standard PDF document viewer |
| **VLC Media Player** | WinGet (`VideoLAN.VLC`) | Universal multimedia player |
| **K-Lite Codec Pack Standard** | WinGet (`CodecGuide.K-LiteCodecPack.Standard`) | Complete pack of audio/video filters and codecs |
| **Topgrade** | WinGet (`topgrade-rs.topgrade`) | Unified system and package update manager |
| **Zoom** | WinGet (`Zoom.Zoom`) | Video conferencing and online meeting platform |
| **Microsoft Teams** | WinGet (`Microsoft.Teams`) | Collaboration, chat, and meetings client (new Teams app) |
| **AnyDesk** | WinGet (`AnyDeskSoftwareGmbH.AnyDesk`) | Remote desktop for support and remote access |
| **RustDesk** | WinGet (`RustDesk.RustDesk`) | Open-source remote desktop, with self-hosted server option |
| **scrcpy** | WinGet (`Genymobile.scrcpy`) | Mirror and control Android devices over USB or Wi-Fi |
| **Chocolatey** | Official script (`community.chocolatey.org`) | Machine-level package manager for Windows |
| **Scoop** | Official script (`get.scoop.sh`) | User-oriented portable package manager |
| **aTube Catcher** | Direct download + InnoSetup | Multimedia downloader and converter |
| **Microsoft Office LTSC 2024** | Microsoft ODT + XML (64-bit, ES) | Word, Excel, PowerPoint, Outlook (LTSC ProPlus Volume) |

---

## 📋 Prerequisites

- **Operating System:** Windows 10 (version 1809 or later) or Windows 11 (64-bit).
- **Permissions:** **Administrator** privileges.
- **Internet Connection:** Active and stable throughout the entire process.
- **Disk Space:** At least 5-10 GB free for downloading and installing Office and the remaining programs.

---

## 🔐 PowerShell Execution Policy

Both `ejecutar_instalador.bat` and `instalar_programas.ps1` check the execution policy before continuing:

| Situation | Behavior |
| :--- | :--- |
| Policy enforced by **GPO** (`MachinePolicy` or `UserPolicy`) | It is not modified; a warning is shown and execution continues with `-ExecutionPolicy Bypass`. |
| Policy other than `Unrestricted` (no GPO) | **`Unrestricted`** is set in the `LocalMachine` and `CurrentUser` scopes. |
| Policy already `Unrestricted` | Confirmation is shown and nothing is changed. |

This way, after the first run you can directly launch any `.ps1` scripts on the machine.

If at any point you want to revert the change to a more secure value:

```powershell
Set-ExecutionPolicy -Scope LocalMachine -ExecutionPolicy RemoteSigned -Force
Set-ExecutionPolicy -Scope CurrentUser  -ExecutionPolicy Undefined -Force
```

> ⚠️ **Security warning:** `Unrestricted` allows any script to run, even unsigned ones. On corporate or shared machines, `RemoteSigned` is preferable, as it only requires a signature for scripts downloaded from the Internet.

---

## 🚀 Usage Instructions

### Method 1: Double-click (Recommended)
1. Download or extract the folder to any location (for example, `Downloads` or `Desktop`).
2. Right-click **`ejecutar_instalador.bat`** and select **"Run as administrator"** (or simply double-click it; the script will automatically request elevation through UAC).
3. Accept the User Account Control (UAC) dialog box.
4. The process will start in the PowerShell console and run unattended.
5. When finished, press **ENTER** to close the window.

### Method 2: From PowerShell
1. Open **PowerShell as Administrator** (Win + X > Terminal / PowerShell as Administrator).
2. Navigate to the project folder:
   ```powershell
   cd "C:\Path\To\sc_basic_11"
   ```
3. Run the script bypassing the execution policy:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\instalar_programas.ps1
   ```

---

## 🛠️ Repository Structure

- **[`ejecutar_instalador.bat`](ejecutar_instalador.bat)**: Batch launcher that checks administrator permissions, elevates privileges, and launches PowerShell with `ExecutionPolicy Bypass`.
- **[`instalar_programas.ps1`](instalar_programas.ps1)**: Main PowerShell script responsible for managing WinGet packages, web downloads, XML configuration, and Office installation.
- **[`GUIA_DIDACTICA.md`](GUIA_DIDACTICA.md)**: Technical and didactic manual that explains in detail the script's internal workings, PowerShell syntax, silent installer management, and error troubleshooting.
- **[`.github/workflows/mirror-to-gitlab.yml`](.github/workflows/mirror-to-gitlab.yml)**: GitHub Actions workflow that automatically replicates the repository to GitLab.

---

## 🔍 Resolution of the Detected Error (`err.txt`)

### What error occurred?
```text
En C:\Users\...\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### Why did it happen?
1. **Line-ending conflict (LF vs CRLF) in *Here-Strings* (`@" ... "@`):**
   In Windows PowerShell 5.1 (the default Windows engine), multiline block delimiters (*here-strings*) are extremely strict. If the file is saved with Unix line endings (`LF` instead of `CRLF`), or if the closing `"@` delimiter has any space or indentation before it, PowerShell does not detect the end of the block.
2. **Domino effect toward the end of the file:**
   Because it did not detect the closing of the Office XML at line 144, PowerShell interpreted all remaining code as part of the string text. Upon reaching the absolute end of the file (line 182), it threw the syntax error `TerminatorExpectedAtEndOfString`.
3. **False clue at line 182:**
   Line 182 contained `$Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")`. The error seemed to point to that line because it was where the file ended, but the real failure was dozens of lines higher up in the *here-string*.

### Corrections applied:
- The *here-string* block was replaced with a structured array of strings (`@('...') | Set-Content`), permanently eliminating vulnerability to indentation or LF/CRLF line-ending issues.
- The official download links for the **Office Deployment Tool (ODT)** (the previous link returned an HTTP 404 error) and **aTube Catcher** (the original subdomain no longer resolved) were updated.
- Advanced detection for **WinGet** was implemented that works even when running under elevated Administrator accounts where `%LOCALAPPDATA%\Microsoft\WindowsApps` is not registered in the PATH.
- All scripts were standardized with `CRLF` line endings (Windows standard).
- The final pause `$Host.UI.RawUI.ReadKey(...)` was replaced with `Read-Host`, which does not depend on the console API and works equally well in interactive consoles, elevated sessions, and redirected environments.
- The `.ps1` file was saved in **UTF-8 with BOM**, so that Windows PowerShell 5.1 correctly interprets Spanish accents and symbols.
- An **execution policy** check was added: if it is not enforced by GPO, `Unrestricted` is set in `LocalMachine` and `CurrentUser`; if it already is, it is confirmed without changes.

---

## 🆕 Latest Update: Zoom, Teams, AnyDesk, RustDesk, and scrcpy

Five applications have been added to the deployment through WinGet:

| Application | WinGet ID | Notes |
| :--- | :--- | :--- |
| **Zoom** | `Zoom.Zoom` | Installs the Zoom desktop client. |
| **Microsoft Teams** | `Microsoft.Teams` | Installs the **new Teams app** (MSIX client, work or school). |
| **AnyDesk** | `AnyDeskSoftwareGmbH.AnyDesk` | Remote desktop client. It may require setting an unattended access password in its interface. |
| **RustDesk** | `RustDesk.RustDesk` | Open-source remote desktop. Works out of the box with public servers; supports a self-hosted server. |
| **scrcpy** | `Genymobile.scrcpy` | Portable utility to view and control an Android device from the PC. |

> **Note about Teams:** the installation requires the **"App Installer"** component to be up to date, since the new Teams app is distributed as an MSIX package. If the machine uses the consumer version (*Teams free*), the ID can be changed to the one corresponding to that variant.
>
> **Note about AnyDesk and RustDesk:** both install a remote access service. To be able to connect **without anyone accepting** the session on the remote machine, you must set an unattended access password in each program's interface. RustDesk also allows configuring a **self-hosted server** if you do not want to use the public infrastructure.
>
> **Note about scrcpy:** it is installed as a **portable** application (ZIP) and adds the `scrcpy` alias to the PATH. To use it, you need an Android device with **USB debugging** enabled and the **ADB** included in the scrcpy package. Typical connection:
> ```powershell
> scrcpy              # device connected via USB
> adb devices         # check that the device appears as authorized
> ```
> For a wireless connection, first pair the device with `adb pair` and then connect it with `adb connect <IP>:<port>`.
>
> To check the available identifiers on your machine, you can run:
> ```powershell
> winget search Zoom
> winget search Teams
> winget search AnyDesk
> winget search RustDesk
> winget search scrcpy
> ```

---

## 🍫 Package Managers: Chocolatey and Scoop

In addition to WinGet, the script installs two complementary package managers. Both are skipped if they are already present on the machine.

| Manager | Installation | Scope | Usage command |
| :--- | :--- | :--- | :--- |
| **Chocolatey** | Official script from `community.chocolatey.org` | Machine (`C:\ProgramData\chocolatey`) | `choco install <package>` |
| **Scoop** | Official script from `get.scoop.sh` | User (`%USERPROFILE%\scoop`) | `scoop install <package>` |

### Chocolatey

- Requires Administrator privileges (the script already has them).
- It is installed using the community's official script:

```powershell
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

- Detection: `Get-Command choco` or existence of `C:\ProgramData\chocolatey\bin\choco.exe`.

### Scoop

- Installs portable tools in the user's profile.
- Since the script runs elevated, `-RunAsAdmin` is required:

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

- Detection: `Get-Command scoop` or existence of `%USERPROFILE%\scoop\shims\scoop.cmd`.
- When finished, its *shims* are added to the current session's PATH.

> **Result:** after the first run, the machine will have **three complementary managers**: WinGet (system packages), Chocolatey (traditional installers), and Scoop (portable tools).

---

## ♻️ Skipping Already Installed Programs (Idempotency)

The script is **idempotent**: it can be run multiple times on the same machine without reinstalling what is already present. Before installing each application, it checks its status and, if it already exists, shows a notice and moves on to the next one:

```text
    [=] Google Chrome ya está instalado. Se omite.
```

### How each type of software is detected

| Software | Detection method |
| :--- | :--- |
| **WinGet** packages (Chrome, 7-Zip, Adobe, VLC, K-Lite, Topgrade, Zoom, AnyDesk, RustDesk, scrcpy) | `winget list --id <ID> -e` and exit code check |
| **Microsoft Teams** | `Get-AppxPackage -Name MSTeams` (MSIX package) and, as a fallback, WinGet |
| **aTube Catcher** | Search in the Windows registry (`Uninstall`) by name |
| **Microsoft Office LTSC 2024** | `HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration` key (`ProductReleaseIds`) |
| **Chocolatey** | `Get-Command choco` or `C:\ProgramData\chocolatey\bin\choco.exe` |
| **Scoop** | `Get-Command scoop` or `%USERPROFILE%\scoop\shims\scoop.cmd` |

### Functions involved

- `Test-WingetAppInstalled`: queries WinGet and, optionally, an Appx package.
- `Test-SoftwareInstalled`: traverses the three uninstall registry branches (HKLM 64-bit, HKLM 32-bit, and HKCU).
- `Test-Office2024Installed`: verifies whether Office 2024 ProPlus Volume is deployed with Click-to-Run.

> **Benefit:** in addition to saving time, it avoids downloading Office or the external installers again, and reduces the risk of errors from reinstalling over a version in use.

---

## 🔁 Automatic Bidirectional GitHub ↔ GitLab Mirror

The two repositories are automatically synchronized **in both directions**:

- **GitHub:** https://github.com/BENDER35/script_insbasic_10-11
- **GitLab:** https://gitlab.com/BENDER_5000/script_insbasic_10-11

| Direction | Mechanism | Trigger |
| :--- | :--- | :--- |
| **GitHub → GitLab** | GitHub Actions (`.github/workflows/mirror-to-gitlab.yml`) | `push`, `delete`, scheduled every 6 h, and manual run |
| **GitLab → GitHub** | GitLab native push mirror (ID `4172568`) | Every ref change in GitLab + automatic retry |

### How it works

1. **GitHub → GitLab:** the workflow configures the deployment SSH key (`GITLAB_MIRROR_KEY`), clones GitHub, and runs `git push --atomic --prune` of `refs/heads/*` and `refs/tags/*` to GitLab, with 5 retries and final verification of the `main` SHA.
2. **GitLab → GitHub:** the GitLab *push mirror* uses a dedicated SSH key (registered as a deploy key in GitHub with write permission) and verified `github.com` fingerprints.
3. There are no loops: a push that does not change refs does not generate new synchronization events.

### Manual verification

```bash
# SHA on GitHub
gh api repos/BENDER35/script_insbasic_10-11/commits/main --jq .sha

# SHA on GitLab
glab api projects/88547555/repository/commits/main | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])"

# GitLab -> GitHub mirror status
glab api projects/88547555/remote_mirrors/4172568 \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['update_status'], d['last_error'])"

# Workflow status
gh run list --workflow=mirror-to-gitlab.yml --limit 5
```

If both SHAs match and `last_error` is `null`, the synchronization is correct.

### Maintenance

- GitHub → GitLab key: **GitLab → Settings → Repository → Deploy keys** (`GitHub Actions Mirror`, with write access) and secret **GitHub → Settings → Secrets and variables → Actions → `GITLAB_MIRROR_KEY`**.
- GitLab → GitHub key: **GitHub → Settings → Deploy keys** (`GitLab Push Mirror`, with write access) and **GitLab → Settings → Repository → Mirroring repositories**.
- Force a sync: **Actions → Mirror to GitLab → Run workflow** or the mirror synchronization button in GitLab.
- If the GitLab namespace changes, update `GITLAB_URL` in the workflow and the mirror URL in GitLab.

## Windows usage

- **WSL2 (recommended):** run `wsl --install`, open Ubuntu and use the `.sh` scripts as on Linux.
- **Native PowerShell:** the mirror scripts have `.ps1` versions in `scripts/`:

```powershell
$env:GITLAB_TOKEN = "your-gitlab-token"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "your-github-token"
.\scripts\mirror-to-github.ps1
```

- If the main script is Bash-only, run it from WSL or Git Bash.


## Android usage

- **Termux (recommended):** install Termux from F-Droid, run `pkg update && pkg install git openssh`, then clone the repository with `git clone <url>`.
- **Termux mirror scripts:** available in `scripts/` with the `.termux.sh` suffix:

```bash
export GITLAB_TOKEN="your-gitlab-token"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="your-github-token"
./scripts/mirror-to-github.termux.sh
```

- The original `.sh` scripts also work in Termux. If a tool needs a desktop environment, use `proot-distro install ubuntu`.


## Windows (.NET) version

The mirror is also implemented in C#/.NET 10 under `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "your-gitlab-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "your-github-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Target repositories are preconfigured in `mirror.json`; you can also pass `--repo=owner/name.git`.
