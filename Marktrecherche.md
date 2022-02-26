# Bestehende Produkte:

### Yoga mit Modi
* Videos
* Yoga Übungen werden von einem 3D Avatar ausgeführt
* repräsentiert Primierminister Indens Narendra Modi
* ein Video besteht aus mehreren Übungen
* Bewegungen werden von verschiedenen Betrachtungswinkeln gezeigt
* Zoom auf bestimmte Körperregion
* zur Veranschaulichung:
* Animationen (Striche)
* Texte
* Voice Over
* in verschiedenen Sprachen vorhanden
* ungewiss, ob Motion Capture
* https://www.youtube.com/watch?v=TSvxys_Ywq0

### Webseite
* eLearning Plattform mit virtuellen Trainern (Avataren)
* Unterweisungen, Schulungen und Trainings (Brandschutz, Sicherheit, 4drivers)
* Übersicht zum Lernfortschritt und Statistik
* im Internet-Browser
* 30 Sprachen und Gebärdensprache
* Beinhaltet:
* Fragenelemente
* frei editierbar (vom Unternehmen/Kunden)
* interaktive Gesprächspartner
* Erstellung und Nutzung eigener Avatare mit VuppetMaster
* ungewiss, ob Motion Capture
* https://www.charamel.com/

### TriCat

* Webseite
* virtuelle Lern- und Arbeitswelten (eLearning)
* Räume für das virtuelle Zusammentreffen
* Konferenzen, Trainings, Ersthelfer
* Audioaufnahme
* Whitboards
* Umfragen
* VR
* unterschiedliche Perspektiven (Ego, Verfolger, frei steuerbar)
* bedingt mit MoCap zu tun
* Quelle: https://www.tricat.net/





# Bestehende Frameworks:
### Unity 
zur Erstellung des UI und der Funktionen
* WebPlayer Plugin für die Implementierung im Browser
* in Unity entwickelte Spiele werden im Browser zur Verfügung gestellt 
* https://brackeys.com/
### Unreal 
alternative zu Unity
* https://docs.unrealengine.com/4.27/en-US/SharingAndReleasing/HTML5/GettingStarted/
### WebGL 
zur Darstellung des UI im Web
* Library, verwendet für komplizierte 3d Objekte
* Render Grafiken mit 60 frames/second
* https://levelup.gitconnected.com/how-to-host-unity-games-on-the-web-54cf7e8610ee
### Javascript und three.js 
zur Erstellung des UI und der Funktionen 
* https://sbcode.net/threejs/
## fertige Projekte (interaktive Anzeige der 3d Animationen)
* „BHV Viewer“: zur Einbettung auf der eigenen Webplattform http://luozhipi.github.io/3d/BVH_player.html
* model viewer: zur Einbettung auf der eigenen Webplattform über eine API https://modelviewer.dev/
* nicht für alle Browser geeignet
* nur für gltf/glb-Formate



# State of the art

### Cologne Motion Capture Database (CMCD)
* verwendet WEBGL für die Darstellung der 3D Modelle
* ohne Avatar, nur Skelettmodell
* Drehen, Zoomen, Pausieren ist möglich
* Möglichkeit die Hüfte zu fixieren, um Bewegung auf der Stelle auszuführen
* Möglichkeit Knoten zu entfernen, um Linien als Skelettmodell zu erhalten

### Avatar SDK
* verwendet Unity für die Funktionen und WebGL für die Darstellung der 3D Modelle
* Möglichkeit von bestimmten Bewegungen (zwinkern, blinzeln, lächeln) der Avatare
* selbe Bewegung mit unterschiedlichem Avatar
* Erstellen und Anpassen eines Avatars

### Mixamo
* Mixamo verwendet Adobe zur Darstellung
* Darstellung von einzelnen Avataren mit Animation durch Gifs
* Und Darstellung nach Anklicken in einem Fenster mit Möglichkeit zum Drehen und Zoomen

# Empfehlung zu Frameworks
Es existieren bereits Frameworks, die für die interaktive Darstellung von 3d Animationen  bzw. MoCap Daten im Web verwendet werden können. Darunter: BHV Viewer und model viewer. Diese bieten zwar eine unkomplizierte Einbettung eines Fensters für das Anschauen von Animationen, haben jedoch mehrere Einschränkungen (Datenformate und Funktionen). Aus diesem Grund empfiehlt es sich über die Darstellung der Motion Capture Daten und Funktionen über Unity/Unreal und WebGL zu ermöglichen. Unity und Unreal werden für die Entwicklung von 3D-Spielen eingesetzt, können aber auch für andere Projekte wie Erstellung und Anpassung von Avataren (Avatar SDK) zum Einsatz kommen. Sie bieten im Gegensatz zu fertigen Viewern eine uneingeschränkte Anpassung des UI mit sämtlichen Funktionen. Über ein Webplayer Plugin ist es möglich sein Unity Projekt im Webbrowser zu implementieren. Zudem spielt auch das persönliche Interesse sich in Unity/Unreal und die Programmiersprache C# einzuarbeiten eine große Rolle, weshalb die Entscheidung der Implementierung im nächsten Semester auf Unity nahe gelegt wird.



