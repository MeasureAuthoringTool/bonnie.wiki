# Adding new data criteria

For an example, we will add "Immunization, Administered" and "Immunization, Allergy" to Bonnie.

Documentation for "Immunization, Administered" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 39
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 179

Documentation for "Immunization, Allergy" can be found in:
* [QMD 4.2](https://ecqi.healthit.gov/system/files/qdm_4_2.pdf) page 40
* [HQMF QDM IG](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=346) vol 2 page 183

## HQMF

### lib/hqmf-model/data_criteria.json

`data_criteria.json` is used in `lib/hqmf-model/data_criteria.rb`. In `data_criteria.rb`, `data_criteria.json` is parsed to create a settings mapping

To add "Immunization, Administered", add the following:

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


To add "Immunization, Allergy", add the following:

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
* `title`:
* `category`: The QDM datatype. This is used as `data_criteria.rb` as a way to collect multiple data criteria with the same data type together (e.g. "Immunization, Administered" and "Immunization, Ordered").
* `definition`:
* `status`:
* `sub_category`:
* `hard_status`:
* `patient_api_function`:
* `not_supported`:

## SimpleXML