### 2019-01
* Feld Entstehungszeit (chronological term) zugefügt in Marc 548
* Verknüpfung zu sonstigen Personen zugefügt in Marc 700
* Verknüpfung zu Liturgischen Festen zugefügt in Marc 747
* Verknüpfung zu anderen Werken zugefügt in Marc 930
* Restrukturierung des Bemerkungsfeldes in Marc 680
* RDA registry Elemente im Hilfetexten nachgetragen
* Verbesserte Darstellung in der Vollanzeige
* Verknüpfung zur Literatur als "Source data not found" in 675 zugefügt

Offen sind folgende Punkte:
- Originaler Schlüssel: im Marc-Standard gibt es kein analoges Feld in 031. Vorschlag: Anmerkung im Bemerkungsfeld zum Musikincipit 031$q
- Originales Text incipit: während der Marc-Standard in 031$t sogar die Angabe des vorliegenden Textes vorsieht, soll laut RISM-Richtlinien (noch) standardisiert werden. Vorschlag: Eingabe des Vorlage-Textes in 031$t
- Angabe weitere Gelegenheitsdaten: bisher wird mit Liturgischen Festen verknüpft, dazu ist die Trennung von "sakralen" bzw. "säkularen" Events inhaltlich kritisch. Vorschlag: Eingabe von Gelegenheitsdaten in Liturgischen Festen, Umbenennung dieses Normbestandes von "Liturgical Feasts" zu "Events"
- Verlinkung zu (CD-)Aufnahmen (eventuell 856): hier könnte über URL auf eine externe ID einer Aufnahme gelinkt werden. Es sollte nur geklärt werden, welche offene standardisierte Datenbank dafür in Frage kommt.
- Für Verknüfungen auf Werke gibt es zahlreiche Typen (z.B. "Werke A variiert Werk B", "Werk A paraphrasiert Werk B"). Welche Verknüpfungstypen sind möglich?
- Ähnlich bei Datierungen. Gegenwärtig habe ich nur "Date of origin"(Entstehungszeit) eingefügt. Git es noch mehr Typen, und welche?
- Schließlich gilt dies auch noch für weitere Personen: was für Funktionen können Personen noch bei Werken ausüben (analog etwa zu "Textverfasser")?
- Für die meisten Felder der Werkebene fehlen noch weitergehende Richtlinien.