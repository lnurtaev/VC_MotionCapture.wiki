Am 3. Design Sprint Tag wurde ein Prototyp anhand des Storyboards aus dem Design Sprint Tag 2 erstellt. Für die Erstellung wurde das Tool Figma ausgewählt, da es viele nützliche Plugins enthält und einen interaktiven Durchlauf durch die Screens ermöglicht.
[Figma Prototyp](https://www.figma.com/file/Zh0yUSixSp6SHQJWpZEBE2/VC-Prototyp?node-id=0%3A1)

# Prototyp Version 1 und erste Probleme
Die Aufgabenverteilung der ersten Tageshälfte sah wie folgt aus:
* Tristan: Vorbereitung der Screenerstellung
* Lali: Aussuchen der 3D Modelle und Import in Figma

Die einzelnen Screens mit den wichtigen Funktionen wurden zunächst skizziert und geordnet. Währenddessen wurde nach einer Lösung gesucht, um 3D Modelle mit Bewegungen in Figma darzustellen. 
Die erste Methode war eine Darstellung mittels Javascript Code im Webbrowser. Über die Bibliothek three.js können 3D Modelle eingelesen und dargestellt werden. Bei der Durchführung mittels three.js kam es jedoch immer wieder zu Problemen, da man sich zunächst in die Funktionen der Bibliothek reinlesen musste. Da dies zu zeitaufwändig wäre, wurde nach einer anderen Lösung gesucht. 
Bei der zweiten Methode sollten die Motion Capture Daten der Cologne Motion Capture Database [(CMCD)](https://mocap.web.th-koeln.de/index.php) über ein Plugin in Figma eingelesen werden. Um dies zu ermöglichen mussten die bvh-Dateien zuerst in fbx-Dateien umgewandelt werden. Dies wurde sowohl mittels Blender als auch über Webanwendungen versucht, jedoch wurde dadurch das 3D Modell nicht mehr angezeigt. Da es an Erfahrungen mit der Arbeit von Motion Capture Daten mangelte, wurden diese ebenfalls verworfen. 

In der zweiten Hälfte des Tages wurde die Entscheidung getroffen vorübergehend mit Videodateien aus Youtube zu arbeiten. Videos wie [Yoga with Modi](https://www.youtube.com/watch?v=qqhx3bckcjs&list=PLBG6UuYpOcTtJuejaJLPYjhEcjdslRWGY&index=11) zeigen einen Avatar, der Yogaübungen vormacht. Da zu viel Zeit mit dem Vorskizzieren und Recherche der 3D Modelle betrieben wurde, wurde die Erstellung der Screens untereinander aufgeteilt.

Die Fertigstellung des Prototypen wurde auf weitere Tage verschoben.


# Prototyp Version 2
Für eine geeignete Lösung der Implementierung der 3D Modelle wurden kostenfreie Modelle auf den Seiten [free3d](https://free3d.com/) und [sketchfab](https://sketchfab.com/feed) im fbx und obj Format ausgewählt und runtergeladen. Diese konnten im Design Tool für 3D Modelle Spline importiert werden. Die Ausgabe konnte über Spline mittels eines Codes auf andere Seiten eingebettet werden. Der IFrame Code wurde in Figma über das Plugin Anima eingefügt. So konnten 3D Modelle im Figma Prototypen angezeigt und interaktiv gedreht und angeschaut werden. Die Ausführung des Prototypen erfolgt so über Anima und enthält die wichtigste Funktion - das interaktive Betrachten eines 3D Modells. Leider ist eine Darstellung einer Bewegung über Spline nicht möglich, weswegen nur Standbilder verwendet wurden.


# Vorbereitung Nutzerinterviews
Für den 4. Design Sprint Tag wurden Personen für Nutzerinterviews gesucht und angeschrieben, um den Prototypen zu testen. Da am 4. Design Sprint Tag ein Termin für die Einführung in das Motion Capture Studio am Campus Gummersbach statt findet, wurden die Termine für die Interviews nach dem 8.12. verschoben. Es wurden überwiegend mehrere Sportlehrer aus verschiedenen Schulen in Gummersbach und Köln angeschrieben. Desweiteren wurden zusätzlich Bekannte angeschrieben, um genügend Durchführungen der Interviews zu erhalten.
Der Ablauf der Interviews soll wie folgt aussehen:
### Vorstellung:
* Vorstellung unseres Teams
* Vorstellung unseres Ziels
* Person stellt sich vor

### Aufgaben:
Erstelle ein neues Video indem du:
1. einen Clip auswählst und ihn von allen Seiten betrachtest
2. füge einen zweiten Clip hinzu
3. nimm eine Audio auf und füge sie hinzu
4. füge Text hinzu
5. stelle es fertig, indem du Titel und Text ergänzt

### Fragen:
* Ist die Bedienung für die Bewältigung der Aufgaben verständlich?
* Gibt es Funktionen, die hinzugefügt werden müssen?
* Trifft die Aktion ein, die Sie beim Klicken der Buttons erwartet haben?
* Fanden Sie etwas besonders gut/schlecht?
* Kennen Sie Anwendungen, die ähnliche Funktionen haben?
* Können Sie sich vorstellen die Anwendung im Lehrkontext zu verwenden? Ist sie hilfreich?
