Anforderungsmanagement ist ein wichtiger Teil der Projektplanung.


# Anforderungen
Anforderungen werden in der Regel in Funktional und Nicht-Funktional sortiert, wobei die Definition für Nicht-Funktionale Anforderungen nicht einheitlich festgelegt ist. Für dieses Projekt werden die Anforderungen daher in Funktional (F) und Qualitativ (Q) sortiert, wobei Qualitativ beispielsweise Performance des Systems beinhaltet. Da das primäre Ziel des Projekts einem Proof of Concept ähnelt, werden die Funktionalen Anforderungen priorisiert und Qualitative Anforderungen können zu gunsten der Umsetzung einer Funktionalen Anforderung zunächst vernachlässigt werden.

| Bezeichnung | Beschreibung |
| --- | --- |
| F10 | Das System muss dem Lehrer die Möglichkeit bieten MoCap Daten einzusehen. |
| F20 | Das System muss dem Nutzer die Möglichkeit bieten Videos interaktiv zu betrachten. |
| F30 | Das System muss dem Lehrer die Möglichkeit bieten Inhalte in seinen Kursen zu teilen |
| F40 | Das System muss dem Lehrer die Möglichkeit bieten Inhalte in seinen Kursen zu teilen |
| F50 | Das System muss dem Schüler die Möglichkeit bieten geteilte Inhalte in seinen Kursen zu konsumieren. |
| F60 | Das System muss dem Lehrer die Möglichkeit bieten Inhalte zu speichern. |
| F70 | Das System muss dem Lehrer die Möglichkeit bieten eigene Inhalte zu verwalten. |
| F80 | Das System muss fähig sein Informationen wie Titel, Beschreibung und Länge zu erstellten Videos anzugeben. |
| F90 | Das System sollte Avatare für die Präsentation der MoCap Daten abbilden. |
| F100 | Das System sollte dem Lehrer die Möglichkeit bieten eigene Kurse zu erstellen. |
| F110 | Das System sollte dem Schüler die Möglichkeit bieten Kursen beizutreten. |
| F120 | Das System sollte fähig sein eine interaktive Vorschau von Clips zu ermöglichen. |
| F130 | Das System sollte dem Lehrer die Möglichkeit bieten Clips zu einem neuen Inhalt hinzuzufügen |
| F140 | Das System sollte dem Lehrer die Möglichkeit bieten die Cliplänge anzupassen. |
| F150 | Das System sollte dem Lehrer die Möglichkeit bieten Audiodateien zu erstellen. |
| F160 | Das System sollte dem Lehrer die Möglichkeit bieten Textinhalte zu erstellen. |
| F170 | Das System sollte dem Lehrer die Möglichkeit bieten erstellte Textelemente zu bearbeiten. |
| Q10 | Das System soll fähig sein die Videoinhalte stabil auf durchschnittlichen Computern darzustellen. |
| Q20 | Das System soll fähig sein die Videoinhalte stabil bei durchschnittlichen Internetverbindungen darzustellen |


## Stakeholder

| Stakeholder | Kategorie | Bezug | Beschreibung |
| --- | --- | --- | --- |
| Lehrkräfte | Individuum | Interesse | Erstellen von Videos |
|  |  | Interesse | Veröffentlichen von Lehrvideos |
|  |  | Interesse | Austausch mit anderen Benutzern |
|  |  | Anteil | Selbsterstellte Inhalte |
|  |  | Anteil | Selbst aufgezeichnete MoCap Daten |
|  |  | Anrecht | Datenschutz/-sicherheit |
| Lernende | Individuum | Interesse | Konsumieren von geteilten Inhalten |
|  |  | Interesse | Austausch mit anderen Benutzern |
|  |  | Anrecht | Datenschutz/-sicherheit |
| Bildungseinrichtungen | Organisation | Interesse | Verwalten der Kurse von mehreren Lehrkräften |
|  |  | Anteil | Inhalte der Kurse |
|  |  | Anteil | Daten der Kurse |
|  |  | Anrecht | Datenschutz/-sicherheit |
| MoCap Unternehmen | Organisation | Interesse | MoCap Systeme verkaufen |
|  |  | Interesse | MoCap Studio vermieten |


## Benutzergruppen

Ein Benutzer kann abhänging vom Kontexten zu mehreren Benutzergruppen gehören.

| Gruppe | Beschreibung |
| --- | --- |
| Administrator | Verwaltet das System. Kann Benutzeraccounts deaktivieren und löschen.  |
| Kursverwalter | Verwaltet einen oder mehrere Kurse. Kann Kursteilnehmer zu Kursleitern oder Moderatoren ernennen. Kann beim erstellen eines neuen Kurses direkt einen anderen Benutzer als Kursleiter festlegen. |
| Kursleiter | Leiter eines Kurses. Ist für die Veröffentlichung von Kursinhalten und die Verwaltung dieses Kurses zuständig. Kann Kursteilnehmer zu Moderatoren ernennen. Kann Kursteilnehmer aus dem Kurs kicken oder bannen. |
| Moderator | Kann Kursteilnehmer aus dem Kurs kicken oder bannen. Kann Kommentare vo Kursteilnehmern verwalten. |
| Kursteilnehmer | Kann veröffentlichte Inhalte konsumieren. Kann veröffentlichte Inhalte kommentieren. |


# User Stories
User Stories werden in diesem Projekt entsprechend des Behaviour Driven Developments (BDD) strukturiert und genutzt, um Arbeitspakete für die Implementierung zu erstellen.

## User Story Template
Entsprechend dem Template wurden die Funktionen des Systems in User Stories sortiert und in Szenarien ausformuliert. Die vollständige Liste ist auf der Seite [User Stories](https://github.com/lnurtaev/VC_MotionCapture/wiki/User-Stories) zu finden.

### **Titel : Template**
**As a** Akteur ,  
**I want** eine Funktion ,  
**so that** ein Vorteil der Funktion .

_Szenario 1 : Beipspiel Szenario_  
**Given** Voraussetzung  
**and** weitere Voraussetzung  
**when** Event, welches das Szenario auslöst  
**then** erwartetes Ergebnis  
**and** Ergänzung des Ergebnisses