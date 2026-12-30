# Installazione

QALO Lab+ non ha ancora i certificati di Apple e Microsoft. Per questo al primo avvio compare un avviso, anche se il file è integro. Scarica il programma solo dalla pagina [Releases](../../releases) di questo progetto.

## Mac

Serve un Mac con chip Apple (M1 o successivo) e macOS 13 o più recente.

1. Apri il file .dmg e trascina **QALO Lab+** nella cartella **Applicazioni**.
2. Apri il programma con un doppio clic. Compare un avviso: chiudilo **senza** spostare il programma nel Cestino.
3. Vai in **Impostazioni di Sistema > Privacy e sicurezza** e scorri in basso.
4. Accanto al nome QALO Lab+ premi **Apri comunque** e conferma.

Dalla volta dopo si apre normalmente.

Per gli ingressi dal vivo il Mac chiede il permesso di usare la telecamera. Per finestre e schermi attiva QALO Lab+ in **Privacy e sicurezza > Registrazione schermo**, poi riapri il programma.

## Windows

Serve Windows 10 o 11 a 64 bit. Non serve la password di amministratore.

1. Estrai lo zip e apri il file .exe che contiene.
2. Se compare **PC protetto da Windows**, premi **Ulteriori informazioni** e poi **Esegui comunque**.
3. Segui l'installazione, che dura circa un minuto.

Per toglierlo usa **Impostazioni > App**, come per gli altri programmi.

## Controllare il file scaricato (facoltativo)

Il codice del tuo file deve essere uguale a quello in [SHA256SUMS.txt](SHA256SUMS.txt).

- Mac, nel Terminale: `shasum -a 256 ~/Downloads/QALO-Lab-0.3.2-Mac.dmg`
- Windows, in PowerShell: `Get-FileHash "$HOME\Downloads\QALO-Lab-0.3.2-Windows.zip"`

## Primi passi

Trascina i file audio, video o immagini nella lista. **Spazio** = GO, **Esc** = ferma tutto.

Per passare un progetto a un altro computer usa **Esporta zip con tutti i file**, estrai lo zip e apri il file .qalo.
