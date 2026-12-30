# Guida all'uso

Su Windows e Linux usa **Ctrl** dove qui è scritto **Cmd**.

## La scaletta

![La scaletta](../immagini/scaletta.gif)

1. Trascina i file audio, video o immagini nella lista, oppure premi **Aggiungi file**.
2. Mettili in ordine trascinando le righe.
3. Premi **Spazio** o **GO**: parte la prossima cue, quella con la freccia gialla.
4. Salva con **Cmd+S**. Il progetto è un file `.qalo`.

Ogni cue ha un'attesa prima e una dopo. La colonna **Poi** decide che cosa succede in seguito: aspetta il GO, fa partire subito la successiva (dopo l'attesa indicata) oppure la fa partire alla fine.

Oltre ai file ci sono le cue **Dissolvenza**, **Stop**, **Attesa**, **Promemoria** e **Dal vivo**.

## Tasti

| Tasto | Che cosa fa |
|---|---|
| Spazio | GO |
| Esc | Ferma tutto con una sfumata. Premuto due volte, taglia subito |
| P | Pausa e ripresa |
| [ e ] | Pausa di tutto, ripresa di tutto |
| S | Ferma le cue selezionate |
| V | Prova la cue selezionata, senza cambiare la prossima |
| Cmd+E | Passa da modifica a spettacolo e viceversa |
| Cmd+U | Mostra o nasconde l'uscita video |
| Cmd+T | Schermata di prova |
| Cmd+M | Video mapping |
| Cmd+K | Stream Deck |

Puoi anche dare un **Tasto rapido** a una singola cue. In modalità **Spettacolo** la scaletta non si può modificare per sbaglio.

## Audio

- **Uscite.** In Impostazioni scegli una o più uscite per tutto il progetto. Ogni cue può avere le sue.
- **Multitraccia.** Un file a più canali si divide in tracce, ognuna con volume, muto, solo e uscita. Per unire più file selezionali e premi **Cmd+G**.
- **Normalizzare.** Seleziona le cue e premi **Cmd+L**. I file originali non cambiano.
- **Plug-in Audio Units**, solo su Mac.

## Ingressi dal vivo

Premi **Dal vivo** e scegli una telecamera, una scheda di acquisizione, la finestra di un altro programma o uno schermo intero. Da questi ingressi passa solo l'immagine. Per i segnali di rete con immagine e audio c'è il plug-in [QALO Rete](qalo-rete.md).

## Stream Deck

Chiudi il programma di Elgato, collega lo Stream Deck e apri **Vista > Stream Deck…**. I tasti seguono da soli la scaletta.

## Progetti QLab

Con **File > Importa un progetto QLab…** apri le scalette di QLab 5 anche senza QLab installato. Dopo l'importazione controlla la scaletta: alcune funzioni di QLab in QALO non esistono.

## Passare il progetto a un altro computer

1. Scegli **File > Esporta zip con tutti i file…**
2. Sull'altro computer estrai lo zip e apri il file `.qalo`.

## Plug-in

Dal menu **Plug-in** scegli **Installa un plug-in…** e seleziona il file `.qaloplugin`. Per toglierlo usa **Rimuovi un plug-in**: puoi cancellare anche le impostazioni e gli accessi che aveva salvato.

Un plug-in ha pieno accesso al computer: installa solo quelli di cui ti fidi.

- [QALO Scan](qalo-scan.md), per scansionare le facciate
- [QALO Rete](qalo-rete.md), per i segnali NDI®
- [QALO Spotify](spotify.md), per l'ascolto personale

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video)
