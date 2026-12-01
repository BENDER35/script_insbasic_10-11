# 🚀 Instalador Desatendíu de Software pa Windows 10 y 11

<div align="center">

| 🇪🇸 [Español](README.md) | 🇬🇧 [English](README_EN.md) | 🇦🇸 [Bable / Asturianu](README_AST.md) |
| :---: | :---: | :---: |

<img src="assets/castana-zuecos-champignon.svg" alt="Castaña, zuecos y champiñón" width="720" />

*Castaña, zuecos y champiñón — símbolos de la tierra y del oficiu asturianu*

</div>

Esti proyeutu ufre un sistema d'instalación silenciosa y desatendida diseñáu pa configurar rápido un equipu nuevu o recién formateáu con Windows 10 o Windows 11.

---

## 🌐 Idiomas / Languages / Llingües

La documentación ta disponible en trés llingües:

| Llingua | README | Guía didáctica |
| :--- | :--- | :--- |
| **Español** | [README.md](README.md) | [GUIA_DIDACTICA.md](GUIA_DIDACTICA.md) |
| **English** | [README_EN.md](README_EN.md) | [GUIA_DIDACTICA_EN.md](GUIA_DIDACTICA_EN.md) |
| **Bable (asturianu)** | [README_AST.md](README_AST.md) | [GUIA_DIDACTICA_AST.md](GUIA_DIDACTICA_AST.md) |

El **bable** (tamién llamáu *asturianu*) ye la llingua tradicional d'Asturies. Les versiones en bable usen la terminoloxía propia de la zona pa los elementos de la imaxe: **castaña**, **zuecos** y **champiñón**.

---

## 📦 Software incluyíu

El script automatiza la descarga y la instalación de les siguientes ferramientes esenciales:

| Software | Métodu | Descripción |
| :--- | :--- | :--- |
| **Google Chrome** | WinGet (`Google.Chrome`) | Navegador web de Google |
| **7-Zip** | WinGet (`7zip.7zip`) | Compresor y descompresor de ficheros d'altu rendimientu |
| **Adobe Acrobat Reader (64-bit)** | WinGet (`Adobe.Acrobat.Reader.64-bit`) | Visor estándar de documentos PDF |
| **VLC Media Player** | WinGet (`VideoLAN.VLC`) | Reproductor multimedia universal |
| **K-Lite Codec Pack Standard** | WinGet (`CodecGuide.K-LiteCodecPack.Standard`) | Paquete completu de filtros y códecs d'audiu/vídeu |
| **Topgrade** | WinGet (`topgrade-rs.topgrade`) | Xestor d'actualización unificada de sistemes y paquetes |
| **Zoom** | WinGet (`Zoom.Zoom`) | Plataforma de videoconferencies y xuntes en llinia |
| **Microsoft Teams** | WinGet (`Microsoft.Teams`) | Veceru de collaboración, chat y xuntes (nueva app de Teams) |
| **AnyDesk** | WinGet (`AnyDeskSoftwareGmbH.AnyDesk`) | Escritoriu remoto pa sofitu y accesu a distancia |
| **RustDesk** | WinGet (`RustDesk.RustDesk`) | Escritoriu remoto de códigu abiertu, con opción de servidor propiu |
| **scrcpy** | WinGet (`Genymobile.scrcpy`) | Control y espeyu de dispositivos Android por USB o Wi-Fi |
| **Chocolatey** | Script oficial (`community.chocolatey.org`) | Xestor de paquetes pa Windows a nivel de máquina |
| **Scoop** | Script oficial (`get.scoop.sh`) | Xestor de paquetes portable empobináu al usuariu |
| **aTube Catcher** | Descarga directa + InnoSetup | Descargador y convertidor multimedia |
| **Microsoft Office LTSC 2024** | Microsoft ODT + XML (64-bit, ES) | Word, Excel, PowerPoint, Outlook (LTSC ProPlus Volume) |

---

## 📋 Requisitos previos

- **Sistema operativu:** Windows 10 (versión 1809 o superior) o Windows 11 (64 bits).
- **Permisos:** Privilexos d'**Alministrador**.
- **Conexón a Internet:** Activa y estable mientres tol procesu.
- **Espaciu en discu:** Mínimu 5-10 GB llibres pa la descarga y la instalación d'Office y el restu de programes.

---

## 🔐 Política d'execución de PowerShell

Tanto `ejecutar_instalador.bat` como `instalar_programas.ps1` comprueben la política d'execución enantes de siguir:

| Situación | Comportamientu |
| :--- | :--- |
| Política impuesta por **GPO** (`MachinePolicy` o `UserPolicy`) | Nun se modifica; avísase y síguese con `-ExecutionPolicy Bypass`. |
| Política distinta de `Unrestricted` (sen GPO) | Establécese **`Unrestricted`** nos ámbitos `LocalMachine` y `CurrentUser`. |
| Política yá `Unrestricted` | Amosase confirmación y nun se camuda nada. |

D'esta miente, tres la primer execución van poder llanzase directamente cualesquier scripts `.ps1` del equipu.

Si en dalgún momentu quies revertir el cambiu a un valor más seguru:

```powershell
Set-ExecutionPolicy -Scope LocalMachine -ExecutionPolicy RemoteSigned -Force
Set-ExecutionPolicy -Scope CurrentUser  -ExecutionPolicy Undefined -Force
```

> ⚠️ **Avisu de seguridá:** `Unrestricted` dexa executar cualquier script, inclusive ensin firma dixital. N'equipos corporativos o compartíos ye preferible `RemoteSigned`, que namás esixe firma a los scripts descargaos d'Internet.

---

## 🚀 Instrucciones d'usu

### Métodu 1: Doble clic (recomendáu)
1. Descarga o descomprime la carpeta en cualquier allugamientu (por exemplu, `Descargas` o `Escritorio`).
2. Fai clic derechu sobre **`ejecutar_instalador.bat`** y seleiciona **"Executar como alministrador"** (o simplemente fai doble clic; el script pidirá l'elevación automáticamente per mediu de UAC).
3. Acepta'l cuadru de diálogu de Control de Cuentes d'Usuariu (UAC).
4. El procesu va entamar na consola de PowerShell y va executase de forma desatendida.
5. Al acabar, pri **ENTER** pa cerrar la ventana.

### Métodu 2: Dende PowerShell
1. Abre **PowerShell como Alministrador** (Win + X > Terminal / PowerShell como Alministrador).
2. Navega hasta la carpeta del proyeutu:
   ```powershell
   cd "C:\Ruta\A\sc_basic_11"
   ```
3. Executa'l script omitiendo la política d'execución:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\instalar_programas.ps1
   ```

---

## 🛠️ Estructura del repositoriu

- **[`ejecutar_instalador.bat`](ejecutar_instalador.bat)**: Llanzador por llotes que comprueba permisos d'alministrador, eleva privilexos y llanza PowerShell con `ExecutionPolicy Bypass`.
- **[`instalar_programas.ps1`](instalar_programas.ps1)**: Script principal en PowerShell encargáu de xestionar paquetes WinGet, descargues web, configuración XML y la instalación d'Office.
- **[`GUIA_DIDACTICA.md`](GUIA_DIDACTICA.md)**: Manual téunicu y didácticu qu'esplica detalladamente'l funcionamientu internu del script, sintaxis de PowerShell, xestión d'instaladores silenciosos y resolución d'errores.
- **[`.github/workflows/mirror-to-gitlab.yml`](.github/workflows/mirror-to-gitlab.yml)**: Workflow de GitHub Actions que replica automáticamente'l repositoriu en GitLab.

---

## 🔍 Resolución del error detectáu (`err.txt`)

### ¿Qué error se produció?
```text
En C:\Users\...\instalar_programas.ps1: 182 Carácter: 54
+ $null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
+                                                      ~~
Falta la cadena en el terminador: ".
    + CategoryInfo          : ParserError: (:) [], ParseException
    + FullyQualifiedErrorId : TerminatorExpectedAtEndOfString
```

### ¿Por qué asocedió?
1. **Conflicto de saltos de llinia (LF vs CRLF) nos *Here-Strings* (`@" ... "@`):**
   En Windows PowerShell 5.1 (el motor por defectu de Windows), los delimitadores de bloque multillinea (*here-strings*) son estremadamente estrictos. Si'l ficheru se guarda con terminaciones de llinia Unix (`LF` en llugar de `CRLF`), o si'l delimitador de cierre `"@` tien cualquier espaciu o sangría por delante, PowerShell nun detecta'l cierre del bloque.
2. **Efectu dominó escontra'l final del ficheru:**
   Al nun detectar el cierre del XML d'Office na llinia 144, PowerShell interpretó tol código restante como parte del testu de la cadena. Al algamar el final absolutu del ficheru (la llinia 182), llanzó l'error de sintaxis `TerminatorExpectedAtEndOfString`.
3. **Falsa pista na llinia 182:**
   La llinia 182 contenía `$Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")`. L'error paecía señalar a esa llinia por ser el puntu onde terminaba'l ficheru, pero'l fallu real taba decenes de llinies más arriba nel *here-string*.

### Correcciones aplicaes:
- Sustituyóse'l bloque *here-string* por un array estructuráu de cadenes (`@('...') | Set-Content`), eliminando pa siempres la vulnerabilidá a problemes de sangría o saltos de llinia LF/CRLF.
- Actualizáronse los enllaces oficiales de descarga de **Office Deployment Tool (ODT)** (l'enllace anterior devolvía error HTTP 404) y de **aTube Catcher** (el subdominiu orixinal yá nun resolvía).
- Implementóse una detección avanzada pa **WinGet** que funciona inclusive cuando s'executa baxo cuentes d'Alministrador elevaes onde `%LOCALAPPDATA%\Microsoft\WindowsApps` nun ta rexistráu nel PATH.
- Estandarizáronse tolos scripts con finales de llinia `CRLF` (Windows estándar).
- Sustituyóse la pausa final `$Host.UI.RawUI.ReadKey(...)` por `Read-Host`, que nun depende de la API de consola y funciona igual en consoles interactives, sesiones elevaes y entornos redirixíos.
- Guardóse'l ficheru `.ps1` en **UTF-8 con BOM**, de mou que Windows PowerShell 5.1 interpreta correutamente los acentos y símbolos del castellán.
- Amestóse una comprobación de la **política d'execución**: si nun ta impuesta por GPO, establécese `Unrestricted` en `LocalMachine` y `CurrentUser`; si yá lo ta, confírmase ensin camudancies.

---

## 🆕 Última actualización: Zoom, Teams, AnyDesk, RustDesk y scrcpy

Amiestáronse cinco aplicaciones al despliegue per mediu de WinGet:

| Aplicación | ID de WinGet | Notes |
| :--- | :--- | :--- |
| **Zoom** | `Zoom.Zoom` | Instala'l veceru d'escritoriu de Zoom. |
| **Microsoft Teams** | `Microsoft.Teams` | Instala la **nueva aplicación de Teams** (veceru MSIX, trabayu o centru educativu). |
| **AnyDesk** | `AnyDeskSoftwareGmbH.AnyDesk` | Veceru d'escritoriu remoto. Pue riquir configurar una contraseña d'accesu desatendíu na so interfaz. |
| **RustDesk** | `RustDesk.RustDesk` | Escritoriu remoto de códigu abiertu. Funciona ensin configuración colos servidores públicos; almite servidor propiu. |
| **scrcpy** | `Genymobile.scrcpy` | Utilidá portable pa ver y controlar un Android dende'l PC. |

> **Nota sobre Teams:** la instalación rique que'l componente **"Instalador d'aplicaciones" (App Installer)** tea actualizáu, yá que la nueva app de Teams se distribúi como paquete MSIX. Si l'equipu usa la versión de consumidor (*Teams gratis*), pue camudase l'ID pol que correspuenda a esa variante.
>
> **Nota sobre AnyDesk y RustDesk:** dambos instalen un serviciu d'accesu remoto. Pa poder coneutate **ensin que naide acepte** la sesión nel equipu remoto, hai qu'establecer una contraseña d'accesu desatendíu na interfaz de cada programa. RustDesk dexa amás configurar un **servidor propiu (self-hosted)** si nun se desea usar la infraestructura pública.
>
> **Nota sobre scrcpy:** s'instala como aplicación **portable** (ZIP) ya añade l'alias `scrcpy` al PATH. Pa usalo necesites un dispositivu Android con **Depuración USB** activada y l'**ADB** incluyíu nel paquete de scrcpy. Conexón típica:
> ```powershell
> scrcpy              # dispositivo conectado por USB
> adb devices         # comprobar que el dispositivo aparece autorizado
> ```
> Pa conexón inalámbrica, primero empareya'l dispositivu con `adb pair` y depués coneuta con `adb connect <IP>:<puerto>`.
>
> Pa comprobar los identificadores disponibles nel to equipu puedes executar:
> ```powershell
> winget search Zoom
> winget search Teams
> winget search AnyDesk
> winget search RustDesk
> winget search scrcpy
> ```

---

## 🍫 Xestores de paquetes: Chocolatey y Scoop

Amás de WinGet, el script instala dos xestores de paquetes complementarios. Dambos se omítense si yá tán presentes nel equipu.

| Xestor | Instalación | Ámbitu | Comandu d'usu |
| :--- | :--- | :--- | :--- |
| **Chocolatey** | Script oficial de `community.chocolatey.org` | Máquina (`C:\ProgramData\chocolatey`) | `choco install <paquete>` |
| **Scoop** | Script oficial de `get.scoop.sh` | Usuariu (`%USERPROFILE%\scoop`) | `scoop install <paquete>` |

### Chocolatey

- Rique privilexos d'Alministrador (el script yá los tien).
- S'instala per mediu del script oficial de la comunidá:

```powershell
$chocoInstallScript = (New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1')
Invoke-Expression $chocoInstallScript
```

- Detección: `Get-Command choco` o esistencia de `C:\ProgramData\chocolatey\bin\choco.exe`.

### Scoop

- Instala ferramientes portables nel perfil del usuariu.
- Como'l script s'executa eleváu, ye necesariu `-RunAsAdmin`:

```powershell
Invoke-Expression "& {$(Invoke-RestMethod -Uri 'https://get.scoop.sh')} -RunAsAdmin"
```

- Detección: `Get-Command scoop` o esistencia de `%USERPROFILE%\scoop\shims\scoop.cmd`.
- Al acabar, los sos *shims* amiéstense al PATH de la sesión actual.

> **Resultáu:** tres la primer execución, l'equipu va disponer de **trés xestores** complementarios: WinGet (paquetes del sistema), Chocolatey (instaladores tradicionales) y Scoop (ferramientes portables).

---

## ♻️ Omisión de programes yá instalaos (idempotencia)

El script ye **idempotente**: pue executase varies vegaes sobre'l mesmu equipu ensin reinstalar lo que yá ta presente. Enantes d'instalar cada aplicación comprueba'l so estáu y, si yá esiste, amuesa un avisu y pasa a la siguiente:

```text
    [=] Google Chrome ya está instalado. Se omite.
```

### Cómo se detecta cada tipu de software

| Software | Métodu de detección |
| :--- | :--- |
| Paquetes de **WinGet** (Chrome, 7-Zip, Adobe, VLC, K-Lite, Topgrade, Zoom, AnyDesk, RustDesk, scrcpy) | `winget list --id <ID> -e` y comprobación del códigu de salida |
| **Microsoft Teams** | `Get-AppxPackage -Name MSTeams` (paquete MSIX) y, como respaldu, WinGet |
| **aTube Catcher** | Gueta nel rexistru de Windows (`Uninstall`) por nome |
| **Microsoft Office LTSC 2024** | Clave `HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration` (`ProductReleaseIds`) |
| **Chocolatey** | `Get-Command choco` o `C:\ProgramData\chocolatey\bin\choco.exe` |
| **Scoop** | `Get-Command scoop` o `%USERPROFILE%\scoop\shims\scoop.cmd` |

### Funciones implicaes

- `Test-WingetAppInstalled`: consulta WinGet y, opcionalmente, un paquete Appx.
- `Test-SoftwareInstalled`: recorre les trés rames del rexistru de desinstalación (HKLM 64 bits, HKLM 32 bits y HKCU).
- `Test-Office2024Installed`: verifica si Office 2024 ProPlus Volume ta desplegáu con Click-to-Run.

> **Ventaya:** amás d'ahorrar tiempu, evítase descargar de nuevo Office o los instaladores esternos, y réduzse'l riesgu d'errores por reinstalar sobre una versión n'usu.

---

## 🔁 Espeyu automáticu bidireccional GitHub ↔ GitLab

Los dos repositorios sincronícense automáticamente **en dambos sentíos**:

- **GitHub:** https://github.com/BENDER35/script_insbasic_10-11
- **GitLab:** https://gitlab.com/BENDER_5000/script_insbasic_10-11

| Direición | Mecanismu | Disparador |
| :--- | :--- | :--- |
| **GitHub → GitLab** | GitHub Actions (`.github/workflows/mirror-to-gitlab.yml`) | `push`, `delete`, programación cada 6 h y execución manual |
| **GitLab → GitHub** | Push mirror nativo de GitLab (ID `4172568`) | Cada cambiu de refs en GitLab + reintentu automáticu |

### Cómo funciona

1. **GitHub → GitLab:** el workflow configura la clave SSH de despliegue (`GITLAB_MIRROR_KEY`), clona GitHub y fai `git push --atomic --prune` de `refs/heads/*` y `refs/tags/*` a GitLab, con 5 reintentos y verificación final del SHA.
2. **GitLab → GitHub:** el *push mirror* de GitLab usa una clave SSH dedicada (rexistrada como deploy key en GitHub con permisu d'escritura) y les huelles de `github.com` verificaes.
3. Nun hai bucles: un push que nun camudia refs nun xenera nuevos eventos de sincronización.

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

Si dambos SHA coinciden y `last_error` ye `null`, la sincronización ye correuta.

### Mantenimientu

- Clave GitHub → GitLab: **GitLab → Settings → Repository → Deploy keys** (`GitHub Actions Mirror`, con escritura) y secretu **GitHub → Settings → Secrets and variables → Actions → `GITLAB_MIRROR_KEY`**.
- Clave GitLab → GitHub: **GitHub → Settings → Deploy keys** (`GitLab Push Mirror`, con escritura) y **GitLab → Settings → Repository → Mirroring repositories**.
- Forzar una sincronización: **Actions → Mirror to GitLab → Run workflow** o'l botón de sincronización del espeyu en GitLab.
- Si cambia'l namespace de GitLab, actualiza `GITLAB_URL` nel workflow y la URL del espeyu en GitLab.

## Usu en Windows

- **WSL2 (recomendáu):** executar `wsl --install`, abrir Ubuntu y executar los scripts `.sh` como en Linux.
- **PowerShell nativu:** los scripts d’espeyu tienen versión `.ps1` en `scripts/`:

```powershell
$env:GITLAB_TOKEN = "el-to-token-de-gitlab"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "el-to-token-de-github"
.\scripts\mirror-to-github.ps1
```

- Si’l script principal ye solo Bash, executalu dende WSL o Git Bash.


## Usu n'Android

- **Termux (recomendáu):** instala Termux dende F-Droid y executa `pkg update && pkg install git openssh`; dempués clona’l repositoriu con `git clone <url>`.
- **Scripts d’espeyu pa Termux:** tan en `scripts/` col sufixu `.termux.sh`:

```bash
export GITLAB_TOKEN="el-to-token-de-gitlab"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="el-to-token-de-github"
./scripts/mirror-to-github.termux.sh
```

- Los scripts `.sh` orixinales tamién funcionen en Termux. Si una ferramienta rique escritoriu, usa `proot-distro install ubuntu`.


## Versión de Windows (.NET)

L’espeyu tamién ta implementáu en C#/.NET 10 en `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "el-to-token-de-gitlab"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "el-to-token-de-github"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Los repositorios de destino vienen configuraos en `mirror.json`; tamién puedes indicar `--repo=owner/name.git`.
