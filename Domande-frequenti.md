# Domande frequenti

## VM ClearCheck è sicuro? Cosa fa esattamente?
Prima misura, poi propone. L'app analizza il PC, mostra un piano di azioni spiegate una per una e applica solo quelle confermate. Prima di modificare tenta di creare un punto di ripristino di Windows e alla fine produce un rapporto con azioni riuscite, fallite e modalità di annullamento. Non promette miracoli in un clic.

## Posso annullare le modifiche?
Sì, per le azioni reversibili. Ogni sessione è registrata nello Storico e può essere annullata interamente o per singola voce. Resta anche il punto di ripristino di Windows, se creato correttamente. Alcune azioni sono dichiarate non annullabili prima dell'applicazione.

## È un antivirus?
No. Non sostituisce l'antivirus e non rimuove malware. Il rapporto può segnalare operazioni pianificate sospette indicando nome, percorso e programma eseguito: sono indizi da far verificare con un antivirus aggiornato o da un tecnico.

## Perché Windows mostra un avviso SmartScreen?
Perché l'installer non ha ancora una firma digitale Authenticode riconosciuta da Microsoft. SmartScreen avvisa per programmi nuovi o poco diffusi, anche se legittimi. Scarica solo dal [sito](https://mivenner.github.io/vm-clearcheck-sito/) o dal [repository GitHub](https://github.com/Mivenner/vm-clearcheck). Maggiori dettagli in [[SmartScreen e firma]].

## I miei dati lasciano il PC?
No. Non c'è telemetria, account o invio automatico di dati. Analisi, rapporti e licenze restano sul PC. Le connessioni avvengono solo per azioni avviate dall'utente, come il controllo aggiornamenti e le prove di rete.

## Il PC tornerà come nuovo?
Dipende dalla causa della lentezza. Se il problema è software, spesso il miglioramento è misurabile. Se il disco è guasto o la memoria è insufficiente, nessuna ottimizzazione può sostituire l'intervento hardware. Il rapporto prima/dopo aiuta a distinguere i due casi.

## Funziona su Windows 10?
Sì, su Windows 10 versione 1809 o successiva e su Windows 11, a 64 bit. VM ClearCheck non sostituisce gli aggiornamenti di sicurezza Microsoft.

## Ho un indirizzo IP statico: rischio di restare senza rete?
Gli azzeramenti di rete sono proposti solo nel livello Tecnico. Prima dell'intervento l'app fotografa indirizzo, maschera, gateway e DNS impostati manualmente; dopo li riapplica e li verifica, ripetendo il controllo dopo il riavvio. Se qualcosa non torna, il rapporto dichiara l'errore e indica i valori da reinserire manualmente.

## Servono i diritti di amministratore?
L'app si avvia senza privilegi. Windows chiede il permesso UAC quando serve applicare o annullare modifiche, creare rapporti o importare una licenza.

## Quale versione devo scaricare?
Per l'uso normale scarica la [versione Latest](https://github.com/Mivenner/vm-clearcheck/releases/latest), attualmente la **0.5.6**. La **0.6.6** è in pre-release e in riprova su PC vero; le 0.6.0–0.6.5 sono superate e non vanno provate; non viene distribuita come aggiornamento automatico.

## Come contatto il supporto?
Consulta le FAQ e le indicazioni aggiornate sul [sito](https://mivenner.github.io/vm-clearcheck-sito/). L'indirizzo email di supporto definitivo sarà pubblicato sul sito quando il dominio sarà attivo; finché non è pubblicato, non usare indirizzi trovati altrove. Per una segnalazione tecnica allega, se possibile, il rapporto generato dall'app, dopo aver verificato che non contenga informazioni che non vuoi condividere.

## Dove segnalo un errore o propongo una funzione?
Usa le [segnalazioni del repository GitHub](https://github.com/Mivenner/vm-clearcheck/issues), evitando di pubblicare dati personali o rapporti completi non anonimizzati. Per condividere un rapporto senza dati personali, aprilo prima con l'[Analizzatore rapporti ClearCheck](https://mivenner.github.io/vm-clearcheck-report-analyzer/): lo legge solo nel tuo browser e prepara un riepilogo anonimizzato da incollare nella segnalazione. Non pubblicare il rapporto HTML completo.