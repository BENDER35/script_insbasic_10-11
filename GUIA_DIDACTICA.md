# 🎓 Guía Didáctica: Arquitectura y Funcionamiento del Instalador Desatendido

<div align="center">

| 🇪🇸 [Español](GUIA_DIDACTICA.md) | 🇬🇧 [English](GUIA_DIDACTICA_EN.md) | 🇦🇸 [Bable / Asturianu](GUIA_DIDACTICA_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Castaña, zuecos y champiñón" width="720" />

*Castaña, zuecos y champiñón — símbolos de la tierra y del oficio asturiano*

</div>

Esta guía didáctica explica en profundidad cómo funciona el sistema de despliegue automatizado contenido en este repositorio, los fundamentos de PowerShell aplicados a la administración de sistemas y cómo evitar los errores más comunes al automatizar tareas en Windows.

---

## 🌐 Idiomas / Languages / Llingües

Esta guía y el README están disponibles en **español**, **inglés** y **bable (asturianu)**:

| Idioma | README | Guía didáctica |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

El bable conserva las denominaciones tradicionales de los elementos de la ilustración: **castaña**, **zuecos** y **champiñón**.

---

## 📑 Tabla de Contenidos

1. [Conceptos Fundamentales: ¿Qué es una Instalación Desatendida?](#1-conceptos-fundamentales-qué-es-una-instalación-desatendida)
2. [Flujo General de Ejecución](#2-flujo-general-de-ejecución)
3. [Análisis Paso a Paso del Script](#3-análisis-paso-a-paso-del-script)
   - [Fase 0: Elevación de Privilegios y Preparación de la Sesión](#fase-0-elevación-de-privilegios-y-preparación-de-la-sesión)
   - [Fase 1: Despliegue con Gestor de Paquetes Moderno (WinGet)](#fase-1-despliegue-con-gestor-de-paquetes-moderno-winget)
   - [Fase 2: Gestores de Paquetes Adicionales (Chocolatey y Scoop)](#fase-2-gestores-de-paquetes-adicionales-chocolatey-y-scoop)
   - [Fase 3: Instalación Silenciosa Tradicional (InnoSetup - aTube Catcher)](#fase-3-instalación-silenciosa-tradicional-innosetup---atube-catcher)
   - [Fase 4: Despliegue Empresarial con XML (Microsoft Office LTSC 2024)](#fase-4-despliegue-empresarial-con-xml-microsoft-office-ltsc-2024)
   - [Fase 5: Limpieza y Control de Flujo](#fase-5-limpieza-y-control-de-flujo)
4. [Anatomía del Error de `err.txt`: Por qué Ocurrió y Qué Aprendemos](#4-anatomía-del-error-de-errtxt-por-qué-ocurrió-y-qué-aprendemos)
5. [Buenas Prácticas para Scripts en Entornos Windows](#5-buenas-prácticas-para-scripts-en-entornos-windows)

---

## 1. Conceptos Fundamentales: ¿Qué es una Instalación Desatendida?

Una **instalación desatendida** (también denominada silenciosa, *silent* o *headless*) es aquella que se ejecuta sin requerir interacción por parte del usuario. No se muestran asistentes con botones de "Siguiente", no se piden confirmaciones de rutas ni acuerdos de licencia de forma interactiva en pantalla.

### Ventajas:
- **Repetibilidad:** Se instalan exactamente los mismos programas y configuraciones en cada máquina.
- **Ahorro de tiempo:** En lugar de hacer clic durante 45 minutos en múltiples instaladores, un único script deja el ordenador listo de fondo.
- **Estandarización:** Evita la instalación accidental de barras de herramientas (*adware*) o complementos no deseados.

---

## 2. Flujo General de Ejecución

El siguiente diagrama ilustra cómo se comunican los componentes del proyecto:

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

## 3. Análisis Paso a Paso del Script

### Fase 0: Elevación de Privilegios y Preparación de la Sesión

#### A. El lanzador por lotes (`ejecutar_instalador.bat`)
Windows bloquea por defecto la ejecución de scripts `.ps1` mediante su política de seguridad (*Execution Policy*). Para que cualquier usuario pueda iniciarlo sin lidiar con la consola:
```cmd
net session >nul 2>&1
if %errorLevel% neq 0 (
    powershell.exe -NoProfile -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0instalar_programas.ps1"
```
- `net session`: Comando estándar de Windows que solo devuelve código de salida `0` si el proceso posee un *token* de administrador.
- `-Verb RunAs`: Invoca el diálogo UAC pidiendo consentimiento al usuario.
- `-ExecutionPolicy Bypass`: Permite ejecutar el script actual en memoria sin cambiar permanentemente la seguridad global del sistema operativo.
- `%~dp0`: Variable de entorno de Batch que contiene la ruta exacta de la carpeta donde se encuentra el archivo `.bat`.

#### B. Codificación y optimización de red en PowerShell
```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8

[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12 -bor [Net.SecurityProtocolType]::Tls13
$ProgressPreference = 'SilentlyContinue'
```
- **UTF-8:** Evita que caracteres acentuados o símbolos del idioma español se muestren como caracteres extraños en la consola.
- **TLS 1.2 / 1.3:** Los servidores web modernos rechazan conexiones con TLS 1.0/1.1 por motivos de seguridad. Esta directiva fuerza el uso de protocolos criptográficos actuales.
- `$ProgressPreference = 'SilentlyContinue'`: **Optimización clave en PowerShell 5.1.** Por defecto, `Invoke-WebRequest` dibuja una barra de progreso carácter a carácter en pantalla que satura la CPU y puede ralentizar descargas grandes hasta 10 veces. Al silenciarla, la velocidad de descarga pasa a ser óptima.

#### C. Política de ejecución de PowerShell

Windows bloquea por defecto los scripts `.ps1` mediante la *Execution Policy*. El lanzador `.bat` ya utiliza `-ExecutionPolicy Bypass` para el proceso concreto, pero además el script comprueba y ajusta la política persistente:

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

**Orden de precedencia de la política** (de mayor a menor):
1. `MachinePolicy` / `UserPolicy` (directiva de grupo, no modificable por el usuario).
2. `Process` (parámetro `-ExecutionPolicy` de la línea de comandos).
3. `CurrentUser`.
4. `LocalMachine`.

Consecuencias prácticas:
- Si existe una **GPO**, `Set-ExecutionPolicy` no puede imponerse: el script lo detecta, avisa y sigue funcionando gracias a `-ExecutionPolicy Bypass`.
- Si no existe GPO, se ajustan `LocalMachine` y `CurrentUser` a `Unrestricted`, de modo que los scripts `.ps1` puedan ejecutarse directamente en el futuro.
- `Unrestricted` no exige firma digital; en entornos corporativos conviene valorar `RemoteSigned`.

---

### Fase 1: Despliegue con Gestor de Paquetes Moderno (WinGet)

**Windows Package Manager (WinGet)** es la herramienta oficial de Microsoft para gestionar software desde la línea de comandos, similar a `apt` en Debian/Ubuntu o `brew` en macOS.

#### El desafío de WinGet en sesiones de Administrador
Cuando un script se eleva a Administrador, la variable de entorno `PATH` puede no incluir la ruta `%LOCALAPPDATA%\Microsoft\WindowsApps`, provocando que el comando `winget` no sea reconocido directamente. Para resolver esto, implementamos una función de búsqueda progresiva:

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

#### Los parámetros de instalación:
```powershell
& $wingetCmd install --id $app.Id -e --silent --accept-source-agreements --accept-package-agreements --force
```
- `--id <Identificador>`: Busca el paquete por su identificador unívoco oficial (ej. `Google.Chrome`), evitando coincidencias ambiguas.
- `-e` (*--exact*): Exige que el ID coincida exactamente.
- `--silent`: Solicita al instalador subyacente (MSI, Inno, NSIS) que se instale sin mostrar ventanas gráficas.
- `--accept-source-agreements` y `--accept-package-agreements`: Acepta automáticamente las licencias del repositorio y del fabricante.
- `--force`: Fuerza la continuación del proceso ante advertencias no críticas.

#### Casos particulares: Zoom, Teams, AnyDesk, RustDesk y scrcpy

El array `$wingetApps` incluye ahora también estas cinco aplicaciones:

```powershell
@{ Name = "Zoom";            Id = "Zoom.Zoom" },
@{ Name = "Microsoft Teams"; Id = "Microsoft.Teams"; Appx = "MSTeams" },
@{ Name = "AnyDesk";         Id = "AnyDeskSoftwareGmbH.AnyDesk" },
@{ Name = "RustDesk";        Id = "RustDesk.RustDesk" },
@{ Name = "scrcpy";          Id = "Genymobile.scrcpy" }
```

- **Zoom (`Zoom.Zoom`)** es un instalador tradicional (MSI/EXE) que acepta el modificador `--silent` sin problemas.
- **Microsoft Teams (`Microsoft.Teams`)** corresponde a la **nueva aplicación de Teams**, que se distribuye como paquete **MSIX**. Esto implica dos matices importantes:
  1. El equipo debe tener actualizado el componente **App Installer** (el mismo que proporciona WinGet). Si está obsoleto, la instalación de Teams puede fallar.
  2. `--silent` se transmite al instalador, pero al tratarse de una app empaquetada el resultado depende del propio paquete. Si Teams ya está instalado, WinGet devolverá un código distinto de `0` y el script lo mostrará como aviso (`[i] Código de retorno`), sin detener el resto del proceso.
- **AnyDesk (`AnyDeskSoftwareGmbH.AnyDesk`)** se instala de forma silenciosa como servicio. Tras la instalación, el acceso desatendido (sin que nadie acepte la conexión) debe configurarse aparte desde la interfaz de AnyDesk, estableciendo una contraseña de acceso no supervisado.
- **RustDesk (`RustDesk.RustDesk`)** es un escritorio remoto **de código abierto** (licencia AGPL-3.0). Se instala como servicio y funciona sin configuración con los servidores públicos de RustDesk. Sus particularidades:
  1. Permite usar un **servidor propio** (*self-hosted*) configurando ID/Relay Server y la clave pública en la aplicación; útil si no se quieren usar servidores de terceros.
  2. Como AnyDesk, para acceso no supervisado hay que fijar una **contraseña permanente** en la configuración de seguridad.
  3. Al ser una aplicación independiente, puede convivir sin conflicto con AnyDesk; el script instala ambas.
- **scrcpy (`Genymobile.scrcpy`)** es un caso especial: se distribuye como **ZIP portable**. WinGet lo descomprime y crea un alias de comando (`scrcpy`) en el PATH. No es un instalador MSI/EXE, por lo que:
  1. No aparece como programa tradicional en "Aplicaciones instaladas", sino como paquete portable de WinGet.
  2. Para funcionar necesita **ADB** (incluido en el ZIP de scrcpy) y un dispositivo Android con **Depuración USB** activada. La primera vez, el móvil mostrará un diálogo de autorización de la clave RSA.
  3. Ejemplos de uso: `scrcpy` (USB) o `adb connect <IP>:<puerto>` seguido de `scrcpy` para conexión inalámbrica.
  4. En equipos ARM64, WinGet selecciona automáticamente el binario `scrcpy-winarm64`.

> **Consejo didáctico:** para conocer los identificadores exactos disponibles se puede usar `winget search <nombre>`. Nunca se debe inventar un ID: si no coincide exactamente (`-e`), la instalación falla.

#### Idempotencia: no reinstalar lo que ya está

Antes de lanzar cada instalación, el bucle consulta el estado del paquete:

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
- `winget list --id <ID> -e` devuelve un **código de salida distinto de cero** cuando no encuentra el paquete, por lo que se usa `$LASTEXITCODE` como señal principal.
- Algunas versiones antiguas devuelven `0` y escriben un mensaje de "no encontrado"; por eso se descarta también ese texto (en inglés y español).
- `continue` salta directamente a la siguiente iteración del `foreach`, de modo que el programa omitido no se descarga ni se ejecuta.
- Para **Teams** se consulta además el paquete Appx `MSTeams`, porque al ser MSIX su identificador en `winget list` no siempre coincide con `Microsoft.Teams`.

---

### Fase 2: Gestores de Paquetes Adicionales (Chocolatey y Scoop)

Además de WinGet, el script instala dos gestores de paquetes muy utilizados en Windows para ampliar las posibilidades de automatización posterior.

#### Chocolatey

Chocolatey es un gestor de paquetes clásico de Windows, orientado a instalaciones a nivel de máquina (MSI/EXE). Requiere privilegios de Administrador, que el script ya posee.

- Se instala ejecutando el **script oficial** de la comunidad.
- Ruta de instalación por defecto: `C:\ProgramData\chocolatey`.
- Detección previa: `Get-Command choco` o existencia de `C:\ProgramData\chocolatey\bin\choco.exe`.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

#### Scoop

Scoop es un gestor orientado al **usuario**, que instala herramientas portables en `%USERPROFILE%\scoop` y crea *shims* en el PATH.

- Se instala con el script oficial `get.scoop.sh`.
- Como el script se ejecuta con privilegios elevados, es imprescindible pasar `-RunAsAdmin`; de lo contrario, Scoop rechaza la instalación.
- Detección previa: `Get-Command scoop` o existencia de `%USERPROFILE%\scoop\shims\scoop.cmd`.

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

#### Idempotencia y diferencias entre ambos

| Aspecto | Chocolatey | Scoop |
| :--- | :--- | :--- |
| Ámbito | Máquina (Administrador) | Usuario (`%USERPROFILE%\scoop`) |
| Tipo de paquetes | MSI/EXE, instaladores tradicionales | Portables, ZIP, scripts |
| Comando | `choco install <paquete>` | `scoop install <paquete>` |
| Detección usada | `Get-Command choco` + ruta en `ProgramData` | `Get-Command scoop` + ruta en `%USERPROFILE%` |

Ambos se **omiten si ya están instalados**, igual que el resto de programas del script. Al finalizar, el script añade `%USERPROFILE%\scoop\shims` al PATH de la sesión actual para que `scoop` esté disponible de inmediato.

---

### Fase 3: Instalación Silenciosa Tradicional (InnoSetup - aTube Catcher)

Programas que no forman parte del catálogo oficial de WinGet se descargan directamente desde su servidor oficial y se ejecutan mediante sus respectivos parámetros de instalación desatendida.

Antes de descargar, el script comprueba el registro de Windows para saber si aTube Catcher ya existe:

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

Se consultan las tres ubicaciones habituales porque los instaladores de 32 bits se registran en `WOW6432Node` y las instalaciones por usuario en `HKCU`. Si se detecta `aTube Catcher`, se omite toda la fase de descarga.

`aTube Catcher` utiliza el empaquetador **InnoSetup**. Los parámetros estándar de InnoSetup son:
```powershell
Start-Process -FilePath $aTubeInstaller -ArgumentList "/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-" -Wait -PassThru
```
- `/VERYSILENT`: Realiza la instalación sin mostrar barra de progreso ni ventana alguna.
- `/SUPPRESSMSGBOXES`: Oprime cualquier cuadro de diálogo emergente o mensaje modal.
- `/NORESTART`: Evita que el equipo se reinicie automáticamente tras la instalación.
- `/SP-`: Omite la pregunta inicial *"¿Desea continuar con la instalación?"*.
- `-Wait`: Detiene la ejecución del script de PowerShell hasta que el instalador finalice por completo.

---

### Fase 4: Despliegue Empresarial con XML (Microsoft Office LTSC 2024)

Microsoft Office no se distribuye mediante un único instalador `.exe` estándar. Microsoft utiliza la **Office Deployment Tool (ODT)** (*setup.exe*) y un archivo de configuración en formato XML.

Antes de descargar la ODT, el script verifica si Office 2024 ya está desplegado:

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

Office Click-to-Run registra en `ProductReleaseIds` los productos instalados. Si aparece `ProPlus2024Volume`, se omite por completo la descarga de la ODT y la instalación, ahorrando varios gigabytes de tráfico y tiempo.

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
- `OfficeClientEdition="64"`: Descarga la arquitectura nativa de 64 bits.
- `Channel="PerpetualVL2024"`: Canal de actualización perpetua para licencias por volumen de Office 2024 (LTSC).
- `Product ID="ProPlus2024Volume"`: Paquete Office Professional Plus 2024 (Word, Excel, PowerPoint, Outlook, OneNote, Access).
- `<Language ID="es-es" />`: Idioma español (España).
- `<ExcludeApp ID="Lync" />`: Excluye Skype for Business (obsoleto).
- `<RemoveMSI />`: Desinstala automáticamente versiones antiguas de Office basadas en instalador MSI (Office 2016 o anteriores).
- `Display Level="None" AcceptEULA="TRUE"`: Oculta la interfaz gráfica y acepta el acuerdo de licencia de Microsoft.

---

### Fase 5: Limpieza y Control de Flujo

Al terminar la instalación, el script limpia el directorio temporal en `$env:TEMP\InstaladorDesatendido` para liberar espacio en el disco duro:
```powershell
Remove-Item -Path $WorkDir -Recurse -Force -ErrorAction SilentlyContinue
```

Y para evitar que la ventana se cierre de golpe si el usuario hizo doble clic:
```powershell
Write-Host "Presione ENTER para salir..." -ForegroundColor Yellow
$null = Read-Host
```
Se utiliza `Read-Host` en lugar de `$Host.UI.RawUI.ReadKey(...)` por tres motivos:
1. `ReadKey` no admite un argumento de tipo cadena como `"NoEcho,IncludeKeyDown"`; esa sintaxis provoca errores según la versión de PowerShell y el contexto de ejecución.
2. `Read-Host` funciona en consolas interactivas, sesiones elevadas, tareas programadas y entornos redirigidos (por ejemplo, SCCM o Intune).
3. Al no depender de la API de consola, no genera excepciones si no existe una ventana real asociada al proceso.

---

## 4. Anatomía del Error de `err.txt`: Por qué Ocurrió y Qué Aprendemos

El error capturado en [`err.txt`](err.txt) fue:
```text
En C:\Users\ROJO9263\Downloads\sc_basic_11\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### La trampa del "Here-String" en PowerShell
En PowerShell, las cadenas multilínea pueden declararse con la sintaxis *here-string*:
```powershell
$texto = @"
línea 1
línea 2
"@
```

Sin embargo, el analizador sintáctico (*parser*) de **Windows PowerShell 5.1** impone reglas inflexibles:
1. El delimitador de apertura `@"` debe ser el último carácter de la línea.
2. El delimitador de cierre `"@` **debe estar forzosamente en la primera columna (columna 0)**. Si tiene un solo espacio o tabulador de sangría, PowerShell **no lo reconoce como cierre**.
3. **El salto de línea debe coincidir con el formato del archivo:** Si el archivo se editó en Linux o con un editor que guardó en formato Unix (`LF` en lugar de `CRLF`), Windows PowerShell a menudo pasa por alto la marca de cierre.

### ¿Por qué la consola apuntó a la línea 182 si el error estaba en la línea 144?
Dado que PowerShell nunca encontró el cierre `"@` en la línea 144, consideró que **todas las líneas siguientes** (el código de ejecución de Office, la limpieza de temporales y los mensajes finales) **eran texto dentro de la cadena XML**.

Al llegar a la línea 182 (la última línea del script), el archivo terminó físicamente sin haber cerrado la comilla. Por esa razón, el motor reportó:
> *"Falta la cadena en el terminador"* en el último carácter del archivo (Línea 182, Carácter 54).

### La solución elegante:
En lugar de depender de la frágil sintaxis de *here-strings*, generamos el XML como un array de cadenas independientes:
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
**Ventajas:**
- Permite sangrar el código respetando la legibilidad.
- Es 100% inmune a saltos de línea Unix (`LF`) o Windows (`CRLF`).
- `Set-Content` escribe automáticamente el archivo utilizando la codificación UTF-8 y los saltos de línea nativos del sistema.

### Endurecimiento adicional de la pausa final
Aunque el origen real del error estaba en el *here-string*, la línea que PowerShell señalaba (`ReadKey`) también se ha sustituido por `Read-Host`. De este modo:
- Desaparece por completo la construcción que aparecía en el mensaje de error.
- La pausa final es compatible con cualquier modo de ejecución (interactivo, elevado o desatendido).
- El archivo se guarda ahora en **UTF-8 con BOM**, para que Windows PowerShell 5.1 no malinterprete los caracteres acentuados del español.

### Ampliación del catálogo: Zoom, Teams, AnyDesk, RustDesk y scrcpy
La versión actual añade **Zoom** (`Zoom.Zoom`), **Microsoft Teams** (`Microsoft.Teams`), **AnyDesk** (`AnyDeskSoftwareGmbH.AnyDesk`), **RustDesk** (`RustDesk.RustDesk`) y **scrcpy** (`Genymobile.scrcpy`) al bloque de WinGet. Todos se instalan dentro del mismo bucle `foreach`, por lo que heredan automáticamente la detección de software ya instalado, el manejo de códigos de retorno y los acuerdos de licencia ya explicados en la Fase 1.

### Gestores de paquetes adicionales: Chocolatey y Scoop
También se incorporan **Chocolatey** y **Scoop** como herramientas de segundo nivel. No se instalan mediante WinGet, sino con sus respectivos scripts oficiales, y cuentan con detección propia para evitar reinstalaciones. Esto permite que, tras ejecutar el instalador una primera vez, el equipo disponga de tres gestores complementarios: WinGet (sistema), Chocolatey (máquina) y Scoop (usuario).

---

## 5. Buenas Prácticas para Scripts en Entornos Windows

1. **Usa siempre finales de línea CRLF en scripts `.ps1` y `.bat`:**
   Configura tu editor (como VS Code) para que guarde los archivos destinados a Windows con terminación `CRLF` (`\r\n`).
2. **Evita Here-Strings con comillas dobles si hay código anidado:**
   Prefiere matrices de cadenas (`@('linea 1', 'linea 2')`) o lectura desde archivos plantilla externos.
3. **Controla las variables de entorno en procesos elevados:**
   No asumas que `winget`, `choco` o comandos de usuario estarán disponibles en una sesión de administrador; implementa comprobaciones defensivas de rutas.
4. **Verifica siempre la validez de los enlaces externos:**
   Servicios de descarga como Microsoft ODT o sitios web de terceros actualizan periódicamente sus URLs. Implementa alternativas (*fallbacks*) o verificación de código de estado HTTP.
5. **No bloquees la consola en modo desatendido:**
   Protege siempre las llamadas a `ReadKey()` o `Read-Host` para que no provoquen errores si el script se llega a ejecutar a través de herramientas de administración remota como SCCM, Intune o tareas programadas.
6. **Diseña scripts idempotentes:**
   Comprueba siempre si el software ya está instalado antes de descargarlo o ejecutarlo. Esto permite relanzar el script tras un fallo sin repetir trabajo y evita reinstalaciones innecesarias. En Windows conviven varios mecanismos de detección (WinGet, Appx/MSIX y registro `Uninstall`), por lo que conviene combinarlos según el tipo de aplicación.
7. **Gestiona la política de ejecución con criterio:**
   `Unrestricted` facilita la ejecución de scripts locales, pero elimina la comprobación de firma. Para uso puntual es preferible `-ExecutionPolicy Bypass` en el proceso; para uso persistente, valora `RemoteSigned`. Ten en cuenta que una GPO siempre tiene prioridad y no puede sobrescribirse desde un script.

---

## 6. Sincronización bidireccional GitHub ↔ GitLab

El repositorio se mantiene duplicado en dos proveedores mediante dos mecanismos complementarios, uno por dirección:

- **GitHub → GitLab**: workflow `mirror-to-gitlab.yml` de GitHub Actions. Usa la clave de despliegue `GITLAB_MIRROR_KEY` y hace `git push --atomic --prune` con reintentos y verificación del SHA de `main`.
- **GitLab → GitHub**: *push mirror* nativo de GitLab (ID `4172568`). Usa una clave SSH dedicada añadida como deploy key en GitHub y las huellas de `github.com` previamente registradas.

### ¿Por qué no se produce un bucle?

Cada sincronización solo mueve refs que han cambiado. Cuando el receptor ya está al día, `git push` no actualiza ninguna referencia y, por tanto, no dispara un nuevo evento. Además, el push del workflow incluye la opción `-o ci.skip` para no provocar pipelines innecesarios en GitLab.

### Comprobación

```bash
# SHA en ambos extremos
gh api repos/BENDER35/script_insbasic_10-11/commits/main --jq .sha
glab api projects/88547555/repository/commits/main | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])"

# Estado del mirror de GitLab hacia GitHub
glab api projects/88547555/remote_mirrors/4172568 \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['update_status'], d['last_error'])"
```

Un `update_status: finished` con `last_error: null` y SHAs idénticos confirma que el espejo bidireccional funciona.

## Apéndice: Windows

1. Instala WSL2 con `wsl --install` y trabaja desde la distro Ubuntu.
2. Para sincronizar espejos desde PowerShell, define `GITLAB_TOKEN` o `GH_TOKEN` y ejecuta el `.ps1` correspondiente en `scripts/`.
3. Comprueba el resultado con `git status` y con `git ls-remote` en ambas plataformas.


## Apéndice: Android

1. Instala Termux desde F-Droid (no desde Google Play) y ejecuta `pkg update && pkg install git openssh`.
2. Clona el repositorio y entra en él: `git clone <url> && cd <repo>`.
3. Para sincronizar espejos desde el móvil, define `GITLAB_TOKEN` o `GH_TOKEN` y ejecuta `scripts/mirror-to-gitlab.termux.sh` o `scripts/mirror-to-github.termux.sh`.
4. Verifica con `git status`, `git ls-remote` y comprobando que los cambios aparecen en la otra plataforma.


## Apéndice: versión Windows (.NET)

1. Instala el SDK de .NET 10 y abre PowerShell en `dotnet/MirrorNet`.
2. Compila con `dotnet publish -c Release -r win-x64 --self-contained false`.
3. Define `GITLAB_TOKEN` o `GH_TOKEN` y ejecuta `MirrorNet.exe --to=gitlab` o `--to=github`.
4. El programa comprueba cada código de salida de `git` y avisa si falla algo.
