# Adding new data criteria

For an example, we will add "Immunization, Administered" and "Immunization, Allergy" to Bonnie.

Documentation for "Immunization, Administered" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 39
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 179

Documentation for "Immunization, Allergy" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 40
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 183

## HQMF

### [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/hqmf-model/data_criteria.json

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

### [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/util/hqmfr2_template_oid_map.json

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

### [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/hqmf-parser/2.0/value_set_helper.rb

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

### [health-data-standards](https://github.com/projectcypress/health-data-standards):lib/health-data-standards/models/record.rb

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

### [Patient API](https://github.com/projecttacoma/patientapi):app/assets/javascripts/

This directory needs to be checked to see if a new model needs to be created for the Patient API. It's likely that the new data type will be a variation on an existing data type, and you won't need to add a new model. However, you may need to change the existing model to make sure that it contains any new attributes.

Apparently, several of these model files were developed _before_ QDM was developed. This means there are some misalignments with QDM.

Most models inherit from the `CodedEntry` class (in `app/assets/javascripts/core.js.coffee`). The `CodedEntry` class provides things like `startDate`, `endDate`, `reason`, and `negationReason` (like `negationRationale`).

### [Patient API](https://github.com/projecttacoma/patientapi):app/assets/javascripts/patient.js.coffee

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

## SimpleXML