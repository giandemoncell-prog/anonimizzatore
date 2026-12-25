# Anonimizzatore General Purpose v1.2.4

Versione di sicurezza: chiude alcuni casi in cui dati personali potevano restare nei documenti anonimizzati. **Aggiornamento consigliato a tutti.**

## Sicurezza: documenti Word

- **I campi dei moduli vengono anonimizzati.** Il testo scritto nei campi compilabili di Word (controlli contenuto, frequenti nei moduli scolastici e sanitari) non veniva letto: restava in chiaro nel documento prodotto e non arrivava né alle regole né al modello AI.
- **Immagini, grafici e SmartArt vengono tolti davvero.** Dalla v1.2.3 le immagini sparivano dalla pagina, ma il file (per esempio una firma o una foto) restava dentro il `.docx`. Lo stesso accadeva per grafici e SmartArt, il cui testo non veniva mai letto.
- **Link e proprietà del file ripuliti.** Gli indirizzi dei link `mailto:` e le proprietà come "Azienda" o "Responsabile" restavano nascosti nel file.
- **Dati spezzati da una tabulazione.** Un numero di telefono separato da una tabulazione (per esempio "333⇥1234567") veniva riconosciuto ma poteva restare in chiaro nella copia formattata.
- **Controllo finale sul file prodotto.** Prima di salvare, il programma rilegge il documento scritto e verifica che non contenga più nessuno dei dati trovati. Se ne resta anche uno, usa l'output semplice, che è sempre sicuro.

## Correzioni

- **Pagine HTML vuote.** Il testo di una pagina HTML dopo un `<meta charset>`, cioè quasi tutta la pagina, veniva scartato e il file anonimizzato risultava vuoto.
- **Risposte AI incomplete non vengono più salvate.** Se il modello si interrompe, supera il limite di lunghezza, risponde vuoto o la connessione cade, il programma mostra un errore chiaro invece di salvare un documento incompleto. I testi senza a capo molto lunghi vengono divisi correttamente.
- **La prima riga del documento non viene più cancellata.** Righe come "Di seguito gli obiettivi…" o "Certosa di Pavia" venivano scambiate per la frase introduttiva del modello ("Certo, ecco il testo…") e tolte.
- **Elaborazione di una cartella (interfaccia grafica).** Il file mapping di ogni documento conteneva anche i dati dei documenti elaborati prima. Ora ogni mapping contiene solo i dati del proprio file.
- **Lettere accentate.** I file `.txt`, `.csv`, `.html` e `.json` salvati da Blocco note o Excel (codifica Windows) perdevano le accentate: "Nicolò" diventava "Nicol�".
- **CSV con punto e virgola.** I CSV di Excel in italiano (separati da `;`) vengono divisi in colonne.
- **File XML.** Vengono letti anche gli attributi (`<paziente nome="…"/>`), dove spesso si trovano i dati.
- **Messaggi più chiari** per i `.msg` di Outlook in formato binario e per i `.docx` danneggiati o rinominati.
- **Ripristino dei documenti Word.** La de-anonimizzazione copre anche le intestazioni di prima pagina e delle pagine pari e le caselle di testo, e non duplica più il testo dei link.
- **Interfaccia web.** Il documento originale caricato e la mapping caricata per il ripristino vengono cancellati appena finita l'elaborazione. Restano solo i file da scaricare. Il titolo delle pagine HTML prodotte non contiene più il nome del file originale.

## Come aggiornare

Scarica l'installer o lo ZIP allegato e installalo sopra la versione precedente. Se hai modificato i profili YAML, conserva una copia dei tuoi file prima di aggiornare.

Se usi l'interfaccia web, la cartella `outputs/` può contenere documenti di sessioni precedenti: controllala e cancella ciò che non ti serve.

---

Domande, segnalazioni o richieste di nuovi formati e profili: **giandemoncell@gmail.com**
