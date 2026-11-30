# Aktueller Stand (30.11.2026, nachmittags)

## Eingeplant in Metricool (jeweils + Instagram-Story am selben Tag)

| Termin | ID | Video | Hinweis |
|---|---|---|---|
| Mo 30.11. **18:00** (Story 20:00) | SD-05 | Ein Rechner, drei Bühnenmonitore | Nachholtermin für den verpassten Fr 27.11.; erst am Nachmittag fertig, daher 18:00 statt 10:00 |
| Di 01.12. 10:00 | NSM-01 | Internet auf der grünen Wiese | Auf Dominiks Hinweis komplett neu: Tausende Menschen, Mobilfunk überlastet → wir bauen vor Ort auf, Absprache mit Netzbetreibern, WLAN für Team & Gäste, Social-Media-Reichweite. Wichtiges Akquise-Video. |
| Fr 04.12. 10:00 | TD-04 | Spindelmutter für Bambu Lab H2D | Neu: Aufhänger „Heizbett hängt schief“. Material (iglidur) nur noch klein im Bild und in der Caption. |
| Di 08.12. 10:00 | NSM-13 | Internet weg? Die Kasse merkt es nicht. | Neu: „professioneller Ausfallschutz“ – kein Produktname (sonst richten Kunden es selbst ein) |
| Fr 11.12. 10:00 | SD-11 | Die Weihnachtsrede läuft zu lang | Redezeit-Ampel exakt wie in StageDisplay 1.3.5 |
| Di 15.12. 10:00 | NSM-08 | Repeater oder Access Point? | Zweimal überarbeitet: nicht „Funk vs. Kabel“ (Repeater gibt es auch mit LAN), sondern Position und Bauform (Steckdose unten/hinter Möbeln, selbst auf dem Schrank ungleichmäßig, AP für die Decke gebaut), lohnt sich schon im Einfamilienhaus, ein Kabel, mehrere APs = ein WLAN, getrennte Netze, Planung/Einbau/Fernwartung |

Vorlauf damit bis 15.12. (gut zwei Wochen).

## Für Claude Code: als Nächstes

1. **TD-10** „Weihnachten gerettet“ – Fr 18.12. (Stimme Ostfriesland)
2. **NSM-18** „Werbung im ganzen Heimnetz blocken“ – Di 22.12.
3. **SD-06** „5 Dinge auf jedem Bühnenmonitor“ – Mi 23.12.
4. **NSM-19** „Dein WLAN fährt mit in den Urlaub“ – Di 29.12. (optional Foto aus Dominiks Wohnwagen)
5. **SD-12** „StageDisplay 2026“ – Mi 30.12. – **Material nötig:** Dominiks Liste der Neuerungen 2026. Jetzt schon anfragen.

## Regeln aus dieser Runde (zusätzlich zu CLAUDE.md)

- **NetSecure.Media:** Name mit „Punkt“ sprechen, Slogan am Ende flüstern (`[whispers]`), siehe CLAUDE.md.
- **Realistischer darstellen**, wo es um echte Einsätze geht (Events, Läden): Szenen mit Menschen/Orten statt nur Symbolen. Event-Netze: immer „wir bauen vor Ort auf“, nicht „vorkonfiguriert übergeben“.
- **Produktvideos (TechnikDruck):** mit dem Problem/Symptom einsteigen, das der Kunde sieht. Materialnamen nicht sprechen, nur im Bild/der Caption.
- **Fakten vorsichtig formulieren** (keine Pauschalaussagen, keine erfundenen Produktnamen oder Zahlen).
- **Keine Produktnamen, die zum Selbermachen einladen** (Dominik, 30.11.): nicht „UniFi Gateway“, „UniFi 5G Backup“, „Travel Router“, „UniFi Protect“ … sondern die **Leistung** benennen, die wir einrichten („professioneller Ausfallschutz“, „Werbefilter fürs ganze Netz“, „Kameras ohne Cloud-Abo“). Betrifft beim Bauen u. a. NSM-18, NSM-19, NSM-03, NSM-05, NSM-10, NSM-15, NSM-17, NSM-14, NSM-22, NSM-24, NSM-25 – deren Plan-Texte nennen noch UniFi-Produkte und müssen umformuliert werden.
- **Keine falschen Pauschalaussagen** (z. B. „Dein Repeater halbiert dein WLAN“). Lieber den echten Unterschied erklären.
- **Erklär- und Vergleichsvideos erst inhaltlich abstimmen:** Unterschiede und Vorteile beider Seiten zuerst als Liste mit Dominik klären, dann Sprechertext und Video bauen. Access Points sind laut Dominik auch für Privatkunden mit kleinen Häusern interessant (Position an der Decke, Bauform).


## Technik beim Videobau (Dominiks Mac)

- Vorlagen: Ordner `~/ClaudeAI/Socal/<id>/` (z. B. `nsm01`, `sd05`, `td04`): `index.html` mit `renderAt(t)`, `tts_v4.py` (Eleven v4, Wortzeiten, `[whispers]`-Tag wird übersprungen), `render.js` (bricht bei fehlenden Schriften/Dateien ab), `make_fonts.py` (Schriften eingebettet).
- Kontaktabzug: `python3 ~/ClaudeAI/Socal/werkzeuge/kontaktabzug.py <video> <bild.png>`.
- Buchstabierte Kürzel (P-L-A …) richtet ElevenLabs falsch aus → Zeiten mit `silencedetect` prüfen.
- Lautheit: zweistufig `loudnorm` (I=-15, TP=-1.5), BT.709-Tags setzen.
