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


#### Diagnosis Report Bundle (FHIR DiagnosisReport Resource)

```xml

<Bundle xmlns:ns3="http://i2b2.harvard.edu/fhir/core" xmlns="http://hl7.org/fhir">
  <entry>
    <resource>
      <DiagnosticReport>
        <id value="1000000005-1"/>
        <text>
          <status value="generated"/>
          <div xmlns="http://www.w3.org/1999/xhtml">AM9M6FUP9IUFK32RJBUSCE0G98FTLOP65DDCHKP4J4U57EGGQ199E047JV5OERLFEETGMS371QUHK79IUQ032UB11JA3R4F6HP96GFPGBRH2QMHQGALMN37GSJ2JKKED93F2904TIM1AFPDDKV1ET9H96R2SERU7CP18QHMQN5OVIQFQCFLEMF7T8RB5CA5V4FAA8TVJ5M8JBP7!DOB9GICKH2DDV2BU9C67BTNQF32OC57L230VVDU776LP9INLVE1CF824MGQULI9RB67794EVDC6RNB26BPRD1PL3CSMFBQC02URFN10RBVMSTNOFOC70DFUQ75V7H22HHBDRU40K8IQGI6TE1OC7MCJHQ76AEFT5AQMF39TFMDUHGDA9RH048J3359JCCPQA8U1BS559N8ICK44J2QI1UH0969PRF5S1KN5KSDG6S121LETC6O6I7HU6F3I87MV2LS2!A5PID44ED7VAEF7PEC2N2K1RN185ITP5Q8U49O47HTFN253RQ7R85ENR85LO818DEBJ0F8BCQ21U1F14F90J3C58LM!125NQR9435FG!117073UUP861K3IDHQI9Q28PL8FFLOH6AASBF41982K9T5LPVU9146OUNNUDE6CGM3V62K8EB5O8IJ6I3KDSRQ3AC6D655O62PCRV98B9H1437N5RS9DPG8S5DGNE6FMM!3504P2HCNORRE65VG4FR1H0DPRA12FUQUQI4GIRAUCLP87S16BP89R50O9U4VQHA5CE1B042U6RM0GACLSB24RCFL6BCTFDA4OOTGSEJ9F0SOF0EBIHDOB46G4ERVBMFICFEMG6RG8MOSI!1ICP0BLBKBDC47IDQQQF5U7AJMBE4Q2RT2MDVEADM1GL310EB9TPDGA9ASALMN19OC5MC967VL0MNMETJKB4S73GGEA8B9IJLEK36DNM753E9P3OCD17GDR29T6IN2G7DM3HAP0R3IUS8Q81HQB3SGNEL6ES6JAFK8D3MEU7EDCGQOEMBMVIH5EIM0VCS9HO8LRB2A1DM7OAJPD!7QLT5N1IB31OODRTDBMJKTS8CPESO8ED6RM0PBT4T3DPPMK5C6P0US3J1REQBMNG!POJN2LDJ5TND!HFB71DT9D60!!CK1HQKPFDJI15B0SCUGFPP8H4U8V1H8BVRLT5KC4DASRR9DDCM7OBEUT0INQDJ0U24ANJ8D28M1QUU2FO041FK4I0KE2BMQ7TA0RUF15F80SQ5S1PKDS7399ICMTME2E2N2EDIJFMEM2IB55N963Q61FROCUFPP0VQ32EFNK6D3GUKF7NJ0GGE1BQLDJBV7ME9S81RSH4HNA82VIFKB3TR49UOPB01A2V556EMJ2S25L2JJSPDA0TPAF9OJ5H10OU3VT</div>
        </text>
        <status value="final"/>
        <code>
          <coding>
            <system value="http://loinc.org"/>
            <code value="72230-6"/>
          </coding>
        </code>
        <subject>
          <reference value="Patient/1000000005"/>
        </subject>
        <effectiveDateTime value="2003-09-09T00:00:00+05:00"/>
        <issued value="2003-09-09T00:00:00+05:00"/>
        <performer>
          <reference value="Organization/TODO"/>
        </performer>
      </DiagnosticReport>
    </resource>
  </entry>
  <entry>
    <resource>
      <DiagnosticReport>
        <id value="1000000005-2"/>
        <text>
          <status value="generated"/>
          <div xmlns="http://www.w3.org/1999/xhtml">Radiology: MRI

Report Status: Final
Exam: MRI LoExtJt W/O
Ordering Provider: Burns, Frank M.D.

HISTORY: 
Questioning arthritis right ankle/foot

REPORT:
TECHNIQUE: Multiplanar MR of the right ankle was obtained per standard departmental protocol, without administration of Gadolinium.

COMPARISON: There are no prior studies available for comparison.

FINDINGS:
There are multifocal findings of narrowed joint spaces, subchondral cyst formation, marginal and central erosions involving many of the bony interfaces, consistent with an inflammatory arthropathy. There is diffuse soft tissue edema, as well as edematous changes of the muscles around the ankle joint, consistent with an inflammatory versus infections process. 

IMPRESSION:
Finding consistent with inflammatory arthritis.

[report_end]</div>
        </text>
        <status value="final"/>
        <code>
          <coding>
            <system value="http://loinc.org"/>
            <code value="72230-6"/>
          </coding>
        </code>
        <subject>
          <reference value="Patient/1000000005"/>
        </subject>
        <effectiveDateTime value="2003-09-09T00:00:00+05:00"/>
        <issued value="2003-09-09T00:00:00+05:00"/>
        <performer>
          <reference value="Organization/TODO"/>
        </performer>
      </DiagnosticReport>
    </resource>
  </entry>
</Bundle>


```