# Componenti di altri autori

QALO Lab+ contiene questi componenti. I testi completi delle licenze sono in [licenze-terze-parti](licenze-terze-parti).

| Componente | Dove | Licenza |
|---|---|---|
| [Electron](https://github.com/electron/electron/tree/v45.8.2) 45.8.2 | Mac, Windows e Linux | [MIT](licenze-terze-parti/Electron-LICENSE.txt) |
| Chromium e le sue librerie, compresa la libreria FFmpeg di Electron (LGPL 2.1 o successiva) | Mac, Windows e Linux | [varie](licenze-terze-parti/Chromium-LICENSES.html) |
| [FFmpeg](https://ffmpeg.org) N-130592-g2f9b44c128 | Windows e Linux, programma separato | [LGPL 3](licenze-terze-parti/FFmpeg-LGPLv3.txt) con [GPL 3](licenze-terze-parti/FFmpeg-GPLv3.txt) |
| Stream Deck, node-hid, hidapi, jpeg-turbo, yazl e altri | Mac, Windows e Linux | [MIT, BSD, Apache 2.0, 0BSD](licenze-terze-parti/componenti-npm.txt) |
| Libreria [NDI®](https://ndi.video) 6.4 di Vizrt NDI AB, non modificata | plug-in QALO Rete | [licenza NDI](LICENZA.md#qalo-rete-e-la-libreria-ndi), con le [licenze delle sue parti](licenze-terze-parti/NDI-licenze.txt) |
| [grandi](https://www.npmjs.com/package/grandi) 2.0.2 | plug-in QALO Rete | [Apache 2.0](licenze-terze-parti/grandi-LICENSE.txt) |

QALO Scan e QALO Spotify contengono solo codice di Aloservice. **Soloist**, il lettore richiesto da QALO Spotify, non è incluso: si scarica da Spotify.

NDI® is a registered trademark of Vizrt NDI AB.

## FFmpeg per Windows e Linux

Questo software usa codice di [FFmpeg](https://ffmpeg.org), distribuito con licenza LGPL versione 3. FFmpeg non è di Aloservice.

- È la versione LGPL non modificata compilata da [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) il 23 dicembre 2026 (tag `autobuild-2026-12-23-12-40`, pacchetti `win64-lgpl` e `linux64-lgpl`). Non contiene le parti GPL x264 e x265.
- QALO Lab+ lo avvia come programma separato. Puoi sostituirlo con un'altra versione: nella cartella di installazione è `resources\ffmpeg.exe` su Windows e `resources/ffmpeg` su Linux<!--DA-CONFERMARE percorso-->.
- **Sorgenti:** la cartella [sorgenti-ffmpeg](sorgenti-ffmpeg) contiene il codice di FFmpeg di quella versione e gli script con cui è stato compilato. Gli script indicano indirizzo e revisione esatta di ogni libreria inclusa.

Sul Mac le conversioni usano gli strumenti di macOS e FFmpeg come programma separato non c'è.
