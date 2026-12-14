# SmartScreen e firma

## Perché compare l'avviso?
Gli eseguibili di VM ClearCheck non sono ancora firmati con un certificato Authenticode riconosciuto da Microsoft. Per questo Windows SmartScreen può mostrare un avviso all'avvio dell'installer o del programma, soprattutto finché il file è nuovo o poco diffuso. L'avviso non significa automaticamente che il file sia dannoso, ma non va ignorato alla leggera.

## Come verificare la provenienza
1. Scarica solo dal [sito ufficiale](https://mivenner.github.io/vm-clearcheck-sito/) o dalle [release GitHub](https://github.com/Mivenner/vm-clearcheck/releases).
2. Per l'uso normale scegli la [versione Latest](https://github.com/Mivenner/vm-clearcheck/releases/latest), attualmente la **0.5.6**.
3. Controlla che nome e versione del file corrispondano alla release scelta.
4. Se il file arriva da un altro sito, da un messaggio o da una copia non verificabile, non avviarlo: scaricalo di nuovo dalla fonte ufficiale.
5. Il codice sorgente è pubblico nel [repository](https://github.com/Mivenner/vm-clearcheck) con licenza MIT.

## Stato della firma
La firma digitale è **in preparazione**. Non viene promessa una data e, finché non sarà attiva e verificabile nelle proprietà del file, l'avviso SmartScreen continuerà a essere dichiarato apertamente nella documentazione e sul sito. La firma dell'aggiornamento interno dell'app, quando presente, è un meccanismo distinto dalla firma Authenticode riconosciuta da Windows.

## Controllo intelligente delle app
Su alcuni PC Windows il Controllo intelligente delle app può bloccare programmi non firmati o senza reputazione sufficiente. VM ClearCheck non chiede di disattivare protezioni di Windows per funzionare. Se il blocco impedisce l'installazione, conserva il rapporto o la schermata dell'errore e verifica prima provenienza e versione del file.