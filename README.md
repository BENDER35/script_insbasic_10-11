# Mirror Status
- GitHub: https://github.com/BENDER35/sc_basic_11
- GitLab: https://gitlab.com/BENDER_5000/sc_basic_11

This project is mirrored between GitHub and GitLab for backup and accessibility.


<div align="center">

| 🇪🇸 [Español](README.md) | 🇬🇧 [English](README_EN.md) | 🇦🇸 [Bable / Asturianu](README_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Castaña, zuecos y champiñón" width="720" />

*Castaña, zuecos y champiñón — símbolos de la tierra y del oficio asturiano*

</div>

Este proyecto proporciona un sistema de instalación silenciosa y desatendida diseñado para configurar rápidamente un equipo nuevo o recién formateado con Windows 10 o Windows 11.

---

## 🌐 Idiomas / Languages / Llingües

La documentación está disponible en tres idiomas:

| Idioma | README | Guía didáctica |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

El **bable** (también llamado *asturianu*) es la lengua tradicional de Asturias. Las versiones en bable usan la terminología propia de la zona para los elementos de la imagen: **castaña**, **zuecos** y **champiñón**.

---

## 📦 Software Incluido

El script automatiza la descarga e instalación de las siguientes herramientas esenciales:

| Software | Método | Descripción |
| :--- | :--- | :--- |
| **Google Chrome** | WinGet (`Google.Chrome`) | Navegador web de Google |
| **7-Zip** | WinGet (`7zip.7zip`) | Compresor y descompresor de archivos de alto rendimiento |
| **Adobe Acrobat Reader (64-bit)** | WinGet (`Adobe.Acrobat.Reader.64-bit`) | Visor estándar de documentos PDF |
| **VLC Media Player** | WinGet (`VideoLAN.VLC`) | Reproductor multimedia universal |
| **K-Lite Codec Pack Standard** | WinGet (`CodecGuide.K-LiteCodecPack.Standard`) | Paquete completo de filtros y códecs de audio/vídeo |
| **Topgrade** | WinGet (`topgrade-rs.topgrade`) | Gestor de actualización unificada de sistemas y paquetes |
| **Zoom** | WinGet (`Zoom.Zoom`) | Plataforma de videoconferencias y reuniones online |
| **Microsoft Teams** | WinGet (`Microsoft.Teams`) | Cliente de colaboración, chat y reuniones (nueva app de Teams) |
| **AnyDesk** | WinGet (`AnyDeskSoftwareGmbH.AnyDesk`) | Escritorio remoto para soporte y acceso a distancia |
| **RustDesk** | WinGet (`RustDesk.RustDesk`) | Escritorio remoto de código abierto, con opción de servidor propio |
| **scrcpy** | WinGet (`Genymobile.scrcpy`) | Control y espejo de dispositivos Android por USB o Wi-Fi |
| **Chocolatey** | Script oficial (`community.chocolatey.org`) | Gestor de paquetes para Windows a nivel de máquina |
| **Scoop** | Script oficial (`get.scoop.sh`) | Gestor de paquetes portable orientado al usuario |
| **aTube Catcher** | Descarga directa + InnoSetup | Descargador y convertidor multimedia |
| **Microsoft Office LTSC 2024** | Microsoft ODT + XML (64-bit, ES) | Word, Excel, PowerPoint, Outlook (LTSC ProPlus Volumen) |

---

## 📋 Requisitos Previos

- **Sistema Operativo:** Windows 10 (versión 1809 o superior) o Windows 11 (64 bits).
- **Permisos:** Privilegios de **Administrador**.
- **Conexión a Internet:** Activa y estable durante todo el proceso.
- **Espacio en disco:** Mínimo 5-10 GB libres para la descarga e instalación de Office y el resto de programas.

---

## 🔐 Política de Ejecución de PowerShell

Tanto `ejecutar_instalador.bat` como `instalar_programas.ps1` comprueban la política de ejecución antes de continuar:

| Situación | Comportamiento |
| :--- | :--- |
| Política impuesta por **GPO** (`MachinePolicy` o `UserPolicy`) | No se modifica; se avisa y se continúa con `-ExecutionPolicy Bypass`. |
| Política distinta de `Unrestricted` (sin GPO) | Se establece **`Unrestricted`** en los ámbitos `LocalMachine` y `CurrentUser`. |
| Política ya `Unrestricted` | Se muestra confirmación y no se cambia nada. |

De este modo, tras la primera ejecución se podrán lanzar directamente cualesquiera scripts `.ps1` del equipo.

Si en algún momento quieres revertir el cambio a un valor más seguro:

```powershell
Set-ExecutionPolicy -Scope LocalMachine -ExecutionPolicy RemoteSigned -Force
Set-ExecutionPolicy -Scope CurrentUser  -ExecutionPolicy Undefined -Force
```

> ⚠️ **Aviso de seguridad:** `Unrestricted` permite ejecutar cualquier script, incluso sin firma digital. En equipos corporativos o compartidos es preferible `RemoteSigned`, que solo exige firma a los scripts descargados de Internet.

---

## 🚀 Instrucciones de Uso

### Método 1: Doble clic (Recomendado)
1. Descarga o descomprime la carpeta en cualquier ubicación (por ejemplo, `Descargas` o `Escritorio`).
2. Haz clic derecho sobre **`ejecutar_instalador.bat`** y selecciona **"Ejecutar como administrador"** (o simplemente haz doble clic; el script solicitará elevación automáticamente mediante UAC).
3. Acepta el cuadro de diálogo de Control de Cuentas de Usuario (UAC).
4. El proceso comenzará en la consola de PowerShell y se ejecutará de forma desatendida.
5. Al finalizar, presiona **ENTER** para cerrar la ventana.

### Método 2: Desde PowerShell
1. Abre **PowerShell como Administrador** (Win + X > Terminal / PowerShell como Administrador).
2. Navega hasta la carpeta del proyecto:
   ```powershell
   cd "C:\Ruta\A\sc_basic_11"
   ```
3. Ejecuta el script omitiendo la política de ejecución:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\instalar_programas.ps1
   ```

---

## 🛠️ Estructura del Repositorio

- **[`ejecutar_instalador.bat`](ejecutar_instalador.bat)**: Lanzador por lotes que comprueba permisos de administrador, eleva privilegios y lanza PowerShell con `ExecutionPolicy Bypass`.
- **[`instalar_programas.ps1`](instalar_programas.ps1)**: Script principal en PowerShell encargado de gestionar paquetes WinGet, descargas web, configuración XML e instalación de Office.
- **[`GUIA_DIDACTICA.md`](GUIA_DIDACTICA.md)**: Manual técnico y didáctico que explica detalladamente el funcionamiento interno del script, sintaxis de PowerShell, gestión de instaladores silenciosos y resolución de errores.
- **[`.github/workflows/mirror-to-gitlab.yml`](.github/workflows/mirror-to-gitlab.yml)**: Workflow de GitHub Actions que replica automáticamente el repositorio en GitLab.

---

## 🔍 Resolución del Error Detectado (`err.txt`)

### ¿Qué error se produjo?
```text
En C:\Users\...\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### ¿Por qué ocurrió?
1. **Conflicto de saltos de línea (LF vs CRLF) en *Here-Strings* (`@" ... "@`):**
   En Windows PowerShell 5.1 (el motor por defecto de Windows), los delimitadores de bloque multilínea (*here-strings*) son extremadamente estrictos. Si el archivo se guarda con terminaciones de línea Unix (`LF` en lugar de `CRLF`), o si el delimitador de cierre `"@` tiene cualquier espacio o sangría por delante, PowerShell no detecta el cierre del bloque.
2. **Efecto dominó hacia el final del archivo:**
   Al no detectar el cierre del XML de Office en la línea 144, PowerShell interpretó todo el código restante como parte del texto de la cadena. Al alcanzar el final absoluto del archivo (la línea 182), lanzó el error de sintaxis `TerminatorExpectedAtEndOfString`.
3. **Falsa pista en la línea 182:**
   La línea 182 contenía `$Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")`. El error parecía señalar a esa línea por ser el punto donde terminaba el archivo, pero el fallo real estaba decenas de líneas más arriba en el *here-string*.

### Correcciones aplicadas:
- Se reemplazó el bloque *here-string* por un array estructurado de cadenas (`@('...') | Set-Content`), eliminando para siempre la vulnerabilidad a problemas de sangría o saltos de línea LF/CRLF.
- Se actualizaron los enlaces oficiales de descarga de **Office Deployment Tool (ODT)** (el enlace anterior devolvía error HTTP 404) y de **aTube Catcher** (el subdominio original ya no resolvía).
- Se implementó una detección avanzada para **WinGet** que funciona incluso cuando se ejecuta bajo cuentas de Administrador elevadas donde `%LOCALAPPDATA%\Microsoft\WindowsApps` no está registrado en el PATH.
- Se estandarizaron todos los scripts con finales de línea `CRLF` (Windows estándar).
- Se sustituyó la pausa final `$Host.UI.RawUI.ReadKey(...)` por `Read-Host`, que no depende de la API de consola y funciona igual en consolas interactivas, sesiones elevadas y entornos redirigidos.
- Se guardó el archivo `.ps1` en **UTF-8 con BOM**, de modo que Windows PowerShell 5.1 interpreta correctamente los acentos y símbolos del español.
- Se añadió una comprobación de la **política de ejecución**: si no está impuesta por GPO, se establece `Unrestricted` en `LocalMachine` y `CurrentUser`; si ya lo está, se confirma sin cambios.

---

## 🆕 Última Actualización: Zoom, Teams, AnyDesk, RustDesk y scrcpy

Se han añadido cinco aplicaciones al despliegue mediante WinGet:

| Aplicación | ID de WinGet | Notas |
| :--- | :--- | :--- |
| **Zoom** | `Zoom.Zoom` | Instala el cliente de escritorio de Zoom. |
| **Microsoft Teams** | `Microsoft.Teams` | Instala la **nueva aplicación de Teams** (cliente MSIX, trabajo o centro educativo). |
| **AnyDesk** | `AnyDeskSoftwareGmbH.AnyDesk` | Cliente de escritorio remoto. Puede requerir configurar una contraseña de acceso desatendido en su interfaz. |
| **RustDesk** | `RustDesk.RustDesk` | Escritorio remoto de código abierto. Funciona sin configuración con los servidores públicos; admite servidor propio. |
| **scrcpy** | `Genymobile.scrcpy` | Utilidad portable para ver y controlar un Android desde el PC. |

> **Nota sobre Teams:** la instalación requiere que el componente **"Instalador de aplicaciones" (App Installer)** esté actualizado, ya que la nueva app de Teams se distribuye como paquete MSIX. Si el equipo usa la versión de consumidor (*Teams gratis*), puede cambiarse el ID por el que corresponda a esa variante.
>
> **Nota sobre AnyDesk y RustDesk:** ambos instalan un servicio de acceso remoto. Para poder conectarte **sin que nadie acepte** la sesión en el equipo remoto, hay que establecer una contraseña de acceso desatendido en la interfaz de cada programa. RustDesk permite además configurar un **servidor propio (self-hosted)** si no se desea usar la infraestructura pública.
>
> **Nota sobre scrcpy:** se instala como aplicación **portable** (ZIP) y añade el alias `scrcpy` al PATH. Para usarlo necesitas un dispositivo Android con **Depuración USB** activada y el **ADB** incluido en el paquete de scrcpy. Conexión típica:
> ```powershell
> scrcpy              # dispositivo conectado por USB
> adb devices         # comprobar que el dispositivo aparece autorizado
> ```
> Para conexión inalámbrica, primero empareja el dispositivo con `adb pair` y luego conéctalo con `adb connect <IP>:<puerto>`.
>
> Para comprobar los identificadores disponibles en tu equipo puedes ejecutar:
> ```powershell
> winget search Zoom
> winget search Teams
> winget search AnyDesk
> winget search RustDesk
> winget search scrcpy
> ```

---

## 🍫 Gestores de Paquetes: Chocolatey y Scoop

Además de WinGet, el script instala dos gestores de paquetes complementarios. Ambos se omiten si ya están presentes en el equipo.

| Gestor | Instalación | Ámbito | Comando de uso |
| :--- | :--- | :--- | :--- |
| **Chocolatey** | Script oficial de `community.chocolatey.org` | Máquina (`C:\ProgramData\chocolatey`) | `choco install <paquete>` |
| **Scoop** | Script oficial de `get.scoop.sh` | Usuario (`%USERPROFILE%\scoop`) | `scoop install <paquete>` |

### Chocolatey

- Requiere privilegios de Administrador (el script ya los tiene).
- Se instala mediante el script oficial de la comunidad:

```powershell
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

- Detección: `Get-Command choco` o existencia de `C:\ProgramData\chocolatey\bin\choco.exe`.

### Scoop

- Instala herramientas portables en el perfil del usuario.
- Como el script se ejecuta elevado, es necesario `-RunAsAdmin`:

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

- Detección: `Get-Command scoop` o existencia de `%USERPROFILE%\scoop\shims\scoop.cmd`.
- Al terminar, sus *shims* se añaden al PATH de la sesión actual.

> **Resultado:** tras la primera ejecución, el equipo dispondrá de **tres gestores** complementarios: WinGet (paquetes del sistema), Chocolatey (instaladores tradicionales) y Scoop (herramientas portables).

---

## ♻️ Omisión de programas ya instalados (Idempotencia)

El script es **idempotente**: puede ejecutarse varias veces sobre el mismo equipo sin reinstalar lo que ya está presente. Antes de instalar cada aplicación comprueba su estado y, si ya existe, muestra un aviso y pasa a la siguiente:

```text
    [=] Google Chrome ya está instalado. Se omite.
```

### Cómo se detecta cada tipo de software

| Software | Método de detección |
| :--- | :--- |
| Paquetes de **WinGet** (Chrome, 7-Zip, Adobe, VLC, K-Lite, Topgrade, Zoom, AnyDesk, RustDesk, scrcpy) | `winget list --id <ID> -e` y comprobación del código de salida |
| **Microsoft Teams** | `Get-AppxPackage -Name MSTeams` (paquete MSIX) y, como respaldo, WinGet |
| **aTube Catcher** | Búsqueda en el registro de Windows (`Uninstall`) por nombre |
| **Microsoft Office LTSC 2024** | Clave `HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration` (`ProductReleaseIds`) |
| **Chocolatey** | `Get-Command choco` o `C:\ProgramData\chocolatey\bin\choco.exe` |
| **Scoop** | `Get-Command scoop` o `%USERPROFILE%\scoop\shims\scoop.cmd` |

### Funciones implicadas

- `Test-WingetAppInstalled`: consulta WinGet y, opcionalmente, un paquete Appx.
- `Test-SoftwareInstalled`: recorre las tres ramas del registro de desinstalación (HKLM 64 bits, HKLM 32 bits y HKCU).
- `Test-Office2024Installed`: verifica si Office 2024 ProPlus Volume está desplegado con Click-to-Run.

> **Ventaja:** además de ahorrar tiempo, se evita descargar de nuevo Office o los instaladores externos, y se reduce el riesgo de errores por reinstalar sobre una versión en uso.

---

## 🔁 Mirror Automático Bidireccional GitHub ↔ GitLab

Los dos repositorios se sincronizan automáticamente **en ambos sentidos**:

- **GitHub:** https://github.com/BENDER35/script_insbasic_10-11
- **GitLab:** https://gitlab.com/BENDER_5000/script_insbasic_10-11

| Dirección | Mecanismo | Disparador |
| :--- | :--- | :--- |
| **GitHub → GitLab** | GitHub Actions (`.github/workflows/mirror-to-gitlab.yml`) | `push`, `delete`, programación cada 6 h y ejecución manual |
| **GitLab → GitHub** | Push mirror nativo de GitLab (ID `4172568`) | Cada cambio de refs en GitLab + reintento automático |

### Cómo funciona

1. **GitHub → GitLab:** el workflow configura la clave SSH de despliegue (`GITLAB_MIRROR_KEY`), clona GitHub y hace `git push --atomic --prune` de `refs/heads/*` y `refs/tags/*` a GitLab, con 5 reintentos y verificación final del SHA.
2. **GitLab → GitHub:** el *push mirror* de GitLab usa una clave SSH dedicada (registrada como deploy key en GitHub con permiso de escritura) y las huellas de `github.com` verificadas.
3. No hay bucles: un push que no cambia refs no genera Nuevos eventos de sincronización.

### Verificación manual

```bash
# SHA en GitHub
gh api repos/BENDER35/script_insbasic_10-11/commits/main --jq .sha

# SHA en GitLab
glab api projects/88547555/repository/commits/main | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])"

# Estado del mirror GitLab -> GitHub
glab api projects/88547555/remote_mirrors/4172568 \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['update_status'], d['last_error'])"

# Estado de los workflows
gh run list --workflow=mirror-to-gitlab.yml --limit 5
```

Si ambos SHA coinciden y `last_error` es `null`, la sincronización está correcta.

### Mantenimiento

- Clave GitHub → GitLab: **GitLab → Settings → Repository → Deploy keys** (`GitHub Actions Mirror`, con escritura) y secreto **GitHub → Settings → Secrets and variables → Actions → `GITLAB_MIRROR_KEY`**.
- Clave GitLab → GitHub: **GitHub → Settings → Deploy keys** (`GitLab Push Mirror`, con escritura) y **GitLab → Settings → Repository → Mirroring repositories**.
- Forzar una sincronización: **Actions → Mirror to GitLab → Run workflow** o el botón de sincronización del mirror en GitLab.
- Si cambia el namespace de GitLab, actualiza `GITLAB_URL` en el workflow y la URL del mirror en GitLab.

## Uso en Windows

- **WSL2 (recomendado):** `wsl --install`, después abre Ubuntu y ejecuta los scripts `.sh` como en Linux.
- **PowerShell nativo:** los scripts de espejo tienen versión `.ps1` en `scripts/`:

```powershell
$env:GITLAB_TOKEN = "tu-token-de-gitlab"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "tu-token-de-github"
.\scripts\mirror-to-github.ps1
```

- Si el script principal solo existe en Bash, ejecútalo desde WSL o Git Bash.


## Uso en Android

- **Termux (recomendado):** instala Termux desde F-Droid y ejecuta `pkg update && pkg install git openssh`; después clona el repositorio con `git clone <url>`.
- **Scripts de espejo para Termux:** están en `scripts/` con el sufijo `.termux.sh`:

```bash
export GITLAB_TOKEN="tu-token-de-gitlab"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="tu-token-de-github"
./scripts/mirror-to-github.termux.sh
```

- Los scripts `.sh` originales también funcionan en Termux. Si alguna herramienta requiere escritorio, usa `proot-distro install ubuntu`.


## Versión Windows (.NET)

El espejo también está implementado en C#/.NET 10 en `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "tu-token-de-gitlab"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "tu-token-de-github"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Los repositorios de destino ya vienen configurados en `mirror.json`; también puedes indicarlos con `--repo=owner/name.git`.
