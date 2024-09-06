## Installazione del server locale di stampa in Windows
1. [Scarica](https://github.com/delivery-pro/delivery-pro-wiki/raw/main/DeliveryPro_Server_Stampa_Installer.exe) e apri il file `DeliveryPro_Server_Stampa_Installer.exe`.

2. Nella finestra che si aprirà clicca su `Install` e attendi la fine del processo di installazione, poi clicca su `Close`.

3. Per verificare che l'installazione è andata a buon fine, clicca sul collegamento a `DeliveryPro Server Stampa` presente nel menu Start oppure clicca su [questo link](http://localhost:8000): dovrebbe aprirsi una scheda del browser che mostra il server in esecuzione.

## Utilizzo dell'applicazione web
In ogni momento puoi recarti nelle [impostazioni stampante](https://app.deliverypro.cloud/#/settings-printers) su DeliveryPro per aprire l'applicazione web del server locale di stampa:

- Clicca su `Printers` se vuoi vedere le stampanti salvate o se vuoi testare il funzionamento di una stampante (fai clic sull'icona della stampante per generare una comanda di prova).

- Clicca su `Add Printer` per aggiungere i dati della tua stampante (gli stessi dati dovranno poi essere presenti anche nelle [impostazioni stampante](https://app.deliverypro.cloud/#/settings-printers) su DeliveryPro): per la stampante consigliata si raccomanda di usare porta=9100 e characters_per_line=80.

**N.B.:** per il corretto funzionamento dell'applicazione web deve essere presente almeno una stampante salvata, perciò ti consigliamo di inserire sempre una nuova stampante prima di cancellarne una (in linea di massima ti basta creare una nuova stampante usando i dati della stampante di default già presente prestando attenzione a cambiare l'indirizzo IP).

## Risoluzione dei problemi
- Alcuni software anti-virus potrebbero spostare in quarantena determinati files necessari per la corretta esecuzione del server. Se ciò accade apri la sezione quarantena del tuo anti-virus e ripristina i files rilevati come minaccia prestando attenzione ad aggiungere l'eccezione.
- All'avvio del tuo computer potresti veder apparire e scomparire una finestra: vuol dire semplicemente che il server si sta avviando.
- Se riscontri dei malfunzionamenti, nella maggior parte dei casi puoi risolvere disinstallando il server di stampa e ripetendo l'installazione.

