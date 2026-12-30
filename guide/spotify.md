# Guida a QALO Spotify

Con questo plug-in i brani di Spotify diventano cue nella scaletta di QALO Lab+, per l'**ascolto personale**.

È un plug-in indipendente: non è un prodotto di Spotify, non è affiliato a Spotify e non ne ha l'approvazione.

[▶ Guarda il video](../../../releases/download/v0.3.5/QALO-Spotify-video.mp4) (1:11, brani inventati)

## Prima di iniziare: le condizioni

- **Solo uso personale e non commerciale.** Le [regole di Spotify](https://developer.spotify.com/policy) non permettono di suonare i brani in pubblico, quindi nemmeno prima, durante o dopo uno spettacolo. Per il pubblico usa brani di cui hai i diritti.
- **Niente mix e niente video.** I brani non si possono sovrapporre ad altro audio né sincronizzare con video o mapping.
- **Account e chiave tuoi.** Servono Spotify Premium e una chiave personale. Non darla ad altri e non usare quella di un altro.
- **Internet sempre attivo e stabile.** Se cade la connessione, la musica si ferma. I brani non si scaricano.

Il plug-in chiede di accettare queste condizioni al primo avvio.

![Le condizioni da accettare](../immagini/spotify-condizioni.png)

## Che cosa serve

- QALO Lab+ 0.3.5 o successivo
- Uno di questi computer:
  - Mac con chip Apple e macOS 13 o più recente
  - PC Windows a 64 bit con processore Intel o AMD (non ARM)
  - PC Linux x86_64 con PipeWire o PulseAudio. Su Linux il plug-in non è ancora stato provato con Spotify vero
- Spotify Premium
- **Soloist**, il lettore gratuito di Spotify. Non è incluso in QALO: ognuno lo scarica dal sito di Spotify

## Preparazione

1. Nel menu **Plug-in** scegli **Installa un plug-in…** e seleziona il file di QALO Spotify. Leggi e accetta le condizioni.
2. **Scarica Soloist.** Premi **Apri la pagina di Spotify** e scarica la versione per il tuo computer (su Linux "x86_64 Linux"). Non aprire il file: torna in QALO e premi **Scegli il file…**
3. **Crea la chiave.** Premi **Crea la chiave**, accedi con il tuo account Premium, genera la chiave e incollala in QALO.
4. **Abbina QALO.** Apri l'app Spotify su un telefono o computer nella stessa rete e fai partire un brano. Nell'elenco dei dispositivi scegli **QALO Lab+**. Di solito si fa una volta sola.

## Aggiungere i brani

1. Premi **Spotify** nella finestra principale.
2. Incolla il link di un brano, un album o una playlist e premi **Aggiungi**. Ogni brano diventa una cue.

Le cue Spotify sono viola, con la scritta **STREAMING**.

![Una playlist divisa in cue](../immagini/spotify-scaletta.png)

## Come si comportano

- Hanno solo play, pausa e stop: niente volume, dissolvenze o plug-in audio.
- Quando parte una cue Spotify le altre cue audio e video si fermano, e viceversa.
- **Sostituisci con file…** mette al suo posto un file tuo. È facoltativo.
- **Apri in Spotify** mostra il brano nell'app.
- Le playlist lunghe si fermano a 500 brani. Dopo averne aggiunta una, controlla che ci siano tutti.

## Ogni 90 giorni

Ogni versione di Soloist smette di funzionare 90 giorni dopo la sua creazione. QALO avvisa prima: scarica la versione nuova dalla pagina di Spotify e sceglila di nuovo. Scade il programma, non la chiave.

## I tuoi dati

Chiave e accesso restano sul tuo computer: Aloservice non li riceve. Per cancellarli premi **Scollega Spotify…**

## Se la musica continua dopo la chiusura

Può succedere se QALO viene chiuso a forza. Riapri QALO e poi il plug-in dal menu **Plug-in**: la musica si ferma.

---

Spotify è un marchio di Spotify AB.
