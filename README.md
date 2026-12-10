# Ausweis-Erkennung – Test

Testseite für die iPad-Anmeldung des Kompass Therapiezentrums.
Erkennt e-card (beide Seiten), europäische Krankenversicherungskarten aller Länder, Reisepässe, Personalausweise und Aufenthaltstitel weltweit (maschinenlesbare Zone), EU-Führerscheine, edu.card und weitere Ausweise – auch mehrere Karten hintereinander.

Die Erkennung läuft vollständig im Browser des Geräts. Es werden keine Daten gespeichert oder übertragen.

Verwendet:
- [Tesseract.js](https://github.com/naptha/tesseract.js) und tesseract.js-core – Apache-2.0
- Tesseract-Sprachdaten „deu“ – Apache-2.0
- IBM Plex Sans – SIL Open Font License 1.1
- Vornamenliste (names.txt) abgeleitet aus „nam_dict.txt“ von Jörg Michael (über das Paket gender-guesser) – GNU Free Documentation License 1.2
