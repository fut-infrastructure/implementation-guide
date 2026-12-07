# Introduction
PatientAnswerSignificance holds individualised triage indicators for one patient. It is a slim copy of an ehealth-questionnaire. It contains the item structure (`linkId` and `type`) and the `ehealth-questionnaire-answerSignificance` extensions, and nothing else. Clinicians use it when the general answer significance on the questionnaire does not fit the patient.

# Scope and Usage
The resource is created with the `$create-patient-answersignificance` operation on a ServiceRequest. The operation:
* copies the item structure and the answer significance from the first Questionnaire in the `relatedArtifact` of the ServiceRequest's ActivityDefinition, including nested items
* sets `derivedFrom` to the questionnaire reference of the ActivityDefinition (`relatedArtifact.resource`) with the technical version of the questionnaire, for example `https://questionnaire.<env>.ehealth.sundhed.dk/fhir/Questionnaire/15764/_history/2`
* sets the `ehealth-patient-answersignificance-subject` and `ehealth-patient-answersignificance-episodeOfCare` extensions from the ServiceRequest, and the `ehealth-patient-answersignificance-carePlan` extension to the CarePlan whose `activity` references the ServiceRequest
* sets the `ehealth-servicerequest-patientAnswerSignificance` extension on the ServiceRequest in the same transaction
* returns the created PatientAnswerSignificance

The operation rejects the request:
* with HTTP 403 if the ServiceRequest is outside the security context of the user
* with HTTP 422 if the ServiceRequest already refers to a PatientAnswerSignificance, or if its `ehealth-individualisation-locked` extension is `true`
* with HTTP 422 if the ActivityDefinition has no Questionnaire in `relatedArtifact`, or if the ServiceRequest is not the activity of exactly one CarePlan

A PatientAnswerSignificance can only be created with the operation. Any other create, also inside a transaction Bundle, is rejected with HTTP 422.

After creation, only the `answerSignificance` extensions can be added, changed or removed. The `derivedFrom` element, the item structure and the subject, CarePlan and EpisodeOfCare extensions cannot be changed.

### When the individualised indicators apply
The reference on the ServiceRequest decides which indicators apply. When a QuestionnaireResponse is submitted for a ServiceRequest that has the reference, the infrastructure sets the URL of the current version (`.../_history/{vid}`) in the `ehealth-questionnaireresponse-patientAnswerSignificance` extension. Triage then uses the individualised indicators of that version in full, and does not use the answer significance of the questionnaire. The two sources are never mixed. When the ServiceRequest has no reference, triage uses the answer significance of the questionnaire.

If the referenced PatientAnswerSignificance cannot be resolved, the response is not triaged, and a task is created for the response that was not triaged.

The ClinicalImpression with the triage result refers to the version that was used, as a fact in the `ehealth-clinicalimpression-decisionContext` extension.

Removing the reference from the ServiceRequest does not delete the PatientAnswerSignificance. The reference can be set again later.

### Sharing between ServiceRequests
Several ServiceRequests can refer to the same PatientAnswerSignificance, if their ActivityDefinitions refer to the same questionnaire and they are in the same CarePlan and EpisodeOfCare. The check compares `derivedFrom` without the `/_history/{vid}` part.
