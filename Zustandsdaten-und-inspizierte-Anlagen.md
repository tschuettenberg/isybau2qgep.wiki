* Die Struktur der Zustandsdaten ist objektbezogen _(vgl. [Arbeitshilfen Abwasser](https://github.com/tschuettenberg/isybau2qgep/wiki/Abwassertechnische-Anlagen))._ 
* Auf Objektebene ([Abwassertechnische Anlagen](https://github.com/tschuettenberg/isybau2qgep/wiki/Abwassertechnische-Anlagen)) wird zwischen **Rohrleitungen** (Haltungen und Leitungen), **Knoten** und **Bauwerken** unterschieden.
* Die SQL Skripte [ia_rohr.sql]() und [ia_knoten.sql]() setzen auf die mittels des QGR Treibers GMLAS [importierten](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen) ISYBAU XML-Daten auf und dienen der Bildung der "Inspizierte Abwassertechnische Anlagen" in Verbindung mit ihrer [Geometrie](https://github.com/tschuettenberg/isybau2qgep/wiki/Geometriebildung) zur Erzeugung von PostGIS-Layern.
* Die Struktur der Inspektionsdaten für die jeweiligen Objekte ist grundsätzlich ähnlich. Es wird unterschieden zwischen:	
  * Allgemeinen Daten, die Inspektion betreffend
  * Grunddaten
  * Inspektionsdaten (n Feststellungen)
  * Bewertungsdaten
  * Dokumenten