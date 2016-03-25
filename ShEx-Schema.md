

#### ShEx Schema for Metadata Repository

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