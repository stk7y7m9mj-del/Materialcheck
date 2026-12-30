# Materialcheck (statische Webapp)

## Start
Dateien gemeinsam in einem Verzeichnis ablegen. Lokal z. B. `python3 -m http.server 8000` ausführen und die angezeigte localhost-Adresse öffnen. Alternativ Dateien in ein öffentliches GitHub-Repository legen und GitHub Pages für den Root-Ordner aktivieren.

## Daten
`materialliste.json` enthält `gegenstaende[]`, je `id`, `name`, `container[]`; jeder Container hat `id`, `name`, `artikel[]`; jeder Artikel `id`, `name`, `soll` (nichtnegative ganze Zahl). Die Beispieldaten sind **keine reale medizinische Packliste** und müssen durch autorisierte Soll-Listen ersetzt werden. IDs je Gegenstand/Container eindeutig halten.

## Datenschutz / Verhalten
Keine persönlichen Daten oder Empfängeradresse im Repository. Keine Serverübermittlung der Ist-Mengen, kein Browser-Speicher. CSV wird lokal heruntergeladen. `mailto:` öffnet den konfigurierten Mailclient, wenn vorhanden; der Nutzer ergänzt den Empfänger und versendet selbst. Große Fehlbestandslisten können die Längenbegrenzung von mailto-Links überschreiten: CSV als Alternative verwenden.

## Spätere externe JSON-Quelle
In `app.js` die URL in `fetch('./materialliste.json')` durch eine konfigurierte HTTPS-Adresse ersetzen. Bei anderem Ursprung muss der Datenserver CORS zulassen. Keine geheimen Zugangsdaten im Frontend ablegen.
