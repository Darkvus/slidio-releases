# Slidio Desktop — descargas

Instaladores de **Slidio Desktop**, la app de escritorio de [Slidio](https://slidio.darkvus.com) (presentaciones con gráficos interactivos).

> Este repositorio **solo publica los instaladores** (pestaña *Releases*). El código de Slidio es privado.

## Descargar
Ve a **[Releases](../../releases/latest)** y elige el instalador de tu sistema, o descarga directamente desde la web de Slidio, que detecta tu sistema automáticamente: <https://slidio.darkvus.com>.

| Sistema | Fichero |
|---|---|
| Windows 10/11 (x64) | `Slidio-Setup-<versión>-x64.exe` |
| macOS Apple Silicon (M1 o posterior) | `Slidio-<versión>-mac-arm64.dmg` |
| macOS Intel | `Slidio-<versión>-mac-x64.dmg` |
| Linux (cualquier distribución) | `Slidio-<versión>-linux-x86_64.AppImage` |
| Debian / Ubuntu | `Slidio-<versión>-linux-amd64.deb` |

## Instalar con Scoop (Windows)

```powershell
scoop bucket add slidio https://github.com/Darkvus/slidio-releases
scoop install slidio/slidio
scoop update slidio    # para actualizar, con Slidio cerrado
```

## Instalación sin firma de código
Por ahora los instaladores **no están firmados**, así que el sistema mostrará un aviso la primera vez:
- **Windows (SmartScreen):** *Más información* → *Ejecutar de todas formas*.
- **macOS (Gatekeeper):** clic derecho sobre la app → *Abrir*; o en Terminal: `xattr -dr com.apple.quarantine /Applications/Slidio.app`.
- **Linux:** `chmod +x Slidio-*.AppImage` y ejecútalo; o `sudo apt install ./Slidio-*.deb`.

## Comprobar la descarga
Cada `latest*.yml` incluye el `sha512` (base64) de los instaladores de su plataforma. En Linux/macOS: `openssl dgst -sha512 -binary <fichero> | base64`.

## Cuenta
La app usa tu cuenta de Slidio (la misma que en la web). Al abrirla verás el inicio de sesión.
