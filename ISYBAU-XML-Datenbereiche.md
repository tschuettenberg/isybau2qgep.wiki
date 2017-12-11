In einem XML-ISYBAU-Austauschformat wird zwischen fünf Datenbereichen unterschieden, zu denen die folgenden [importierten Layer](https://github.com/tschuettenberg/isybau2qgep/wiki/ISYBAU-XML-einlesen) gehören:

### Metadaten
* identifikation
  * identifikation_datenkollektive_kennungen_kollektiv

### Stammdaten
* identifikation_datenkollektive_stammdatenkollektiv
  * identifikatio_datenkollekti_stammdatenkoll_auftraege_auftrag
  * identifikation_datenkollektiv_stammdatenkoll_umfelder_umfeld
  * identifikati_datenkollekti_stammdatenkol_`abwassertechn[ische]anlage`
    * ident_daten_stamm_abwasanlag_`kante`_profil_sonder_koordinaten
    * ident_daten_stamm_abwasanlag_`knote[n]_bauwe[rk]`_behan_anlage_anlage
      * iden_date_stam_abwaanla_knote_bauwe_behan_anlag_anlag_deckel
      * ident_datenk_stammd_abwassanlage_knoten_bauwer_pumpwe_deckel
      * ident_datenk_stammd_abwassanlage_knoten_bauwer_becken_deckel
      * ident_datenk_stammd_abwassanlage_knoten_bauwer_zister_deckel
    * identi_datenk_stammd_abwassanlage_geomet_`geomet[riedaten]_knoten_punkt`
    * identi_datenk_stammd_abwassanlage_geomet_`geomet[riedaten]_kanten_kante`
    * ident_daten_stammd_abwassanlage_geomet_`geomet[riedaten]_polygo[ne]_polygon`
      * ident_daten_stamm_abwasanlag_geome_geome_polygo_`polygo[n]_kante`
    * identifi_datenkol_stammdat_abwasseranlage_sanierun_massnahme
    * identifi_datenkol_stammdat_abwasseranlage_dokumente_dokument


### Zustandsdaten
### Hydraulische Daten
### Betriebsdaten

## Referenzlisten
Referenzlisten werden zentral geführt. Dadurch werden Redundanzen weitestgehend ausgeschlossen. Jeder Referenzliste ist eine eindeutige Nummer zugeordnet. Die Referenzlisten sind als SimpleTypes in einem zentralen XML-Schema zusammengefasst und werden an den erforderlichen Stellen eingebunden. 