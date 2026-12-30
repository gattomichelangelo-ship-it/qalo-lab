# Guida a QALO Rete

QALO Rete trova i segnali NDI® nella rete del computer e li mette fra gli ingressi dal vivo di QALO Lab+, con immagine e audio. NDI® è una tecnologia di [Vizrt NDI AB](https://ndi.video).

[▶ Guarda il video](../../../releases/download/v0.3.5/QALO-Rete-video.mp4) (1:12, immagini simulate)

## Installarlo

Serve QALO Lab+ 0.3.5 o successivo, su Mac con chip Apple, Windows a 64 bit o Linux x64.

1. Nel menu **Plug-in** scegli **Installa un plug-in…** e seleziona il file di QALO Rete.
2. Leggi le condizioni, spunta la casella e premi **Continua**.
3. Se il Mac chiede di cercare dispositivi nella rete locale, consentilo. Se Windows chiede il permesso per il firewall, consentilo per la rete che usi.
4. Su Linux serve Avahi, il servizio che cerca i dispositivi in rete. Spesso c'è già; su Ubuntu e Debian si installa con `sudo apt install avahi-daemon libavahi-client3`.

## Usarlo

1. Scegli **Cue > Ingresso dal vivo…**
2. Sotto **Segnali NDI® dalla rete** scegli la sorgente e guarda l'anteprima.
3. Premi **Usa questa**. Nasce una cue "Dal vivo" che si lancia con il GO.

Nella cue puoi:

- prendere o no l'audio e scegliere uscita e volume;
- usare sfumature e dissolvenze;
- mandare il segnale sul video mapping;
- scegliere la qualità ridotta, se la rete è lenta.

La pausa ferma l'immagine e toglie l'audio. Se la sorgente si spegne, QALO avvisa e la riprende quando torna. Le grafiche con sfondo trasparente restano trasparenti.

## Se qualcosa non va

- **Il segnale non compare.** Controlla che il trasmettitore sia nella stessa rete. Se è in un'altra sottorete, scrivi il suo indirizzo in **Plug-in > QALO Rete**. Sul Mac controlla **Impostazioni di Sistema > Privacy e sicurezza > Rete locale**.
- **L'immagine va a scatti.** Usa il cavo, non il Wi-Fi: un segnale 1080p a 60 occupa in genere più di 100 megabit al secondo.
- **L'audio è troppo forte.** Alcune apparecchiature professionali trasmettono a un livello più alto: abbassa il volume della cue.
- **C'è una cue Spotify.** Una cue NDI® con audio e una cue Spotify non suonano insieme: la seconda ferma la prima.

Per avere un segnale di prova usa gli strumenti gratuiti su [ndi.video/tools](https://ndi.video/tools).

Su Mac QALO Rete è stato provato con una telecamera esterna collegata in rete. Su Linux è stato provato in un ambiente virtuale, con segnali creati sullo stesso computer. Su un PC Windows non è ancora stato provato: controllalo prima di un evento.

---

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video). QALO Lab+ e QALO Rete non sono prodotti di Vizrt NDI AB e non ne hanno la sponsorizzazione. Le condizioni sono nella [licenza](../LICENZA.md#qalo-rete-e-la-libreria-ndi).
