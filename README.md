<p align="center"><img src="immagini/copertina.jpg" alt="QALO Lab+" width="100%"></p>

<p align="center"><b>Lancia audio, video e immagini da una scaletta, per spettacoli ed eventi.</b><br>
Per Mac con chip Apple, Windows e Linux. In italiano, gratuito.</p>

<p align="center">
<a href="../../releases/download/v0.3.5/QALO-Lab-0.3.5-Mac.dmg"><b>⬇ Scarica per Mac (.dmg)</b></a> &nbsp;·&nbsp;
<a href="../../releases/download/v0.3.5/QALO-Lab-0.3.5-Windows.zip"><b>⬇ Scarica per Windows (.zip)</b></a> &nbsp;·&nbsp;
<a href="../../releases/download/v0.3.5/QALO-Lab-0.3.5-Linux.deb"><b>⬇ Scarica per Linux (.deb)</b></a><br>
<a href="../../releases/download/v0.3.5/QALO-Lab-0.3-novita.mp4"><b>▶ Guarda il video</b></a> (la facciata è simulata)
</p>

![La scaletta di QALO Lab+: ogni GO lancia la cue successiva](immagini/scaletta.gif)

## Che cosa fa

- **Scaletta di cue.** Metti in ordine audio, video, immagini, dissolvenze, stop, attese e promemoria. Spazio fa partire la prossima, Esc ferma tutto.
- **Multitraccia.** I file audio a più tracce hanno volume, muto, solo e uscita per ogni traccia.
- **Volumi uniformi.** La normalizzazione porta i brani allo stesso livello, solo quando lo chiedi tu.
- **Più uscite audio**, da scegliere per il progetto o per la singola cue.
- **Video mapping.** Superfici piane, curve o a griglia, maschere e più proiettori con bordi sfumati.
- **Ingressi dal vivo.** Telecamere, finestre di altri programmi e schermi diventano cue. Passa solo l'immagine, senza audio. Con il plug-in QALO Rete arrivano anche i segnali NDI®, con immagine e audio.
- **Stream Deck.** I tasti mostrano da soli i brani in corso e le prossime cue.
- **Progetti QLab.** Importa le scalette da QLab 5, anche su Windows.
- **Progetti da passare ai colleghi.** Uno zip contiene la scaletta con tutti i suoi file.
- **Plug-in audio di sistema** (Audio Units), solo su Mac.

| Volumi uniformi | Multitraccia |
|---|---|
| ![Normalizzazione dei volumi](immagini/volumi.png) | ![Tracce](immagini/multitraccia.png) |
| **Video mapping** | **Stream Deck (simulato)** |
| ![Video mapping](immagini/video-mapping.png) | ![Stream Deck](immagini/stream-deck.png) |

## Plug-in

Si scaricano a parte e si aggiungono dal menu **Plug-in > Installa un plug-in…** Dallo stesso menu si tolgono. Un plug-in ha pieno accesso al computer: installa solo quelli di cui ti fidi.

| Plug-in | Che cosa aggiunge | Sistemi | Guida |
|---|---|---|---|
| [QALO Scan 0.1.2](../../releases/download/v0.3.5/QALO-Scan-0.1.2.qaloplugin) | Legge una facciata con camera e proiettore e passa le zone al video mapping | Mac, Windows<!--DA-CONFERMARE scan-linux--> | [Apri](guide/qalo-scan.md) |
| [QALO Rete 0.1.1](../../releases/download/v0.3.5/QALO-Rete-0.1.1.qaloplugin) | Porta fra gli ingressi dal vivo i segnali [NDI®](https://ndi.video) della rete, con immagine e audio | Mac, Windows, Linux | [Apri](guide/qalo-rete.md) |
| [QALO Spotify 0.1.1](../../releases/download/v0.3.5/QALO-Spotify-0.1.1.qaloplugin) | Trasforma i brani di Spotify in cue, solo per l'ascolto personale | Mac, Windows, Linux | [Apri](guide/spotify.md) |

![QALO Scan su una facciata simulata](immagini/qalo-scan.png)

*QALO Scan su una facciata simulata.*

**Video:** [QALO Rete](../../releases/download/v0.3.5/QALO-Rete-video.mp4) (1:12, immagini simulate) e [QALO Spotify](../../releases/download/v0.3.5/QALO-Spotify-video.mp4) (1:11, brani inventati).

**QALO Spotify non è per gli spettacoli.** Le regole di Spotify permettono solo l'uso personale: niente pubblico, niente mix, niente sincronia con video. Servono Spotify Premium, una chiave personale e il lettore Soloist, che ognuno scarica da Spotify. È un plug-in indipendente, non affiliato a Spotify.

## Guide

- [Installazione su Mac, Windows e Linux](INSTALLAZIONE.md)
- [Uso della scaletta e tasti](guide/uso.md)
- [Video mapping](guide/video-mapping.md)
- [QALO Scan](guide/qalo-scan.md), [QALO Rete](guide/qalo-rete.md), [QALO Spotify](guide/spotify.md)

## Installazione

| | Mac | Windows | Linux |
|---|---|---|---|
| **Serve** | Chip Apple (M1 o successivo), macOS 13 o più recente | Windows 10 o 11 a 64 bit | PC a 64 bit (x64) con Ubuntu 22.04, Debian 12, Linux Mint 21 o versioni più recenti |
| **File** | [QALO-Lab-0.3.5-Mac.dmg](../../releases/download/v0.3.5/QALO-Lab-0.3.5-Mac.dmg) | [QALO-Lab-0.3.5-Windows.zip](../../releases/download/v0.3.5/QALO-Lab-0.3.5-Windows.zip) | [QALO-Lab-0.3.5-Linux.deb](../../releases/download/v0.3.5/QALO-Lab-0.3.5-Linux.deb) |

QALO Lab+ non ha ancora i certificati di Apple e Microsoft, quindi **al primo avvio Mac e Windows mostrano un avviso**. I passaggi per aprirlo e per controllare il file scaricato sono in [INSTALLAZIONE.md](INSTALLAZIONE.md).

## Limiti noti della 0.3.5

- I plug-in audio di sistema (Audio Units) esistono solo su Mac.
- Su Windows, subito dopo l'invio da QALO Scan, la pagina Mapping può mostrare solo una parte delle zone. Riaprendo il progetto ci sono tutte.<!--DA-CONFERMARE windows-zone-->
- Lo Stream Deck funziona se il programma di Elgato è chiuso.
- QALO Spotify non funziona sui PC Windows con processore ARM. Su Linux non è ancora stato provato con Spotify vero.
- La versione Linux è la prima e finora è stata provata solo in un ambiente virtuale: [i dettagli](INSTALLAZIONE.md#linux). Con Wayland finestre e schermi dal vivo possono non comparire.

Hai trovato un errore? [Scrivilo nelle segnalazioni](../../issues): indica computer, versione del sistema e che cosa stavi facendo.

## Novità

Le modifiche di ogni versione sono nel [CHANGELOG](CHANGELOG.md).

## Licenza

QALO Lab+ è di Aloservice. Il programma è gratuito, il codice sorgente non è pubblico: vedi [LICENZA.md](LICENZA.md). I componenti di altri autori, tra cui Electron e FFmpeg, mantengono le loro licenze: vedi [COMPONENTI.md](COMPONENTI.md).

QLab è un marchio di Figure 53. Stream Deck è un marchio di Elgato. Spotify è un marchio di Spotify AB. NDI® is a registered trademark of Vizrt NDI AB ([ndi.video](https://ndi.video)). QALO Lab+ non è collegato a queste aziende.

---

**In English:** QALO Lab+ is a free cue player for live shows (audio, video, images, video mapping) for Apple silicon Macs, 64-bit Windows and Linux (.deb, x64). The interface is in Italian only. The source code is not public.
