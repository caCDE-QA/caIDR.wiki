#### Links
* i2b2-fhir-cell https://github.com/waghsk/i2b2-fhir-cell


#### Bundle

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Bundle xmlns="http://hl7.org/fhir" xmlns:ns2="http://www.w3.org/1999/xhtml">
    <entry>
        <resource>
            <Patient>
                <id value="1000000005"/>
                <meta>
                    <versionId value="1"/>
                    <lastUpdated/>
                </meta>
                <text>
                    <status value="generated"/>
                    <ns2:div>

                        <ns2:table>
                            <ns2:tbody>
                                <ns2:tr>
                                    <ns2:td>Id</ns2:td>
                                    <ns2:td>1000000005</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Zip</ns2:td>
                                    <ns2:td>01889</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Gender</ns2:td>
                                    <ns2:td>female</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>BirthDate</ns2:td>
                                    <ns2:td>1973-06-25T00:00:00Z</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Marital Status</ns2:td>
                                    <ns2:td>Never married</ns2:td>
                                </ns2:tr>
                            </ns2:tbody>
                        </ns2:table>
                    </ns2:div>
                </text>
                <extension url="http://hl7.org/fhir/StructureDefinition/us-core-race">
                    <valueCodeableConcept>
                        <coding>
                            <system value="http://hl7.org/fhir/v3/Race"/>
                            <code value="UNK"/>
                        </coding>
                    </valueCodeableConcept>
                </extension>
                <extension url="http://hl7.org/fhir/StructureDefinition/us-core-ethnicity">
                    <valueCodeableConcept>
                        <coding>
                            <system value="http://hl7.org/fhir/v3/Ethnicity"/>
                            <code value="UNK"/>
                        </coding>
                    </valueCodeableConcept>
                </extension>
                <identifier>
                    <use value="usual"/>
                    <type>
                        <coding>
                            <system value="http://hl7.org/fhir/v2/0203"/>
                            <code value="MR"/>
                        </coding>
                    </type>
                    <system value="http://fhir.i2b2.org"/>
                    <value value="1000000005"/>
                    <assigner>
                        <display value="i2b2"/>
                    </assigner>
                </identifier>
                <active value="true"/>
                <name>
                    <use value="anonymous"/>
                    <family value="anonymous"/>
                    <given value="anonymous"/>
                </name>
                <gender value="female"/>
                <birthDate value="1973-06-25">
                    <extension url="http://hl7.org/fhir/StructureDefinition/patient-birthTime">
                        <valueDateTime value="1973-06-25T00:00:00Z"/>
                    </extension>
                </birthDate>
                <deceasedBoolean value="false"/>
                <address>
                    <use value="home"/>
                </address>
                <maritalStatus>
                    <coding>
                        <system value="http://hl7.org/fhir/v3/MaritalStatus"/>
                        <code value="S"/>
                        <display value="Never married"/>
                    </coding>
                </maritalStatus>
                <managingOrganization>
                    <reference value="Organization/1"/>
                </managingOrganization>
            </Patient>
        </resource>
    </entry>
    <entry>
        <resource>
            <Patient>
                <id value="1000000005"/>
                <meta>
                    <versionId value="1"/>
                    <lastUpdated/>
                </meta>
                <text>
                    <status value="generated"/>
                    <ns2:div>

                        <ns2:table>
                            <ns2:tbody>
                                <ns2:tr>
                                    <ns2:td>Id</ns2:td>
                                    <ns2:td>1000000005</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Zip</ns2:td>
                                    <ns2:td>01889</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Gender</ns2:td>
                                    <ns2:td>female</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>BirthDate</ns2:td>
                                    <ns2:td>1973-06-25T00:00:00Z</ns2:td>
                                </ns2:tr>
                                <ns2:tr>
                                    <ns2:td>Marital Status</ns2:td>
                                    <ns2:td>Never married</ns2:td>
                                </ns2:tr>
                            </ns2:tbody>
                        </ns2:table>
                    </ns2:div>
                </text>
                <extension url="http://hl7.org/fhir/StructureDefinition/us-core-race">
                    <valueCodeableConcept>
                        <coding>
                            <system value="http://hl7.org/fhir/v3/Race"/>
                            <code value="UNK"/>
                        </coding>
                    </valueCodeableConcept>
                </extension>
                <extension url="http://hl7.org/fhir/StructureDefinition/us-core-ethnicity">
                    <valueCodeableConcept>
                        <coding>
                            <system value="http://hl7.org/fhir/v3/Ethnicity"/>
                            <code value="UNK"/>
                        </coding>
                    </valueCodeableConcept>
                </extension>
                <identifier>
                    <use value="usual"/>
                    <type>
                        <coding>
                            <system value="http://hl7.org/fhir/v2/0203"/>
                            <code value="MR"/>
                        </coding>
                    </type>
                    <system value="http://fhir.i2b2.org"/>
                    <value value="1000000005"/>
                    <assigner>
                        <display value="i2b2"/>
                    </assigner>
                </identifier>
                <active value="true"/>
                <name>
                    <use value="anonymous"/>
                    <family value="anonymous"/>
                    <given value="anonymous"/>
                </name>
                <gender value="female"/>
                <birthDate value="1973-06-25">
                    <extension url="http://hl7.org/fhir/StructureDefinition/patient-birthTime">
                        <valueDateTime value="1973-06-25T00:00:00Z"/>
                    </extension>
                </birthDate>
                <deceasedBoolean value="false"/>
                <address>
                    <use value="home"/>
                </address>
                <maritalStatus>
                    <coding>
                        <system value="http://hl7.org/fhir/v3/MaritalStatus"/>
                        <code value="S"/>
                        <display value="Never married"/>
                    </coding>
                </maritalStatus>
                <managingOrganization>
                    <reference value="Organization/1"/>
                </managingOrganization>
            </Patient>
        </resource>
    </entry>
</Bundle>



```