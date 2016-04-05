#### Links
* i2b2-fhir-cell https://github.com/waghsk/i2b2-fhir-cell


#### Patient Bundle (FHIR Patient Resource)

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

#### Medication Bundle (FHIR Medication Resource)

```xml

<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <Medication xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-14"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p>Name:</p>
          <p>Code:00364246533</p>
        </div>
      </text>
      <code>
        <coding>
          <system value="http://../NDC"/>
          <code value="00364246533"/>
          <primary value="true"/>
        </coding>
      </code>
    </Medication>
  </resource>
</entry>
<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <MedicationStatement xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-14"/>
      <effectivedateTime value="2010-06-22T00:00:00+05:00"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p/>
          <p>refer to Medication Resource</p>
        </div>
      </text>
      <!--<status value="active"/>-->
      <patient>
        <reference value="Patient/1000000005"/>
      </patient>
      <!-- <prescriber>
    <reference value="Practitioner/example"/>
  </prescriber>
    <start value="{$sd}"/>
    <end value="{$ed}"/>
-->
      <medicationReference>
        <reference value="Medication/1000000005-14"/>
      </medicationReference>
      <status value="completed"/>
      <dosageInstruction>
        <timingSchedule>
          <repeat>
            <frequency value="3"/>
            <duration value="1"/>
            <units value="d"/>
          </repeat>
        </timingSchedule>
        <route>
          <coding>
            <system value="http://snomed.info/sct"/>
            <code value="UNK"/>
            <display value="UNK"/>
            <primary value="true"/>
          </coding>
        </route>
        <doseQuantity>
          <value value="5"/>
          <units value="gm"/>
          <system value="http://unitsofmeasure.org"/>
          <code value="gm"/>
        </doseQuantity>
      </dosageInstruction>
    </MedicationStatement>
  </resource>
</entry>


```


#### Labs Bundle (FHIR Observation Resource)

```xml

<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <Observation xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-205"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p/>
        </div>
      </text>
      <code>
        <coding>
          <system value="http://loinc.org"/>
          <code value="LOINC:787-2"/>
          <display value=""/>
          <primary value="true"/>
        </coding>
      </code>
      <effectiveDateTime value="2009-09-17T00:00:00+05:00"/>
      <valueQuantity>
        <value value="89"/>
        <system value="http://unitsofmeasure.org"/>
        <units value="fl"/>
      </valueQuantity>
      <!--   the mandatory quality flags:   -->
      <status value="final"/>
      <reliability value="ok"/>
      <subject>
        <reference value="Patient/1000000005"/>
      </subject>
    </Observation>
  </resource>
</entry>
<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <Observation xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-206"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p/>
        </div>
      </text>
      <code>
        <coding>
          <system value="http://loinc.org"/>
          <code value="LOINC:788-0"/>
          <display value=""/>
          <primary value="true"/>
        </coding>
      </code>
      <effectiveDateTime value="2009-09-17T00:00:00+05:00"/>
      <valueQuantity>
        <value value="13"/>
        <system value="http://unitsofmeasure.org"/>
        <units value="%"/>
      </valueQuantity>
      <!--   the mandatory quality flags:   -->
      <status value="final"/>
      <reliability value="ok"/>
      <subject>
        <reference value="Patient/1000000005"/>
      </subject>
    </Observation>
  </resource>
</entry>

```

#### Diagnosis Bundle (FHIR Condition Resource)

```xml

<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <Condition xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-116"/>
      <status value="generated"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p>Name:</p>
          <p>Code:707.10</p>
        </div>
      </text>
      <patient>
        <reference value="Patient/1000000005"/>
      </patient>
      <onsetdateTime value="2009-09-22T00:00:00+05:00"/>
      <verificationStatus value="confirmed"/>
      <code>
        <coding>
          <system value="http://hl7.org/fhir/sid/icd-9"/>
          <code value="707.10"/>
        </coding>/</code>
      <category>
        <coding>
          <system value="http://hl7.org/fhir/condition-category"/>
          <code value="diagnosis"/>
          <display value="Diagnosis"/>
        </coding>
      </category>
      <clinicalStatus value="active"/>
    </Condition>
  </resource>
</entry>
<entry xmlns="http://hl7.org/fhir" xmlns:ns3="http://i2b2.harvard.edu/fhir/core">
  <resource>
    <Condition xmlns:ns2="http://www.w3.org/1999/xhtml">
      <id value="1000000005-117"/>
      <status value="generated"/>
      <text>
        <status value="generated"/>
        <div xmlns="http://www.w3.org/1999/xhtml">
          <p>Name:</p>
          <p>Code:V49.9</p>
        </div>
      </text>
      <patient>
        <reference value="Patient/1000000005"/>
      </patient>
      <onsetdateTime value="2009-09-30T00:00:00+05:00"/>
      <verificationStatus value="confirmed"/>
      <code>
        <coding>
          <system value="http://hl7.org/fhir/sid/icd-9"/>
          <code value="V49.9"/>
        </coding>/</code>
      <category>
        <coding>
          <system value="http://hl7.org/fhir/condition-category"/>
          <code value="diagnosis"/>
          <display value="Diagnosis"/>
        </coding>
      </category>
      <clinicalStatus value="active"/>
    </Condition>
  </resource>
</entry>



```