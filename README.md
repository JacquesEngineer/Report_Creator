# Inspectie Studio v7

Nederlandstalige, statische checksheetbouwer voor GitHub Pages. Geen buildstap, server of database nodig.

## Belangrijk

De toepassing gebruikt geen automatisch gegenereerd `.xlsx`-sjabloon meer. Microsoft Excel kan programmatisch gegenereerde werkmappen soms repareren. Gebruik daarom het meegeleverde `templates/checksheet-sjabloon.csv`:

1. Open het CSV-bestand in Microsoft Excel.
2. Voeg rijen toe of wijzig de inhoud.
3. Kies **Opslaan als → CSV UTF-8 (door komma's gescheiden)**. De importeur ondersteunt zowel puntkomma's als komma's.
4. Importeer het bestand in Inspectie Studio.

U kunt de checklist ook volledig in de visuele editor maken, zonder Excel.

## GitHub Pages

1. Kopieer alle bestanden naar de hoofdmap van uw repository.
2. Commit en push naar `main`.
3. Open **Settings → Pages**.
4. Kies **Deploy from a branch**, `main`, `/ (root)`.

## Functies

- Visuele sectie- en controlepunteneditor
- Lokaal project opslaan, openen en verwijderen
- JSON-back-up import/export
- CSV-import/export voor Microsoft Excel
- Klantlogo, titel, kleuren en locatie
- Live voorbeeld
- Zelfstandig checksheet-HTML exporteren
- Mobiele camera en fotokeuze
- Automatisch lokaal opslaan van inspectievoortgang
- Inspectieback-up downloaden en openen
- Afdrukken / PDF

## Browser/camera note
Tablet camera capture requires the exported HTML to be opened from GitHub Pages or another HTTPS website. Opening directly inside a ZIP is not supported.
