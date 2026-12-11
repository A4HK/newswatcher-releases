# NewsWatcher

Lector de noticias para Windows en la bandeja del sistema: un panel lateral con tus fuentes (RSS, YouTube, Reddit, Twitch, Steam…), lector integrado, avisos y copias de seguridad. Todo funciona en local, en tu PC.

Este repositorio **solo contiene los instaladores** (en [Releases](../../releases)). El código fuente no es público.

## Instalar

1. Descarga `NewsWatcher-<versión>-setup.exe` de la última release.
2. Ejecútalo (no necesita permisos de administrador).
3. Requisitos: Windows 10 (1809) o superior y WebView2 Runtime (viene con Windows 11; si falta, la app te lo indica).

### Aviso de Windows (SmartScreen)

El ejecutable **no está firmado** con un certificado de código, así que Windows puede mostrar «Windows protegió su PC» o «Publicador desconocido». Para instalarlo: **Más información → Ejecutar de todas formas**. Comprueba antes que el SHA-256 del fichero coincide con el de `latest.json` de la release:

```powershell
Get-FileHash .\NewsWatcher-<versión>-setup.exe -Algorithm SHA256
```

## Actualizaciones

La app comprueba `latest.json` al arrancar y cada 24 h (se puede desactivar en ⚙ → Acerca de). Ese fichero va **firmado con Ed25519**; la app solo instala una versión nueva si la firma es válida con la clave pública que lleva dentro y el SHA-256 del instalador descargado coincide. Si algo no cuadra, no se instala nada.

## Licencia

Freeware: gratis para uso personal. Se proporciona **«tal cual», sin garantías de ningún tipo**; el autor no se hace responsable de daños o pérdidas derivados de su uso. Prohibido redistribuirlo modificado o hacer ingeniería inversa.

© A4HK
