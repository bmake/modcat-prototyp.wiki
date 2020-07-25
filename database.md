### Aufsetzen der Datenbank
Im Projekt wurde mit verschiedenen RDF-Datenbanken und damit verbundenen Technologien experimentiert. In der Anfangsphase wurde [OntoWiki](http://ontowiki.net/) genutzt, um ein einfaches Editieren und Browsen in der Datenbank zu unterstützen. OntoWiki basiert auf einer (inzwischen veralteten Version einer) [Virtuoso](https://virtuoso.openlinksw.com/)-Datenbank, die keine [SPARQL-1.1](https://www.w3.org/TR/sparql11-query/)-Abfragen erlaubt. 

In einer späteren Phase wurde im Kontext einer Kooperation mit der Firma [eccenca GmbH](https://eccenca.com/) aus Leipzig das Produkt Corporate Memory aufgesetzt, welches die Datenbank [Stardog](https://www.stardog.com/) verwendet. Hier konnten die Lizenzprobleme nicht befriedigend gelöst werden.

Schließlich fiel die Entscheidung auf [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/) - eine Open-Source-Datenbank, deren Performance für die Prototyping-Phase vollkommen ausreichend ist und die bezüglich der SPARQL-Abfragen keine Einschränkungen aufweist. Ein Browsen durch die Graph-Daten ist hier nicht möglich, allerdings werden alle Abfrage- und Update-Protokolle sowie vielfältige Ausgabeformate (JSON, XML, CSV, TSV, Tabellarisch) unterstützt. Auch ein direkter Upload von RDF-Dokumenten ist möglich.

Für die erste Spike Solution wurden die Daten für fünf ausgewählte Module aus dem Studiengang Wirtschaftsinformatik Bachelor manuell generiert und in die Datenbank geladen. Die Beschränkung auf wenige Module begrenzte den manuellen Aufwand und schuf zugleich eine sinnvoll auswertbare Datenbasis. Die manuelle Ausführung dieser Aufgabe sorgte für vielfältige Erkenntnisse und Korrekturen am Datenschema.

Die Modulbeschreibungsdaten liegen an der Hochschule in gering strukturierter und heterogener Form vor. Die Heterogenität resultiert nicht nur aus unterschiedlichen Fachkulturen in den drei Fachbereichen, sondern setzt sich vielfach auch innerhalb des Modulkatalogs eines einzelnen Studiengangs fort. Beispielhaft seien aus jedem der drei Fachbereiche je ein aktuell gültiger Modulkatalog verlinkt:
* > [Modulkatalog Wirtschaftsinformatik Bachelor](../blob/master/dataPrep/SourceData/WI_BA_Modulkatalog-2020_05_25.pdf)
* > [Modulkatalog Maschinenbau Bachelor](../blob/master/dataPrep/SourceData/180726_Modulkatalog_Maschinenbau.pdf)
* > [Modulkatalog Informatik Bachelor](../blob/master/dataPrep/SourceData/MHB_BSc_Informatik_SPO2018.pdf)

Es muss also ein Weg gefunden werden, diese Daten mit vertretbarem Aufwand in RDF zu überführen. Dafür wurden drei verschiedene Wege beschritten:
1. Entwicklung eines Python-Skripts auf Basis der re-Bibliothek (Regular Expression).
2. Entwicklung eines Mapping-Tools auf Basis von Excel-Funktionen und Makros.
3. Kombination beider Verfahren.