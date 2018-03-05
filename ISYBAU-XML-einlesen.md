## mittels GMLAS

Es braucht die Open Option "XSD", um auf das lokale Schema zu verweisen [s.o.](https://github.com/tschuettenberg/isybau2qgep/wiki/Voraussetzungen#isybau-schema-referenzieren), um mit dem OGR Treiber GMLAS eine ISYBAU XML-Datei zu öffnen.
```
ogrinfo GMLAS:1302_ISYBAU_XML_Beispieldaten\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml 
-oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd
```
_OSGeo4W Shell: Pfade relativ, entsprechend einem [heruntergeladenen](https://github.com/tschuettenberg/isybau2qgep/archive/master.zip) isybau2qgep Repo... (ggf. [GDAL Version](https://github.com/tschuettenberg/isybau2qgep/wiki/Voraussetzungen#software-versionen) beachten!)_

### Resultat

* Layernamen (z.B. ``identifika_datenkolle_zustandsda_inspiziertabwassertecanlage``) werden durch GMLAS jeweils aus den XML-Elementen (Tabellen), zwischen denen nur 1:1-Relationen bestehen, aneinander gereiht.
  * Der Treiber versucht dabei immer eindeutige Layernamen aus maximal 64 Zeichen zu bilden (mittels Abkürzungs-Logik und laufenden Nummern, falls doch Duplikate auftreten). - _(vgl. [#38](https://github.com/BRGM/gml_application_schema_toolbox/issues/38#issuecomment-342856004))_
* Mit ein und dem selben Eingangsschema führt das natürlich immer zum selben Ergebnis. Das bedeutet, die Layerbezeichnungen von ISYBAU-Importen sind vorhersehbar, was für die standardisierte [Weiterverarbeitung](https://github.com/tschuettenberg/isybau2qgep/wiki/Geometriebildung) von Vorteil ist!

## PostGIS Datenbankimport
Zunächst Schema anlegen, sonst erfolgt der Import in `public`.  
`ogrinfo PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb" -sql "CREATE SCHEMA isybau"`

### leere Tabellen des ISYBAU Schemas anlegen (optional)
```
ogr2ogr -f PostgreSQL PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb schemas=isybau" 
GMLAS:1302_ISYBAU_XML_Schema\1302-metadaten.xsd -oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd
```
* Dadurch werden _alle 62 Tabellen des ISYBAU XML 2013 Schemas_ in der PostgreSQL Datenbank angelegt [(s.u.)](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen/_edit#zus%C3%A4tzliche-gmlas-und-ogr2ogr-optionen). 
  * Dies ist jedoch keine zwingende Vorraussetzung für einen Datenimport.

### Import einer ISYBAU XML-Datei
```
ogr2ogr -f PostgreSQL PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb schemas=isybau" 
GMLAS:1302_ISYBAU_XML_Beispieldaten\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml 
-oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd 
-oo REMOVE_UNUSED_LAYERS=YES -oo REMOVE_UNUSED_FIELDS=YES -forceNullable
```
* Dadurch werden nur die Tabellen und Felder des ISYBAU XML 2013 Schemas in der PostgreSQL Datenbank angelegt, die im XML-Dokunent vorkommen.

#### zusätzliche [GMLAS](http://gdal.org/drv_gmlas.html) und [ogr2ogr](http://www.gdal.org/ogr2ogr.html) Optionen 

_(vgl. Checkboxes der GML App Schema Toolbox)_:
  * `-oo SCHEMA_FULL_CHECKING={NO|YES}` Whether to be pedantic with XSD checking or to be forgiving e.g. if the invalid part of the schema is not referenced in the main document. Defaults to NO.
  * `-oo VALIDATE={NO|YES}`: whether the document should be validated against the schemas. Validation is done at dataset opening. Default is NO.
    * `-oo FAIL_IF_VALIDATION_ERROR={NO|YES}`: Whether a validation error should cause dataset opening to fail. (only used if VALIDATE=YES) Default is NO.
  * `-oo REMOVE_UNUSED_LAYERS={NO|YES}` Im XML nicht vorkommende Layer nicht mit ausgeben, Voreinstellung NO.
  * `-oo REMOVE_UNUSED_FIELDS={NO|YES}` Im XML nicht vorkommende Felder nicht mit ausgeben, Voreinstellung NO.
  * `-forceNullable` Die im Quellschema bestehenden NOT NULL Constraints _nicht_ in die Zieltabellen übertragen, d.h. weniger strikt als das Schema verlangt.
    * ggf. stattdessen `-skipfailures`
  * `-overwrite` überschreiben, d.h. vorhandene Ausgabelayer werden gelöscht und neu, leer angelegt.
  * `-append` Daten werden an vorhandene Layer angefügt, statt diese neu zu erstellen.

**Für einen robusten, vollständgen Import hinsichtlich einer Datenaufbereitung und Weiterverarbeitung empfielt es sich den vollständigen Umfang des Schemas, also alle Layer und alle Felder zu importieren bzw. zu generieren und evt. NOT NULL Fehler zuzulassen.**

***

#### ToDo
* Konfigurationsdatei
* mehrere Importe in das gleiche Schema (_-append_) -> Zusammenführen von ISYBAU XML Dateien
