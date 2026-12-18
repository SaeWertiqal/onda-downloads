<p align="center">
  <img src="assets/onda-logo.png" alt="Onda · ENJOY THE WAVE" width="334">
</p>

<h3 align="center">Tu música local, sin cuentas ni internet<br>Your local music, no accounts, no internet</h3>

<p align="center">
  <a href="../../releases/download/v0.3.3/Onda-0.3.3-portable-x64.zip"><img src="assets/descargar-windows.svg" alt="Descargar Onda 0.3.3 para Windows x64 · Download for Windows" width="420"></a>
</p>

<p align="center">
  <b>Versión 0.3.3 Beta</b> · Windows x64 · Gratis / Free · Por / By Sae<br>
  <a href="../../releases/tag/v0.3.3">Notas de la versión / Release notes</a> · <a href="#español">Español</a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="assets/captura-inicio.png" alt="Pantalla de inicio de Onda / Onda start screen" width="820">
</p>

---

## Español

Onda es un reproductor de música para Windows. Eliges una carpeta o tus canciones sueltas y Onda las reproduce en tu ordenador. No necesita cuenta ni suscripción. Tampoco envía tu música a ningún sitio.

Este repositorio solo sirve para descargar Onda. El código fuente de Onda es privado y no está aquí.

### Qué puedes hacer

- **Escuchar tu música.** Funciona con una carpeta entera, con sus subcarpetas, o con canciones sueltas.
- **Controlar la reproducción.** Tienes cola, pausa, avance, canción anterior y siguiente, repetición y volumen.
- **Crear listas.** Junta canciones de distintas carpetas sin copiar los archivos. Si quieres, Onda las recuerda en tu equipo.
- **Buscar.** No importan las tildes ni las mayúsculas.
- **Convertir a MP3** vídeos y audios tuyos (MP4, M4V, WebM, M4A, WAV y FLAC), sin internet.
- **Elegir el aspecto.** Hay 14 paletas, modo claro y oscuro, y la interfaz está en español e inglés. Se puede usar con el teclado.

<p align="center">
  <img src="assets/captura-reproduccion.png" alt="Onda reproduciendo una canción con la biblioteca abierta" width="820">
</p>

### Requisitos

- Windows de 64 bits. Se ha probado en Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 ya lo trae. Si te falta, Onda te avisa. Instálalo solo desde la web de Microsoft.
- No necesita internet, cuenta ni permisos de administrador.

### Descargar y abrir

1. Pulsa el botón de descarga de arriba, o entra en [la versión 0.3.3](../../releases/tag/v0.3.3) y elige **`Onda-0.3.3-portable-x64.zip`**. En esa página GitHub añade dos archivos automáticos llamados «Source code». No contienen el programa: no los necesitas.
2. Haz clic derecho en el ZIP y elige **Extraer todo**. Extrae todo en una carpeta nueva.
3. Abre la carpeta y haz doble clic en `Onda.exe`. Deja junto al programa las carpetas `componentes` y `licencias`. No copies `Onda.exe` solo.
4. Si ya usas otra versión de Onda, ciérrala antes.

### Comprobar la descarga

Abre PowerShell en la carpeta donde está la descarga:

```powershell
Get-FileHash .\Onda-0.3.3-portable-x64.zip -Algorithm SHA256
```

El resultado debe ser este:

```
DD22CF0044D4BDEB0E8C4FE66B6DC85E91C2FC138047B30D82F19433CA3C4527
```

Puedes compararlo también con `SHA256SUMS.txt`, que acompaña a la versión. Ese archivo incluye la huella de cada archivo del ZIP.

### Tu música y tu privacidad

- Onda solo lee lo que tú eliges. No mueve, renombra, cambia ni borra tus archivos.
- No tiene cuentas, publicidad ni analítica. Tampoco hace envíos automáticos.
- «Guardar MP3» crea una descarga nueva a través del gestor de descargas.

<p align="center">
  <img src="assets/captura-conversion.png" alt="Convertidor de Onda después de guardar un MP3" width="820">
</p>

### Limitaciones de la beta

- **El programa no está firmado.** Windows puede avisar de que el editor es desconocido. Si tu antivirus avisa, no abras el archivo ni desactives tus protecciones, y avisa a Sae.
- Solo se ha probado en Windows 11 de 64 bits. No se ha probado en Windows 10 ni con lector de pantalla.
- No hay instalador. Es una versión portátil: extraer y abrir.
- Los ajustes se pierden al cerrar. Solo se guardan las listas que decidas recordar.

### Informar de un error

Sigue la guía [PRUEBAS.txt](PRUEBAS.txt) y escribe a **saework11@gmail.com**. Indica la versión, que encontrarás en Ajustes › Acerca de Onda, y los pasos para que ocurra el error. No envíes música, rutas de tu equipo, contraseñas ni registros completos.

### Licencia

Onda es gratis. Según [LICENSE.txt](LICENSE.txt), puedes usarlo y compartir gratis el ZIP oficial completo, sin cambios. No se permite modificarlo, venderlo ni distribuir versiones derivadas. Los componentes de terceros mantienen sus propias licencias, que están en la carpeta `licencias` del ZIP. El nombre, el logo y el diseño de Onda pertenecen a Sae.

---

## English

Onda is a music player for Windows. You choose a folder or individual songs and Onda plays them on your computer. It needs no account or subscription, and it never sends your music anywhere.

This repository is only for downloading Onda. Onda's source code is private and is not here.

### What you can do

- **Play your music.** Use a whole folder, with its subfolders, or individual songs.
- **Control playback.** Queue, pause, seek, previous and next, repeat and volume.
- **Make playlists.** Gather songs from different folders without copying files. Onda can remember them on your device if you want.
- **Search.** Accents and capital letters don't matter.
- **Convert to MP3.** Convert your own videos and audio (MP4, M4V, WebM, M4A, WAV and FLAC) offline.
- **Choose the look.** 14 palettes, light and dark mode, Spanish and English. It can be used with the keyboard.

### Requirements

- 64-bit Windows. It has been tested on Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 already includes it. If it's missing, Onda tells you. Only install it from Microsoft's website.
- No internet, account or administrator rights needed.

### Download and open

1. Press the download button above, or open [version 0.3.3](../../releases/tag/v0.3.3) and pick **`Onda-0.3.3-portable-x64.zip`**. On that page GitHub adds two automatic "Source code" files. They don't contain the program, so you don't need them.
2. Right-click the ZIP and choose **Extract All**. Extract everything into a new folder.
3. Open the folder and double-click `Onda.exe`. Keep the `componentes` and `licencias` folders next to it. Don't copy `Onda.exe` on its own.
4. If you use another version of Onda, close it first.

### Check the download

Open PowerShell in the folder that has the download:

```powershell
Get-FileHash .\Onda-0.3.3-portable-x64.zip -Algorithm SHA256
```

The result must be:

```
DD22CF0044D4BDEB0E8C4FE66B6DC85E91C2FC138047B30D82F19433CA3C4527
```

You can also compare it with `SHA256SUMS.txt`, which comes with the release. It lists a hash for every file in the ZIP.

### Your music and your privacy

- Onda only reads what you choose. It never moves, renames, changes or deletes your files.
- It has no accounts, ads, analytics or automatic reports.
- "Save MP3" creates a new download through the download manager.

### Beta limitations

- **The program isn't signed.** Windows may warn about an unknown publisher. If your antivirus flags it, don't open it, keep your protections on, and tell Sae.
- It has only been tested on 64-bit Windows 11. It hasn't been tested on Windows 10 or with a screen reader.
- There's no installer. It's a portable version: extract it and open it.
- Settings are lost when you close Onda. Only the playlists you choose to remember are kept.

### Report a bug

Follow [PRUEBAS.txt](PRUEBAS.txt) and write to **saework11@gmail.com**. Include the version, which is in Settings › About Onda, and the steps that cause the bug. Don't send music, file paths, passwords or full logs.

### License

Onda is free. Under [LICENSE.txt](LICENSE.txt) you may use it and share the complete, unchanged official ZIP at no charge. Modifying it, selling it or distributing derivatives isn't allowed. Third-party components keep their own licenses, which are in the ZIP's `licencias` folder. The Onda name, logo and design belong to Sae.

---

<p align="center"><b>Onda</b> · ENJOY THE WAVE · © 2026 Sae</p>
