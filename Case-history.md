# Case history

Casi reali raccolti durante lo sviluppo e le prove su PC Windows veri. I casi riguardanti PC di terzi sono anonimizzati: non compaiono nomi di computer, utenti o altri identificativi personali. Il metodo comune è semplice: **nessuna versione viene promossa a Latest senza una prova completa superata su un PC Windows vero, riavvio incluso**. I test automatici sono necessari, ma non sostituiscono quella prova.

## L'indirizzo IP statico che spariva
Un PC Windows con indirizzo IP statico, gateway e DNS impostati manualmente è stato usato per provare gli azzeramenti di rete. Tre versioni consecutive hanno fallito per cause diverse: indirizzo manuale non ripristinato dopo il reset; verifica che si fidava dello stato prima del riavvio; riapplicazione in conflitto con la rotta predefinita già presente. La correzione ha introdotto fotografia completa della configurazione manuale, rimozione preventiva delle rotte predefinite, riapplicazione incondizionata, verifica che richiede un indirizzo valido e controllo dopo il riavvio. La riprova completa è stata superata e solo allora la versione **0.5.6** è stata promossa a Latest.

## Il PC cliente compromesso
Un PC cliente presentava problemi di rete dopo una sessione di assistenza. L'analisi in sola lettura di operazioni pianificate, percorsi e date dei file ha mostrato una compromissione preesistente, con componenti contraffatti e meccanismi di persistenza attivi da settimane. Le operazioni anomale sono state disabilitate e al proprietario sono state indicate isolamento dalla rete, revoca delle sessioni, rotazione delle credenziali da un dispositivo pulito e reinstallazione pulita di Windows. Il caso ha portato a rendere più espliciti i rapporti: le operazioni pianificate sospette vengono nominate con percorso ed eseguibile, invece di essere soltanto contate.

## Il falso allarme sulla misura dopo il riavvio
La diagnosi segnalava come sospetta l'operazione pianificata usata dalla stessa app per misurare il PC dopo il riavvio. Il riconoscimento è stato ristretto a percorso, nome, comando e script del motore legittimo: un'imitazione con lo stesso nome ma percorso diverso continua a essere segnalata.

## La scheda di rete e il risparmio energetico
Un'azione impedisce a Windows di spegnere la scheda di rete per risparmiare energia, quando l'impostazione è attiva e il PC non è configurato come aziendale. La prova su PC vero ha mostrato che la fonte affidabile per decidere se proporre l'azione è l'impostazione di sistema. In caso di discordanza, la scheda non viene riavviata inutilmente.

## Lezioni
- Prima il recupero, poi la diagnosi alla radice.
- Un rapporto deve dichiarare anche fallimenti e valori da reinserire manualmente.
- Ogni difetto trovato su PC vero diventa un test automatico.
- Le versioni che non superano la riprova restano pre-release.

Il documento completo nel repository è [docs/case-history.md](https://github.com/Mivenner/vm-clearcheck/blob/main/docs/case-history.md).