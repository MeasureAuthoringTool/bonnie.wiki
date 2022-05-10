# Descriptions and Relationships
## Bonnie
[git repository](https://github.com/MeasureAuthoringTool/bonnie)

Bonnie is an application that enables measure developers to test their electronic clinical quality measures (eCQMs) by creating a test deck of synthetic patient records. These synthetic patient records are calculated against the measure logic and help ensure that the clinical intent of the measure is being met.

Bonnie depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)
* [cqm-parsers](https://github.com/projecttacoma/cqm-parsers)
* [cqm-reports](https://github.com/projecttacoma/cqm-reports)
* [cqframework/cql-execution](https://github.com/cqframework/cql-execution)
* [cqm-execution](https://github.com/projecttacoma/cqm-execution)
* [cqm-execution-service](https://github.com/projecttacoma/cqm-execution-service)

## cqm-models
[git repository](https://github.com/projecttacoma/cqm-models)

This library contains auto generated Mongoid (Ruby) and Mongoose (JavaScript) models that correspond to the QDM (Quality Data Model) specification.

This library depends on:
* [cqframework/cql-execution](https://github.com/cqframework/cql-execution)

## cqm-parsers
[git repository](https://github.com/projecttacoma/cqm-parsers)

This project contains libraries for parsing HQMF documents and parsing MAT packages.

This library depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)

## cqm-reports
[git repository](https://github.com/projecttacoma/cqm-reports)

A library for importing and exporting reporting standards for eCQMs, in particular, QRDA.

This library depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)

## cqframework/cql-execution
[git repository](https://github.com/cqframework/cql-execution)

The CQL Execution Framework is a set of CoffeeScript libraries that can execute CQL artifacts expressed as JSON ELM.

## cqm-execution
[git repository](https://github.com/projecttacoma/cqm-execution)

This repository contains an npm module for calculating eCQMs (electronic clinical quality measures) written in CQL (clinical quality language), using the Project Tacoma [CQM models](https://github.com/projecttacoma/cqm-models).

This library depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)
* [cqframework/cql-execution](https://github.com/cqframework/cql-execution)

## cqm-execution-service
[git repository](https://github.com/projecttacoma/cqm-execution-service)

A Dockerized node-based service for calculating clinical quality measures.

This library depends on:
* [cqm-models](https://github.com/projecttacoma/cqm-models)
* [cqframework/cql-execution](https://github.com/cqframework/cql-execution)
* [cqm-execution](https://github.com/projecttacoma/cqm-execution)

# Diagrams

## Repository dependency chart

<img src="https://raw.githubusercontent.com/wiki/MeasureAuthoringTool/bonnie/images/repo_dependencies.png" alt="Repository dependencies" width="800">

## Parsing MAT packages

<img src="https://raw.githubusercontent.com/wiki/MeasureAuthoringTool/bonnie/images/measure_upload.png" alt="Measure Upload" width="500">

## Front-End Patient Calculation

<img src="https://raw.githubusercontent.com/wiki/MeasureAuthoringTool/bonnie/images/front_end_calculation.png" alt="Front end patient calculation" width="800">

## Back-End Patient Calculation

<img src="https://raw.githubusercontent.com/wiki/MeasureAuthoringTool/bonnie/images/back_end_calculation.png" alt="Back end patient calculation" width="800">

## QRDA Export

<img src="https://raw.githubusercontent.com/wiki/MeasureAuthoringTool/bonnie/images/qrda_export.png" alt="QRDA export" width="500">
