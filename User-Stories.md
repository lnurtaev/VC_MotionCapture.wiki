Hier werden alle User Stories aufgezählt.

### **Titel : Lehrpersonal kann Kurse erstellen**
**As a** lehrkraft ,  
**I want** kurse erstellen ,  
**so that** ich inhalte gezielt mit schülern teilen kann .

_Szenario 1 : ein mitarbeiter der bildungseinrichtung erstellt einen neuen kurs für eine lehrkraft_  
**given** der mitarbeiter hat einen gültigen bildungsaccount  
**and** der mitarbeiter ist mit diesem account angemeldet  
**and** die lehrkraft hat ebenfalls einen gültigen account  
**when** der mitarbeiter einen neuen kurs erstellt  
**and** den account der verantwortlichen lehrkraft als kursleiter angibt  
**then** soll ein neuer kurs existieren  
**and** die lehrkraft soll als kursleiter für diesen kurs verantwortlich sein

_Szenario 2 : eine selbstständige lehrkraft erstellt einen neuen kurs_  
**given** die lehrkraft hat einen gültigen account  
**and** die lehrkraft ist mit diesem account angemeldet  
**when** die lehrkraft einen neuen kurs erstellt  
**then** soll ein neuer kurs erstellt werden  
**and** die lehrkraft soll als kursleiter für diesen kurs verantwortlich sein

### **title: schüler können kursen beitreten**
**as a** schüler ,  
**i want** einem kurs beitreten ,  
**so that** ich zugriff auf die geteilten inhalte habe .

_szenario 1 : schüler tritt kurs bei_  
**given** der schüler hat einen gültigen account  
**and** der schüler ist mit diesem account angemeldet  
**when** der schüler einem kurs beitreten will  
**and** der kursleiter dem beitritt des schülers zustimmt  
**then** wird der schüler zu einem kursteilnehmer  
**and** erhält zugriff auf alle inhalte des kurses  

_szenario 2 : kursleiter lädt schüler zu einem kurs ein_  
**given** der kursleiter hat einen gültigen account  
**and** der kursleiter ist mit diesem account angemeldet  
**and** der schüler hat einen gültigen account  
**when** der kursleiter den schüler zu seinem kurs einlädt  
**and** der schüler diese einladung akzeptiert  
**then** wird der schüler zu einem kursteilnehmer  
**and** erhält zugriff auf alle inhalte des kurses

### **title: kursleiter kann inhalte mit seinen kursen teilen**
**as a** kursleiter ,  
**i want** inhalte mit meinem kurs teilen ,  
**so that** ich diese inhalte mit meinem kurs teilen kann .

_szenario 1 : kursleiter erstellt neuen inhalt zum teilen_  
**given** der kursleiter hat einen gültigen account  
**and** der kursleiter ist mit diesem account angemeldet  
**when** der kursleiter einen neuen inhalt für seinen kurs erstellt  
**and** diesen inhalt in seinem kurs veröffentlicht  
**then** erhalten alle kursteilnehmer zugriff auf diesen inhalt

_szenario 2 : kursleiter teilt bereits erstellten inhalt_
**given** der kursleiter hat einen gültigen account  
**and** der kursleiter ist mit diesem account angemeldet  
**and** der kursleiter hat bereits einen inhalt erstellt  
**when** der kursleiter diesen inhalt in seinem kurs veröffentlicht  
**then** erhalten alle kursteilnehmer zugriff auf diesen inhalt

### **title: details zu kursinhalten sollen einsehbar sein**
**as a** kursteilnehmer ,  
**i want** details zu geteilten inhalten des kurses sehen können ,  
**so that** ich entscheiden kann welche inhalte ich einsehen will .

_szenario 1 : kursteilnehmer sieht details zu geteilten inhalten ein_  
**given** der kursteilnehmer hat einen gültigen account  
**and** der kursteilnehmer ist mit diesem account angemeldet  
**when** der kursteilnehmer die übersicht der geteilten inhalte im kurs einsieht  
**then** kann er details wie titel, länge und beschreibung der inhalte einsehen  
**and** entscheiden welchen inhalt er einsehen will

### **title: kursleiter sollen inhalte erstellen können**
**as a** kursleiter ,  
**i want** inhalte erstellen können ,  
**so that** ich diese mit meinen kursen teilen kann .

_szenario 1 : kursleiter erstellt inhalt_  
**given** der kursleiter hat einen gültigen account  
**and** der kursleiter ist mit diesem account angemeldet  
**when** der kursleiter einen neuen inhalt erstellen will  
**and** alle erforderlichen schritte durchführt  
**then** wird ein neuer inhalt erstellt  
**and** der kursleiter kann diesen mit seinen kursen teilen

### **title: kursteilnehmer kann kursinhalte einsehen**
**as a** kursteilnehmer ,  
**i want** kursinhalte einsehen können ,  
**so that** ich lehrinhalte konsumieren kann .

_szenario 1 : kursteilnehmer sieht kursinhalt ein_  
**given** der kursteilnehmer hat einen gültigen account  
**and** der kursteilnehmer ist mit diesem account angemeldet  
**when** in dem kurs mindestens ein inhalt geteilt wurde  
**and** der kursteilnehmer einen dieser inhalte einsieht  
**then** kann der kursteilnehmer den lehrinhalt konsumieren

### **title: schüler sollen 3d-avatare zur darstellung in videoinhalten auswählen können**
**as a** schüler ,  
**i want** einen 3d-avatar auswählen ,  
**so that** dieser 3d-avatar zur darstellung in videoinhalten für mich genutzt werden kann .

_szenario 1 : der schüler wählt einen vorhandenen avatar aus_  
**given** der schüler hat einen gültigen account  
**and** der schüler ist mit diesem account angemeldet  
**when** der schüler einen vorhandenen avatar auswählt  
**then** wird dieser avatar bei der wiedergabe von videoinhalten zur darstellung des akteurs genutzt

_szenario 2 : der schüler stellt einen eigenen avatar zur verfügung_  
**given** der schüler hat einen gültigen account  
**and** der schüler ist mit diesem account angemeldet  
**and** der schüler besitzt einen eigenen 3d-avatar  
**when** der schüler den eigenen 3d-avatar zur verfügung stellt   
**and** ein moderator die kompatibilität des avatars verifiziert hat  
**then** wird dieser avatar bei der wiedergabe von videoinhalten zur darstellung des akteurs genutzt

### **title: ausgewählte 3d-avatare sollen in videoinhalten den akteur repräsentieren**
**as a** kursteilnehmer ,  
**i want** beim einsehen von videoinhalten den akteur durch meinen ausgewählten 3d-avatar repräsentiert sehen ,  
**so that** iwas mit verbingung zu inhalt .

_szenario 1 : 3d-avatar repräsentiert akteur in ausgewähltem videoinhalt_  
**given** der kursteilnehmer hat einen gültigen account  
**and** der kursteilnehmer ist mit diesem angemeldet  
**and** der kursteilnehmer hat einen 3d-avatar ausgewählt  
**when** der kursteilnehmer einen videoinhalt einsieht  
**then** wird der akteur in dem videoinhalt durch diesen 3d-avatar repräsentiert

### **title: videoinhalte sollen interaktiv betrachtbar sein**
**as a** kursteilnehmer ,  
**i want** geteilte videoinhalte interaktiv einsehen können ,  
**so that** ich den lehrinhalt besser konsumieren kann .

_szenario 1 : kursteilnehmer sieht einen videoinhalt ein_  
**given** der kursteilnehmer hat einen gültigen account  
**and** der kursteilnehmer ist mit diesem account angemeldet  
**and** der kursteilnehmer hat einen videoinhalt ausgewählt  
**when** der kursteilnehmer mit dem video interagiert  
**then** reagiert das dargestellte video auf diese interaktion

### **title: Kursleiter erstellt Textinhalt**
**as a** kursleiter,   
**i want** Textinhalt erstellen und einfügen,  
**so that** das Lehrvideo verständlicher ist.

szenario 1: Kursleiter erstellt einen Textinhalt_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet  
**and** der Kursleiter einen neuen Videoinhalt erstellt  
**when** der Kursleiter einen Text eintippt  
**and** der Kursleiter den Text speichert  
**and** der Kursleiter den Text in der Timeline einfügt  
**then** wird der erstellte Textinhalt im Video eingebunden

### **title: Kursleiter erstellt Audiodatei**
**as a** kursleiter,   
**i want** Audiodatei erstellen und einfügen,  
**so that** das Lehrvideo verständlicher ist.

szenario 1: Kursleiter erstellt eine Audiodatei_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet    
**and** der Kursleiter einen neuen Videoinhalt erstellt    
**when** der Kursleiter das Mikrofonsymbol zur Aufnahme verwendet    
**and** der Kursleiter die Audiodatei speichert    
**and** der Kursleiter die Audiodatei in der Timeline einfügt    
**then** wird die erstellte Audiodatei im Video eingebunden

### **title: Kursleiter sieht interaktive Vorschau eines Clips**
**as a** kursleiter,   
**i want** eine interaktive Vorschau eines Clips ansehen,  
**so that** ich den Inhalt des Clips erfahre.

szenario 1: Kursleiter sieht interaktive Vorschau eines Clips_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet    
**and** der Kursleiter einen neuen Videoinhalt erstellt  
**when** der Kursleiter einen Clip auswählt  
**then** sieht der Kursleiter eine interaktive Vorschau des Clips in einem Fenster

### **title: Kursleiter sieht Motion Capture Daten ein**
**as a** kursleiter,   
**i want** eine erstellte Motion Capture Daten als Clips einsehen,  
**so that** ich aus den Clips ein Videoinhalt erstellen kann.

szenario 1: Kursleiter sieht Motion Capture Daten ein_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet   
**and** der Kursleiter einen neuen Videoinhalt erstellt   
**when** sich in der Datenbank aufgenommene Motion Capture Daten befinden  
**then** sieht Kursleiter Motion Capture Daten ein

### **title: Kursleiter passt Cliplänge an**
**as a** kursleiter,   
**i want** die Länge eines Clips anpassen,  
**so that** der Clip kürzer oder länger angezeigt wird

szenario 1: Kursleiter schneidet einen Clip kurz_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet   
**and** der Kursleiter einen neuen Videoinhalt erstellt   
**and** der Kursleiter einen Clip auswählt  
**when** der Kursleiter den Clip auf der Timeline an einer bestimmten Stelle trimmt
**then** ist der Clip verkürzt worden

szenario 2: Kursleiter zieht einen Clip in die Länge/Kürze_  
**given** der Kursleiter hat einen gültigen account  
**and** der Kursleiter ist mit diesem account angemeldet   
**and** der Kursleiter einen neuen Videoinhalt erstellt   
**and** der Kursleiter einen Clip auswählt  
**when** der Kursleiter den Clip auf der Timeline lang oder kurz zieht
**then** ist der Clip verkürzt und in schneller Geschwindigkeit oder verlängert und in kurzer Geschwindigkeit
