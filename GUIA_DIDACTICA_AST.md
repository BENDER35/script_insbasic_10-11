# 🎓 Guía didáctica: Arquitectura y funcionamientu del instalador desatendíu

<div align="center">

| 🇪🇸 [Español](GUIA_DIDACTICA.md) | 🇬🇧 [English](GUIA_DIDACTICA_EN.md) | 🇦🇸 [Bable / Asturianu](GUIA_DIDACTICA_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Castaña, zuecos y champiñón" width="720" />

*Castaña, zuecos y champiñón — símbolos de la tierra y del oficiu asturianu*

</div>

Esta guía didáctica esplica en fondura cómo funciona'l sistema de despliegue automatizáu conteníu nesti repositoriu, los fundamentos de PowerShell aplicaos a l'alministración de sistemes y cómo evitar los errores más comunes al automatizar xeres en Windows.

---

## 🌐 Idiomas / Languages / Llingües

Esta guía y el README tán disponibles en **español**, **inglés** y **bable (asturianu)**:

| Llingua | README | Guía didáctica |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

El bable caltién les denominaciones tradicionales de los elementos de la ilustración: **castaña**, **zuecos** y **champiñón**.

---

## 📑 Tabla de conteníos

1. [Conceptos fundamentales: ¿Qué ye una instalación desatendida?](#1-conceptos-fundamentales-qué-es-una-instalación-desatendida)
2. [Fluxu xeneral d'execución](#2-flujo-general-de-ejecución)
3. [Análisis pasu a pasu del script](#3-análisis-paso-a-paso-del-script)
   - [Fase 0: Elevación de privilexos y preparación de la sesión](#fase-0-elevación-de-privilegios-y-preparación-de-la-sesión)
   - [Fase 1: Despliegue con xestor de paquetes modernu (WinGet)](#fase-1-despliegue-con-gestor-de-paquetes-moderno-winget)
   - [Fase 2: Xestores de paquetes adicionales (Chocolatey y Scoop)](#fase-2-gestores-de-paquetes-adicionales-chocolatey-y-scoop)
   - [Fase 3: Instalación silenciosa tradicional (InnoSetup - aTube Catcher)](#fase-3-instalación-silenciosa-tradicional-innosetup---atube-catcher)
   - [Fase 4: Despliegue empresarial con XML (Microsoft Office LTSC 2024)](#fase-4-despliegue-empresarial-con-xml-microsoft-office-ltsc-2024)
   - [Fase 5: Llimpieza y control de fluxu](#fase-5-limpieza-y-control-de-flujo)
4. [Anatomía del error de `err.txt`: por qué asocedió y qué aprendemos](#4-anatomía-del-error-de-errtxt-por-qué-ocurrió-y-qué-aprendemos)
5. [Buenes práctiques pa scripts n'entornos Windows](#5-buenas-prácticas-para-scripts-en-entornos-windows)

---

## 1. Conceptos fundamentales: ¿Qué ye una instalación desatendida?

Una **instalación desatendida** (tamién denominada silenciosa, *silent* o *headless*) ye aquella que s'executa ensin riquir interacción per parte del usuariu. Nun s'amosen asistentes con botones de "Siguiente", nun se piden confirmaciones de rutes nin alcuerdos de llicencia de forma interactiva en pantalla.

### Ventayes:
- **Repetibilidá:** Instálense exactamente los mesmos programes y configuraciones en cada máquina.
- **Ahorru de tiempu:** En llugar de facer clic mientres 45 minutos en múltiples instaladores, un solu script dexa l'ordenador llistu de fondu.
- **Estandarización:** Evita la instalación accidental de barres de ferramientes (*adware*) o complementos non deseyaos.

---

## 2. Fluxu xeneral d'execución

El siguiente diagrama ilustra cómo se comuniquen los componentes del proyeutu:

```mermaid
flowchart TD
    A["Usuario inicia ejecutar_instalador.bat"] --> B{"¿Tiene permisos de Administrador?"}
    B -- No --> C["Solicitar elevación UAC (Start-Process -Verb RunAs)"]
    C --> A
    B -- Sí --> D["Lanzar powershell.exe con ExecutionPolicy Bypass"]
    D --> E["instalar_programas.ps1: Configurar TLS y UTF-8"]
    E --> F["Detección robusta de winget.exe"]
    F --> G["Instalación de aplicaciones base (Chrome, 7-Zip, VLC, Adobe, Zoom, Teams, AnyDesk, RustDesk, scrcpy, etc.)"]
    G --> H["Instalación de gestores de paquetes: Chocolatey y Scoop"]
    H --> I["Descarga e instalación silenciosa de aTube Catcher (InnoSetup)"]
    I --> J["Descarga ODT + Generación configuration.xml + Setup Office 2024"]
    J --> K["Limpieza de archivos temporales en %TEMP%"]
    K --> L["Fin del proceso y pausa interactiva"]
```

---

## 3. Análisis pasu a pasu del script

### Fase 0: Elevación de privilexos y preparación de la sesión

#### A. El llanzador por llotes (`ejecutar_instalador.bat`)
Windows bloquea por defectu la execución de scripts `.ps1` per mediu de la so política de seguridá (*Execution Policy*). Pa que cualquier usuariu pueda entamalo ensin lluchar cola consola:
```cmd
net session >nul 2>&1
if %errorLevel% neq 0 (
    powershell.exe -NoProfile -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0instalar_programas.ps1"
```
- `net session`: Comandu estándar de Windows que namás devuelve códigu de salida `0` si'l procesu tien un *token* d'alministrador.
- `-Verb RunAs`: Invoca'l diálogu UAC pidiendo consentimientu al usuariu.
- `-ExecutionPolicy Bypass`: Dexa executar el script actual en memoria ensin camudar permanentemente la seguridá global del sistema operativu.
- `%~dp0`: Variable d'entornu de Batch que contién la ruta exacta de la carpeta onde s'atopa'l ficheru `.bat`.

#### B. Codificación y optimización de rede en PowerShell
```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8

[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12 -bor [Net.SecurityProtocolType]::Tls13
$ProgressPreference = 'SilentlyContinue'
```
- **UTF-8:** Evita que los caracteres acentuaos o símbolos de la llingua castellana s'amosen como caracteres estraños na consola.
- **TLS 1.2 / 1.3:** Los servidores web modernos refugen conexones con TLS 1.0/1.1 por motivos de seguridá. Esta directiva fuercia l'usu de protocolos criptográficos actuales.
- `$ProgressPreference = 'SilentlyContinue'`: **Optimización clave en PowerShell 5.1.** Por defectu, `Invoke-WebRequest` dibuxa una barra de progresu carácter a carácter en pantalla que satura la CPU y pue ralentizar descargues grandes hasta 10 vegaes. Al silenciala, la velocidá de descarga pasa a ser óptima.

#### C. Política d'execución de PowerShell

Windows bloquea por defectu los scripts `.ps1` per mediu de la *Execution Policy*. El llanzador `.bat` yá usa `-ExecutionPolicy Bypass` pa'l procesu concretu, pero amás el script comprueba y afaia la política persistente:

```powershell
$gpoMachine = Get-ExecutionPolicy -Scope MachinePolicy
$gpoUser    = Get-ExecutionPolicy -Scope UserPolicy

if ($gpoMachine -ne 'Undefined' -or $gpoUser -ne 'Undefined') {
    # La política viene impuesta por GPO: no se puede cambiar
} else {
    foreach ($scope in @('LocalMachine', 'CurrentUser')) {
        if ((Get-ExecutionPolicy -Scope $scope) -ne 'Unrestricted') {
            Set-ExecutionPolicy -Scope $scope -ExecutionPolicy Unrestricted -Force
        }
    }
}
```

**Orde de precedencia de la política** (de mayor a menor):
1. `MachinePolicy` / `UserPolicy` (directiva de grupu, non modificable pol usuariu).
2. `Process` (parámetru `-ExecutionPolicy` de la llinia de comandos).
3. `CurrentUser`.
4. `LocalMachine`.

Consecuencies práctiques:
- Si esiste una **GPO**, `Set-ExecutionPolicy` nun puede imponese: el script detéctalo, avisa y sigue funcionando gracies a `-ExecutionPolicy Bypass`.
- Si nun esiste GPO, afáyense `LocalMachine` y `CurrentUser` a `Unrestricted`, de mou que los scripts `.ps1` puedan executase directamente nel futuru.
- `Unrestricted` nun esixe firma dixital; n'entornos corporativos convien valorar `RemoteSigned`.

---

### Fase 1: Despliegue con xestor de paquetes modernu (WinGet)

**Windows Package Manager (WinGet)** ye la ferramienta oficial de Microsoft pa xestionar software dende la llinia de comandos, similar a `apt` en Debian/Ubuntu o `brew` en macOS.

#### El desafíu de WinGet en sesiones d'Alministrador
Cuando un script s'eleva a Alministrador, la variable d'entornu `PATH` pue nun incluyir la ruta `%LOCALAPPDATA%\Microsoft\WindowsApps`, provocando que'l comandu `winget` nun seya reconocíu directamente. Pa resolver esto, implementamos una función de gueta progresiva:

```powershell
function Get-WinGetExecutable {
    # 1. Comprobar PATH
    $cmd = Get-Command "winget" -ErrorAction SilentlyContinue
    if ($cmd) { return "winget" }

    # 2. Comprobar en Program Files (WindowsApps del sistema)
    $appInstaller = Get-ChildItem "$env:ProgramFiles\WindowsApps\Microsoft.DesktopAppInstaller_*_x64__8wekyb3d8bbwe\winget.exe" -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($appInstaller -and (Test-Path $appInstaller.FullName)) {
        return $appInstaller.FullName
    }

    # 3. Comprobar por paquete AppX registrado
    $pkg = Get-AppxPackage -AllUsers -Name "Microsoft.DesktopAppInstaller" -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($pkg -and $pkg.InstallLocation) {
        $candidate = Join-Path $pkg.InstallLocation "winget.exe"
        if (Test-Path $candidate) { return $candidate }
    }

    return $null
}
```

#### Los parámetros d'instalación:
```powershell
& $wingetCmd install --id $app.Id -e --silent --accept-source-agreements --accept-package-agreements --force
```
- `--id <Identificador>`: Gueta'l paquete pol so identificador únicu oficial (ex. `Google.Chrome`), evitando coincidencies ambigües.
- `-e` (*--exact*): Esixe que l'ID coincida exactamente.
- `--silent`: Pide al instalador subxacente (MSI, Inno, NSIS) que s'instale ensin amosar ventanes gráfiques.
- `--accept-source-agreements` y `--accept-package-agreements`: Acepta automáticamente les llicencies del repositoriu y del fabricante.
- `--force`: Fuercia la continuación del procesu ante alvertencies non crítiques.

#### Casos particulares: Zoom, Teams, AnyDesk, RustDesk y scrcpy

L'array `$wingetApps` inclúi agora tamién estes cinco aplicaciones:

```powershell
@{ Name = "Zoom";            Id = "Zoom.Zoom" },
@{ Name = "Microsoft Teams"; Id = "Microsoft.Teams"; Appx = "MSTeams" },
@{ Name = "AnyDesk";         Id = "AnyDeskSoftwareGmbH.AnyDesk" },
@{ Name = "RustDesk";        Id = "RustDesk.RustDesk" },
@{ Name = "scrcpy";          Id = "Genymobile.scrcpy" }
```

- **Zoom (`Zoom.Zoom`)** ye un instalador tradicional (MSI/EXE) que acepta'l modificador `--silent` ensin problemes.
- **Microsoft Teams (`Microsoft.Teams`)** correspuende a la **nueva aplicación de Teams**, que se distribúi como paquete **MSIX**. Esto implica dos matices importantes:
  1. L'equipu debe tener actualizáu'l componente **App Installer** (el mesmu que proporciona WinGet). Si ta obsoletu, la instalación de Teams pue fallar.
  2. `--silent` tresmítese al instalador, pero al tratase d'una app empaquetada'l resultáu depende del propiu paquete. Si Teams yá ta instaláu, WinGet devolverá un códigu distintu de `0` y el script amosarálo como avisu (`[i] Códigu de retornu`), ensin detener el restu del procesu.
- **AnyDesk (`AnyDeskSoftwareGmbH.AnyDesk`)** s'instala de forma silenciosa como serviciu. Tres la instalación, l'accesu desatendíu (ensin que naide acepte la conexón) debe configurase aparte dende la interfaz d'AnyDesk, estableciendo una contraseña d'accesu non supervisáu.
- **RustDesk (`RustDesk.RustDesk`)** ye un escritoriu remoto **de códigu abiertu** (llicencia AGPL-3.0). S'instala como serviciu y funciona ensin configuración colos servidores públicos de RustDesk. Les sos particularidaes:
  1. Dexa usar un **servidor propiu** (*self-hosted*) configurando ID/Relay Server y la clave pública na aplicación; útil si nun se quieren usar servidores de terceros.
  2. Como AnyDesk, pa accesu non supervisáu hai qu'afitar una **contraseña permanente** na configuración de seguridá.
  3. Al ser una aplicación independiente, pue convivir ensin conflictu con AnyDesk; el script instala dambes.
- **scrcpy (`Genymobile.scrcpy`)** ye un casu especial: se distribúi como **ZIP portable**. WinGet descomprímelo y crea un alias de comandu (`scrcpy`) nel PATH. Nun ye un instalador MSI/EXE, polo que:
  1. Nun apaez como programa tradicional en "Aplicaciones instalaes", sinón como paquete portable de WinGet.
  2. Pa funcionar rique **ADB** (incluyíu nel ZIP de scrcpy) y un dispositivu Android con **Depuración USB** activada. La primer vegada, el móvil amosará un diálogu d'autorización de la clave RSA.
  3. Exemplos d'usu: `scrcpy` (USB) o `adb connect <IP>:<puerto>` seguíu de `scrcpy` pa conexón inalámbrica.
  4. N'equipos ARM64, WinGet seleiciona automáticamente'l binariu `scrcpy-winarm64`.

> **Conseyu didácticu:** pa conocer los identificadores exactos disponibles pue usase `winget search <nombre>`. Nunca se debe inventar un ID: si nun coincide exactamente (`-e`), la instalación falla.

#### Idempotencia: nun reinstalar lo que yá ta

Enantes de llanzar cada instalación, el bucle consulta l'estáu del paquete:

```powershell
if (Test-WingetAppInstalled -WingetExe $wingetCmd -Id $app.Id -AppxName $app.Appx) {
    Write-Host "    [=] $($app.Name) ya está instalado. Se omite." -ForegroundColor DarkGray
    continue
}
```

La función `Test-WingetAppInstalled` combina dos comprobaciones:

```powershell
function Test-WingetAppInstalled {
    param([string]$WingetExe, [string]$Id, [string]$AppxName)

    # 1. Paquetes MSIX/Appx (nueva app de Teams)
    if ($AppxName) {
        $appx = Get-AppxPackage -Name $AppxName -ErrorAction SilentlyContinue
        if ($appx) { return $true }
    }

    # 2. Paquetes registrados en WinGet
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

Detalles importantes:
- `winget list --id <ID> -e` devuelve un **códigu de salida distintu de cero** cuando nun atopa'l paquete, polo que s'usa `$LASTEXITCODE` como señal principal.
- Delles versiones antigües devuelven `0` y escriben un mensaxe de "non atopáu"; por eso tamién se descarta esi testu (n'inglés y en castellán).
- `continue` salta directamente a la siguiente iteración del `foreach`, de mou que'l programa omítiu nun se descarga nin s'executa.
- Pa **Teams** consúltase amás el paquete Appx `MSTeams`, porque al ser MSIX el so identificador en `winget list` nun siempre coincide con `Microsoft.Teams`.

---

### Fase 2: Xestores de paquetes adicionales (Chocolatey y Scoop)

Amás de WinGet, el script instala dos xestores de paquetes bien usaos en Windows pa ampliar les posibilidaes d'automatización posterior.

#### Chocolatey

Chocolatey ye un xestor de paquetes clásicu de Windows, empobináu a instalaciones a nivel de máquina (MSI/EXE). Rique privilexos d'Alministrador, que'l script yá tien.

- S'instala executando'l **script oficial** de la comunidá.
- Ruta d'instalación por defectu: `C:\ProgramData\chocolatey`.
- Detección previa: `Get-Command choco` o esistencia de `C:\ProgramData\chocolatey\bin\choco.exe`.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

#### Scoop

Scoop ye un xestor empobináu al **usuariu**, qu'instala ferramientes portables en `%USERPROFILE%\scoop` y crea *shims* nel PATH.

- S'instala col script oficial `get.scoop.sh`.
- Como'l script s'executa con privilexos elevaos, ye imprescindible pasar `-RunAsAdmin`; de lo contrario, Scoop refuga la instalación.
- Detección previa: `Get-Command scoop` o esistencia de `%USERPROFILE%\scoop\shims\scoop.cmd`.

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

#### Idempotencia y diferencies ente dambos

| Aspectu | Chocolatey | Scoop |
| :--- | :--- | :--- |
| Ámbitu | Máquina (Alministrador) | Usuariu (`%USERPROFILE%\scoop`) |
| Tipu de paquetes | MSI/EXE, instaladores tradicionales | Portables, ZIP, scripts |
| Comandu | `choco install <paquete>` | `scoop install <paquete>` |
| Detección usada | `Get-Command choco` + ruta en `ProgramData` | `Get-Command scoop` + ruta en `%USERPROFILE%` |

Dambos se **omiten si yá tán instalaos**, igual que'l restu de programes del script. Al acabar, el script añade `%USERPROFILE%\scoop\shims` al PATH de la sesión actual pa que `scoop` tea disponible de momentu.

---

### Fase 3: Instalación silenciosa tradicional (InnoSetup - aTube Catcher)

Los programes que nun formen parte del catálogu oficial de WinGet descárguense directamente dende'l so servidor oficial y exeuten per mediu de los sos respectivos parámetros d'instalación desatendida.

Enantes de descargar, el script comprueba'l rexistru de Windows pa saber si aTube Catcher yá esiste:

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

Consúltense les trés allugamientos habituales porque los instaladores de 32 bits rexístrense en `WOW6432Node` y les instalaciones por usuariu en `HKCU`. Si se detecta `aTube Catcher`, omítese tola fase de descarga.

`aTube Catcher` usa l'empaquetador **InnoSetup**. Los parámetros estándar de InnoSetup son:
```powershell
Start-Process -FilePath $aTubeInstaller -ArgumentList "/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-" -Wait -PassThru
```
- `/VERYSILENT`: Fai la instalación ensin amosar barra de progresu nin ventana dalguna.
- `/SUPPRESSMSGBOXES`: Oprime cualquier cuadru de diálogu emerxente o mensaxe modal.
- `/NORESTART`: Evita que l'equipu se reinicie automáticamente tres la instalación.
- `/SP-`: Omite la pregunta inicial *"¿Desea siguir cola instalación?"*.
- `-Wait`: Detién la execución del script de PowerShell hasta que l'instalador acabe dafechu.

---

### Fase 4: Despliegue empresarial con XML (Microsoft Office LTSC 2024)

Microsoft Office nun se distribúi per mediu d'un solu instalador `.exe` estándar. Microsoft usa la **Office Deployment Tool (ODT)** (*setup.exe*) y un ficheru de configuración en formatu XML.

Enantes de descargar la ODT, el script verifica si Office 2024 yá ta desplegáu:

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

Office Click-to-Run rexistra en `ProductReleaseIds` los productos instalaos. Si apaez `ProPlus2024Volume`, omítese dafechu la descarga de la ODT y la instalación, ahorrando varios gigabytes de tráficu y tiempu.

#### Estructura del XML de configuración:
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
- `OfficeClientEdition="64"`: Descarga l'arquiteutura nativa de 64 bits.
- `Channel="PerpetualVL2024"`: Canal d'actualización perpetua pa llicencies por volume de Office 2024 (LTSC).
- `Product ID="ProPlus2024Volume"`: Paquete Office Professional Plus 2024 (Word, Excel, PowerPoint, Outlook, OneNote, Access).
- `<Language ID="es-es" />`: Llingua castellana (España).
- `<ExcludeApp ID="Lync" />`: Esclúi Skype for Business (obsoletu).
- `<RemoveMSI />`: Desinstala automáticamente versiones antigües d'Office basaes n'instalador MSI (Office 2016 o anteriores).
- `Display Level="None" AcceptEULA="TRUE"`: Oculta la interfaz gráfica y acepta l'alcuerdu de llicencia de Microsoft.

---

### Fase 5: Llimpieza y control de fluxu

Al acabar la instalación, el script llimpia'l direutoriu temporal en `$env:TEMP\InstaladorDesatendido` pa lliberar espaciu nel discu duru:
```powershell
Remove-Item -Path $WorkDir -Recurse -Force -ErrorAction SilentlyContinue
```

Y pa evitar que la ventana se cierre de golpe si'l usuariu fizo doble clic:
```powershell
Write-Host "Presione ENTER para salir..." -ForegroundColor Yellow
$null = Read-Host
```
Úsase `Read-Host` en llugar de `$Host.UI.RawUI.ReadKey(...)` por trés motivos:
1. `ReadKey` nun almite un argumentu de tipu cadena como `"NoEcho,IncludeKeyDown"`; esa sintaxis provoca errores según la versión de PowerShell y el contestu d'execución.
2. `Read-Host` funciona en consoles interactives, sesiones elevaes, xeres programaes y entornos redirixíos (por exemplu, SCCM o Intune).
3. Al nun depender de la API de consola, nun xenera esceiciones si nun esiste una ventana real acomuñada al procesu.

---

## 4. Anatomía del error de `err.txt`: por qué asocedió y qué aprendemos

El error capturáu en [`err.txt`](err.txt) foi:
```text
En C:\Users\ROJO9263\Downloads\sc_basic_11\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### La trampa del "Here-String" en PowerShell
En PowerShell, les cadenes multillinea puen declarase cola sintaxis *here-string*:
```powershell
$texto = @"
línea 1
línea 2
"@
```

Sicasí, l'analizador sintácticu (*parser*) de **Windows PowerShell 5.1** impón regles ríxides:
1. El delimitador d'apertura `@"` debe ser el postrer carácter de la llinia.
2. El delimitador de cierre `"@` **debe tar forzosamente na primer columna (columna 0)**. Si tien un solu espaciu o tabulador de sangría, PowerShell **nun lu reconoz como cierre**.
3. **El salto de llinia debe coincidir col formatu del ficheru:** Si'l ficheru editóse en Linux o con un editor que guardó en formatu Unix (`LF` en llugar de `CRLF`), Windows PowerShell munches vegaes pasa por alto la marca de cierre.

### ¿Por qué la consola apuntó a la llinia 182 si l'error taba na llinia 144?
Dau que PowerShell nunca atopó'l cierre `"@` na llinia 144, consideró que **toles llinies siguientes** (el códigu d'execución d'Office, la llimpieza de temporales y los mensaxes finales) **yeren testu dientro de la cadena XML**.

Al llegar a la llinia 182 (la postrer llinia del script), el ficheru terminó físicamente ensin cerrar la comilla. Por esa razón, el motor informó:
> *"Falta la cadena nel terminador"* nel postrer carácter del ficheru (Llinia 182, Carácter 54).

### La solución elegante:
En llugar de depender de la fráxil sintaxis de los *here-strings*, xeneramos el XML como un array de cadenes independientes:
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
**Ventayes:**
- Dexa sangrar el códigu respetando la llexibilidá.
- Ye 100% inmune a saltos de llinia Unix (`LF`) o Windows (`CRLF`).
- `Set-Content` escribe automáticamente'l ficheru usando la codificación UTF-8 y los saltos de llinia nativos del sistema.

### Endurecimientu adicional de la pausa final
Anque l'orixe real del error taba nel *here-string*, la llinia que PowerShell señalaba (`ReadKey`) tamién se sustituyó por `Read-Host`. D'esta miente:
- Desapaez dafechu la construcción qu'aparecía nel mensaxe d'error.
- La pausa final ye compatible con cualquier mou d'execución (interactivu, eleváu o desatendíu).
- El ficheru guárdase agora en **UTF-8 con BOM**, pa que Windows PowerShell 5.1 nun malinterprete los caracteres acentuaos del castellán.

### Ampliación del catálogu: Zoom, Teams, AnyDesk, RustDesk y scrcpy
La versión actual amiesta **Zoom** (`Zoom.Zoom`), **Microsoft Teams** (`Microsoft.Teams`), **AnyDesk** (`AnyDeskSoftwareGmbH.AnyDesk`), **RustDesk** (`RustDesk.RustDesk`) y **scrcpy** (`Genymobile.scrcpy`) al bloque de WinGet. Toos s'instalen dientro del mesmu bucle `foreach`, polo que herieden automáticamente la detección de software yá instaláu, el manexu de códigos de retornu y los alcuerdos de llicencia yá esplicaos na Fase 1.

### Xestores de paquetes adicionales: Chocolatey y Scoop
Tamién s'incorporen **Chocolatey** y **Scoop** como ferramientes de segundu nivel. Nun s'instalen per mediu de WinGet, sinón colos sos respectivos scripts oficiales, y cunten con detección propia pa evitar reinstalaciones. Esto dexa que, tres executar l'instalador una primer vegada, l'equipu disponga de trés xestores complementarios: WinGet (sistema), Chocolatey (máquina) y Scoop (usuariu).

---

## 5. Buenes práctiques pa scripts n'entornos Windows

1. **Usa siempre finales de llinia CRLF nos scripts `.ps1` y `.bat`:**
   Configura'l to editor (como VS Code) pa que guarde los ficheros destinaos a Windows con terminación `CRLF` (`\r\n`).
2. **Evita Here-Strings con comilles dobles si hai códigu anidáu:**
   Prefier matrices de cadenes (`@('linea 1', 'linea 2')`) o llectura dende ficheros plantilla esternos.
3. **Controla les variables d'entornu en procesos elevaos:**
   Nun asumas que `winget`, `choco` o comandos d'usuariu van tar disponibles nuna sesión d'alministrador; implementa comprobaciones defensives de rutes.
4. **Verifica siempre la validez de los enllaces esternos:**
   Servicios de descarga como Microsoft ODT o sitios web de terceros actualicen periódicamente les sos URL. Implementa alternatives (*fallbacks*) o verificación de códigu d'estáu HTTP.
5. **Nun bloquees la consola en mou desatendíu:**
   Protege siempre les llamaes a `ReadKey()` o `Read-Host` pa que nun provoquen errores si'l script llega a executase per mediu de ferramientes d'alministración remota como SCCM, Intune o xeres programaes.
6. **Diseña scripts idempotentes:**
   Comprueba siempre si'l software yá ta instaláu enantes de descargalo o executalo. Esto dexa relanzar el script tres un fallu ensin repitir trabayu y evita reinstalaciones innecesaries. En Windows conviven varios mecanismos de detección (WinGet, Appx/MSIX y rexistru `Uninstall`), polo que convien combinalos según el tipu d'aplicación.
7. **Xestiona la política d'execución con criteriu:**
   `Unrestricted` facilita la execución de scripts locales, pero elimina la comprobación de firma. Pa usu puntual ye preferible `-ExecutionPolicy Bypass` nel procesu; pa usu persistente, valora `RemoteSigned`. Ten en cuenta que una GPO siempre tien prioridá y nun puede sobrescribise dende un script.

---

## 6. Sincronización bidireccional GitHub ↔ GitLab

El repositoriu caltiénse duplicáu en dos proveedores per mediu de dos mecanismos complementarios, ún por direición:

- **GitHub → GitLab**: workflow `mirror-to-gitlab.yml` de GitHub Actions. Usa la clave de despliegue `GITLAB_MIRROR_KEY` y fai `git push --atomic --prune` con reintentos y verificación del SHA de `main`.
- **GitLab → GitHub**: *push mirror* nativo de GitLab (ID `4172568`). Usa una clave SSH dedicada amiestada como deploy key en GitHub y les huelles de `github.com` previamente rexistraes.

### ¿Por qué nun se produz un bucle?

Cada sincronización namás mueve refs que camudaron. Cuando'l receptor yá ta al día, `git push` nun actualiza nenguna referencia y, por tanto, nun dispara un nuevu eventu. Amás, el push del workflow inclúi la opción `-o ci.skip` pa nun provocar pipelines innecesarios en GitLab.

### Comprobación

```bash
# SHA en ambos extremos
gh api repos/BENDER35/script_insbasic_10-11/commits/main --jq .sha
glab api projects/88547555/repository/commits/main | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])"

# Estado del mirror de GitLab hacia GitHub
glab api projects/88547555/remote_mirrors/4172568 \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['update_status'], d['last_error'])"
```

Un `update_status: finished` con `last_error: null` y SHAs idénticos confirma que l'espeyu bidireccional funciona.

## Apéndiz: Windows

1. Instala WSL2 con `wsl --install` y trabaya dende la distro Ubuntu.
2. Pa sincronizar espeyos dende PowerShell, define `GITLAB_TOKEN` o `GH_TOKEN` y executa’l `.ps1` correspondiente en `scripts/`.
3. Comprueba’l resultáu con `git status` y `git ls-remote` en dambes plataformes.


## Apéndiz: Android

1. Instala Termux dende F-Droid (non de Google Play) y executa `pkg update && pkg install git openssh`.
2. Clona’l repositoriu: `git clone <url> && cd <repo>`.
3. Pa sincronizar espeyos dende’l móvil, define `GITLAB_TOKEN` o `GH_TOKEN` y executa `scripts/mirror-to-gitlab.termux.sh` o `scripts/mirror-to-github.termux.sh`.
4. Comprueba con `git status`, `git ls-remote` y viendo los cambios na otra plataforma.


## Apéndiz: versión de Windows (.NET)

1. Instala’l SDK de .NET 10 y abre PowerShell en `dotnet/MirrorNet`.
2. Compila con `dotnet publish -c Release -r win-x64 --self-contained false`.
3. Define `GITLAB_TOKEN` o `GH_TOKEN` y executa `MirrorNet.exe --to=gitlab` o `--to=github`.
4. El programa comprueba cada códigu de salida de `git` y avisa si da fallu daqué.
