# Analyse von query.js
## modcat-prototyp: src>views>query.js

### Parameter/Variablen:

Param
* Eingabe-Parameter, das bestimmt welche Query gebaut werden soll

moduleUri
* URI des Moduls, dessen Daten angefordert werden
* Beispiel: https://bmake.th-brandenburg.de/module/AlgoDat
* Funktion fügt <> hinzu, selbst machen für Tests

studyProgramm
* Studiengang?

code
* Code/Modulkürzel des Moduls, dessen Daten angefordert werden
* Beispiel: AlgoDat
* Ist ein Substring der moduleUri, wird aus dieser erstellt

### **Queries**
Rahmendaten – SVGqueryBase

Genutzt:
* Param
* moduleUri
* studProgram
* code

Basierend auf URI/Modulkürzel werden detaillierte Informationen abgerufen, die dessen
Veranstaltungsbedingungen beschreiben
* ECTs
* Dauer in Semestern
* Lehrperson URI und Namen
* Instanz = aktuelle Ausgabe dieses Semester
* Modultyp (Pflicht, Wahl, Wahlpflicht)
* Notengewichtung
* Lernformen
* Sprache/Verwendbarkeit auf Deutsch
* Zyklus, Sommer- oder Wintersemester
* Vorausgesetzte Module

Wiederverwendbarkeit
* Viele Unterpunkte (OPTIONAL, FILTER) sind wiederverwertbar

### Didaktik – SVGqueryOutcome

Genutzt:
* param
* moduleUri
* code

Basierend auf URI/Modulkürzel werden Informationen zu Bloomscher Taxonomie , Inhalten
und Prüfungsleistungen abgefragt
Wiederverwendbarkeit
* Nicht für die Filterseite nützlich
* Bei der Detailseite Modulbeschreibung und deren Subpage Didaktik wichtig
* Unterpunkte (OPTIONAL), die nützen können
Lernergebnisse, Kompetenzen, Bloomsche Taxonomie
Prüfungsleistungen
Inhaltselemente

### Methodik – SVGqueryMethod

Genutzt:
* Param
* moduleUri
* code
Basierend auf URI/Modulkürzel werden Informationen zu Lehrform(en), Zahl der
Arbeitsstunden und workLoadDetails?
Wiederverwendbarkeit
* Nicht für die Filterseite nützlich
* Bei der Detailseite Modulbeschreibung und deren Subpage Methodik wichtig
* Unterpunkte (OPTIONAL), die nützlich sein können
Lehr- und Lernmethode
Gesamtworkload, Workloadkomponente in Stunden


### Literatur – SVGqueryLiteratur
Genutzt:
* Param
* moduleUri

Basierend auf URI werden detaillierte Informationen zur Literatur angefragt
* URI
* Titel
* Auflage
* Autor
* * URI
* * Lable
* * Vor- und Nachname
* * Link zum Profil
* Datum der Veröffentlichung
* ISBN
* DOI (?litIdentifier)
* Start- und Endseite
* Herausgeber URI und Name

Wiederverwendbarkeit
* Nicht für die Filterseite nützlich
* Bei der Detailseite Modulbeschreibung und deren Subpage Literatur wichtig
* Es gibt Subqueries für die aufgelisteten Details

PDF
Für PDF Erstellung?
Genutzt:
* Param
* moduleUri
* studyProgram
* code

wenig kommentiert und unübersichtlich, aber viele OPTIONALS, die genutzt werden könnten,
möglicherweise zu aufwendig