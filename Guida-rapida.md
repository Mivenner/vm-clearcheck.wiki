# Guida rapida

## Requisiti

- Windows 10 versione 1809 o successiva, oppure Windows 11.
- Sistema a 64 bit (x64).
- WebView2, già presente in Windows 11 e nei Windows 10 aggiornati. Se manca, l'installer può scaricarlo da Microsoft.
- Diritti di amministratore quando servono per applicare o annullare modifiche, creare rapporti o importare una licenza.

## 1. Scarica la versione stabile

Apri la [release Latest](https://github.com/Mivenner/vm-clearcheck/releases/latest) e scarica l'installer consigliato per l'uso normale, oppure lo zip portatile utile su chiavetta. La versione stabile attuale è la **0.5.6**. La **0.6.3** è una pre-release in riprova: non è la versione Latest e va installata manualmente solo se si vuole partecipare alla prova.

## 2. Installa o avvia la versione portatile

L'installer richiede i diritti di amministratore e installa il programma per tutti gli utenti del PC. Nella versione portatile, eseguibile, cartella motore, file portatile e LEGGIMI.txt devono restare insieme nella stessa cartella. Gli eseguibili non sono ancora firmati con un certificato Authenticode riconosciuto: Windows SmartScreen può mostrare un avviso. Leggi [[SmartScreen e firma]] prima di proseguire e scarica solo dalle pagine ufficiali.

## 3. Misura e leggi il piano

Avvia VM ClearCheck e segui il percorso guidato. L'app misura il PC e propone un piano con azioni spiegate una per una. Controlla quali azioni sono selezionate, quali sono reversibili, se serve il riavvio e se Windows chiederà i diritti di amministratore tramite UAC.

## 4. Conferma solo ciò che vuoi applicare

Nessuna modifica viene applicata senza conferma. Prima della prima modifica l'app tenta di creare un punto di ripristino di Windows. Se Windows non lo consente, l'app lo dichiara; l'annullamento dallo Storico resta disponibile per le azioni reversibili.

## 5. Riavvia se richiesto e leggi il rapporto

Alcune modifiche richiedono il riavvio. Dopo il riavvio l'app può completare la misura «dopo» e mostrare il confronto. Il rapporto finale indica cosa è stato fatto, cosa è fallito o è stato saltato, punteggio e misure prima/dopo e come annullare le azioni reversibili.

## 6. Annulla dallo Storico

Dallo **Storico** puoi annullare una singola azione reversibile o un'intera sessione, dopo conferma. Le azioni dichiarate non annullabili, come alcune pulizie, disinstallazioni e azzeramenti di rete, non possono essere ripristinate dallo Storico.

Vedi anche [[Domande frequenti]] e [[Livelli e licenze]].