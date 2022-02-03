**Hinweis: Die Skripte wurde basierend auf ISYBAU XML-2013 entwickelt!**

* Abwassertechnische Anlagen werden gemäß der [ISYBAU-Austauschformate Abwasser](http://www.arbeitshilfen-abwasser.de/html/ISYBAU_Austauschformate_Abwasser.14.08.html) grundsätzlich in Kanten und Knoten differenziert und bilden den Hauptbestandteil der sog. Stammdaten.
  * _vgl. [ISYBAU Glossar](http://www.arbeitshilfen-abwasser.de/html/A12Glossar.html)_
* Die SQL Skripte [aa_kante.sql](https://github.com/tschuettenberg/isybau2qgep/blob/master/aa_kante.sql) und [aa_knoten.sql](https://github.com/tschuettenberg/isybau2qgep/blob/master/aa_knoten.sql) setzen auf die mittels des QGR Treibers GMLAS [importierten](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen) ISYBAU XML-Daten auf und dienen der Bildung dieser Abwassertechnischen Anlagen in Verbindung mit ihrer [Geometrie](https://github.com/tschuettenberg/isybau2qgep/wiki/Geometriebildung) zur Erzeugung von PostGIS-Layern.
* _Da bei einem Import mit `-overwrite` auch alle Views gelöscht werden, könnte man diese in ein eigenes Schema auslagern_ (z.B. "`qgisybau`").

## KANTE
1. **Haltung** (H) _"Strecke eines Abwasserkanals zwischen zwei Schächten und/oder Sonderbauwerken."_
2. **Leitung** (L) _Anschlussleitungen_
3. **Rinne** (RI) _(Entwässerungsrinnen)_ und **Gerinne** (GE) _(Fließgewässer)_  
_wegen jeweils geringem Attributumfang hier nicht differenziert_

## KNOTEN
1. punktförmig dargestellte **Schächte** (S), repräsentiert durch den Schachtmittelpunkt.
2. **Anschlusspunkte** (AP), verschiedene Punkte, Anfangs- und/oder Endpunkte von Leitungen. _[(vgl. V106)](http://www.arbeitshilfen-abwasser.de/html/A7-8-2Stammdaten.html#685387)_
3. **Bauwerke** (BW) punktförmig, alle Typen.  
_Hier keine Differenzierung nach [Bauwerkstyp G400](http://www.arbeitshilfen-abwasser.de/html/A7-8-2Stammdaten.html#683381), kann man z.B. auch in QGIS machen._  
_(flächenförmige Bauwerke nicht im SQL.)_
4. **Deckel/Abdeckung**: alle Arten von Deckeln und Einstiegs-Abdeckungen von Schächte und Bauwerken zusammengefasst.  
_Kein Objekt im ISYBAU Modell aber hilfreich für Kartendarstellung und notwendig zur Vermeidung von Multipart-/GeometryCollection-Objekten. (Schachtabdeckung 1:1; Abdeckung von Versickerungsanlagen 1:1; Für die Bauwerkstypen Pumpwerk, Becken, Behandlungsanlage und Zisterne können jeweils 1:n Deckel dokumentiert sein.)_
