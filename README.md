# Chiaroltre P7M Reader

**Vederci chiaro nel digitale.**

Lettore gratuito e portatile di file `.p7m` per Windows, sviluppato nell'ambito del progetto Chiaroltre.

## Disponibilità

La versione 0.4.0 beta è in fase di collaudo finale. Non è ancora disponibile una release pubblica. Quando sarà autorizzata, sarà possibile scaricarla dalla sezione [Releases](../../releases) di questo repository.

## Cosa permette di fare

- Aprire buste CMS/P7M con contenuto incorporato, nei formati supportati.
- Controllare l'integrità crittografica delle firme nei casi supportati, anche con più firmatari o buste annidate.
- Consultare i dati dichiarati dai certificati dei firmatari.
- Estrarre il documento quando i controlli previsti sono superati, senza aprirlo automaticamente.
- Esportare un rapporto testuale locale.

## Requisiti e utilizzo

Applicazione portatile per Windows con .NET Framework compatibile. Il collaudo iniziale è stato eseguito su Windows 10; la compatibilità con altri ambienti è ancora da verificare. Per il salvataggio protetto è richiesto un disco locale fisso NTFS.

Una volta disponibile una release pubblica: scaricare il relativo ZIP, confrontare l'impronta SHA-256 con quella pubblicata, eseguire una scansione antivirus aggiornata, estrarre il pacchetto e avviare il programma. **La versione 0.4.0 beta non è firmata con Authenticode.** Windows potrebbe mostrare avvisi relativi all'editore sconosciuto o bloccare l'avvio. Non aggirare i blocchi e non disabilitare SmartScreen o altre protezioni di Windows. L'impronta SHA-256 verifica la corrispondenza dei byte ma non sostituisce la firma del codice.

## Limiti importanti

Il controllo dell'integrità crittografica **non equivale alla verifica della validità giuridica della firma digitale**. Il lettore non accerta l'identità del firmatario, la qualificazione o attendibilità del certificato, la revoca, le marche temporali o la robustezza degli algoritmi. Per le verifiche con effetti legali utilizzare strumenti idonei.

Il formato e il nome del documento estratto non sono certificati. Il contrassegno di sicurezza di Windows non sostituisce un antivirus; non aprire allegati di provenienza non attendibile. Conservare sempre la busta P7M originale.

## Riservatezza

L'elaborazione dei documenti avviene in locale. Il lettore non richiede un account né prevede telemetria o caricamento dei documenti su un servizio remoto. Non allegare documenti personali o aziendali alle segnalazioni pubbliche.

## Distribuzione e segnalazioni

Questo repository è destinato alla documentazione e alle future release del prodotto, non alla pubblicazione del codice sorgente. La versione beta è gratuita per uso personale e professionale, anche aziendale, secondo le condizioni di utilizzo allegate al pacchetto. Il software gratuito non implica una licenza open source.

Per segnalare problemi, utilizzare la sezione Issues quando sarà disponibile, indicando versione del programma, versione di Windows e una descrizione riproducibile con dati dimostrativi.

Progetto Chiaroltre — [YouTube](https://www.youtube.com/@chiaroltre).
