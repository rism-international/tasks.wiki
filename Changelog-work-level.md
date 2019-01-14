### 2019-01
* added chronological term ("Entstehungszeit") in 548
* added people relationship in 700
* added relationship to liturgical feast in 747
* added work to work relationship in 930
* reorganized remark field in 680

Offen sind folgende Punkte:
- original clef: im Marc-Standard gibt es kein analoges Feld in 031. Vorschlag: Anmerkung im Bmerkungsfeld zum Musikincipit
- original text incipit: während der Marc-Standard in 031$t sogar die Angabe des vorliegenden Textes vorsieht, soll laut RISM-Richtlinien standardisiert werden. Vorschlag: Eingabe des Vorlage-Textes in 031$t
- Angabe weitere Gelegeinheitsdaten: bisher wird mit Liturgischen Festen verknüpft, dazu ist die Trennung von "sakralen" bzw. "sekularen" Events inhaltlich kritisch. Vorschlag: Eingabe von Gelegenheitsdaten in Liturgischen Festen, Umbenennung des Normbestandes von "Liturgical Feasts" zu "Events"
- Verlinkung zu Aufnahmen (eventuell 856): hier könnte über URL auf eine externe ID einer Aufnahme gelinkt werden. Es sollte nur geklärt werden, welche offene standardisierte Datenbank dafür in Frage kommt.
- Für Verlinkungen auf Werke gibt es zahlreiche Typen (z.B. "Werke A variiert Werk B", "Werk A paraphrasiert Werk B"). Welche Verlinkunstypen sind möglich.
- Ähnlich bei Datierungen. Gegenwärtig habe ich nur "Date of origin"(Entstehungszeit) eingefügt. Git es noch mehr Typen, und welche?
- Schließlich gilt ähnliches auch noch für weitere Personen: was für Funktionen können Personen noch bei Werken ausüben (analog etwa zu "Textverfasser").