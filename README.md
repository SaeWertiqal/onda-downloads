<p align="center">
  <img src="assets/onda-logo.png" alt="Onda · ENJOY THE WAVE" width="334">
</p>

<h3 align="center">Tu música local, sin cuentas ni internet<br>Your local music, no accounts, no internet</h3>

<p align="center">
  <a href="../../releases/download/v0.5.0/Onda-0.5.0-portable-x64.zip"><img src="assets/descargar-windows.svg" alt="Descargar Onda 0.5.0 para Windows x64 · Download for Windows" width="420"></a>
</p>

<p align="center">
  <b>Versión 0.5.0 Beta</b> · Windows x64 · Gratis / Free · Por / By Sae<br>
  <a href="../../releases/tag/v0.5.0">Notas de la versión / Release notes</a> · <a href="../../releases/tag/v0.4.0">Versión anterior / Previous: 0.4.0</a> · <a href="#español">Español</a> · <a href="#english">English</a>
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
- **Ver la música.** Seis visualizadores siguen lo que suena. Puedes pararlos en Ajustes.
- **Controlar la reproducción.** Tienes cola, pausa, avance, canción anterior y siguiente, repetición y volumen.
- **Cambiar la velocidad y el tono**, por separado o a la vez, sin modificar tus archivos.
- **Crear playlists.** Arrastra canciones a una playlist o usa el botón **+**. Junta canciones de distintas carpetas sin copiar los archivos.
- **Buscar.** No importan las tildes ni las mayúsculas.
- **Convertir a MP3** vídeos y audios tuyos (MP4, M4V, WebM, M4A, WAV y FLAC), sin internet.
- **Hacerla tuya.** Hay 25 paletas, 2 estilos, 4 fondos, 15 letras, modo claro y oscuro, y paneles que puedes mover y cambiar de tamaño. Onda lo recuerda. Está en español e inglés y se puede usar con el teclado.

<p align="center">
  <img src="assets/captura-reproduccion.png" alt="Onda reproduciendo una canción con la biblioteca y las playlists abiertas" width="820">
</p>

### Novedades de la 0.5.0

- **Estilo Prisma** y 11 paletas de tres colores.
- **Cinco visualizadores nuevos:** Pulse, Spectrum, Echo, Frequency y Aura.
- **Distribución a tu gusto:** cinco diseños de partida, y los tuyos guardados con nombre.
- **Letras:** 15 incluidas, algunas de las que tengas en Windows y las que importes.
- **Velocidad** de 0,5× a 2× y **tono** de −12 a +12 semitonos.
- **Acceso directo en Inicio**, si lo pides en Ajustes › General.
- Onda recuerda la paleta, el modo y el idioma que elijas.

<p align="center">
  <img src="assets/captura-prisma.png" alt="Onda con el estilo Prisma y el visualizador Spectrum" width="820">
</p>

### Si ya usas la 0.4.0

1. Cierra Onda.
2. Extrae el ZIP nuevo en una carpeta fija, por ejemplo `Documentos\Onda`. No lo mezcles con los archivos de la versión anterior.
3. Abre el `Onda.exe` nuevo. Tu biblioteca y tus playlists siguen ahí, porque no se guardan en la carpeta del programa.
4. En Ajustes › General pulsa «Crear acceso directo en Inicio». Desde Inicio puedes anclarlo a la barra de tareas.
5. Cuando compruebes que todo está bien, borra la carpeta antigua.

Si mueves la carpeta, vuelve a crear el acceso directo. Si vienes de la 0.3.3, añade la misma carpeta de música y Onda te propone recuperar tus listas.

### Requisitos

- Windows de 64 bits. Se ha probado en Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 ya lo trae. Si te falta, Onda te avisa. Instálalo solo desde la web de Microsoft.
- No necesita internet, cuenta ni permisos de administrador.

### Descargar y abrir

1. Pulsa el botón de descarga de arriba, o entra en [la versión 0.5.0](../../releases/tag/v0.5.0) y elige **`Onda-0.5.0-portable-x64.zip`**. En esa página GitHub añade dos archivos automáticos llamados «Source code». No contienen el programa: no los necesitas.
2. Haz clic derecho en el ZIP y elige **Extraer todo**. Extrae todo en una carpeta nueva.
3. Abre la carpeta y haz doble clic en `Onda.exe`. Deja junto al programa las carpetas `componentes` y `licencias`. No copies `Onda.exe` solo.
4. Si ya usas otra versión de Onda, ciérrala antes.

### Comprobar la descarga

Abre PowerShell en la carpeta donde está la descarga:

```powershell
Get-FileHash .\Onda-0.5.0-portable-x64.zip -Algorithm SHA256
```

El resultado debe ser este:

```
EF05E78BD623A82AD0E38C99ABD43FC615BBA120CBB5FF527D3C02F1FF6C1FE9
```

La huella de `Onda.exe`, una vez extraído, es `B2618458297BBC515D9A697E20444FF09085E1D2942222B86182FD07842EE0C5`. Las de todos los archivos están en `SHA256SUMS.txt`, que acompaña a la versión.

### Tu música y tu privacidad

- Onda solo lee lo que tú eliges. No mueve, renombra, cambia ni borra tus archivos.
- Si eliges «Copiar a Música\Onda», crea copias nuevas en esa carpeta. Antes te enseña el destino y el espacio. Si tu carpeta Música se sincroniza con OneDrive u otro servicio, ese servicio podría subirlas.
- La biblioteca se guarda en tu equipo, en `%LOCALAPPDATA%\sae.onda.playlists`, sin cifrar: ubicaciones, huellas y playlists, nunca audio. «Borrar datos de Onda» la elimina sin tocar tu música.
- Tus ajustes y las letras que importes también se quedan en tu equipo.
- No tiene cuentas, publicidad ni analítica. Tampoco hace envíos automáticos.
- «Guardar MP3» crea una descarga nueva a través del gestor de descargas.

<p align="center">
  <img src="assets/captura-conversion.png" alt="Convertidor de Onda después de guardar un MP3" width="820">
</p>

### Limitaciones de la beta

- **El programa no está firmado.** Windows puede avisar de que el editor es desconocido. Si tu antivirus avisa, no abras el archivo ni desactives tus protecciones, y avisa a Sae.
- Solo se ha probado en Windows 11 de 64 bits. No se ha probado en Windows 10 ni con lector de pantalla.
- No hay instalador. Es una versión portátil: extraer y abrir.
- El cambio de tono se ha comprobado con mediciones. Con cambios grandes, las voces y la batería pueden sonar raras.
- Crear el acceso directo se ha probado en una carpeta de prueba. Anclarlo a la barra de tareas depende de Windows y no se ha comprobado.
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
- **See the music.** Six visualizers follow what's playing. You can stop them in Settings.
- **Control playback.** Queue, pause, seek, previous and next, repeat and volume.
- **Change speed and pitch**, separately or together, without modifying your files.
- **Make playlists.** Drag songs onto a playlist or use the **+** button. Gather songs from different folders without copying files.
- **Search.** Accents and capital letters don't matter.
- **Convert to MP3.** Convert your own videos and audio (MP4, M4V, WebM, M4A, WAV and FLAC) offline.
- **Make it yours.** 25 palettes, 2 styles, 4 backgrounds, 15 fonts, light and dark mode, and panels you can move and resize. Onda remembers it. Spanish and English. It can be used with the keyboard.

### What's new in 0.5.0

- **Prisma style** and 11 three-color palettes.
- **Five new visualizers:** Pulse, Spectrum, Echo, Frequency and Aura.
- **Your own layout:** five starting designs, plus yours saved by name.
- **Fonts:** 15 included, some you may have in Windows and any you import.
- **Speed** from 0.5× to 2× and **pitch** from −12 to +12 semitones.
- **Start menu shortcut**, if you ask for it in Settings › General.
- Onda remembers the palette, mode and language you choose.

### If you already use 0.4.0

1. Close Onda.
2. Extract the new ZIP into a permanent folder, such as `Documents\Onda`. Don't mix it with the files from the previous version.
3. Open the new `Onda.exe`. Your library and playlists are still there, because they aren't stored in the program folder.
4. In Settings › General press "Create Start menu shortcut". From Start you can pin it to the taskbar.
5. Once you see that everything works, delete the old folder.

If you move the folder, create the shortcut again. Coming from 0.3.3, add the same music folder and Onda offers to bring back your playlists.

### Requirements

- 64-bit Windows. It has been tested on Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 already includes it. If it's missing, Onda tells you. Only install it from Microsoft's website.
- No internet, account or administrator rights needed.

### Download and open

1. Press the download button above, or open [version 0.5.0](../../releases/tag/v0.5.0) and pick **`Onda-0.5.0-portable-x64.zip`**. On that page GitHub adds two automatic "Source code" files. They don't contain the program, so you don't need them.
2. Right-click the ZIP and choose **Extract All**. Extract everything into a new folder.
3. Open the folder and double-click `Onda.exe`. Keep the `componentes` and `licencias` folders next to it. Don't copy `Onda.exe` on its own.
4. If you use another version of Onda, close it first.

### Check the download

Open PowerShell in the folder that has the download:

```powershell
Get-FileHash .\Onda-0.5.0-portable-x64.zip -Algorithm SHA256
```

The result must be:

```
EF05E78BD623A82AD0E38C99ABD43FC615BBA120CBB5FF527D3C02F1FF6C1FE9
```

Once extracted, the hash of `Onda.exe` is `B2618458297BBC515D9A697E20444FF09085E1D2942222B86182FD07842EE0C5`. `SHA256SUMS.txt`, which comes with the release, lists every file.

### Your music and your privacy

- Onda only reads what you choose. It never moves, renames, changes or deletes your files.
- If you choose "Copy to Music\Onda", it creates new copies in that folder. It shows you the destination and the space first. If your Music folder syncs with OneDrive or another service, that service could upload them.
- The library is stored on your computer, in `%LOCALAPPDATA%\sae.onda.playlists`, unencrypted: locations, fingerprints and playlists, never audio. "Clear Onda data" deletes it without touching your music.
- Your settings and any fonts you import also stay on your computer.
- It has no accounts, ads, analytics or automatic reports.
- "Save MP3" creates a new download through the download manager.

### Beta limitations

- **The program isn't signed.** Windows may warn about an unknown publisher. If your antivirus flags it, don't open it, keep your protections on, and tell Sae.
- It has only been tested on 64-bit Windows 11. It hasn't been tested on Windows 10 or with a screen reader.
- There's no installer. It's a portable version: extract it and open it.
- Pitch shifting has been checked with measurements. With large changes, voices and drums may sound odd.
- Creating the shortcut was tested in a test folder. Pinning it to the taskbar depends on Windows and hasn't been checked.
- Editing a song's tags changes its file. If it's in a playlist, it shows as "File changed" and you decide whether to use the new one.
- It hasn't been tested on several computers, with external or network drives, on touch screens, or when switching headphones during playback.

### Report a bug

Follow [PRUEBAS.txt](PRUEBAS.txt) and write to **saework11@gmail.com**. Include the version, which is in Settings › About Onda, and the steps that cause the bug. Don't send music, file paths, passwords or full logs.

### License

Onda is free. Under [LICENSE.txt](LICENSE.txt) you may use it and share the complete, unchanged official ZIP at no charge. Modifying it, selling it or distributing derivatives isn't allowed. Third-party components keep their own licenses, which are in the ZIP's `licencias` folder. The Onda name, logo and design belong to Sae.

---

<p align="center"><b>Onda</b> · ENJOY THE WAVE · © 2026 Sae</p>
