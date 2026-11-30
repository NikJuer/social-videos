# Aktueller Stand (30.11.2026, nachmittags)

## Eingeplant in Metricool (jeweils + Instagram-Story am selben Tag)

| Termin | ID | Video | Hinweis |
|---|---|---|---|
| Mo 30.11. **18:00** (Story 20:00) | SD-05 | Ein Rechner, drei Bühnenmonitore | Nachholtermin für den verpassten Fr 27.11.; erst am Nachmittag fertig, daher 18:00 statt 10:00 |
| Di 01.12. 10:00 | NSM-01 | Internet auf der grünen Wiese | Auf Dominiks Hinweis komplett neu: Tausende Menschen, Mobilfunk überlastet → wir bauen vor Ort auf, Absprache mit Netzbetreibern, WLAN für Team & Gäste, Social-Media-Reichweite. Wichtiges Akquise-Video. |
| Fr 04.12. 10:00 | TD-04 | Spindelmutter für Bambu Lab H2D | Neu: Aufhänger „Heizbett hängt schief“. Material (iglidur) nur noch klein im Bild und in der Caption. |
| Di 08.12. 10:00 | NSM-13 | Internet weg? Die Kasse merkt es nicht. | „UniFi 5G Backup“ ist kein Produktname → allgemein „5G-Backup von UniFi“ |
| Fr 11.12. 10:00 | SD-11 | Die Weihnachtsrede läuft zu lang | Redezeit-Ampel exakt wie in StageDisplay 1.3.5 |
| Di 15.12. 10:00 | NSM-08 | Warum Repeater bremsen | Hook als Frage, „viele Repeater“ statt pauschal; erklärt das Warum, grenzt sich von NSM-28 ab |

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

## Technik beim Videobau (Dominiks Mac)

- Vorlagen: Ordner `~/ClaudeAI/Socal/<id>/` (z. B. `nsm01`, `sd05`, `td04`): `index.html` mit `renderAt(t)`, `tts_v4.py` (Eleven v4, Wortzeiten, `[whispers]`-Tag wird übersprungen), `render.js` (bricht bei fehlenden Schriften/Dateien ab), `make_fonts.py` (Schriften eingebettet).
- Kontaktabzug: `python3 ~/ClaudeAI/Socal/werkzeuge/kontaktabzug.py <video> <bild.png>`.
- Buchstabierte Kürzel (P-L-A …) richtet ElevenLabs falsch aus → Zeiten mit `silencedetect` prüfen.
- Lautheit: zweistufig `loudnorm` (I=-15, TP=-1.5), BT.709-Tags setzen.
