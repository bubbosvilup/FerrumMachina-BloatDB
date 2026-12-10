# BloatDB schema 1

UTF-8 JSON, massimo 4 MiB, massimo 5000 voci. Radice: format, schema, version, entries. `version` è la versione del contenuto. Consultare schema.json per tipi, enumerazioni e limiti. Nessun campo extra, nessuna chiave JSON duplicata.

## Identificazione

ID globalmente univoci e stabili. Confronti esatti, case-insensitive, dopo trim degli spazi esterni. Nessun regex, wildcard, substring o comando proveniente dal database. AppX: nome del pacchetto esatto (non PackageFullName versionato). Desktop: nome DisplayName esatto AND Publisher esatto; entrambi obbligatori per il match desktop. Gli alias sono elencati esplicitamente; non inferire il publisher. Le liste di alias desktop e publisher sono combinazioni ammesse: separare le voci se tale combinazione non è sicura.

## Ambito

os_versions obbligatorio (10/11). manufacturers, families, models: array vuoto significa nessun vincolo per quella dimensione; altrimenti almeno un valore deve corrispondere. Tutte le dimensioni sono in AND. Modello/famiglia richiedono un produttore esplicito; modello o famiglia sconosciuti non soddisfano vincoli specifici. Normalizzazione produttore e famiglia tramite mapping locale documentato, non da regex remoti. Nessun invio di inventario o identificativi al server.

## Classificazione

promotion e optional_app possono essere consigliate; oem_utility, security_trial, windows_integration, hardware_utility devono essere manuali. recommended è solo un suggerimento: il client decide localmente e richiede conferma. warning descrive effetti collaterali; reason e sources documentano l'identità e la motivazione. I componenti protetti localmente prevalgono sempre. In caso di regole sovrapposte, avvisi combinati e preselezione solo se tutte le regole applicabili la consentono; nessuna duplicazione del candidato.

## Distribuzione

Il client scarica esclusivamente database.json dal percorso HTTPS fisso della repository pubblica, senza token, con consenso, timeout e limite dimensionale effettivo. Validare interamente il contenuto, inclusi ID univoci, ambiti e tipi; in caso di errore usare il fallback incorporato. Non scaricare né eseguire script. Nessun URL o campo remoto utilizzato per avviare processi o costruire argomenti. Le fonti sono riferimenti documentali, non endpoint da interrogare durante la scansione. Disinstallazione tramite identità installate localmente e controlli locali.

## Manutenzione

I file sotto Database/ hanno la stessa radice; database.json è l'unione delle entries, ordinata per id, con versione di release comune. Validare anche l'unione e pubblicare tutti i file in un singolo commit. File vuoti sono validi; nessun dato fittizio di esempio nel database operativo. Le evidenze di un modello non provano che tutte le macchine di quel modello abbiano le stesse app.
