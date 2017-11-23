# ISYBAU XML mittels GMLAS einlesen

Es braucht die Open Option "XSD", um auf das lokale Schema zu verweisen um mit dem OGR Treiber GMLAS eine ISYBAU XML-Datei zu öffnen, Dokumentation: [http://www.gdal.org/drv_gmlas.html](http://www.gdal.org/drv_gmlas.html)  

_Pfade entsprechend einem heruntergeladenen isybau2qgep Repo..._

```
ogrinfo -ro GMLAS:C:\Users\giscoord\Downloads\isybau2qgep-master\1302_ISYBAU_XML_Beispieldaten\ISYBAU_XML-2013-Stammdaten_Sanierung_Abnahme.xml 
-oo XSD=C:\Users\giscoord\Downloads\isybau2qgep-master\1302_ISYBAU_XML_Schema\1302-metadaten.xsd
```
