# Ausweis-Erkennung – Test

Testseite für die iPad-Anmeldung des Kompass Therapiezentrums.
Erkennt e-card (eine Seite genügt), europäische Krankenversicherungskarten aller Länder, Reisepässe, Personalausweise und Aufenthaltstitel weltweit (maschinenlesbare Zone), EU-Führerscheine, edu.card, Studierenden-, Mitarbeiter-, Pensionisten-, Senioren- und Mitgliedsausweise, Bankkarten (IBAN) – auch mehrere Karten hintereinander, ohne Tastendruck.

Ablauf: Karte wird im Bild gefunden, perspektivisch entzerrt, unscharfe Bilder werden übersprungen. Drei Lesemodelle laufen gleichzeitig (Deutsch, alle lateinischen Sonderzeichen, maschinenlesbare Zeile). Grün nur, wenn Vor- und Nachname mehrfach und widerspruchsfrei gelesen bzw. über Prüfziffern bestätigt sind; sonst gelb („bitte prüfen“). Die schärfsten Aufnahmen werden gepuffert und bei Bedarf gründlich nachgelesen.

Die Erkennung läuft vollständig im Browser des Geräts. Es werden keine Daten gespeichert oder übertragen.

Verwendet:
- [Tesseract.js](https://github.com/naptha/tesseract.js) und tesseract.js-core – Apache-2.0
- Tesseract-Sprachdaten „deu“ – Apache-2.0
- Tesseract-Schriftmodell „Latin“ aus tesseract-ocr/tessdata_fast (lang/lat.traineddata.gz, Wörterbuch entfernt) – Apache-2.0, siehe LICENSE-latin-model.txt
- MRZ-Erkennungsmodell (lang/mrz.traineddata.gz) von DoubangoTelecom/tesseractMRZ – BSD-3-Clause, Copyright (c) 2019 DoubangoTelecom, siehe LICENSE-mrz-model.txt
- IBM Plex Sans – SIL Open Font License 1.1
- Vornamenliste (names.txt) abgeleitet aus „nam_dict.txt“ von Jörg Michael (über das Paket gender-guesser) – GNU Free Documentation License 1.2
