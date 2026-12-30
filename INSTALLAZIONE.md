# Installazione

QALO Lab+ non ha ancora i certificati di Apple e Microsoft. Per questo al primo avvio Mac e Windows mostrano un avviso, anche se il file è integro. Scarica il programma solo dalla pagina [Releases](../../releases) di questo progetto.

## Mac

Serve un Mac con chip Apple (M1 o successivo) e macOS 13 o più recente.

1. Apri il file .dmg e trascina **QALO Lab+** nella cartella **Applicazioni**.
2. Apri il programma con un doppio clic. Compare un avviso: chiudilo **senza** spostare il programma nel Cestino.
3. Vai in **Impostazioni di Sistema > Privacy e sicurezza** e scorri in basso.
4. Accanto al nome QALO Lab+ premi **Apri comunque** e conferma.

Dalla volta dopo si apre normalmente.

Per gli ingressi dal vivo il Mac chiede il permesso di usare la telecamera. Per finestre e schermi attiva QALO Lab+ in **Privacy e sicurezza > Registrazione schermo**, poi riapri il programma.

Con il plug-in QALO Rete il Mac chiede anche di cercare dispositivi nella **rete locale**: consentilo.

## Windows

Serve Windows 10 o 11 a 64 bit. Non serve la password di amministratore.

1. Estrai lo zip e apri il file .exe che contiene.
2. Se compare **PC protetto da Windows**, premi **Ulteriori informazioni** e poi **Esegui comunque**.
3. Segui l'installazione, che dura circa un minuto.

Con il plug-in QALO Rete Windows può chiedere il permesso per il firewall: consentilo per la rete che usi.

Per togliere QALO usa **Impostazioni > App**, come per gli altri programmi.

## Linux

Serve un PC a 64 bit (x64) con Ubuntu 22.04, Debian 12, Linux Mint 21 o versioni più recenti.

1. Scarica il file .deb, aprilo con un doppio clic e premi **Installa**.
2. Se il doppio clic non funziona, apri il Terminale nella cartella del file e scrivi:

   ```
   sudo apt install ./QALO-Lab-0.3.5-Linux.deb
   ```
3. Apri **QALO Lab+** dal menu delle applicazioni.

Per toglierlo scrivi `sudo apt remove qalo-lab`.

Finestre e schermi fra gli ingressi dal vivo possono non comparire con Wayland. In quel caso esci e, nella schermata di accesso, scegli la sessione **Xorg**.

La versione Linux è la prima: finora è stata provata su Ubuntu 24.04 in un ambiente virtuale, senza schede audio, proiettori, telecamere e Stream Deck veri. Prova il tuo impianto prima di usarla in uno spettacolo.

## Aggiornare dalla 0.3.2

Chiudi QALO Lab+ e installa la versione nuova sopra quella vecchia. I progetti salvati restano dove sono. Prima di aggiornare a ridosso di uno spettacolo, tieni una copia del progetto con **Esporta zip con tutti i file**.

## Plug-in

1. Scarica il file `.qaloplugin` dalla pagina [Releases](../../releases). Non serve aprirlo.
2. In QALO Lab+ apri il menu **Plug-in** e scegli **Installa un plug-in…**

Le guide: [QALO Scan](guide/qalo-scan.md), [QALO Rete](guide/qalo-rete.md), [QALO Spotify](guide/spotify.md).

## Controllare il file scaricato (facoltativo)

Il codice del tuo file deve essere uguale a quello in [SHA256SUMS.txt](SHA256SUMS.txt).

- Mac, nel Terminale: `shasum -a 256 ~/Downloads/QALO-Lab-0.3.5-Mac.dmg`
- Windows, in PowerShell: `Get-FileHash "$HOME\Downloads\QALO-Lab-0.3.5-Windows.zip"`
- Linux, nel Terminale: `sha256sum ~/Scaricati/QALO-Lab-0.3.5-Linux.deb`

## Primi passi

Trascina i file audio, video o immagini nella lista. **Spazio** = GO, **Esc** = ferma tutto.

Per passare un progetto a un altro computer usa **Esporta zip con tutti i file**, estrai lo zip e apri il file .qalo.

Il resto è nella [guida all'uso](guide/uso.md).
