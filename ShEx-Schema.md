

#### ShEx Schema for Metadata Repository
* http://www.w3.org/2013/ShEx/FancyShExDemo?starting-nodes=tcga%3A3088785&schema=prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20%0A%0Astart%20%3D%20%0A%3CDataElement%3E%0A%23%3CEnumeratedValueDomain%3E%0A%0A%3CDataElement%3E%20%7B%0A%20%20a%20(mms%3ADataElement)%2C%0A%20%20(%20%20mms%3AdataElementValueDomain%20%40%3CDescriptiveValueDomain%3E%0A%20%20%20%7C%20mms%3AdataElementValueDomain%20%40%3CEnumeratedValueDomain%3E)%0A%7D%20%0A%0A%3CValueDomain%3E%20%7B%0A%20%20mms%3AsomethingInCommon%20.%0A%7D%0A%3CDescriptiveValueDomain%3E%20%7B%20%26%3CValueDomain%3E%2C%0A%20%20a%20(mms%3ADesscriptiveValueDomain)%2C%0A%7D%0A%3CEnumeratedValueDomain%3E%20%7B%20%26%3CValueDomain%3E%2C%0A%20%20a%20(mms%3AEnumeratedValueDomain)%2C%0A%20%20%5Emms%3AinValueDomain%20%40%3CPermissibleValue%3E%2C%0A%7D%0A%0A%3CPermissibleValue%3E%20%7B%0A%20%20a%20(mms%3APermissibleValue)%2C%0A%20%20mms%3AinValueDomain%20%40%3CEnumeratedValueDomain%3E%2C%0A%7D&data=%40prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20.%20%0A%40prefix%20tcga%3A%20%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%23%3E%20.%20%0A%0A%0Atcga%3A3088785%20a%20mms%3ADataElement%20%3B%0A%20%20mms%3AdataElementValueDomain%20tcga%3A3130363%20.%0A%0Atcga%3A3130363%20a%20mms%3AEnumeratedValueDomain%20%3B%0A%20%20mms%3AsomethingInCommon%20%22foo%22%20.%0A%0Atcga%3A3113232%20a%20mms%3APermissibleValue%20%3B%0A%20%20mms%3AinValueDomain%20tcga%3A3130363%20.&colorize=true
* https://www.w3.org/2013/ShEx/FancyShExDemo?starting-nodes=tcga%3A3088785&schema=prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20%0A%0Astart%20%3D%20%0A%3CDataElement%3E%0A%23%3CEnumeratedValueDomain%3E%0A%0A%3CDataElement%3E%20%7B%0A%20%20a%20(mms%3ADataElement)%2C%0A%20%20mms%3AdataElementValueDomain%20%40%3CEnumeratedValueDomain%3E%0A%7D%20%0A%0A%3CEnumeratedValueDomain%3E%20%7B%0A%20%20a%20(mms%3AEnumeratedValueDomain)%2C%0A%20%20mms%3Acontext%20%40%3CDataElement%3E%2C%0A%20%20(%20%20%5Emms%3AinValueDomain%20%40%3CPermissibleValue%3E%0A%20%20%20%7C%20%5Emms%3AdataElementValueDomain%20%40%3CDataElement%3E)%2B%0A%7D%0A%0A%3CPermissibleValue%3E%20%7B%0A%20%20a%20(mms%3APermissibleValue)%2C%0A%20%20mms%3AinValueDomain%20%40%3CEnumeratedValueDomain%3E%2C%0A%7D&data=%40prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20.%20%0A%40prefix%20tcga%3A%20%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%23%3E%20.%20%0A%0A%0Atcga%3A3088785%20a%20mms%3ADataElement%20%3B%0A%20%20mms%3Acontext%20tcga%3Aclinical_pharmaceutical%3B%0A%20%20mms%3AdataElementValueDomain%20tcga%3A3130363%20.%0A%0Atcga%3A3130363%20a%20mms%3AEnumeratedValueDomain%20%3B%20%0A%20%20mms%3Acontext%20tcga%3A3088785%20.%0A%0Atcga%3A3113232%20a%20mms%3APermissibleValue%20%3B%0A%20%20mms%3AinValueDomain%20tcga%3A3130363%20.&colorize=true

* http://www.w3.org/2013/ShEx/FancyShExDemo?starting-nodes=tcga%3A3088785&schema=prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20%0A%0Astart%20%3D%20%0A%3CDataElement%3E%0A%23%3CEnumeratedValueDomain%3E%0A%0A%3CDataElement%3E%20%7B%0A%20%20a%20(mms%3ADataElement)%2C%0A%20%20mms%3AdataElementValueDomain%20%40%3CEnumeratedValueDomain%3E%0A%7D%20%0A%0A%3CEnumeratedValueDomain%3E%20%7B%0A%20%20a%20(mms%3AEnumeratedValueDomain)%2C%0A%20%20mms%3Acontext%20%40%3CDataElement%3E%2C%0A%20%20%5Emms%3AinValueDomain%20%40%3CPermissibleValue%3E%0A%7D%0A%0A%3CPermissibleValue%3E%20%7B%0A%20%20a%20(mms%3APermissibleValue)%2C%0A%20%20mms%3AinValueDomain%20%40%3CEnumeratedValueDomain%3E%2C%0A%7D%0A&data=%40prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20.%20%0A%40prefix%20tcga%3A%20%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%23%3E%20.%20%0A%0A%0Atcga%3A3088785%20a%20mms%3ADataElement%20%3B%0A%20%20mms%3Acontext%20tcga%3Aclinical_pharmaceutical%3B%0A%20%20mms%3AdataElementValueDomain%20tcga%3A3130363%20.%0A%0Atcga%3A3130363%20a%20mms%3AEnumeratedValueDomain%20%3B%20%0A%20%20mms%3Acontext%20tcga%3A3088785%20.%0A%0Atcga%3A3113232%20a%20mms%3APermissibleValue%20%3B%0A%20%20mms%3AinValueDomain%20tcga%3A3130363%20.&colorize=true

* https://www.w3.org/2013/ShEx/FancyShExDemo?starting-nodes=%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%233088785%3E&schema=prefix%20dc%3A%20%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0Aprefix%20dcterms%3A%20%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%20%20%0Aprefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20%0Aprefix%20owl%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%20%20%0Aprefix%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%20%0Aprefix%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%20%0Aprefix%20skos%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%20%0Aprefix%20xsd%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%20%0Aprefix%20tcga%3A%20%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%23%3E%20%0A%0Astart%20%3D%20%3CDataElement%3E%0A%0A%3CDataElement%3E%20%7B%0Ardf%3Atype%20(mms%3ADataElement)%2C%0Ardfs%3Alabel%20xsd%3Astring%2C%0Askos%3Adefinition%20xsd%3Astring%2C%0Amms%3AdataElementLabel%20xsd%3Astring%2C%0Amms%3AdataElementDescription%20xsd%3Astring%2C%0Askos%3Anotation%20xsd%3Astring%2C%0Amms%3AdataElementValueDomain%20%40%3CEnumeratedValueDomain%3E%0A%7D%20%0A%0A%3CEnumeratedValueDomain%3E%20%7B%0Amms%3Acontext%20%40%3CDataElement%3E%2C%0Ardf%3Atype%20(mms%3AEnumeratedValueDomain)%2C%0Ardfs%3Alabel%20xsd%3Astring%2C%0Askos%3Adefinition%20xsd%3Astring%2C%0Askos%3Anotation%20xsd%3Astring%2C%0Amms%3Adatatype%20xsd%3Astring%0A%7D%0A%0A%3CPermissibleValue%3E%20%7B%0Ardf%3Atype%20(mms%3APermissibleValue)%2C%0Ardfs%3Alabel%20xsd%3Astring%2C%0Amms%3AinValueDomain%20%40%3CEnumeratedValueDomain%3E%2C%0Amms%3Avaluemeaning%20xsd%3Astring%2C%0Amms%3Ameaningconcepts%20xsd%3Astring%2C%0Amms%3Ameaningdescription%20xsd%3Astring%2C%0Askos%3Anotation%20xsd%3Astring%0A%7D%0A%0A&data=%40prefix%20dc%3A%20%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%20.%20%0A%40prefix%20dcterms%3A%20%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%20.%20%0A%40prefix%20mms%3A%20%3Chttp%3A%2F%2Frdf.cdisc.org%2Fmms%23%3E%20.%20%0A%40prefix%20owl%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%20.%20%0A%40prefix%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%20.%20%0A%40prefix%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%20.%20%0A%40prefix%20skos%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%20.%20%0A%40prefix%20xsd%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%20.%20%0A%40prefix%20tcga%3A%20%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%23%3E%20.%20%0A%0A%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%233088785%3E%20%0Amms%3Acontext%20tcga%3Aclinical_pharmaceutical%3B%20%0Ardf%3Atype%20mms%3ADataElement%20%3B%20%0Ardfs%3Alabel%20%22Total%20Dose%20Units%22%5E%5Exsd%3Astring%20%3B%20%0Askos%3Adefinition%20%22Code%20to%20represent%20the%20unit%20of%20measure%20(UOM)%20associated%20with%20a%20total%20dose%20for%20treatment.%22%5E%5Exsd%3Astring%20%3B%20%0Amms%3AdataElementLabel%20%22Total%20Dose%20Units%22%5E%5Exsd%3Astring%20%3B%20%0Amms%3AdataElementDescription%20%22Code%20to%20represent%20the%20unit%20of%20measure%20(UOM)%20associated%20with%20a%20total%20dose%20for%20treatment.%22%5E%5Exsd%3Astring%20%3B%20%0Askos%3Anotation%20%22CDE_ID%3A3088785%22%5E%5Exsd%3Astring%20%3B%20%0Amms%3AdataElementValueDomain%20tcga%3A3130363%3B%20%0A.%0A%0A%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%233130363%3E%20%0Amms%3Acontext%20tcga%3A3088785%3B%20%0Ardf%3Atype%20mms%3AEnumeratedValueDomain%20%3B%20%0Ardfs%3Alabel%20%22Potency%20Total%20Dose%20Code%22%5E%5Exsd%3Astring%20%3B%20%0Askos%3Adefinition%20%22A%20dose%20administration%20rate%20unit%20where%20the%20amount%20of%20product%20to%20be%20delivered%20or%20administered%20is%20calculated%20in%20micrograms%20as%20a%20function%20of%20the%20subject%27s%20weight%20in%20kilograms%20and%20is%20delivered%20or%20administered%20over%20the%20time%20period%20of%20one%20week.%22%5E%5Exsd%3Astring%20%3B%20%0Askos%3Anotation%20%22VD_ID%3A3130363%22%5E%5Exsd%3Astring%20%3B%20%0Amms%3Adatatype%20%22CHARACTER%22%5E%5Exsd%3Astring%20%3B%20%0A.%0A%0A%0A%0A%3Chttp%3A%2F%2Fcancergenome.nih.gov%2Ftcga%233113232%3E%20%0Amms%3AinValueDomain%20tcga%3A3130363%3B%20%0Ardf%3Atype%20mms%3APermissibleValue%20%3B%20%0Ardfs%3Alabel%20%22ug%2Fkg%2Fwk%22%5E%5Exsd%3Astring%20%3B%20%0Amms%3Ameaning%20%22Microgram%20per%20Kilogram%20per%20Week%22%5E%5Exsd%3Astring%20%3B%20%0Askos%3Anotation%20%22VD_ID%3A3113232%22%5E%5Exsd%3Astring%20%3B%20%0A.&colorize=true


```xml

prefix dc: <http://purl.org/dc/elements/1.1/>
prefix dcterms: <http://purl.org/dc/terms/>  
prefix mms: <http://rdf.cdisc.org/mms#> 
prefix owl: <http://www.w3.org/2002/07/owl#>  
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
prefix skos: <http://www.w3.org/2004/02/skos/core#> 
prefix xsd: <http://www.w3.org/2001/XMLSchema#> 
prefix tcga: <http://cancergenome.nih.gov/tcga#> 

start = <EnumeratedValueDomain>

<DataElement> {
rdf:type (mms:DataElement),
rdfs:label xsd:string,
skos:definition xsd:string,
mms:dataElementLabel xsd:string,
mms:dataElementDescription xsd:string,
skos:notation xsd:string,
mms:dataElementValueDomain @<EnumeratedValueDomain>
} 

<EnumeratedValueDomain> {
mms:context @<DataElement>,
rdf:type (mms:EnumeratedValueDomain),
rdfs:label xsd:string,
skos:definition xsd:string,
skos:notation xsd:string,
mms:datatype xsd:string
}

<PermissibleValue> {
rdf:type (mms:PermissibleValue),
rdfs:label xsd:string,
mms:inValueDomain @<EnumeratedValueDomain>,
mms:valuemeaning xsd:string,
mms:meaningconcepts xsd:string,
mms:meaningdescription xsd:string,
skos:notation xsd:string
}


```