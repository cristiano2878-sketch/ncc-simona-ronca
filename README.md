# Foglio di servizio NCC - Simona Ronca

Progetto Android che racchiude l'applicazione HTML in una WebView locale: funziona senza connessione Internet.

## Dati già impostati
- Intestataria: Simona Ronca
- Sede: Poppi (AR)
- Autorizzazione: n. 5
- Veicolo/targa preimpostato: GE014JA
- Nome app Android: NCC Simona Ronca

## Funzioni
- Nuovo foglio di servizio e archivio
- Autista, cliente, telefono, partenza/destinazione, orari, chilometri, importo, passeggeri e note
- Numerazione progressiva automatica dei nuovi servizi
- Modifica ed eliminazione
- Ricerca, totale importi e backup JSON
- Salvataggio locale sul telefono e uso offline

## Come ottenere l'APK
Questo archivio contiene il progetto Android, non un APK già compilato. Per generare l'APK senza installare Android Studio sul PC:

1. Crea un repository GitHub e carica il contenuto di questa cartella (tutti i file, compresa la cartella nascosta `.github`).
2. Apri la scheda **Actions** del repository.
3. Avvia **Build APK Android** (oppure attendi il completamento automatico dopo il push).
4. Apri l'esecuzione completata e scarica l'artefatto **NCC-Simona-Ronca-APK**.
5. Estrai lo ZIP dell'artefatto e installa `app-debug.apk` sul telefono Android. Se richiesto, autorizza l'installazione da quella sorgente.

L'APK generato è una build debug firmata automaticamente per l'installazione e il collaudo. Per pubblicazione sul Play Store serve una build release firmata con una chiave personale.
