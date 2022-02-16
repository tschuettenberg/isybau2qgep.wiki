# Abwasser-Datenformate in QGIS
### Hintergrund
Im Verlauf des [QGIS Anwendertreffens 2017](https://qgis.de/doku.php?id=site:anwendertreffen:kassel2017) in Kassel gab es eine [Diskussionsrunde](https://qgis.de/doku.php?id=site:abwasser:stammtisch2017) zum Thema "QGIS für die Verwaltung von Abwasserinfrastrukturen". Die Diskussion drehte sich um zwei Aspekte, nämlich:

* [QGIS als Abwasser-Informationssystem](https://qgis.de/doku.php?id=site:abwasser:stammtisch2017#qgis_als_abwasser-informationssystem)
* [Abwasser-Datenformate und Schnittstellen](https://qgis.de/doku.php?id=site:abwasser:stammtisch2017#abwasser-datenformate_und_schnittstellen)

D.h. wie kann QGIS spezielle Fachsoftware (Fachschalen) ersetzen, bzw. welche Funktionen bietet QGIS für die Abwasserdatenverwaltung und wie kann es dadurch in bestehenden Umgebungen eingesetzt werden?  
Und wie kann man in QGIS mit den in der Abwasserwelt weit verbreiteten speziellen Datenformaten und Schnittstellen, wie z.B. ISYBAU-xml oder DWA M-150, umgehen?

## isybau2qgep

**Hinweis: Die folgenden Entwicklungen basieren auf ISYBAU XML-2013 (Formatversion 2013-02)!**

Im Nachgang zu dieser Diskussion habe ich diese Anleitung für die Verwendung der [ISYBAU Austauschformate Abwasser (XML)](http://www.arbeitshilfen-abwasser.de/html/A7ISYBAU_ATF_XML.html) in [QGIS](https://qgis.org) sowie in Verbindung mit der QGIS-basierten Abwasserfachschale [QGEP](https://github.com/QGEP/QGEP) erstellt.  
_Eventuell könnte hieraus auch ein QGIS Plugin entstehen..._

Aus meiner Sicht gibt es dabei zwei Ziele bzw. Aufgabenbereiche:

### 1. Einfache Anzeige und Nutzung von ISYBAU XML in QGIS
* Verwendung der [GML Application Schema toolbox](https://github.com/BRGM/gml_application_schema_toolbox)
* bzw. des **[OGR Treibers GMLAS](https://gdal.org/drivers/vector/gmlas.html#vector-gmlas)**
  * [siehe Voraussetzungen!](https://github.com/tschuettenberg/isybau2qgep/wiki/Voraussetzungen)
  * [einlesen und DB Import:](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen)
  * Weiterverarbeitung mittels SQL
    * [Geometrien erzeugen](https://github.com/tschuettenberg/isybau2qgep/wiki/Geometriebildung) 
    * [Objekte ("Abwassertechnische Anlage" etc.) bilden](https://github.com/tschuettenberg/isybau2qgep/wiki/Abwassertechnische-Anlagen)
    * Prüfung der Datenqualität, Validierung
  * ggf. QGIS Projektdatei und Layerstile erstellen

### 2. Migration ins QGEP Schema
* Schema-zu-Schema Transfer mit SQL
* ...

