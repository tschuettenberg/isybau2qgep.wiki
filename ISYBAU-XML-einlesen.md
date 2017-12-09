## mittels GMLAS

Es braucht die Open Option "XSD", um auf das lokale Schema zu verweisen [s.o.](https://github.com/tschuettenberg/isybau2qgep/wiki/Voraussetzungen#isybau-schema-referenzieren), um mit dem OGR Treiber GMLAS eine ISYBAU XML-Datei zu öffnen.
```
ogrinfo GMLAS:1302_ISYBAU_XML_Beispieldaten\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml 
-oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd
```
_OSGeo4W Shell: Pfade relativ, entsprechend einem heruntergeladenen isybau2qgep Repo..._

### Resultat

* Layernamen (z.B. ``identifika_datenkolle_zustandsda_inspiziertabwassertecanlage``) werden durch GMLAS jeweils aus den XML-Elementen (Tabellen), zwischen denen nur 1:1-Relationen bestehen, aneinander gereiht.
  * Der Treiber versucht dabei immer eindeutige Layernamen aus maximal 64 Zeichen zu bilden (mittels Abkürzungs-Logik und laufenden Nummern, falls doch Duplikate auftreten). - _(vgl. [#38](https://github.com/BRGM/gml_application_schema_toolbox/issues/38#issuecomment-342856004))_
* Mit ein und dem selben Eingangsschema führt das natürlich immer zum selben Ergebnis. Das bedeutet, die Layerbezeichnungen von ISYBAU-Importen sind vorhersehbar, was für die standardisierte Weiterverarbeitung von Vorteil ist!

### PostGIS Datenbankimport
Zunächst Schema anlegen, sonst erfolgt der Import in `public`.
```
ogrinfo PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb" -sql "CREATE SCHEMA isybau"
```
#### leere Tabellen des ISYBAU Schemas anlegen (optional)
```
ogr2ogr -f PostgreSQL PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb schemas=isybau" 
GMLAS:1302_ISYBAU_XML_Schema\1302-metadaten.xsd -oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd
```
* Dadurch werden alle 62 Tabellen des ISYBAU 2013 Schemas in der PostgreSQL Datenbank angelegt. Dies ist jedoch keine zwingende Vorraussetzung für einen Datenimport.

#### Import einer ISYBAU XML-Datei
```
ogr2ogr -f PostgreSQL PG:"host=localhost port=5432 dbname=testdb password=xyz user=twb schemas=isybau" 
GMLAS:1302_ISYBAU_XML_Beispieldaten\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml 
-oo XSD=1302_ISYBAU_XML_Schema\1302-metadaten.xsd 
-oo REMOVE_UNUSED_LAYERS=YES -oo REMOVE_UNUSED_FIELDS=YES -forceNullable
```
* Dadurch werden die Tabellen und Felder des ISYBAU 2013 Schemas in der PostgreSQL Datenbank angelegt, die im XML-Dokunent vorkommen.

* zusätzliche Optionen:
  * `-forceNullable` Die im Quellschema bestehenden NOT NULL Constraints _nicht_ in die Zieltabellen übertragen.
  * `-overwrite`
  * `-oo REMOVE_UNUSED_LAYERS=NO`
  * `-oo REMOVE_UNUSED_FIELDS=NO`
  * `-oo EXPOSE_METADATA_LAYERS=YES`


```
ogr2ogr -overwrite -f PostgreSQL PG:"host=localhost port=5432 dbname=kanal password=xyz user=twb schemas=isybau" 
GMLAS:Q:\isybau_schema\1302-metadaten.xsd -oo XSD=Q:\isybau_schema\1302-metadaten.xsd -oo REMOVE_UNUSED_LAYERS=NO 
-oo REMOVE_UNUSED_FIELDS=NO -oo EXPOSE_METADATA_LAYERS=YES -nlt CONVERT_TO_LINEAR -forceNullable
```

#### (weiterer) Import im angegebenen Schema (_-append_)
```
ogr2ogr -append -update -f PostgreSQL PG:"host=localhost port=5432 dbname=kanal password=xyz user=twb schemas=isybau" 
GMLAS:Q:\gdm\isybau2qgep\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml -oo XSD=Q:\isybau_schema\1302-metadaten.xsd 
-oo REMOVE_UNUSED_LAYERS=NO -oo REMOVE_UNUSED_FIELDS=NO -oo EXPOSE_METADATA_LAYERS=YES -nlt CONVERT_TO_LINEAR -forceNullable
```