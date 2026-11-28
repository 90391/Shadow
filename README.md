# StikDebug Map — funzioni di viaggio

Basato su StikDebug 3.2.2 (dal 28/11/2026; prima 3.1.11, copia in `vecchia-3.1.11`), con licenza AGPL-3.0 originale.
Dalla 3.2.2 la guida usa la sessione condivisa di StikDebug: la simulazione resta attiva anche se esci dalla schermata della mappa. Velocità, pausa e avanzamento stanno in uno stato condiviso (`DrivePlaybackState`), quindi Pausa, velocità e Stop funzionano anche da una schermata riaperta; se all'apertura resta un percorso che nessuna guida sta più seguendo, viene sbloccato e l'ultimo punto resta come posizione fissa. Si può preparare un percorso anche con una posizione fissa attiva: Play Route la sostituisce.
Il workflow va su `xcode-27` (immagine GitHub con Xcode 27.1), perché dalla 3.2.1 StikDebug richiede Xcode 27.

- Menu percorso → Scegli sulla mappa: due tocchi per partenza e arrivo.
- Menu percorso → Aggiungi tappe sulla mappa: fino a 12 punti in ordine, Annulla punto per correggere, Calcola per ottenere le strade tra le tappe.
- Velocità: cursore da 5 a 130 km/h, modificabile durante la guida.
- Pausa/Riprendi: mantiene la posizione raggiunta e riparte dallo stesso punto.
- Altro → Salva percorso; menu percorso → Percorsi salvati per riaprire o eliminare tragitti. Salvati localmente nell’app, con velocità e opzioni.
- Opzioni guida → Andata e ritorno: ripercorre lo stesso tracciato al contrario, senza ricalcolare i sensi unici. Impostare prima dell’avvio.
- Avanzamento: distanza percorsa, distanza rimanente, tempo attivo ed ETA alla velocità impostata; la pausa non conta nel tempo attivo.
- Opzioni guida → Ripristina GPS reale all’arrivo: se disattivato rimane all’ultimo punto; con ritorno attivo l’ultimo punto è la partenza.

Stop interrompe il viaggio e richiede il ripristino GPS. Se la connessione fallisce, un avviso richiede di controllare il collegamento e riprovare Stop. Il funzionamento in background resta soggetto ai limiti di iOS: durante i test mantenere l’app visibile. Dopo una sospensione non viene recuperato il tempo con un salto di posizione.

Il workflow compila un IPA non firmato per l’installazione tramite iloader. Non contiene credenziali Apple o file di abbinamento. Origine: https://github.com/StikDebug/StikDebug/tree/3.2.2

Le funzioni devono essere provate sul dispositivo dopo la compilazione; il successo del build non verifica la risposta GPS delle altre app.
