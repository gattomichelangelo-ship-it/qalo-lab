# Componenti di altri autori

QALO Lab+ contiene questi componenti. I testi completi delle licenze sono in [licenze-terze-parti](licenze-terze-parti).

| Componente | Dove | Licenza |
|---|---|---|
| [Electron](https://github.com/electron/electron/tree/v45.8.2) 45.8.2 | Mac e Windows | [MIT](licenze-terze-parti/Electron-LICENSE.txt) |
| Chromium e le sue librerie, compresa la libreria FFmpeg di Electron (LGPL 2.1 o successiva) | Mac e Windows | [varie](licenze-terze-parti/Chromium-LICENSES.html) |
| [FFmpeg](https://ffmpeg.org) N-130592-g2f9b44c128 | Windows, programma separato `ffmpeg.exe` | [LGPL 3](licenze-terze-parti/FFmpeg-LGPLv3.txt) con [GPL 3](licenze-terze-parti/FFmpeg-GPLv3.txt) |
| Stream Deck, node-hid, hidapi, jpeg-turbo, yazl e altri | Mac e Windows | [MIT, BSD, Apache 2.0, 0BSD](licenze-terze-parti/componenti-npm.txt) |

## FFmpeg per Windows

Questo software usa codice di [FFmpeg](https://ffmpeg.org), distribuito con licenza LGPL versione 3. FFmpeg non è di Aloservice.

- `ffmpeg.exe` è la versione LGPL non modificata compilata da [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) il 23 dicembre 2026. Non contiene le parti GPL x264 e x265.
- QALO Lab+ lo avvia come programma separato. Puoi sostituirlo con un'altra versione: è in `resources\ffmpeg.exe`, nella cartella di installazione.
- **Sorgenti:** il file `FFmpeg-sorgenti.zip`, nella stessa Release, contiene il codice di FFmpeg di quella versione e gli script con cui è stato compilato. Gli script indicano indirizzo e revisione esatta di ogni libreria inclusa.

Sul Mac le conversioni usano gli strumenti di macOS e `ffmpeg.exe` non c'è.
