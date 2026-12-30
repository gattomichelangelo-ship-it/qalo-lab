<p align="center"><img src="immagini/copertina.jpg" alt="QALO Lab+" width="100%"></p>

<p align="center"><b>Lancia audio, video e immagini da una scaletta, per spettacoli ed eventi.</b><br>
Per Mac con chip Apple e per Windows. In italiano, gratuito.</p>

<p align="center">
<a href="../../releases/download/v0.3.2/QALO-Lab-0.3.2-Mac.dmg"><b>⬇ Scarica per Mac (.dmg)</b></a> &nbsp;·&nbsp;
<a href="../../releases/download/v0.3.2/QALO-Lab-0.3.2-Windows.zip"><b>⬇ Scarica per Windows (.zip)</b></a> &nbsp;·&nbsp;
<a href="../../releases/download/v0.3.2/QALO-Lab-0.3-novita.mp4"><b>▶ Guarda il video</b></a>
</p>

[![Anteprima del video](immagini/anteprima.gif)](../../releases/download/v0.3.2/QALO-Lab-0.3-novita.mp4)

*La facciata del video è simulata al computer.*

## Che cosa fa

- **Scaletta di cue.** Metti in ordine audio, video, immagini, dissolvenze, stop, attese e promemoria. Spazio fa partire la prossima, Esc ferma tutto.
- **Multitraccia.** I file audio a più tracce hanno volume, muto, solo e uscita per ogni traccia.
- **Volumi uniformi.** La normalizzazione porta i brani allo stesso livello, solo quando lo chiedi tu.
- **Più uscite audio**, da scegliere per il progetto o per la singola cue.
- **Video mapping.** Superfici piane, curve o a griglia, maschere e più proiettori con bordi sfumati.
- **Ingressi dal vivo.** Telecamere, finestre di altri programmi e schermi diventano cue. Passa solo l'immagine, senza audio.
- **Stream Deck.** I tasti mostrano da soli i brani in corso e le prossime cue.
- **Progetti QLab.** Importa le scalette da QLab 5, anche su Windows.
- **Progetti da passare ai colleghi.** Uno zip contiene la scaletta con tutti i suoi file.
- **Plug-in audio di sistema** (Audio Units), solo su Mac.

| Scaletta | Multitraccia |
|---|---|
| ![Finestra principale](immagini/finestra-principale.png) | ![Tracce](immagini/multitraccia.png) |
| **Video mapping** | **Stream Deck (simulato)** |
| ![Video mapping](immagini/video-mapping.png) | ![Stream Deck](immagini/stream-deck.png) |

## QALO Scan, il plug-in per le facciate

QALO Scan legge una facciata con una camera e un proiettore, propone le zone come portone e finestre e le passa al video mapping. Accetta una camera collegata, un video fatto col telefono o foto singole. C'è anche una facciata simulata, per provarlo senza attrezzatura.

1. [Scarica QALO Scan 0.1.2](../../releases/download/v0.3.2/QALO-Scan-0.1.2.qaloplugin).
2. In QALO Lab+ apri il menu **Plug-in** e scegli **Installa un plug-in…**

Un plug-in ha pieno accesso al computer: installa solo quelli di cui ti fidi.

![QALO Scan su una facciata simulata](immagini/qalo-scan.png)

## Installazione

| | Mac | Windows |
|---|---|---|
| **Serve** | Chip Apple (M1 o successivo), macOS 13 o più recente | Windows 10 o 11 a 64 bit |
| **File** | [QALO-Lab-0.3.2-Mac.dmg](../../releases/download/v0.3.2/QALO-Lab-0.3.2-Mac.dmg) | [QALO-Lab-0.3.2-Windows.zip](../../releases/download/v0.3.2/QALO-Lab-0.3.2-Windows.zip) |

QALO Lab+ non ha ancora i certificati di Apple e Microsoft, quindi **al primo avvio il computer mostra un avviso**. I passaggi per aprirlo e per controllare il file scaricato sono in [INSTALLAZIONE.md](INSTALLAZIONE.md).

## Limiti noti della 0.3.2

- Un plug-in installato non si può ancora togliere dal menu.
- Su Windows, subito dopo l'invio da QALO Scan, la pagina Mapping può mostrare solo una parte delle zone. Riaprendo il progetto ci sono tutte.
- Lo Stream Deck funziona se il programma di Elgato è chiuso.

Hai trovato un errore? [Scrivilo nelle segnalazioni](../../issues): indica computer, versione del sistema e che cosa stavi facendo.

## Novità

Le modifiche di ogni versione sono nel [CHANGELOG](CHANGELOG.md).

## Licenza

QALO Lab+ è di Aloservice. Il programma è gratuito, il codice sorgente non è pubblico: vedi [LICENZA.md](LICENZA.md). I componenti di altri autori, tra cui Electron e FFmpeg, mantengono le loro licenze: vedi [COMPONENTI.md](COMPONENTI.md).

QLab è un marchio di Figure 53. Stream Deck è un marchio di Elgato. QALO Lab+ non è collegato a queste aziende.

---

**In English:** QALO Lab+ is a free cue player for live shows (audio, video, images, video mapping) for Apple silicon Macs and 64-bit Windows. The interface is in Italian only. The source code is not public.
