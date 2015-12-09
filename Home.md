Welcome to the caIDR wiki!

### caIDR: Tools for creation of integrated data repository (IDR) for cancer research.

#### Action Items before the end of November (November 5, 2015)
* create tools to convert NCI Thesaurus into i2b2 ontology database format
  * NCI Thesaurus download https://cbiit.nci.nih.gov/evs-download/thesaurus-downloads
  * A python script has been developed to output concept paths in i2b2 table format though some enhancements will be needed..
* create tools to convert TCGA data dictionary and metadata into i2b2 ontology database format
  * TCGA data dictionary https://tcga-data.nci.nih.gov/docs/dictionary/
  * Plan to covert the data dictionary to CIMI ADL and then to i2b2 ontology


#### Action Items before the end of November (Oct 29, 2015)
* create tools to convert NCI Thesaurus into i2b2 ontology database format
  * NCI Thesaurus download https://cbiit.nci.nih.gov/evs-download/thesaurus-downloads
* create tools to convert TCGA data dictionary and metadata into i2b2 ontology database format
  * TCGA data dictionary https://tcga-data.nci.nih.gov/docs/dictionary/
* create tools to convert NAACCR cancer registry data dictionary and metadata into i2b2 ontology database format
  * https://www.naaccr.org/StandardsandRegistryOperations/VolumeII.aspx
* load some TCGA clinical and drug data into i2b2 CRC data repository
  * TCGA clinical data https://tcga-data.nci.nih.gov/tcgafiles/ftp_auth/distro_ftpusers/anonymous/tumor/ov/bcr/biotab/clin/

#### Useful Links
* Standardized Vocabularies for OMOP CDM http://www.ohdsi.org/web/athena/
* OHDSI GitHub website: https://github.com/OHDSI
* http://www.cyberciti.biz/faq/mac-os-x-remove-known-host/
* http://www.liquidweb.com/kb/how-to-install-docker-on-ubuntu-14-04-lts/
* https://hub.docker.com/r/d2rqmapper/d2rq-mapper/

#### DisGenet.org
* http://www.disgenet.org/
* http://rdf.disgenet.org/sparql/

#### morhp-rdb
* https://github.com/oeg-upm/morph-rdb
* https://github.com/oeg-upm/morph-rdb/wiki
* http://www.w3.org/TR/2012/REC-r2rml-20120927/
* https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial
* https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-ubuntu-14-04

#### d2rqmapper
* http://www.swat4ls.org/wp-content/uploads/2015/10/SWAT4LS_2015_paper_7.pdf

#### i2b2 numeric dialog
* The term’s c_metadataxml entry in the metadata table i2b2 controls the appearance of the numeric dialog.

```xml
<?xml version="1.0"?><ValueMetadata><Version>3.02</Version><CreationDateTime>04/15/2007 01:23:11</CreationDateTime><TestID>total_dose</TestID><TestName>Total Dose</TestName><DataType>PosFloat</DataType><CodeType>GRP</CodeType><Loinc>789-8</Loinc><Flagstouse>total_dose</Flagstouse><Oktousevalues>Y</Oktousevalues><MaxStringLength></MaxStringLength><LowofLowValue>0</LowofLowValue><HighofLowValue>100</HighofLowValue><LowofHighValue>1000</LowofHighValue><HighofHighValue>10000</HighofHighValue><LowofToxicValue></LowofToxicValue><HighofToxicValue></HighofToxicValue><EnumValues></EnumValues><CommentsDeterminingExclusion><Com></Com></CommentsDeterminingExclusion><UnitValues><NormalUnits>mg</NormalUnits><NormalUnits>mg/m2</NormalUnits><NormalUnits>mg/kg</NormalUnits><NormalUnits>mg/day</NormalUnits><NormalUnits>mg/m2/wk</NormalUnits><NormalUnits>ug</NormalUnits><EqualUnits>m/ul</EqualUnits><EqualUnits>mil/ul</EqualUnits><EqualUnits>m/mm3</EqualUnits><EqualUnits>mil/cum</EqualUnits><EqualUnits>mil/cmm</EqualUnits><EqualUnits>k6/ul</EqualUnits><ExcludingUnits></ExcludingUnits><ConvertingUnits><Units></Units><MultiplyingFactor></MultiplyingFactor></ConvertingUnits></UnitValues><Analysis><Enums /><Counts /><New /></Analysis></ValueMetadata>

'''

