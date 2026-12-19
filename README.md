<p align="center">
  <img src="assets/onda-logo.png" alt="Onda · ENJOY THE WAVE" width="334">
</p>

<h3 align="center">Tu música local, sin cuentas ni internet<br>Your local music, no accounts, no internet</h3>

<p align="center">
  <a href="../../releases/download/v0.4.0/Onda-0.4.0-portable-x64.zip"><img src="assets/descargar-windows.svg" alt="Descargar Onda 0.4.0 para Windows x64 · Download for Windows" width="420"></a>
</p>

<p align="center">
  <b>Versión 0.4.0 Beta</b> · Windows x64 · Gratis / Free · Por / By Sae<br>
  <a href="../../releases/tag/v0.4.0">Notas de la versión / Release notes</a> · <a href="../../releases/tag/v0.3.3">Versión anterior / Previous: 0.3.3</a> · <a href="#español">Español</a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="assets/captura-inicio.png" alt="Pantalla de inicio de Onda / Onda start screen" width="820">
</p>

---

## Español

Onda es un reproductor de música para Windows. Eliges una carpeta o tus canciones sueltas y Onda las reproduce en tu ordenador. No necesita cuenta ni suscripción. Tampoco envía tu música a ningún sitio.

Este repositorio solo sirve para descargar Onda. El código fuente de Onda es privado y no está aquí.

### Qué puedes hacer

- **Tener una biblioteca permanente.** Añade carpetas enteras o canciones sueltas. Siguen ahí al volver a abrir Onda, y los archivos idénticos no se repiten.
- **Ver la música.** Las ondas siguen los graves, los medios y los agudos de lo que suena. Puedes pararlas en Ajustes.
- **Controlar la reproducción.** Tienes cola, pausa, avance, canción anterior y siguiente, repetición y volumen.
- **Crear playlists.** Arrastra canciones a una playlist o usa el botón **+**. Junta canciones de distintas carpetas sin copiar los archivos.
- **Buscar.** No importan las tildes ni las mayúsculas.
- **Convertir a MP3** vídeos y audios tuyos (MP4, M4V, WebM, M4A, WAV y FLAC), sin internet.
- **Elegir el aspecto.** Hay 14 paletas, 4 fondos, modo claro y oscuro, y la interfaz está en español e inglés. Se puede usar con el teclado.

<p align="center">
  <img src="assets/captura-reproduccion.png" alt="Onda reproduciendo una canción con la biblioteca y las playlists abiertas" width="820">
</p>

### Novedades de la 0.4.0

- Biblioteca permanente, con tres formas de añadir música: recordar dónde está, copiarla a `Música\Onda` o usarla solo en esta sesión.
- Pantalla nueva: el nombre de la canción arriba, las ondas a toda la altura y tus playlists bajo los controles.
- Cuatro fondos: Original, Malla de luz, Puntos y Estrellas.
- Si una canción falta, Onda distingue «No disponible» de «Archivo modificado» y te deja localizarla.

**Si vienes de la 0.3.3:** al añadir la misma carpeta, Onda te propone recuperar las listas que guardaste.

### Requisitos

- Windows de 64 bits. Se ha probado en Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 ya lo trae. Si te falta, Onda te avisa. Instálalo solo desde la web de Microsoft.
- No necesita internet, cuenta ni permisos de administrador.

### Descargar y abrir

1. Pulsa el botón de descarga de arriba, o entra en [la versión 0.4.0](../../releases/tag/v0.4.0) y elige **`Onda-0.4.0-portable-x64.zip`**. En esa página GitHub añade dos archivos automáticos llamados «Source code». No contienen el programa: no los necesitas.
2. Haz clic derecho en el ZIP y elige **Extraer todo**. Extrae todo en una carpeta nueva.
3. Abre la carpeta y haz doble clic en `Onda.exe`. Deja junto al programa las carpetas `componentes` y `licencias`. No copies `Onda.exe` solo.
4. Si ya usas otra versión de Onda, ciérrala antes.

### Comprobar la descarga

Abre PowerShell en la carpeta donde está la descarga:

```powershell
Get-FileHash .\Onda-0.4.0-portable-x64.zip -Algorithm SHA256
```

El resultado debe ser este:

```
DACD00C42B718A695B030409B49F9CB8CC27F34A24AA6642453D875EC9733DF4
```

La huella de `Onda.exe`, una vez extraído, es `7E8A87D5E3968D20456B7B58B4A1D28D28D712F34AA2CC4E448A54B3A7E760A7`. Las de todos los archivos están en `SHA256SUMS.txt`, que acompaña a la versión.

### Tu música y tu privacidad

- Onda solo lee lo que tú eliges. No mueve, renombra, cambia ni borra tus archivos.
- Si eliges «Copiar a Música\Onda», crea copias nuevas en esa carpeta. Antes te enseña el destino y el espacio. Si tu carpeta Música se sincroniza con OneDrive u otro servicio, ese servicio podría subirlas.
- La biblioteca se guarda en tu equipo, en `%LOCALAPPDATA%\sae.onda.playlists`, sin cifrar: ubicaciones, huellas y playlists, nunca audio. «Borrar datos de Onda» la elimina sin tocar tu música.
- No tiene cuentas, publicidad ni analítica. Tampoco hace envíos automáticos.
- «Guardar MP3» crea una descarga nueva a través del gestor de descargas.

<p align="center">
  <img src="assets/captura-conversion.png" alt="Convertidor de Onda después de guardar un MP3" width="820">
</p>

### Limitaciones de la beta

- **El programa no está firmado.** Windows puede avisar de que el editor es desconocido. Si tu antivirus avisa, no abras el archivo ni desactives tus protecciones, y avisa a Sae.
- Solo se ha probado en Windows 11 de 64 bits. No se ha probado en Windows 10 ni con lector de pantalla.
- No hay instalador. Es una versión portátil: extraer y abrir.
- Onda recuerda el fondo y la opción de las ondas. La paleta, el modo y el idioma se eligen de nuevo al abrir.
- Cambiar las etiquetas de una canción cambia su archivo. Si está en una playlist, aparece como «Archivo modificado» y tú decides si usar el nuevo.
- No se ha probado con varios equipos, discos externos o de red, pantalla táctil ni al cambiar de auriculares mientras suena.

### Informar de un error

Sigue la guía [PRUEBAS.txt](PRUEBAS.txt) y escribe a **saework11@gmail.com**. Indica la versión, que encontrarás en Ajustes › Acerca de Onda, y los pasos para que ocurra el error. No envíes música, rutas de tu equipo, contraseñas ni registros completos.

### Licencia

Onda es gratis. Según [LICENSE.txt](LICENSE.txt), puedes usarlo y compartir gratis el ZIP oficial completo, sin cambios. No se permite modificarlo, venderlo ni distribuir versiones derivadas. Los componentes de terceros mantienen sus propias licencias, que están en la carpeta `licencias` del ZIP. El nombre, el logo y el diseño de Onda pertenecen a Sae.

---

## English

Onda is a music player for Windows. You choose a folder or individual songs and Onda plays them on your computer. It needs no account or subscription, and it never sends your music anywhere.

This repository is only for downloading Onda. Onda's source code is private and is not here.

### What you can do

- **Keep a permanent library.** Add whole folders or individual songs. They're still there when you reopen Onda, and identical files aren't repeated.
- **See the music.** The waves follow the bass, mids and treble of what's playing. You can stop them in Settings.
- **Control playback.** Queue, pause, seek, previous and next, repeat and volume.
- **Make playlists.** Drag songs onto a playlist or use the **+** button. Gather songs from different folders without copying files.
- **Search.** Accents and capital letters don't matter.
- **Convert to MP3.** Convert your own videos and audio (MP4, M4V, WebM, M4A, WAV and FLAC) offline.
- **Choose the look.** 14 palettes, 4 backgrounds, light and dark mode, Spanish and English. It can be used with the keyboard.

### What's new in 0.4.0

- A permanent library, with three ways to add music: remember where it is, copy it to `Music\Onda` or use it for this session only.
- A new screen: the song name on top, full-height waves and your playlists under the controls.
- Four backgrounds: Original, Light mesh, Dots and Stars.
- If a song is missing, Onda tells "Unavailable" from "File changed" and lets you locate it.

**Coming from 0.3.3:** when you add the same folder, Onda offers to bring back the playlists you saved.

### Requirements

- 64-bit Windows. It has been tested on Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 already includes it. If it's missing, Onda tells you. Only install it from Microsoft's website.
- No internet, account or administrator rights needed.

### Download and open

1. Press the download button above, or open [version 0.4.0](../../releases/tag/v0.4.0) and pick **`Onda-0.4.0-portable-x64.zip`**. On that page GitHub adds two automatic "Source code" files. They don't contain the program, so you don't need them.
2. Right-click the ZIP and choose **Extract All**. Extract everything into a new folder.
3. Open the folder and double-click `Onda.exe`. Keep the `componentes` and `licencias` folders next to it. Don't copy `Onda.exe` on its own.
4. If you use another version of Onda, close it first.

### Check the download

Open PowerShell in the folder that has the download:

```powershell
Get-FileHash .\Onda-0.4.0-portable-x64.zip -Algorithm SHA256
```

The result must be:

```
DACD00C42B718A695B030409B49F9CB8CC27F34A24AA6642453D875EC9733DF4
```

Once extracted, the hash of `Onda.exe` is `7E8A87D5E3968D20456B7B58B4A1D28D28D712F34AA2CC4E448A54B3A7E760A7`. `SHA256SUMS.txt`, which comes with the release, lists every file.

### Your music and your privacy

- Onda only reads what you choose. It never moves, renames, changes or deletes your files.
- If you choose "Copy to Music\Onda", it creates new copies in that folder. It shows you the destination and the space first. If your Music folder syncs with OneDrive or another service, that service could upload them.
- The library is stored on your computer, in `%LOCALAPPDATA%\sae.onda.playlists`, unencrypted: locations, fingerprints and playlists, never audio. "Clear Onda data" deletes it without touching your music.
- It has no accounts, ads, analytics or automatic reports.
- "Save MP3" creates a new download through the download manager.

### Beta limitations

- **The program isn't signed.** Windows may warn about an unknown publisher. If your antivirus flags it, don't open it, keep your protections on, and tell Sae.
- It has only been tested on 64-bit Windows 11. It hasn't been tested on Windows 10 or with a screen reader.
- There's no installer. It's a portable version: extract it and open it.
- Onda remembers the background and the waves option. You choose the palette, mode and language again each time you open it.
- Editing a song's tags changes its file. If it's in a playlist, it shows as "File changed" and you decide whether to use the new one.
- It hasn't been tested on several computers, with external or network drives, on touch screens, or when switching headphones during playback.

### Report a bug

Follow [PRUEBAS.txt](PRUEBAS.txt) and write to **saework11@gmail.com**. Include the version, which is in Settings › About Onda, and the steps that cause the bug. Don't send music, file paths, passwords or full logs.

### License

Onda is free. Under [LICENSE.txt](LICENSE.txt) you may use it and share the complete, unchanged official ZIP at no charge. Modifying it, selling it or distributing derivatives isn't allowed. Third-party components keep their own licenses, which are in the ZIP's `licencias` folder. The Onda name, logo and design belong to Sae.

---

<p align="center"><b>Onda</b> · ENJOY THE WAVE · © 2026 Sae</p>
