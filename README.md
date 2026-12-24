<p align="center">
  <img src="assets/onda-logo.png" alt="Onda · ENJOY THE WAVE" width="334">
</p>

<h3 align="center">Tu música local, sin cuentas ni internet<br>Your local music, no accounts, no internet</h3>

<p align="center">
  <a href="../../releases/download/v0.6.0/Onda-0.6.0-portable-x64.zip"><img src="assets/descargar-windows.svg" alt="Descargar Onda 0.6.0 para Windows x64 · Download for Windows" width="420"></a>
</p>

<p align="center">
  <b>Versión 0.6.0 Beta</b> · Windows x64 · Gratis / Free · Por / By Sae<br>
  <a href="../../releases/tag/v0.6.0">Notas de la versión / Release notes</a> · <a href="../../releases/tag/v0.5.0">Versión anterior / Previous: 0.5.0</a> · <a href="#español">Español</a> · <a href="#english">English</a>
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
- **Buscar y filtrar** por título, artista, álbum o género. No importan las tildes ni las mayúsculas.
- **Convertir a MP3** vídeos y audios tuyos (MP4, M4V, WebM, M4A, WAV y FLAC), sin internet.
- **Hacerla tuya.** Hay 10 temas, 25 paletas, 2 estilos, 4 fondos, 15 letras, modo claro y oscuro, y paneles que puedes mover y cambiar de tamaño. Onda lo recuerda. Está en español e inglés y se puede usar con el teclado.

<p align="center">
  <img src="assets/captura-reproduccion.png" alt="Onda reproduciendo una canción con la biblioteca y las playlists abiertas" width="820">
</p>

### Novedades de la 0.6.0

- **Favoritas:** marca canciones con el corazón y míralas juntas.
- **Título, artista, álbum y portada**, leídos de tus archivos en tu ordenador. Filtra por artista, álbum y género.
- **Colección Onda:** diez temas que cambian fondo, colores, letra y visualizador a la vez.
- **Mis temas:** guarda hasta 24 aspectos completos con nombre.
- **Mi imagen:** usa un JPG, PNG o WebP tuyo como fondo.
- **Playlists:** ordena las canciones arrastrándolas.
- **Reducir movimiento**, en Ajustes › Apariencia. Si Windows ya lo pide, Onda lo respeta.
- Si la ventana se recarga mientras añades música, la lista ya no se queda a medias.

<p align="center">
  <img src="assets/captura-temas.png" alt="Ajustes de Onda con los diez temas de la Colección Onda" width="820">
</p>

<p align="center">
  <img src="assets/captura-galaxy.png" alt="Onda con el tema Galaxy" width="820">
</p>

### Si ya usas la 0.4.0 o la 0.5.0

> **Importante:** la 0.6.0 adapta tu biblioteca y las versiones anteriores ya no pueden abrirla. Antes, Onda guarda una copia comprobada en tu equipo. Si no puede guardarla, no cambia nada y te avisa.

1. Cierra Onda.
2. Extrae el ZIP nuevo en una carpeta fija, por ejemplo `Documentos\Onda`. No lo mezcles con los archivos de la versión anterior.
3. Abre el `Onda.exe` nuevo. Tu biblioteca y tus playlists siguen ahí, porque no se guardan en la carpeta del programa.
4. En Ajustes › General pulsa «Crear acceso directo en Inicio». Desde Inicio puedes anclarlo a la barra de tareas.
5. Cuando compruebes que todo está bien, borra la carpeta antigua.

Si mueves la carpeta, vuelve a crear el acceso directo. Si vienes de la 0.3.3, añade la misma carpeta de música y Onda te propone recuperar tus listas.

**Para volver a la 0.5.0:** cierra Onda y abre `%LOCALAPPDATA%\sae.onda.playlists\biblioteca`. Mueve a otra carpeta `catalogo.sqlite3` y los que empiecen igual y terminen en `-wal` o `-shm`. Después copia `catalogo-v1.sqlite3` y llama a la copia `catalogo.sqlite3`. Se pierde lo que hayas hecho desde que instalaste la 0.6.0, pero no tu música.

### Requisitos

- Windows de 64 bits. Se ha probado en Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 ya lo trae. Si te falta, Onda te avisa. Instálalo solo desde la web de Microsoft.
- No necesita internet, cuenta ni permisos de administrador.

### Descargar y abrir

1. Pulsa el botón de descarga de arriba, o entra en [la versión 0.6.0](../../releases/tag/v0.6.0) y elige **`Onda-0.6.0-portable-x64.zip`**. En esa página GitHub añade dos archivos automáticos llamados «Source code». No contienen el programa: no los necesitas.
2. Haz clic derecho en el ZIP y elige **Extraer todo**. Extrae todo en una carpeta nueva.
3. Abre la carpeta y haz doble clic en `Onda.exe`. Deja junto al programa las carpetas `componentes` y `licencias`. No copies `Onda.exe` solo.
4. Si ya usas otra versión de Onda, ciérrala antes.

### Comprobar la descarga

Abre PowerShell en la carpeta donde está la descarga:

```powershell
Get-FileHash .\Onda-0.6.0-portable-x64.zip -Algorithm SHA256
```

El resultado debe ser este:

```
E27AF92E5A6602ED505D4F46CF5337EC21B1FB929C66000572A9BEC9A926EDEF
```

La huella de `Onda.exe`, una vez extraído, es `1526E32C32537E56A852A3A23AD6C6CE69C0029B2BE7F6B1B4E45D251B9DF563`. Las de todos los archivos están en `SHA256SUMS.txt`, que acompaña a la versión.

### Tu música y tu privacidad

- Onda solo lee lo que tú eliges. No mueve, renombra, cambia ni borra tus archivos.
- Si eliges «Copiar a Música\Onda», crea copias nuevas en esa carpeta. Antes te enseña el destino y el espacio. Si tu carpeta Música se sincroniza con OneDrive u otro servicio, ese servicio podría subirlas.
- La biblioteca se guarda en tu equipo, en `%LOCALAPPDATA%\sae.onda.playlists`, sin cifrar: ubicaciones, huellas, playlists y favoritas, nunca audio. Si vienes de una versión anterior, la copia de seguridad está en la misma carpeta y conserva lo que había ese día. «Borrar datos de Onda» la elimina sin tocar tu música.
- Las etiquetas y portadas se leen en tu equipo y no se guardan ni se buscan en internet.
- Tus ajustes, temas, imágenes de fondo y las letras que importes también se quedan en tu equipo.
- No tiene cuentas, publicidad ni analítica. Tampoco hace envíos automáticos.
- «Guardar MP3» crea una descarga nueva a través del gestor de descargas.

<p align="center">
  <img src="assets/captura-conversion.png" alt="Convertidor de Onda después de guardar un MP3" width="820">
</p>

### Limitaciones de la beta

- **El programa no está firmado.** Windows puede avisar de que el editor es desconocido. Si tu antivirus avisa, no abras el archivo ni desactives tus protecciones, y avisa a Sae.
- Solo se ha probado en Windows 11 de 64 bits. No se ha probado en Windows 10 ni con lector de pantalla.
- No hay instalador. Es una versión portátil: extraer y abrir.
- «Deshacer cambio», en la Colección Onda, solo está disponible hasta cerrar Ajustes. Guarda antes tu aspecto en «Mis temas» si quieres conservarlo.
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
- **Search and filter** by title, artist, album or genre. Accents and capital letters don't matter.
- **Convert to MP3.** Convert your own videos and audio (MP4, M4V, WebM, M4A, WAV and FLAC) offline.
- **Make it yours.** 10 themes, 25 palettes, 2 styles, 4 backgrounds, 15 fonts, light and dark mode, and panels you can move and resize. Onda remembers it. Spanish and English. It can be used with the keyboard.

### What's new in 0.6.0

- **Favorites:** mark songs with the heart and see them together.
- **Title, artist, album and cover**, read from your files on your computer. Filter by artist, album and genre.
- **Onda collection:** ten themes that change background, colors, font and visualizer at once.
- **My themes:** save up to 24 complete looks by name.
- **My image:** use your own JPG, PNG or WebP as the background.
- **Playlists:** reorder songs by dragging them.
- **Reduce motion**, in Settings › Appearance. If Windows already asks for it, Onda respects it.
- If the window reloads while you add music, the list no longer stays incomplete.

### If you already use 0.4.0 or 0.5.0

> **Important:** 0.6.0 adapts your library, and earlier versions can no longer open it. Onda first saves a verified copy on your computer. If it can't, it changes nothing and tells you.

1. Close Onda.
2. Extract the new ZIP into a permanent folder, such as `Documents\Onda`. Don't mix it with the files from the previous version.
3. Open the new `Onda.exe`. Your library and playlists are still there, because they aren't stored in the program folder.
4. In Settings › General press "Create Start menu shortcut". From Start you can pin it to the taskbar.
5. Once you see that everything works, delete the old folder.

If you move the folder, create the shortcut again. Coming from 0.3.3, add the same music folder and Onda offers to bring back your playlists.

**To go back to 0.5.0:** close Onda and open `%LOCALAPPDATA%\sae.onda.playlists\biblioteca`. Move `catalogo.sqlite3` and the files that start the same and end in `-wal` or `-shm` to another folder. Then copy `catalogo-v1.sqlite3` and name the copy `catalogo.sqlite3`. You lose anything done since you installed 0.6.0, but not your music.

### Requirements

- 64-bit Windows. It has been tested on Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 already includes it. If it's missing, Onda tells you. Only install it from Microsoft's website.
- No internet, account or administrator rights needed.

### Download and open

1. Press the download button above, or open [version 0.6.0](../../releases/tag/v0.6.0) and pick **`Onda-0.6.0-portable-x64.zip`**. On that page GitHub adds two automatic "Source code" files. They don't contain the program, so you don't need them.
2. Right-click the ZIP and choose **Extract All**. Extract everything into a new folder.
3. Open the folder and double-click `Onda.exe`. Keep the `componentes` and `licencias` folders next to it. Don't copy `Onda.exe` on its own.
4. If you use another version of Onda, close it first.

### Check the download

Open PowerShell in the folder that has the download:

```powershell
Get-FileHash .\Onda-0.6.0-portable-x64.zip -Algorithm SHA256
```

The result must be:

```
E27AF92E5A6602ED505D4F46CF5337EC21B1FB929C66000572A9BEC9A926EDEF
```

Once extracted, the hash of `Onda.exe` is `1526E32C32537E56A852A3A23AD6C6CE69C0029B2BE7F6B1B4E45D251B9DF563`. `SHA256SUMS.txt`, which comes with the release, lists every file.

### Your music and your privacy

- Onda only reads what you choose. It never moves, renames, changes or deletes your files.
- If you choose "Copy to Music\Onda", it creates new copies in that folder. It shows you the destination and the space first. If your Music folder syncs with OneDrive or another service, that service could upload them.
- The library is stored on your computer, in `%LOCALAPPDATA%\sae.onda.playlists`, unencrypted: locations, fingerprints, playlists and favorites, never audio. If you come from an earlier version, the backup copy is in the same folder and keeps what was there that day. "Clear Onda data" deletes it without touching your music.
- Tags and covers are read on your computer. They aren't saved or looked up online.
- Your settings, themes, background images and any fonts you import also stay on your computer.
- It has no accounts, ads, analytics or automatic reports.
- "Save MP3" creates a new download through the download manager.

### Beta limitations

- **The program isn't signed.** Windows may warn about an unknown publisher. If your antivirus flags it, don't open it, keep your protections on, and tell Sae.
- It has only been tested on 64-bit Windows 11. It hasn't been tested on Windows 10 or with a screen reader.
- There's no installer. It's a portable version: extract it and open it.
- "Undo theme", in the Onda collection, is only available until you close Settings. Save your look in "My themes" first if you want to keep it.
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
