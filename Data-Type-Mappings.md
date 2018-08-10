# HDS to QDM

|**QDM**| **HDS** | **Patient API** |
| --- | --- | --- |
| Adverse Event |||
|| `Address` | `(core.js.coffee) Address` |
|| `Allergy` | `Allergy` |
| `Assessment` | `Assessment` | `Assessment` |
|| `CareExperience` | `CareExperience` |
|| `CareGoal` | `CareGoal` |
|| `CDAIdentifier` | `(provider.js.coffee) providerID` |
|| `CodedResultValue` | `Result` |
|| `Communication` | `Communication` |
|| `Condition` | `Condition` |
|| `EncounterPrincipalDiagnosis` | `Encounter` |
|| `Encounter` | `Encounter` |
|| `Entry` | something |
|| `Facility` | `(core.js.coffee) Facility` |
|| `FamilyHistory` | `FamilyHistory` |
|| `FulfillmentHistory` | `(medication.js.coffee) Fulfillment` |
|| `FunctionalStatus` | `FunctionalStatus` |
|| `Guarantor` | `Provider` |
|| `Immunization` | `Immunization` |
|| `InsuranceProvider` | `(core.js.coffee) CodedValue` |
| `Laboratory Test` | `LabResult` | `Result` |
|| `MedicalEquipment` | `MedicalEquipment` |
| `Medication` | `Medication` | `Medication` |
| `Substance` | `Medication` | |
|| `OrderInformation` | `(medication.js.coffee) OrderInformation` |
|| `Organization` | `(core.js.coffee) Organization` |
|| `PatientPreference` | `(core.js.coffee) CodedEntryList` |
|| `Person` | `(core.js.coffee) Person` |
|| `Personable` | something |
|| `PhysicalQuantityResultValue` | `(core.js.coffee) PhysicalQuantity` |
| `Procedure` | `Procedure` | `Procedure` |
| `Physical Exam` | `Procedure` | |
| `Diagnostic Study` | `Procedure` | |
|| `ProviderPerformance` | something |
|| `ProviderPreference` | `(core.js.coffee) CodedEntryList` |
|| `Provider` | `Provider` |
|| `Record` | something |
|| `Reference` | `Exists in HQMF2js patient_api_extension.js.coffee` |
|| `ResultValue` | `Result` |
|| `Support` | (patient.js.coffee) Supports` |
|| `Telecom` | (core.js.coffee) Telecom` |
|| `ThingWithCodes` | something |
|| `Transfer` | `(core.js.coffee) CodedValue` |
|| `TreatingProvider` | `Provider` |
|| `VitalSign` | `(core.js.coffee) CodedEntryList` |

# Patient API to QDM