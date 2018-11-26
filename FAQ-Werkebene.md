<b>Q: </b>Gibt es eine Dokumentation, die die einzelnen Felder naeher definiert und die vorgesehenen Inhalte beschreibt?  
<b>A: </b>Die Richtlinien zu den Werken sind noch in Vorbereitung und sollten demnächst verfügbar sein.

<b>Q: </b>Welche Entitäten sind mit der Werkebene verknuepft?  
<b>A: </b>Werke sind zur Zeit (2018/04) als Objektrelationen verknüft mit Personen, Literatur und Genre. 

<b>Q: </b>Wie werden Beziehungen zwischen Werken gekennzeichnet?  
<b>A: </b>Solche Beziehungen können über Indikatoren angezeigt werden, z.B. "Vorlage". 

<b>Q: </b>Können weitere Objektrelationen hinzugefügt werden?  
<b>A: </b>Ja. Es ist z.B. geplant (2018/04), entsprechende neue Relationen hinzuzufügen, etwa Relation der Werke untereinander oder zu liturgischen Festen.

<b>Q: </b>Wie ist geregelt, welche standardisierten Gattungsbegriffe bei den Werken eingegeben werden?  
<b>A: </b>Gattungsbegriffe werden aus dem Normdatenbereich "Schlagwörter" genommen; eine genauere Regelung findet sich in den Richlinien zu den Musikquellen; für die Werke ist das noch in Vorbereitung: 
"Das Schlagwort gibt einen Hinweis auf die Gattung oder Werkgruppe einer Komposition. Das Feld ist mit der Normdatei Schlagwörter verknüpft.
Das Schlagwort bezieht sich auf das Gesamtwerk bzw. Vorlagewerk, auch bei Bearbeitungen, Ausschnitten oder Einzelsätzen. Bei Teilen aus größeren Vokalwerken kann neben der Gattung des Gesamtwerks auch die Gattung des vorliegendes Ausschnitts (z. B. Arias, Marches) erfasst werden.
Prinzipiell sollte in jedem Titel ein Schlagwort vergeben sein, das auf die Einordnung Bezug nimmt. Besonders wichtig ist das Schlagwort bei Titeln, deren Werkgruppe nicht aus dem Einordnungstitel hervorgeht. Es können mehrere Schlagwörter vergeben werden.
Bei einem Gattungsbegriff als Einordnungstitel korrespondiert dieser zumeist mit dem Schlagwort (650). Bitte benutzen Sie die Arbeitshilfe Einordnungstitel - Schlagworte im Anhang der Richtlinien.
Neue Schlagwort-Einträge erfolgen in Absprache mit der Zentralredaktion."

<b>Q: </b>Gibt es eine Aufstellung der derzeit genutzten Gattungsbegriffe?  
<b>A: </b>Wir haben momentan insgesamt 1.500 Gattunsbegriffe, diese können unter https://muscat.rism.info/admin/standard_terms abgerufen werden 

<b>Q: </b>Gibt es die Möglichkeit, auch mehrere Gattungen einem Werk zuzuordnen?  
<b>A: </b>Ja.

<b>Q: </b>Q: Ist es auf der Quellenebene moeglich, eine alternative Gattungsbezeichnung anzugeben? Z.B. werden dieselben Opern im spaeten 18. Jh. wechselnd als Operette, Singspiel oder noch anders bezeichnet.  
<b>A: </b>Das wäre z.Z. möglich, weil "Genre" noch auf beiden Ebenen vorhanden ist. Aber aus folgendem Grund ist ein solches Vorgehen nicht sehr genau: Bei einer vorliegenden Quelle handelt es sich um die Manifestation eines Werks. Die Gattung ist hingegen der Werkebene zuzuordnen. Unterschiedliche geschichtliche Gattungsbegriffe würden aber den Bereich der Rezeptionsgeschichte eines Werkes berühren; deswegen wäre es ungenau, diese rezeptionsgeschichtlichen Prozesse bei den Quellen zu dokumentieren.
Wenn allerdings RDA als das Rahmenwerk für die Werkimplementation in Muscat diese Möglichkeit vorsehen würde (also zB rdaw:genre [s. http://www.rdaregistry.info/Elements/w/#P10004] für Werke und so etwas wie rdam:genre für Manifestationen), dann könnte man auch diese Relationen abbilden.

<b>Q: </b>Welche Ansetzungen sollte man für den Titel des Werkes wählen?  
<b>A: </b>Der "Titel" eines Werkes ist eine Textrepräsentation und setzt sich insgesamt zusammen aus den Feldern in Marc100. So wäre die Textrepräsentation von http://viaf.org/viaf/212880590 etwa: "Mozart, Wolfgang Amadeus: Serenaden KV 375 E|b; winds". Selbstverständlich können diese Textrepäsentationen jeweils ganz unterschiedlich ausfallen, etwas je nach nationalen Regeln: für z.B. französische Werke wäre vielleicht nur französische Ansetzungen zu wählen etc.; alternative Titel können unbegrenzt in 400 eingegeben werden, und davon wird auch reichlich Gebrauch gemacht (in Spanien lautet der Titel zB "Serenatas", in der Library of Congress "Serenades" etc. pp.). 
Die Textrepräsentation sollte nur möglich vollständig die komplexe Objektentität im Unterschied zu anderen Werken visualisieren. Einen Eindruck dazu kann vielleicht https://portal.dnb.de/opac.htm?method=simpleSearch&cqlMode=true&query=nid%3D300808224 liefern, wo ganz unterschiedliche Titel in den Feldern 400 als "Andere Titel" vorliegen; der Eintrag unter "Titel des Werkes" (Sinfonien, Hob 1 93-104. Nr. 9) ist mitnichten kanonisch: dasselbe Werk wird etwa in der BNF ganz anders betitelt, s. https://catalogue.bnf.fr/ark:/12148/cb13913282s.  

<b>Q:</b> Können mehrere Komponisten für ein Werk angeben werden?  
<b>A:</b> Es gibt in Muscat ein fein granuliertes Zuordnungssystem, welches die Art der Angabe kennzeichnet: so kann der Autor in Feld 100 z.B. angeblich, ermittelt etc. sein. Der Marc-Standard erlaubt nur eine Autorenangabe in Feld 100; allerdings können auf Quellenebene weitere Komponistennahmen in Feld 700 eingetragen werden mit dem Indikator "Komponistenquerverweis". So wäre es möglich, als Autor in Feld 100 "Anonymus" einzutragen und alle anderen Komponisten, die nicht gesichert sind, dann unter Feld 700.
