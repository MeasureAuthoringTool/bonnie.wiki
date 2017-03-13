# Descriptions and Relationships
## Bonnie
[git repository](https://github.com/projecttacoma/bonnie)

Bonnie is an application that enables measure developers to test their electronic clinical quality measures (eCQMs) by creating a test deck of synthetic patient records. These synthetic patient records are calculated against the measure logic and help ensure that the clinical intent of the measure is being met.

Bonnie depends on:
* Bonnie Bundler
* Health Data Standards
* Quality Measure Engine
* HQMF2js
* HQuery Patient API
* SimpleXML Parser

## Bonnie Bundler
[git repository](https://github.com/projecttacoma/bonnie_bundler)

Bonnie Bundler manages loading XML or MAT packages and outputting reports. It uses the Health Data Standards library to manage the HQMF XML loading and the SimpleXML Parser to manage the SimpleXML loading. It uses the Quality Measure Engine for creating bundle export. The bundle exports are used by the Cypress team. Bonnie Bundler is given a configuration file from Bonnie (`bonnie/config/bonnie.yml`).

Bonnie Bundler depends on:
* Health Data Standards
* Quality Measure Engine
* HQMF2js
* HQuery Patient API
* SimpleXML Parser

## Health Data Standards
[git repository](https://github.com/projectcypress/health-data-standards)

Health Data Standards is a library that parses and generates various health data standards. Relevant to Bonnie, Health Data Standards manages parsing HQMF-QDM measures and puts them into an HQMF document model. Additionally, Health Data Standards generates the QRDA documents associated with the synthetic patient test sets included in Bonnie.

Health Data Standards does not have any internal dependencies.

## HQMF2js
[git repository](https://github.com/projecttacoma/hqmf2js)

HQMF2js takes a measure represented as an HQMF document model (as defined in Health Data Standards) and converts the measure logic to javascript code to be used in client-side measure calculations.

HQMF2js depends on
* HQuery Patient API
* Health Data Standards.

## hQuery Patient API
[git repository](https://github.com/projecttacoma/patientapi)

The hQuery Patient API creates an interface to allow patient calculations to be done across patient models. In Bonnie, the Patient API is only used in the auto-generated JavaScript logic. It takes a patient model as an argument. The resulting patient object is used in all of the calculation methods.

hQuery Patient API does not have any internal dependencies.

## Quality Measure Engine
[git repository](https://github.com/pophealth/quality-measure-engine)

The Quality Measure Engine calculates clinical quality measures over a given population. The results are output in JSON and the measure logic is output in JavaScript. The Quality Measure Engine is exclusively used in Bonnie to create bundles for Cypress. It is used by the Bonnie Bundler project.

Quality Measure Engine has no internal dependencies.

## SimpleXML Parser
[git repository](https://github.com/projecttacoma/simplexml_parser)

SimpleXML Parser parses the MAT SimpleXML format into the HQMF Document model, the representation of a measure in Health Data Standards.

SimpleXML Parser depends on
* Health Data Standards

# Diagrams

## Parsing measure uploads

### MAT package
<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/MAT_package_upload.png" alt="MAT package upload repository flow" width="600">

### HQMF XML
<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/HQMF_upload.png" alt="HQMF upload repository flow" width="300">

### SimpleXML
<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/SimpleXML_upload.png" alt="SimpleXML upload repository flow" width="600">

## Measure Logic Generation (on Measure Upload)

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/upload_measure.png" alt="Upload measure repository flow" width="300">

## QRDA Export
<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/export_qrda.png" alt="Export QRDA repository flow" width="300">

## Patient Calculation

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/calculate_patient.png" alt="Calculate patient repository flow" width="300">

## Patient Representation

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/PatientRepresentation1.png" alt="Patient Representation Between Repositories">

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/PatientRepresentation2.png" alt="Additional Patient Representation Between Repositories">

