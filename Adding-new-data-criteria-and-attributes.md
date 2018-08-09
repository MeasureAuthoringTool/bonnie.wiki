* [Adding new data criteria](#adding-new-data-criteria)
* [Adding new attributes](#adding-new-attributes)
* [QDM 5.0 updates for CQL](#qdm-50-updates-for-cql)

# Adding new data criteria

**For CQL, this documentation is in the CQL HQMF IG**
* [CQL HQMF IG for CQL 1.3 published August 2018](https://github.com/projecttacoma/bonnie/wiki/files/V3_IG_CQL_HQMF_R1_STU3_2018AUG.zip)

For an example, we will add "Immunization, Administered" and "Immunization, Allergy" to Bonnie.

Documentation for "Immunization, Administered" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 39
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 179

Documentation for "Immunization, Allergy" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 40
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 183

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/hqmf-model/data_criteria.json

`data_criteria.json` is used in `lib/hqmf-model/data_criteria.rb`. In `data_criteria.rb`, `data_criteria.json` is parsed to create a settings mapping

To add "Immunization, Administered", add the following (note that `status` is used):

```json
  "immunization_administered":{
      "title":"immunization, administered",
      "category":"immunizations",
      "definition":"immunization",
      "status":"administered",
      "sub_category":"",
      "hard_status":true,
      "patient_api_function":"allMedications",
      "not_supported":false},
```


To add "Immunization, Allergy", add the following (note that `sub_category` is used and `definition` is different):

```json
  "immunization_allergy":{
      "title":"immunization, allergy",
      "category":"immunizations",
      "definition":"immunization_allergy",
      "status":"",
      "sub_category":"allergy",
      "hard_status":false,
      "patient_api_function":"allergies",
      "not_supported":false},
```

For each field:
* key: The QDM datatype and status or the QDM datatype and subcategory.
* `title`: The QDM datatype (singular) concatenated with the status or subcategory.
* `category`: The QDM datatype (plural). This is used as `data_criteria.rb` as a way to collect multiple data criteria with the same data type together (e.g. "Immunization, Administered" and "Immunization, Ordered"). This is the name of the field in the patient record (`lib/health-data-standards/models/record.rb`).
* `definition`: The datatype (singular) combined with the subcategory. This is used within `lib/health-data-standards/util/hqmfr2_template_oid_map.json`. _[Lizzie note: I do not know why this is combined with subcategory or why this is a separate field from category. They seem materially the same if subcategory isn't included. Subcategory is always removed from this field when it is used in the code.]_
* `status`: An action on the datatype. Examples are `Recommended`, `Ordered`, `Performed`, and `Administered`. This is used within `lib/health-data-standards/util/hqmfr2_template_oid_map.json`.
* `sub_category`: A modifier on the datatype that is not an action. Examples are `Allergy`, `Adverse Event`, `From Patient to Provider`. _[Lizzie note: This seems functionally the same as `status` and is used in place of `status` in the code when `status` isn't present. `status` and `sub_category` never seem to both be present in a data criteria, so these are basically the same thing.]_
* `hard_status`: A flag that defines how logic around this criteria should be processed. `false` means that events without a `status` field (in addition to data criteria with a matching status field) can be included in calculations around this data criteria. `true` means that only data criteria with a matching status field can be included in calculations around this data criteria.
* `patient_api_function`: How this type of data criteria on the patient model is accessed through the Patient API. This will either be in the [Patient API repository](https://github.com/projecttacoma/patientapi) (`app/assets/javascripts/patient.js.coffee`) or in the [HQMF2JS repository](https://github.com/projecttacoma/hqmf2js) (`app/assets/javascripts/patient_api_extension.js.coffee`).
* `not_supported`: Whether or not this data criteria is supported within Bonnie (i.e. whether or not there's a Patient API function).

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/util/hqmfr2_template_oid_map.json

**For CQL** this needs to be added to `hqmfr2cql_template_oid_map.json`.

`hqmfr2_template_oid_map.json` is used in `lib/health-data-standards/util/hqmf_template_helper.rb` to get the template OID based on the `definition` and `status` of a data criteria, or vice-versa. This is used to help parse HQMF and also to help generate QRDA.

To add "Immunization, Administered", add the following (note that `status` is used):

```json
  "2.16.840.1.113883.10.20.28.3.112":{
      "definition":"immunization",
      "status":"administered",
      "negation":false},
```

To add "Immunization, Allergy", add the following (note that `status` is not used and `definition` is different):

```json
  "2.16.840.1.113883.10.20.28.3.114":{
      "definition":"immunization_allergy",
      "status":"",
      "negation":false},
```

For each field:
* `key`: The HQMF template OID for the data criteria.
* `definition`: The data criteria definition as defined in `lib/hqmf-model/data_criteria.json`.
* `status`: The data criteria status as defined in `lib/hqmf-model/data_criteria.json`.
* `negation`: Whether or not the data criteria can be negated. This is determined by the presence of `negationRationale` in the QDM model.

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/hqmf-parser/2.0/value_set_helper.rb

**For CQL** this goes in lib/hqmf-parser/cql/value_set_helper.rb

`value_set_helper.rb` is used in `lib/hqmf-parser/2.0/data_criteria_helpers/dc_post_processing.rb` to get the appropriate value set for the data criteria. `value_set_helper.rb` contains a mapping between HQMF template OIDs and the xpath to the value set referenced within the template. If a result is included in the template, it also includes an xpath to the result. 

To add "Immunization, Administered", you'd add:

```ruby
'2.16.840.1.113883.10.20.28.3.112' => { valueset_path: "./*/cda:participation[@typeCode='CSM']/cda:role/cda:playingManufacturedMaterial[@classCode='MMAT']/cda:code", result_path: nil }
```

You can see this by looking at the [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346). In volume 2 on page 179 it describes the structure of the "Immunization, Administered" data criteria. On page 183, it gives an example of this data type.

```xml
<substanceAdministrationCriteria classCode="SBADM" moodCode="EVN">
  <templateId>
    <item root="2.16.840.1.113883.10.20.28.3.112"/>
  </templateId>
  <id root="de28ff02-d2cf-436e-898a-58eb49e15b47"/>
  <code code="416118004" codeSystem="2.16.840.1.113883.6.96">
    <displayName value="Administration"/>
  </code>
  <title value="Immunization, Administered"/>
  <statusCode code="completed"/>
  <participation typeCode="CSM">
    <role classCode="MANU">
      <playingManufacturedMaterial classCode="MMAT" determinerCode="KIND">
        <code valueSet="{$QDMElementValueSetOID}"/>
      </playingManufacturedMaterial>
    </role>
  </participation>
</substanceAdministrationCriteria>
```

The `<code valueSet="{$QDMElementValueSetOID}"/>` is the line that's accessed by `./*/cda:participation[@typeCode='CSM']/cda:role/cda:playingManufacturedMaterial[@classCode='MMAT']/cda:code`.

To add "Immunization, Allergy", you'd add:

```ruby
'2.16.840.1.113883.10.20.28.3.114' => { valueset_path: "./*/cda:participation[@typeCode='CSM']/cda:role/cda:playingEntity[@classCode='MMAT']/cda:code", result_path: nil }
```

You can see this by looking at the [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346). In volume 2 on page 183 it describes the structure of the "Immunization, Allergy" data criteria. On page 187, it gives an example of this data type.

```xml
<observationCriteria classCode="OBS" moodCode="EVN">
  <templateId>
    <item root="2.16.840.1.113883.10.20.28.3.114"/>
  </templateId>
  <id root="DA60953A-89EB-4255-8CCF-058996928FBB"/>
  <code code="ASSERTION" codeSystem="2.16.840.1.113883.5.4"/>
  <title value="Immunization, Allergy"/>
  <value xsi:type="CD" code="416098002" codeSystem="2.16.840.1.113883.6.96"
codeSystemName="SNOMED-CT">
    <displayName value="Drug Allergy"/>
  </value>
  <participation typeCode="CSM">
    <role classCode="MANU">
      <playingEntity classCode="MMAT" determinerCode="KIND">
        <code valueSet="{$QDMElementValueSetOID}"/>
      </playingEntity>
    </role>
  </participation>
</observationCriteria>
```

The `<code valueSet="{$QDMElementValueSetOID}"/>` is the line that's accessed by `./*/cda:participation[@typeCode='CSM']/cda:role/cda:playingEntity[@classCode='MMAT']/cda:code`.

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/models/

This directory needs to be checked to see if a new model needs to be created. It's likely that the new data type will be a variation on an existing data type, and you won't need to add a new model. However, you may need to change the existing model to make sure that it contains any new attributes.

Apparently, several of these model files were developed _before_ QDM was developed. This means there are some misalignments with QDM.

Most models inherit from the `Entry` class (in `lib/health-data-standards/models/entry.rb`). The `Entry` class provides things like `startDate`, `endDate`, `reason`, and `negationReason` (like `negationRationale`).

Also note that `authorDatetime` is the same as `startDate` and so does not need to be added to models.

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards.rb

If a new model was created in `lib/health-data-standards/models/`, then it needs to be referenced in this file:

```
require_relative 'health-data-standards/models/immunization'
```

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/models/record.rb

A reference to the new data type needs to be added to the `Record` class (this represents a patient).

You will need to add the following for immunizations:

```ruby
  embeds_many :immunizations
```

And then add `immunizations` to the `Sections` array:

```ruby
  Sections = [:allergies, :care_goals, :conditions, :encounters, :immunizations, :medical_equipment,
   :medications, :procedures, :results, :communications, :family_history, :social_history, :vital_signs, :support, :advance_directives,
   :insurance_providers, :functional_statuses]
```

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/resources/model_json_schema/

This set of models was potentially going to be used by the pop health team. However, it is no longer being used. These do not need to be updated, but it may be a best practice to do so anyways. This is under consideration.

## ~[Patient API](https://github.com/projecttacoma/patientapi):app/assets/javascripts/~

**For CQL** Updates to this file are not needed.

This directory needs to be checked to see if a new model needs to be created for the Patient API. It's likely that the new data type will be a variation on an existing data type, and you won't need to add a new model. However, you may need to change the existing model to make sure that it contains any new attributes.

Apparently, several of these model files were developed _before_ QDM was developed. This means there are some misalignments with QDM.

Most models inherit from the `CodedEntry` class (in `app/assets/javascripts/core.js.coffee`). The `CodedEntry` class provides things like `startDate`, `endDate`, `reason`, and `negationReason` (like `negationRationale`).

Models in this file get used within the `app/assets/javascripts/patient.js.coffee` file.

## ~[Patient API](https://github.com/projecttacoma/patientapi):app/assets/javascripts/patient.js.coffee~

**For CQL** Updates to this file are not needed.

This file needs to be modified to reference any new models that needed to be created.

You add a dependency at the top of the file:

```coffee
# =require immunization.js.coffee
```

And then add a reference to a set of objects for the new model:

```coffee
  ###*
  @returns {hQuery.CodedEntryList} A list of {@link Immunization} objects
  ###
  immunizations: ->
    list = new hQuery.CodedEntryList
    if @json['immunizations']
      for immunization in @json['immunizations']
        list.pushIfUsable(new hQuery.Immunization(immunization))
    list
```

This is what gets used in the `patient_api_function` field in [health-data-standards](https://github.com/projectcypress/health-data-standards):`lib/hqmf-model/data_criteria.json`.

## [CQL QDM Patient API](https://github.com/projecttacoma/cql_qdm_patientapi):app/assets/javascripts/datatypes/

The appropriate data type needs to be added to this file and linked to the HDS model.

## [Bonnie](https://github.com/projecttacoma/bonnie):lib/generation/generator.rb

You need to add an entry here to map what's in [health-data-standards](https://github.com/projectcypress/health-data-standards):`lib/health-data-standards/models/record.rb`
 to what's in [Patient API](https://github.com/projecttacoma/patientapi):`app/assets/javascripts/patient.js.coffee` (or [HQMF2JS](https://github.com/projecttacoma/hqmf2js) `app/assets/javascripts/patient_api_extension.js.coffee`). This only seems to be necessary when there's a difference between the two, so immunizations is not included. As another example, here's care goals:

```ruby
      when :careGoals
        "care_goals"
```

## [Bonnie](https://github.com/projecttacoma/bonnie):lib/assets/hqmf_template_oid_map.json

**DO NOT CHANGE THIS FILE!** For some reason, this is an exact duplicate of [health-data-standards](https://github.com/projectcypress/health-data-standards):`lib/health-data-standards/util/hqmf_template_oid_map.json` WHICH IS THE R1 VERSION OF HQMF! This must mean this is no longer used...

## [Bonnie](https://github.com/projecttacoma/bonnie):app/assets/javascripts/models/measure.js.coffee

This file is the thorax measure model. Information needs to be added mapping the new data criteria to its unique attributes.

This mapping defines what fields are included in the dropdown selection in the Bonnie Patient Builder view.

For immunizations, this is:
```coffee
typeInclusions =
  ...
  immunizations: ['route', 'dose', 'reaction']
  ...
```

**NOTE:** If the data criteria can have a `result` or can be negated, this is done in `app/assets/javascripts/models/data_criteria.js.coffee`.

## [Bonnie](https://github.com/projecttacoma/bonnie):app/assets/javascripts/models/data_criteria.js.coffee

If the data criteria can have a result, this is where that information goes. In the `canHaveResult` method, add the data criteria name (the `definition` concatenated with the `status` if it exists) to the following array:

```coffee
    criteriaType in ['diagnostic_study_performed', 'functional_status_performed', 'intervention_performed', 'laboratory_test_performed',
                     'physical_exam_performed', 'procedure_performed', 'risk_category_assessment']
```

If the data criteria can be negated, the data criteria is added to the `negationList` in the `canHaveNegation` method.

```coffee
    negationList = 
      device:           ['applied', 'ordered', 'recommended']
      diagnostic_study: ['performed', 'ordered', 'recommended']
      encounter:        ['ordered', 'performed', 'recommended']
      function_status:  ['ordered', 'performed', 'recommended']
      immunization:     ['administered', 'ordered']
      intervention:     ['ordered', 'performed', 'recommended']
      laboratory_test:  ['ordered', 'performed', 'recommended']
      medication:       ['administered', 'discharge', 'dispensed', 'ordered']
      physical_exam:    ['ordered', 'performed', 'recommended']
      procedure:        ['ordered', 'performed', 'recommended']
      substance:        ['administered', 'ordered', 'recommended']
```

# Adding new attributes

**For CQL, this documentation is in the CQL HQMF IG**
* [CQL HQMF IG for CQL 1.3 published August 2018](https://github.com/projecttacoma/bonnie/wiki/files/V3_IG_CQL_HQMF_R1_STU3_2018AUG.zip)

For an example, we will add a "Diagnosis" attribute to an "Encounter, Performed" data criteria.

Documentation for the "Diagnosis" attribute for "Encounter, Performed" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 38 as one of the listed attributes for the "Encounter, Performed" datatype.
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 150, page 153 in the table, page 155 number 15, page 156 in the example.

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/hqmf-model/data_criteria.rb

Diagnosis needs to be added to the `FIELDS` hash. The `FIELDS` hash only seems to be used in the SimpleXML parser to ensure that an attribute is a known attribute and to generate HQMF.

```
    FIELDS = {
              ...
              'DIAGNOSIS' => {title:'Diagnosis', coded_entry_method: :diagnosis, code:'29308-4', code_system:'2.16.840.1.113883.6.1' field_type: :value},
              ...
             }
```

For each field:
* `title`: The QDM human readable title for the attribute.
* `coded_entry_method`: this appears to be a way that fields here are referenced within Bonnie.
* `field_type`: The type of whatever will be stored for this attribute. This will often be `:timestamp` or `:value`.
* `code`: **this is not always present** The code for the entry. This should be included to make HQMF generation work properly. This is whatever code is dictated in the HQMF. For Diagnosis, this is in [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 155 and is `29308-4`.
* `code_system`: **this is not always present** This is the oid for whatever code system contains `code`. For Diagnosis, this is LOINC: `2.16.840.1.113883.6.1`. This is also located at (http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 155.
* `template_id`: These appear to be related to HQMFr1 template ids. These appear to be dangerously out of date. Don't include 'template_id'.



Diagnosis also needs to be added to the `VALUE_FIELDS` hash. `VALUE_FIELDS` is keyed by the code. The value is the same as what's used as the key for the `FIELDS` hash. `VALUE_FIELDS` is used to map the code found in the HQMF being parsed to a human readable key that's used in the `@field_values` object in `lib/hqmf-parser/2.0/data_criteria.rb`.

```
    VALUE_FIELDS = {
                    ...
                    '29308-4'   => 'DIAGNOSIS',
                    ...
                   }
```

## [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/models/

Find the model for whatever data criteria the attribute belongs to and add the attribute to that data model. For instance, "Diagnosis" belongs to "Encounter, Performed". This is represented by `lib/health-data-standards/models/encounter.rb`. For "Diagnosis", add the following:

```
field :diagnosis, type: Hash
```

## ~[Patient API](https://github.com/projecttacoma/patientapi):app/assets/javascripts/ or [HQMF2JS](https://github.com/projecttacoma/hqmf2js):app/assets/javascripts/patient_api_extension.js.coffee~

Find the model for whatever data criteria the attribute belongs to and add the attribute to that data model. For instance, "Diagnosis" belongs to "Encounter, Performed". This is represented by `app/assets/javascripts/encounter.js.coffee`. For "Diagnosis", add the following:

```coffee
  ###*
  @returns {CodedValue|CodedValue[]}
  ###
  diagnosis: ->
    if @json['diagnosis']?['codes']
      # Support for diagnosis with multiple codes
      hQuery.createCodedValues @json['diagnosis']['codes']
    else
      hQuery.createCodedValue @json['diagnosis']
```

Other attributes are much simpler, like:

```coffee
  ###*
  @returns {CodedValue}
  ###
  reaction: ->  new hQuery.createCodedValue @json['reaction']
```

Whatever code is included in the `@json[...]` should align with how the patient gets serialized into JSON. In the case of Bonnie, this is determined by the variable naming in the model files located in [health-data-standards](https://github.com/projectcypress/health-data-standards):`lib/health-data-standards/models/`.

## [CQL QDM Patient API](https://github.com/projecttacoma/cql_qdm_patientapi):app/assets/javascripts/datatypes/

The attribute needs to be added to the corresponding model.

## [Bonnie](https://github.com/projecttacoma/bonnie):app/assets/javascripts/models/measure.js.coffee

This file is the thorax measure model. Information needs to be added mapping the new attributes to their existing data criteria.

This mapping defines what fields are included in the dropdown selection in the Bonnie Patient Builder view.

For Diagnosis in Encounter, this is:
```coffee
    typeInclusions =
      ...
      encounters: ['admit_time', 'discharge_time', 'discharge_disposition', 'facility',
        'facility_arrival', 'facility_departure', 'transfer_to', 'transfer_to_time', 
        'transfer_from', 'transfer_from_time', 'principal_diagnosis', 'diagnosis']
      ...
```


**NOTE:** If `result` is what needs to be added or that the data criteria can be negated, this is done in `app/assets/javascripts/models/data_criteria.js.coffee`.

## [Bonnie](https://github.com/projecttacoma/bonnie):app/assets/javascripts/models/data_criteria.js.coffee

If the data criteria can have a result, this is where that information goes. In the `canHaveResult` method, add the data criteria name (the `definition` concatenated with the `status` if it exists) to the following array:

```coffee
    criteriaType in ['diagnostic_study_performed', 'functional_status_performed', 'intervention_performed', 'laboratory_test_performed',
                     'physical_exam_performed', 'procedure_performed', 'risk_category_assessment']
```

If the data criteria can be negated, the data criteria is added to the `negationList` in the `canHaveNegation` method.

```coffee
    negationList = 
      device:           ['applied', 'ordered', 'recommended']
      diagnostic_study: ['performed', 'ordered', 'recommended']
      encounter:        ['ordered', 'performed', 'recommended']
      function_status:  ['ordered', 'performed', 'recommended']
      immunization:     ['administered', 'ordered']
      intervention:     ['ordered', 'performed', 'recommended']
      laboratory_test:  ['ordered', 'performed', 'recommended']
      medication:       ['administered', 'discharge', 'dispensed', 'ordered']
      physical_exam:    ['ordered', 'performed', 'recommended']
      procedure:        ['ordered', 'performed', 'recommended']
      substance:        ['administered', 'ordered', 'recommended']
```

# QDM 5.0 updates for CQL

Because there is substantial bleed over from the HQMF modeling logic to all other parts of the patient and measure models, all of the steps outlined above in `hqmf-model` should be followed. If there is not yet an hqmf oid associated with a data criteria (or never will be), you will need to make something up. This should be addressed at some point in the future.
