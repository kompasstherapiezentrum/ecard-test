# Ausweis-Erkennung – Test

Testseite für die iPad-Anmeldung des Kompass Therapiezentrums.
Erkennt e-card (eine Seite genügt), europäische Krankenversicherungskarten aller Länder, Reisepässe, Personalausweise und Aufenthaltstitel weltweit (maschinenlesbare Zone), EU-Führerscheine, edu.card, Studierenden-, Mitarbeiter-, Pensionisten-, Senioren- und Mitgliedsausweise, Bankkarten (IBAN) – auch mehrere Karten hintereinander, ohne Tastendruck.

Ablauf: Karte wird im ganzen Kamerabild gefunden (auch klein, weiter weg, schräg, gedreht, verkehrt herum oder mit fehlender/abgebrochener Ecke – Kanten aus Helligkeit und Farbe, fehlende Ecken werden aus den Seitenlinien ergänzt), perspektivisch entzerrt, unscharfe Bilder werden übersprungen. Volle Kameraauflösung (bis 4K). Vier Lesemodelle: A Deutsch, B Latein schnell (alle Sonderzeichen), C maschinenlesbare Zeile, D Latein genau (lädt im Hintergrund, liest die Namenszeilen gegen). Ein Name gilt als sicher (grün), wenn er in mindestens zwei ausreichend großen, scharfen Bildern gleich gelesen wurde, mindestens zwei von drei Lesemodellen dieselben Buchstaben sehen, das genaue Modell D nicht widerspricht, Sonderzeichen bestätigt sind und kein Widerspruch besteht; sonst gelb („bitte prüfen“). e-card wird an Schriftzug, Kartenfolgenummer, Serviceline oder 1450 erkannt – auch wenn die SV-Nummer die Prüfziffer nicht besteht (dann gelb, „Prüfziffer stimmt nicht“). Analyse-Ansicht: Kartenrand, Ecken, gelesene Wörter und erkannte Felder werden live im Kamerabild markiert, darunter eine Prüfliste. Bei mehreren Karten derselben Person wird der Name über alle Karten gemeinsam entschieden. Die schärfsten Aufnahmen werden gepuffert und bei Bedarf gründlich nachgelesen.

Die Erkennung läuft vollständig im Browser des Geräts. Es werden keine Daten gespeichert oder übertragen.

Verwendet:
- [Tesseract.js](https://github.com/naptha/tesseract.js) und tesseract.js-core – Apache-2.0
- Tesseract-Sprachdaten „deu“ – Apache-2.0
- Tesseract-Schriftmodell „Latin“ aus tesseract-ocr/tessdata_fast (lang/lat.traineddata.gz, Wörterbuch entfernt) – Apache-2.0, siehe LICENSE-latin-model.txt
- Tesseract-Schriftmodell „Latin“ aus tesseract-ocr/tessdata_best (lang/latb.traineddata.gz, Wörterbuch entfernt) – Apache-2.0, siehe LICENSE-latin-model.txt
- MRZ-Erkennungsmodell (lang/mrz.traineddata.gz) von DoubangoTelecom/tesseractMRZ – BSD-3-Clause, Copyright (c) 2019 DoubangoTelecom, siehe LICENSE-mrz-model.txt
- IBM Plex Sans – SIL Open Font License 1.1
- Vornamenliste mit Häufigkeit (names.txt) abgeleitet aus „nam_dict.txt“ von Jörg Michael (über das Paket gender-guesser) – GNU Free Documentation License 1.2
