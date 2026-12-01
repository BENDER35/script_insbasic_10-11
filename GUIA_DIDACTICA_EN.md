# 🎓 Didactic Guide: Architecture and Operation of the Unattended Installer

<div align="center">

| 🇪🇸 [Español](GUIA_DIDACTICA.md) | 🇬🇧 [English](GUIA_DIDACTICA_EN.md) | 🇦🇸 [Bable / Asturianu](GUIA_DIDACTICA_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Chestnut, clogs, and mushroom" width="720" />

*Chestnut, clogs, and mushroom — symbols of the Asturian land and craft*

</div>

This didactic guide explains in depth how the automated deployment system contained in this repository works, the PowerShell fundamentals applied to systems administration, and how to avoid the most common mistakes when automating tasks in Windows.

---

## 🌐 Idiomas / Languages / Llingües

This guide and the README are available in **Spanish**, **English**, and **Bable (asturianu)**:

| Language | README | Didactic guide |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

Bable preserves the traditional names of the elements in the illustration: **castaña** (chestnut), **zuecos** (clogs), and **champiñón** (mushroom).

---

## 📑 Table of Contents

1. [Fundamental Concepts: What Is an Unattended Installation?](#1-fundamental-concepts-what-is-an-unattended-installation)
2. [General Execution Flow](#2-general-execution-flow)
3. [Step-by-Step Script Analysis](#3-step-by-step-script-analysis)
   - [Phase 0: Privilege Elevation and Session Preparation](#phase-0-privilege-elevation-and-session-preparation)
   - [Phase 1: Deployment with a Modern Package Manager (WinGet)](#phase-1-deployment-with-a-modern-package-manager-winget)
   - [Phase 2: Additional Package Managers (Chocolatey and Scoop)](#phase-2-additional-package-managers-chocolatey-and-scoop)
   - [Phase 3: Traditional Silent Installation (InnoSetup - aTube Catcher)](#phase-3-traditional-silent-installation-innosetup---atube-catcher)
   - [Phase 4: Enterprise Deployment with XML (Microsoft Office LTSC 2024)](#phase-4-enterprise-deployment-with-xml-microsoft-office-ltsc-2024)
   - [Phase 5: Cleanup and Flow Control](#phase-5-cleanup-and-flow-control)
4. [Anatomy of the `err.txt` Error: Why It Happened and What We Learn](#4-anatomy-of-the-errtxt-error-why-it-happened-and-what-we-learn)
5. [Best Practices for Scripts in Windows Environments](#5-best-practices-for-scripts-in-windows-environments)
6. [Bidirectional GitHub ↔ GitLab Synchronization](#6-bidirectional-github--gitlab-synchronization)

---

## 1. Fundamental Concepts: What Is an Unattended Installation?

An **unattended installation** (also called silent or *headless*) is one that runs without requiring user interaction. No wizards with "Next" buttons are shown, and no path confirmations or license agreements are requested interactively on screen.

### Advantages:
- **Repeatability:** Exactly the same programs and configurations are installed on each machine.
- **Time savings:** Instead of clicking for 45 minutes through multiple installers, a single script leaves the computer ready in the background.
- **Standardization:** It prevents the accidental installation of toolbars (*adware*) or unwanted add-ons.

---

## 2. General Execution Flow

The following diagram illustrates how the project components communicate:

```mermaid
flowchart TD
    A["User starts ejecutar_instalador.bat"] --> B{"Does it have Administrator permissions?"}
    B -- No --> C["Request UAC elevation (Start-Process -Verb RunAs)"]
    C --> A
    B -- Yes --> D["Launch powershell.exe with ExecutionPolicy Bypass"]
    D --> E["instalar_programas.ps1: Configure TLS and UTF-8"]
    E --> F["Robust detection of winget.exe"]
    F --> G["Installation of base applications (Chrome, 7-Zip, VLC, Adobe, Zoom, Teams, AnyDesk, RustDesk, scrcpy, etc.)"]
    G --> H["Installation of package managers: Chocolatey and Scoop"]
    H --> I["Download and silent installation of aTube Catcher (InnoSetup)"]
    I --> J["Download ODT + Generate configuration.xml + Setup Office 2024"]
    J --> K["Cleanup of temporary files in %TEMP%"]
    K --> L["End of process and interactive pause"]
```

---

## 3. Step-by-Step Script Analysis

### Phase 0: Privilege Elevation and Session Preparation

#### A. The batch launcher (`ejecutar_instalador.bat`)
Windows blocks the execution of `.ps1` scripts by default through its security policy (*Execution Policy*). So that any user can start it without dealing with the console:
```cmd
net session >nul 2>&1
if %errorLevel% neq 0 (
    powershell.exe -NoProfile -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0instalar_programas.ps1"
```
- `net session`: Standard Windows command that only returns exit code `0` if the process has an administrator *token*.
- `-Verb RunAs`: Invokes the UAC dialog requesting the user's consent.
- `-ExecutionPolicy Bypass`: Allows the current script to run in memory without permanently changing the operating system's global security.
- `%~dp0`: Batch environment variable that contains the exact path of the folder where the `.bat` file is located.

#### B. Encoding and network optimization in PowerShell
```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8

[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12 -bor [Net.SecurityProtocolType]::Tls13
$ProgressPreference = 'SilentlyContinue'
```
- **UTF-8:** Prevents accented characters or Spanish-language symbols from being displayed as strange characters in the console.
- **TLS 1.2 / 1.3:** Modern web servers reject connections with TLS 1.0/1.1 for security reasons. This directive forces the use of current cryptographic protocols.
- `$ProgressPreference = 'SilentlyContinue'`: **Key optimization in PowerShell 5.1.** By default, `Invoke-WebRequest` draws a character-by-character progress bar on screen that saturates the CPU and can slow large downloads down by up to 10 times. Silencing it makes the download speed optimal.

#### C. PowerShell execution policy

Windows blocks `.ps1` scripts by default through the *Execution Policy*. The `.bat` launcher already uses `-ExecutionPolicy Bypass` for the specific process, but the script also checks and adjusts the persistent policy:

```powershell
$gpoMachine = Get-ExecutionPolicy -Scope MachinePolicy
$gpoUser    = Get-ExecutionPolicy -Scope UserPolicy

if ($gpoMachine -ne 'Undefined' -or $gpoUser -ne 'Undefined') {
    # The policy is enforced by GPO: it cannot be changed
} else {
    foreach ($scope in @('LocalMachine', 'CurrentUser')) {
        if ((Get-ExecutionPolicy -Scope $scope) -ne 'Unrestricted') {
            Set-ExecutionPolicy -Scope $scope -ExecutionPolicy Unrestricted -Force
        }
    }
}
```

**Policy precedence order** (highest to lowest):
1. `MachinePolicy` / `UserPolicy` (Group Policy, cannot be modified by the user).
2. `Process` (`-ExecutionPolicy` parameter on the command line).
3. `CurrentUser`.
4. `LocalMachine`.

Practical consequences:
- If a **GPO** exists, `Set-ExecutionPolicy` cannot be enforced: the script detects it, warns, and continues working thanks to `-ExecutionPolicy Bypass`.
- If no GPO exists, `LocalMachine` and `CurrentUser` are set to `Unrestricted`, so `.ps1` scripts can be run directly in the future.
- `Unrestricted` does not require a digital signature; in corporate environments, `RemoteSigned` is worth considering.

---

### Phase 1: Deployment with a Modern Package Manager (WinGet)

**Windows Package Manager (WinGet)** is Microsoft's official tool for managing software from the command line, similar to `apt` on Debian/Ubuntu or `brew` on macOS.

#### The WinGet challenge in Administrator sessions
When a script is elevated to Administrator, the `PATH` environment variable may not include the `%LOCALAPPDATA%\Microsoft\WindowsApps` path, causing the `winget` command to not be recognized directly. To solve this, we implement a progressive search function:

```powershell
function Get-WinGetExecutable {
    # 1. Check PATH
    $cmd = Get-Command "winget" -ErrorAction SilentlyContinue
    if ($cmd) { return "winget" }

    # 2. Check in Program Files (system WindowsApps)
    $appInstaller = Get-ChildItem "$env:ProgramFiles\WindowsApps\Microsoft.DesktopAppInstaller_*_x64__8wekyb3d8bbwe\winget.exe" -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($appInstaller -and (Test-Path $appInstaller.FullName)) {
        return $appInstaller.FullName
    }

    # 3. Check by registered AppX package
    $pkg = Get-AppxPackage -AllUsers -Name "Microsoft.DesktopAppInstaller" -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($pkg -and $pkg.InstallLocation) {
        $candidate = Join-Path $pkg.InstallLocation "winget.exe"
        if (Test-Path $candidate) { return $candidate }
    }

    return $null
}
```

#### Installation parameters:
```powershell
& $wingetCmd install --id $app.Id -e --silent --accept-source-agreements --accept-package-agreements --force
```
- `--id <Identifier>`: Searches for the package by its official unique identifier (e.g., `Google.Chrome`), avoiding ambiguous matches.
- `-e` (*--exact*): Requires the ID to match exactly.
- `--silent`: Requests the underlying installer (MSI, Inno, NSIS) to install without showing graphical windows.
- `--accept-source-agreements` and `--accept-package-agreements`: Automatically accepts the repository and vendor licenses.
- `--force`: Forces the process to continue in the face of non-critical warnings.

#### Special cases: Zoom, Teams, AnyDesk, RustDesk, and scrcpy

The `$wingetApps` array now also includes these five applications:

```powershell
@{ Name = "Zoom";            Id = "Zoom.Zoom" },
@{ Name = "Microsoft Teams"; Id = "Microsoft.Teams"; Appx = "MSTeams" },
@{ Name = "AnyDesk";         Id = "AnyDeskSoftwareGmbH.AnyDesk" },
@{ Name = "RustDesk";        Id = "RustDesk.RustDesk" },
@{ Name = "scrcpy";          Id = "Genymobile.scrcpy" }
```

- **Zoom (`Zoom.Zoom`)** is a traditional installer (MSI/EXE) that accepts the `--silent` modifier without problems.
- **Microsoft Teams (`Microsoft.Teams`)** corresponds to the **new Teams app**, which is distributed as an **MSIX** package. This implies two important nuances:
  1. The machine must have the **App Installer** component up to date (the same one that provides WinGet). If it is outdated, the Teams installation may fail.
  2. `--silent` is passed to the installer, but since it is a packaged app, the result depends on the package itself. If Teams is already installed, WinGet will return a code other than `0` and the script will show it as a warning (`[i] Código de retorno`), without stopping the rest of the process.
- **AnyDesk (`AnyDeskSoftwareGmbH.AnyDesk`)** is installed silently as a service. After installation, unattended access (without anyone accepting the connection) must be configured separately from the AnyDesk interface by setting an unattended access password.
- **RustDesk (`RustDesk.RustDesk`)** is an **open-source** remote desktop (AGPL-3.0 license). It is installed as a service and works out of the box with RustDesk's public servers. Its particularities:
  1. It allows using a **self-hosted server** by configuring the ID/Relay Server and the public key in the application; useful if you do not want to use third-party servers.
  2. Like AnyDesk, for unattended access you must set a **permanent password** in the security settings.
  3. Being an independent application, it can coexist with AnyDesk without conflict; the script installs both.
- **scrcpy (`Genymobile.scrcpy`)** is a special case: it is distributed as a **portable ZIP**. WinGet unzips it and creates a command alias (`scrcpy`) in the PATH. It is not an MSI/EXE installer, so:
  1. It does not appear as a traditional program in "Installed apps", but as a portable WinGet package.
  2. To work, it needs **ADB** (included in the scrcpy ZIP) and an Android device with **USB debugging** enabled. The first time, the phone will show an RSA key authorization dialog.
  3. Usage examples: `scrcpy` (USB) or `adb connect <IP>:<port>` followed by `scrcpy` for a wireless connection.
  4. On ARM64 machines, WinGet automatically selects the `scrcpy-winarm64` binary.

> **Didactic tip:** to find out the exact available identifiers, you can use `winget search <name>`. You should never invent an ID: if it does not match exactly (`-e`), the installation fails.

#### Idempotency: do not reinstall what is already there

Before launching each installation, the loop checks the package status:

```powershell
if (Test-WingetAppInstalled -WingetExe $wingetCmd -Id $app.Id -AppxName $app.Appx) {
    Write-Host "    [=] $($app.Name) ya está instalado. Se omite." -ForegroundColor DarkGray
    continue
}
```

The `Test-WingetAppInstalled` function combines two checks:

```powershell
function Test-WingetAppInstalled {
    param([string]$WingetExe, [string]$Id, [string]$AppxName)

    # 1. MSIX/Appx packages (new Teams app)
    if ($AppxName) {
        $appx = Get-AppxPackage -Name $AppxName -ErrorAction SilentlyContinue
        if ($appx) { return $true }
    }

    # 2. Packages registered in WinGet
    if (-not $WingetExe) { return $false }
    try {
        $output = (& $WingetExe list --id $Id -e --accept-source-agreements 2>$null | Out-String)
        if ($LASTEXITCODE -ne 0) { return $false }
        if ($output -match '(?i)No\s+(installed\s+package|se\s+encontr)') { return $false }
        return $true
    } catch {
        return $false
    }
}
```

Important details:
- `winget list --id <ID> -e` returns a **non-zero exit code** when it does not find the package, so `$LASTEXITCODE` is used as the main signal.
- Some older versions return `0` and write a "not found" message; that is why that text is also discarded (in English and Spanish).
- `continue` jumps directly to the next iteration of the `foreach`, so the skipped program is neither downloaded nor executed.
- For **Teams**, the `MSTeams` Appx package is also queried, because as an MSIX its identifier in `winget list` does not always match `Microsoft.Teams`.

---

### Phase 2: Additional Package Managers (Chocolatey and Scoop)

In addition to WinGet, the script installs two widely used package managers in Windows to expand later automation possibilities.

#### Chocolatey

Chocolatey is a classic Windows package manager, oriented toward machine-level installations (MSI/EXE). It requires Administrator privileges, which the script already has.

- It is installed by running the community's **official script**.
- Default installation path: `C:\ProgramData\chocolatey`.
- Prior detection: `Get-Command choco` or existence of `C:\ProgramData\chocolatey\bin\choco.exe`.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

#### Scoop

Scoop is a **user-oriented** manager that installs portable tools in `%USERPROFILE%\scoop` and creates *shims* in the PATH.

- It is installed with the official `get.scoop.sh` script.
- Since the script runs with elevated privileges, it is essential to pass `-RunAsAdmin`; otherwise, Scoop rejects the installation.
- Prior detection: `Get-Command scoop` or existence of `%USERPROFILE%\scoop\shims\scoop.cmd`.

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

#### Idempotency and differences between them

| Aspect | Chocolatey | Scoop |
| :--- | :--- | :--- |
| Scope | Machine (Administrator) | User (`%USERPROFILE%\scoop`) |
| Package types | MSI/EXE, traditional installers | Portable, ZIP, scripts |
| Command | `choco install <package>` | `scoop install <package>` |
| Detection used | `Get-Command choco` + path in `ProgramData` | `Get-Command scoop` + path in `%USERPROFILE%` |

Both are **skipped if already installed**, just like the rest of the programs in the script. When finished, the script adds `%USERPROFILE%\scoop\shims` to the current session's PATH so that `scoop` is available immediately.

---

### Phase 3: Traditional Silent Installation (InnoSetup - aTube Catcher)

Programs that are not part of the official WinGet catalog are downloaded directly from their official server and run using their respective unattended installation parameters.

Before downloading, the script checks the Windows registry to see if aTube Catcher already exists:

```powershell
function Test-SoftwareInstalled {
    param([string]$NamePattern)

    $uninstallRoots = @(
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    )

    foreach ($root in $uninstallRoots) {
        $found = Get-ItemProperty -Path $root -ErrorAction SilentlyContinue |
                 Where-Object { $_.DisplayName -and $_.DisplayName -match $NamePattern } |
                 Select-Object -First 1
        if ($found) { return $true }
    }
    return $false
}
```

The three usual locations are queried because 32-bit installers are registered in `WOW6432Node` and per-user installations in `HKCU`. If `aTube Catcher` is detected, the entire download phase is skipped.

`aTube Catcher` uses the **InnoSetup** packager. The standard InnoSetup parameters are:
```powershell
Start-Process -FilePath $aTubeInstaller -ArgumentList "/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-" -Wait -PassThru
```
- `/VERYSILENT`: Performs the installation without showing a progress bar or any window.
- `/SUPPRESSMSGBOXES`: Suppresses any pop-up dialog box or modal message.
- `/NORESTART`: Prevents the computer from automatically restarting after installation.
- `/SP-`: Skips the initial *"Do you want to continue with the installation?"* prompt.
- `-Wait`: Stops PowerShell script execution until the installer has completely finished.

---

### Phase 4: Enterprise Deployment with XML (Microsoft Office LTSC 2024)

Microsoft Office is not distributed as a single standard `.exe` installer. Microsoft uses the **Office Deployment Tool (ODT)** (*setup.exe*) and an XML configuration file.

Before downloading the ODT, the script checks whether Office 2024 is already deployed:

```powershell
function Test-Office2024Installed {
    $configKey = 'HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration'
    if (Test-Path $configKey) {
        $config = Get-ItemProperty -Path $configKey -ErrorAction SilentlyContinue
        if ($config -and $config.ProductReleaseIds -match 'ProPlus2024Volume') {
            return $true
        }
    }
    return $false
}
```

Office Click-to-Run registers the installed products in `ProductReleaseIds`. If `ProPlus2024Volume` appears, the ODT download and installation are skipped entirely, saving several gigabytes of traffic and time.

#### Structure of the configuration XML:
```xml
<Configuration>
  <Add OfficeClientEdition="64" Channel="PerpetualVL2024">
    <Product ID="ProPlus2024Volume">
      <Language ID="es-es" />
      <ExcludeApp ID="Lync" />
    </Product>
  </Add>
  <RemoveMSI />
  <Display Level="None" AcceptEULA="TRUE" />
  <Property Name="AUTOACTIVATE" Value="0" />
</Configuration>
```
- `OfficeClientEdition="64"`: Downloads the native 64-bit architecture.
- `Channel="PerpetualVL2024"`: Perpetual update channel for Office 2024 volume licenses (LTSC).
- `Product ID="ProPlus2024Volume"`: Office Professional Plus 2024 package (Word, Excel, PowerPoint, Outlook, OneNote, Access).
- `<Language ID="es-es" />`: Spanish (Spain) language.
- `<ExcludeApp ID="Lync" />`: Excludes Skype for Business (obsolete).
- `<RemoveMSI />`: Automatically uninstalls old MSI-based Office versions (Office 2016 or earlier).
- `Display Level="None" AcceptEULA="TRUE"`: Hides the graphical interface and accepts the Microsoft license agreement.

---

### Phase 5: Cleanup and Flow Control

When the installation is finished, the script cleans up the temporary directory at `$env:TEMP\InstaladorDesatendido` to free up hard disk space:
```powershell
Remove-Item -Path $WorkDir -Recurse -Force -ErrorAction SilentlyContinue
```

And to prevent the window from closing abruptly if the user double-clicked:
```powershell
Write-Host "Presione ENTER para salir..." -ForegroundColor Yellow
$null = Read-Host
```
`Read-Host` is used instead of `$Host.UI.RawUI.ReadKey(...)` for three reasons:
1. `ReadKey` does not accept a string argument like `"NoEcho,IncludeKeyDown"`; that syntax causes errors depending on the PowerShell version and execution context.
2. `Read-Host` works in interactive consoles, elevated sessions, scheduled tasks, and redirected environments (for example, SCCM or Intune).
3. By not depending on the console API, it does not generate exceptions if there is no real window associated with the process.

---

## 4. Anatomy of the `err.txt` Error: Why It Happened and What We Learn

The error captured in [`err.txt`](err.txt) was:
```text
En C:\Users\ROJO9263\Downloads\sc_basic_11\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### The "Here-String" trap in PowerShell
In PowerShell, multiline strings can be declared with the *here-string* syntax:
```powershell
$texto = @"
línea 1
línea 2
"@
```

However, the **Windows PowerShell 5.1** syntax parser imposes inflexible rules:
1. The opening delimiter `@"` must be the last character on the line.
2. The closing delimiter `"@` **must be in the first column (column 0)**. If it has a single space or tab of indentation, PowerShell **does not recognize it as a closing delimiter**.
3. **The line ending must match the file format:** If the file was edited on Linux or with an editor that saved it in Unix format (`LF` instead of `CRLF`), Windows PowerShell often overlooks the closing marker.

### Why did the console point to line 182 if the error was at line 144?
Since PowerShell never found the `"@` closing at line 144, it considered that **all the following lines** (the Office execution code, temporary file cleanup, and final messages) **were text inside the XML string**.

Upon reaching line 182 (the last line of the script), the file physically ended without having closed the quote. For that reason, the engine reported:
> *"The string is missing the terminator"* at the last character of the file (Line 182, Character 54).

### The elegant solution:
Instead of relying on the fragile *here-string* syntax, we generate the XML as an array of independent strings:
```powershell
$configXmlLines = @(
    '<Configuration>'
    '  <Add OfficeClientEdition="64" Channel="PerpetualVL2024">'
    '    <Product ID="ProPlus2024Volume">'
    '      <Language ID="es-es" />'
    '      <ExcludeApp ID="Lync" />'
    '    </Product>'
    '  </Add>'
    '  <RemoveMSI />'
    '  <Display Level="None" AcceptEULA="TRUE" />'
    '  <Property Name="AUTOACTIVATE" Value="0" />'
    '</Configuration>'
)
$configXmlLines | Set-Content -Path $configXmlPath -Encoding UTF8
```
**Advantages:**
- It allows code to be indented while preserving readability.
- It is 100% immune to Unix (`LF`) or Windows (`CRLF`) line endings.
- `Set-Content` automatically writes the file using UTF-8 encoding and the system's native line endings.

### Additional hardening of the final pause
Although the real origin of the error was in the *here-string*, the line that PowerShell pointed to (`ReadKey`) was also replaced by `Read-Host`. This way:
- The construction that appeared in the error message disappears completely.
- The final pause is compatible with any execution mode (interactive, elevated, or unattended).
- The file is now saved in **UTF-8 with BOM**, so that Windows PowerShell 5.1 does not misinterpret the Spanish accented characters.

### Catalog expansion: Zoom, Teams, AnyDesk, RustDesk, and scrcpy
The current version adds **Zoom** (`Zoom.Zoom`), **Microsoft Teams** (`Microsoft.Teams`), **AnyDesk** (`AnyDeskSoftwareGmbH.AnyDesk`), **RustDesk** (`RustDesk.RustDesk`), and **scrcpy** (`Genymobile.scrcpy`) to the WinGet block. All of them are installed within the same `foreach` loop, so they automatically inherit the detection of already installed software, return code handling, and license agreements already explained in Phase 1.

### Additional package managers: Chocolatey and Scoop
**Chocolatey** and **Scoop** are also incorporated as second-level tools. They are not installed through WinGet, but with their respective official scripts, and they have their own detection to avoid reinstallations. This means that, after running the installer for the first time, the machine will have three complementary managers: WinGet (system), Chocolatey (machine), and Scoop (user).

---

## 5. Best Practices for Scripts in Windows Environments

1. **Always use CRLF line endings in `.ps1` and `.bat` scripts:**
   Configure your editor (such as VS Code) to save files intended for Windows with `CRLF` (`\r\n`) endings.
2. **Avoid double-quoted Here-Strings if there is nested code:**
   Prefer string arrays (`@('line 1', 'line 2')`) or reading from external template files.
3. **Control environment variables in elevated processes:**
   Do not assume that `winget`, `choco`, or user commands will be available in an administrator session; implement defensive path checks.
4. **Always verify the validity of external links:**
   Download services such as Microsoft ODT or third-party websites periodically update their URLs. Implement fallbacks or HTTP status code verification.
5. **Do not block the console in unattended mode:**
   Always protect calls to `ReadKey()` or `Read-Host` so that they do not cause errors if the script is run through remote administration tools such as SCCM, Intune, or scheduled tasks.
6. **Design idempotent scripts:**
   Always check whether the software is already installed before downloading or running it. This allows the script to be relaunched after a failure without repeating work and avoids unnecessary reinstallations. Several detection mechanisms coexist in Windows (WinGet, Appx/MSIX, and the `Uninstall` registry), so it is advisable to combine them depending on the application type.
7. **Manage the execution policy wisely:**
   `Unrestricted` makes it easier to run local scripts, but removes signature checking. For occasional use, `-ExecutionPolicy Bypass` in the process is preferable; for persistent use, consider `RemoteSigned`. Keep in mind that a GPO always takes precedence and cannot be overridden from a script.

---

## 6. Bidirectional GitHub ↔ GitLab Synchronization

The repository is kept mirrored on two providers through two complementary mechanisms, one per direction:

- **GitHub → GitLab**: GitHub Actions workflow `mirror-to-gitlab.yml`. It uses the `GITLAB_MIRROR_KEY` deploy key and runs `git push --atomic --prune` with retries and verification of the `main` SHA.
- **GitLab → GitHub**: GitLab native *push mirror* (ID `4172568`). It uses a dedicated SSH key added as a deploy key in GitHub and previously registered `github.com` fingerprints.

### Why doesn't a loop occur?

Each synchronization only moves refs that have changed. When the receiver is already up to date, `git push` does not update any reference and therefore does not trigger a new event. In addition, the workflow push includes the `-o ci.skip` option to avoid triggering unnecessary pipelines in GitLab.

### Verification

```bash
# SHA at both ends
gh api repos/BENDER35/script_insbasic_10-11/commits/main --jq .sha
glab api projects/88547555/repository/commits/main | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])"

# GitLab to GitHub mirror status
glab api projects/88547555/remote_mirrors/4172568 \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['update_status'], d['last_error'])"
```

An `update_status: finished` with `last_error: null` and identical SHAs confirms that the bidirectional mirror is working.

## Appendix: Windows

1. Install WSL2 with `wsl --install` and work from the Ubuntu distribution.
2. To sync mirrors from PowerShell, set `GITLAB_TOKEN` or `GH_TOKEN` and run the corresponding `.ps1` in `scripts/`.
3. Verify with `git status` and `git ls-remote` on both platforms.


## Appendix: Android

1. Install Termux from F-Droid (not Google Play) and run `pkg update && pkg install git openssh`.
2. Clone the repository: `git clone <url> && cd <repo>`.
3. To sync mirrors from your phone, set `GITLAB_TOKEN` or `GH_TOKEN` and run `scripts/mirror-to-gitlab.termux.sh` or `scripts/mirror-to-github.termux.sh`.
4. Verify with `git status`, `git ls-remote` and by checking the changes on the other platform.


## Appendix: Windows (.NET) version

1. Install the .NET 10 SDK and open PowerShell in `dotnet/MirrorNet`.
2. Publish with `dotnet publish -c Release -r win-x64 --self-contained false`.
3. Set `GITLAB_TOKEN` or `GH_TOKEN` and run `MirrorNet.exe --to=gitlab` or `--to=github`.
4. The program checks every `git` exit code and reports failures.
