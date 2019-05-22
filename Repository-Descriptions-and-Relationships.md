# Descriptions and Relationships
## Bonnie
[git repository](https://github.com/projecttacoma/bonnie)

Bonnie is an application that enables measure developers to test their electronic clinical quality measures (eCQMs) by creating a test deck of synthetic patient records. These synthetic patient records are calculated against the measure logic and help ensure that the clinical intent of the measure is being met.

Bonnie depends on:
* [cqm-parsers](https://github.com/projecttacoma/cqm-parsers)
* [cqm-models](https://github.com/projecttacoma/cqm-models)
* [cqframework/cql-execution](https://github.com/cqframework/cql-execution)
* [cqm-execution](https://github.com/projecttacoma/cqm-execution)
* [cqm-execution-service](https://github.com/projecttacoma/cqm-execution-service)
* [cqm-reports](https://github.com/projecttacoma/cqm-reports)

## cqm-parsers
[git repository](https://github.com/projecttacoma/cqm-parsers)

This project contains libraries for parsing HQMF documents and parsing MAT packages.

## cqm-models
[git repository](https://github.com/projecttacoma/cqm-models)

This library contains auto generated Mongoid (Ruby) and Mongoose (JavaScript) models that correspond to the QDM (Quality Data Model) specification.

## cqframework/cql-execution
[git repository](https://github.com/cqframework/cql-execution)

The CQL Execution Framework is a set of CoffeeScript libraries that can execute CQL artifacts expressed as JSON ELM.

## cqm-execution
[git repository](https://github.com/projecttacoma/cqm-execution)

This repository contains an npm module for calculating eCQMs (electronic clinical quality measures) written in CQL (clinical quality language), using the Project Tacoma [CQM models](https://github.com/projecttacoma/cqm-models).

cqm-execution depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)

## cqm-execution-service
[git repository](https://github.com/projecttacoma/cqm-execution-service)

A Dockerized node based service for calculating clinical quality measures.

cqm-execution-service depends on:
* [cqm-execution](https://github.com/projecttacoma/cqm-execution)
* [cqm-models](https://github.com/projecttacoma/cqm-models)

## cqm-reports
[git repository](https://github.com/projecttacoma/cqm-reports)

A library for importing and exporting reporting standards for eCQMs, in particular, QRDA.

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

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/PatientRepresentation.png" alt="Patient Representation Between Repositories">

<img src="https://raw.githubusercontent.com/wiki/projecttacoma/bonnie/images/PatientRepresentation2.png" alt="Additional Patient Representation Between Repositories">

