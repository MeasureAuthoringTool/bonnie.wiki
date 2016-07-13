This page references the code in [Health Data Standards](https://github.com/projectcypress/health-data-standards).

# HQMF Structure

## Data Criteria

### Human Readable

"Diagnosis: Pregnancy" overlaps "Measurement Period"

### HQMF

```
         <entry typeCode="DRIV">
            <localVariableName value="DxPregnancyoverlapsMP_ZofZ9"/>
            <observationCriteria classCode="OBS" moodCode="EVN">
               <templateId>
                  <item root="2.16.840.1.113883.10.20.28.3.110"/>
               </templateId>
               <id extension="Overlaps_E55032C9-B362-410D-8F4F-B49D73B52494"
                   root="01DE3A61-0916-4A43-9ADB-51160DBC2CAA"/>
               <code code="282291009" codeSystem="2.16.840.1.113883.6.96" codeSystemName="SNOMED CT">
                  <displayName value="Diagnosis"/>
               </code>
               <title value="Diagnosis"/>
               <statusCode code="COMPLETED"/>
               <value valueSet="2.16.840.1.113883.3.526.3.378" xsi:type="CD">
                  <displayName value="Pregnancy Grouping Value Set"/>
               </value>
               <temporallyRelatedInformation typeCode="OVERLAP">
                  <qdm:temporalInformation precisionUnit="min"/>
                  <criteriaReference classCode="OBS" moodCode="EVN">
                     <id extension="measureperiod" root="40280381-3e93-d1af-013e-a4cb000f46a4"/>
                  </criteriaReference>
               </temporallyRelatedInformation>
            </observationCriteria>
         </entry>
```
