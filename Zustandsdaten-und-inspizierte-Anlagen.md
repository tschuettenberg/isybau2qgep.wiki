* Die Struktur der Inspektions- und Zustandsdaten ist objektbezogen _(vgl. [Abwassertechnische Anlagen](https://github.com/tschuettenberg/isybau2qgep/wiki/Abwassertechnische-Anlagen))._ 
* Auf Objektebene wird zwischen **Rohrleitungen** (Haltungen und Leitungen), **Knoten** (d.h. Schächten) und **Bauwerken** unterschieden.
* **Inspizierte Abwassertechnische Anlagen** stellen den Zusammenhang zwischen Inspektionsdaten und Abwassertechnischen Anlagen (Stammdaten) dar.
* Die SQL Skripte [ia_rohr.sql]() und [ia_knoten.sql]() setzen auf den mittels des QGR Treibers GMLAS [importierten](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen) ISYBAU XML-Daten auf und dienen zur Darstellung der Inspektionsdaten. 

## Inspektionsdaten
* die optische Inspektion betreffende, allgemeine Daten 
* Grunddaten der inspizierten Anlage, differenziert nach Rohrleitungen, Knoten und Bauwerken; _ggf. als Abgleich oder Korrektur der Stammdaten_
* (ggf.) Bewertungsdaten der objekt- bzw. anlagenbezogenen [Zustandsbeurteilung](http://www.arbeitshilfen-abwasser.de/html/A3-1BautechnischeBewertung.html) zur Sanierungsplanung
* (ggf.) Dokumente

### Zustandsdaten & Stationierung
* Die eigentlichen Zustandsdaten bestehen aus `n` **Feststellungen** pro Inspektion bzw. Anlage sowie deren Kodierung und Klassifizierung.
* Die einzelnen Feststellungen einer Inspektion können anhand ihrer Stationierung mittels linearer Referenzierung auf der [Geometrie](https://github.com/tschuettenberg/isybau2qgep/wiki/Geometriebildung) der zugehörigen Anlage als Punkte oder Linienabschnitte verortet werden.
