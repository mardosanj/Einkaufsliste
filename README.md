# Eventlisten

Kleine, handyfreundliche Web-App für Event-Listen (z. B. Silvester → Frühstück, Abendessen, Allgemein, Kochgruppen …).
Eine einzige Datei (`index.html`), kein Server, keine Installation.

## Funktionen
- Events mit beliebig vielen Listen, Vorlagen (Silvester, Urlaub, Grillabend, Geburtstag, Camping)
- Einträge mit Titel, Menge, Kategorie – in mehrere Listen gleichzeitig kopierbar, jederzeit änderbar
- Wörterbuch mit ~600 Lebensmitteln und Reise-Sachen → Kategorie wird automatisch erkannt und gelernt
- Listen-Vorschlag beim Hinzufügen (z. B. „Tomaten“ → Frühstück, Abendessen)
- Einkaufsmodus: Listen zusammengeführt und nach Supermarkt-Gängen sortiert, Reihenfolge anpassbar
- CSV-Import (mit Vorlage) und CSV-Export, JSON-Backup

## Daten
Gespeichert im Browser (localStorage) – pro Gerät. Über ⋯ → „Backup speichern/laden“ zwischen Geräten übertragen.

## Hosting mit GitHub Pages
Settings → Pages → „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.
Nach ~1 Minute erreichbar unter `https://<benutzer>.github.io/Einkaufsliste/`.

Auf dem Handy: Seite öffnen → „Zum Home-Bildschirm hinzufügen“.

## CSV-Format
```
Liste;Titel;Menge;Kategorie
Frühstück;Brötchen;30 Stk;Brot & Backwaren
Abendessen;Tomaten;500 g;
;Küchenrolle;4 Rollen;
```
Leere Kategorie → automatisch, leere Liste → Vorschlag, unbekannte Liste → wird angelegt.
