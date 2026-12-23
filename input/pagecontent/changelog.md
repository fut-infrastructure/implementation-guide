This is the log of changes made to the eHealth Implementation Guide.

## 12.0.0 (2027-01-20)
### Custom operations
- Added new custom operation $find-or-create-practitioner-specific-careteam on Organization service. Custom operation is used to find or create the Practitioner-specific CareTeam for a Practitioner and authorisation (CCR0284)
- Updated `$persist-login` on Organization service: the input CareTeams must now also contain `identifier` (at least one) and `category` (one of the codes from http://ehealth.sundhed.dk/cs/careteam-category); `reasonCode` is no longer mandatory. See the [OperationDefinition](OperationDefinition--s-persist-login.html) (CCR0284)
- Updated `$fetch-questionnaireresponses`, `$execute-questionnaireresponses` and `$schedule-questionnaireresponses` on Reporting service: `organization` filters on the data controller of the EpisodeOfCare (`ehealth-managing-organization`). The report fails with `REPORTING_MULTIPLE_DATA_CONTROLLERS_ON_EPISODE_OF_CARE` if a found EpisodeOfCare has more than one data controller; `$fetch-questionnaireresponses` returns HTTP 422, and the asynchronous variants end with job status `FAILED`. See the OperationDefinitions for [fetch](OperationDefinition--s-fetch-questionnaireresponses.html), [execute](OperationDefinition--s-execute-questionnaireresponses.html) and [schedule](OperationDefinition--s-schedule-questionnaireresponses.html) (CCR0362)
#### Type operations
- Updated `PlanDefinition/$import`: Questionnaires are created without quality markings (`ehealth-questionnaire-qualityAssurance`); the lock is kept. `PlanDefinition/$export` includes both as stored.
#### Instance operations
- Updated `Questionnaire/$create-clone`: a copy (`clone-operation` `copy`) of a locked Questionnaire (`ehealth-questionnaire-locked` true), in any status, requires modifier-role `owner` or `co-author`. Copies, minor versions and major versions are created without quality markings (`ehealth-questionnaire-qualityAssurance`); the lock is carried over. See the [OperationDefinition](OperationDefinition-Questionnaire-i-create-clone.html).
- Updated `PlanDefinition/$create-clone` and `ActivityDefinition/$create-clone`: a copy (`clone-operation` `copy`) with a locked Questionnaire (`ehealth-questionnaire-locked` true) in `deep-clone-references`, in any status, requires modifier-role `owner` or `co-author` on that Questionnaire; otherwise nothing is created. See the [OperationDefinition](OperationDefinition-ActivityDefinitionPlanDefinition-i-create-clone.html).
- Added `ServiceRequest/$create-patient-answersignificance` on the CarePlan service, which creates the `ehealth-patient-answersignificance` for a ServiceRequest (CCR0307). See the [OperationDefinition](OperationDefinition-ServiceRequest-i-create-patient-answersignificance.html) and the [operation example](POST_ServiceRequest_create-patient-answersignificance.html).
### Capability statements
- Added the `ehealth-patient-answersignificance` Questionnaire resource and the `ServiceRequest/$create-patient-answersignificance` operation to the [CarePlan service CapabilityStatement](CapabilityStatement-careplan.html).
### Code systems
- Added `DR32` (Urininkontinens uden nærmere specificering) to CodeSystem `urn-oid-1.2.208.176.2.4` (SKS).
- Added `DT018`, `DI739`, `DL20`, `DT141`, `KQXD`, `DT813S`, `DS019`, `DS119`, `DS219`, `DS318C`, `DS619`, `DT131`, `DL88`, `DL024M` and `DL97` to CodeSystem `urn-oid-1.2.208.176.2.4.json`
- Added `general` and `practitioner-specific` to http://ehealth.sundhed.dk/cs/careteam-category
- Added CodeSystem `http://ehealth.sundhed.dk/cs/quality-assurance` (Quality Assurance) with codes `mdr-5-5-compliant` (Compliant with MDR Article 5(5)) and `qa-completed` (Quality assurance completed).
### ValueSets
- Added `DR32` (Urininkontinens uden nærmere specificering) to `http://ehealth.sundhed.dk/vs/conditions`.
- Added `DT018`, `DI739`, `DL20`, `DT141`, `KQXD`, `DT813S`, `DS019`, `DS119`, `DS219`, `DS318C`, `DS619`, `DT131`, `DL88`, `DL024M` and `DL97` to ValueSet `http://ehealth.sundhed.dk/vs/wound-conditions`
- Added http://hl7.dk/fhir/core/ValueSet/DkCoreProfessionGroupValueSet to http://ehealth.sundhed.dk/vs/careteam-participant-role
- Added ValueSet `http://ehealth.sundhed.dk/vs/quality-assurance` with all codes from `http://ehealth.sundhed.dk/cs/quality-assurance`.
### ConceptMaps
### Resource/profile changes
- Added extension `ehealth-questionnaire-locked` (boolean, 0..1) to `ehealth-questionnaire`, restricting copying of the Questionnaire to modifier-role `owner` and `co-author`; an absent value means not locked. Inherited by `ehealth-questionnaire-advanced`.
- Added extension `ehealth-questionnaire-qualityAssurance` (0..*) to `ehealth-questionnaire`, holding a quality marking (`code`, required binding to `http://ehealth.sundhed.dk/vs/quality-assurance`) and the `practitioner` and `organization` who added it. `practitioner` and `organization` are set by the infrastructure from the security ticket; a client value is ignored. Inherited by `ehealth-questionnaire-advanced`. Both extensions can be changed by modifier-role `owner` and `co-author` in any status without a new business version.
- Added new `ehealth-patient-answersignificance` profile (Questionnaire based) holding individualised triage indicators for one patient (CCR0307). The profile carries only the item structure (`linkId`, `type`), the `ehealth-questionnaire-answerSignificance` extensions, a versioned `derivedFrom` to the source questionnaire, and the extensions `ehealth-patient-answersignificance-subject`, `ehealth-patient-answersignificance-carePlan` and `ehealth-patient-answersignificance-episodeOfCare`.
- Added extension `ehealth-individualisation-locked` to `ehealth-questionnaire` (and so to `ehealth-questionnaire-advanced`), `ehealth-activitydefinition` and `ehealth-servicerequest` (CCR0307). When `true`, individualised triage indicators are not allowed. `PlanDefinition/$apply` sets it on every new ServiceRequest: `true` when the ActivityDefinition or the questionnaire is locked, otherwise `false`. The value cannot be changed afterwards. **Note for vendors:** keep the extension unchanged when updating a ServiceRequest; removing it, or adding it to a ServiceRequest created without it, is rejected with HTTP 422. An absent extension (resources created before CCR0307) means individualisation is allowed.
- Added extension `ehealth-servicerequest-patientAnswerSignificance` to `ehealth-servicerequest`, referencing the individualised triage indicators that apply to the ServiceRequest (CCR0307).
- Added extension `ehealth-questionnaireresponse-patientAnswerSignificance` to `ehealth-questionnaireresponse`, holding a version-specific canonical (`.../_history/{vid}`) to the individualised triage indicators that applied at submit (CCR0307). **Note for vendors:** the infrastructure sets this extension, and replaces or removes a value sent by the client.
- (BREAKING) References in ClinicalImpression.decisionContext.value are now versioned
- Cardinality of `ehealth-material-communication.payload` increased from 1..1 to 1..2. This is to allow both a versioned (`DocumentReference/x/_history/n`) and an unversioned (`DocumentReference/x`) reference to the same DocumentReference (CCR0338). **Note:** do not assume a single payload element.
- BREAKING ehealth-careteam: identifier is now required (1..*)
- BREAKING ehealth-careteam: category is now required (1..1)
- BREAKING ehealth-careteam: CareTeam no longer has required reasonCode (0..*)
- `ehealth-actionTrigger`: `offset` value is now restricted to `Duration` (`value[x] only Duration`) instead of a type slice. Before, other value types were formally allowed. The type slice let validation reject a Duration offset as the wrong Quantity type.
- `ehealth-answer-Condition`: `operator` value is now restricted to `code` (`value[x] only code`) instead of a type slice. Before, other value types were formally allowed. The type slice let validation reject a code operator as the wrong string type.
- `ehealth-provider-affiliation` `period`, `ehealth-questionnaire-image` `content` and `ehealth-questionnaireresponse-finding-basis` `finding`: value restricted to `Period`, `Reference(Binary)` and `CodeableConcept` (`value[x] only ...`) instead of a type slice. Before, other value types were formally allowed.

## 11.0.7 (2026-12-02)
### ValueSets
- Added `DAUC` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `ECON` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `FRND` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `FTH` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `GUARD` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `MTH` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `NOK` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`
- Added `SONC` to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`

## 11.0.6 (2026-11-27)
### Resource/profile changes
- Documented in the [ehealth-relatedperson](StructureDefinition-ehealth-relatedperson.html) introduction how a RelatedPerson carrying the reserved relationship codes `POWATT` or `PARAUTH` comes into existence, and clarified in both that introduction and the [ehealth-consent](StructureDefinition-ehealth-consent.html) introduction that the consent categories `PORPI` and `RPCTEOC` concern a related person assigned as performer of activities and are unrelated to those relationship codes.

## 11.0.5 (2026-11-16)
### Code systems
- Added danish designations to CodeSystem `http://ehealth.sundhed.dk/cs/plandefinition-recommendation`.
- Added `FeedbackNeeded` (Need feedback to patient on submitted response) and `AssessmentNeeded` (Need assessment by practitioner) to CodeSystem `http://ehealth.sundhed.dk/cs/task-category`.

## 11.0.4 (2026-11-04)
### Custom operations
#### Type operations
- Added the optional input parameter `period` to `RelatedPerson/$create-managed-related-person`, the period the created RelatedPerson is active for. `RelatedPerson.active` is now set at creation from the period: true when today lies within it, with an absent start or end leaving that side open. **Note for vendors:** a related person created with a `period` that has ended or not yet started is created inactive. See the [OperationDefinition](OperationDefinition-ehealth-relatedperson-create-managed.html) and the [operation example](POST_RelatedPerson_create-managed-related-person.html).
### Capability statements
- Added the `date` search parameter (searching `RelatedPerson.period`) and the `create-managed-related-person` operation to the RelatedPerson resource in the [Patient service CapabilityStatement](CapabilityStatement-patient.html).

## 11.0.3 (2026-11-04)
### Custom operations
### Code systems
- Added CodeSystem `http://ehealth.sundhed.dk/cs/mds-codes` regarding `International Parkinson and Movement Disorder Society (MDS)`.
- Added `ZZ5048` (Hoehn og Yahr scale (HY)) to CodeSystem `urn-oid-1.2.208.176.2.4`.
### ValueSets
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/vs/observation-codes`.
### ConceptMaps
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement`.
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder`.
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type`.
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing`.
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`.
- Added `ZZ5048` and MDS codes to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type`.
### Resource/profile changes

## 11.0.2 (2026-11-04)
### Search parameters
- Added search parameter `relatedPersonCPRIdentifier` (CPR identifier) on RelatedPerson
- Added search parameter `relatedPersonRelationshipParauth` (relationship code `PARAUTH`) on RelatedPerson
- Added an uniqueness constraint `relatedPersonCPRIdentifierPatientParauthUnique`: a patient can have at most one RelatedPerson with a given CPR identifier and the relationship code `PARAUTH`. **Note for vendors:** creating a second such RelatedPerson is rejected with HTTP 409 (Conflict).

## 11.0.1 (2026-11-04)
### General changes
- Fixed drop down menus in page render

## 11.0.0 (2026-11-04)
### General changes
- Documented the new consent category `AFPA` (Access for Parent Authority) in the ehealth-consent introduction: a deny Consent (`provision.type = deny`, `provision.data.reference` = EpisodeOfCare) that blocks parental authority holders from accessing a specific EpisodeOfCare (CCR0329).
### Custom operations
- Added `$get-performer-activities` system operation on the CarePlan service, returning the overview of activities a related person (RelatedPerson) is expected to perform on behalf of a Patient, with resolved timeslots and counts of submitted, timely and invalidated measurement data. The operation is the counterpart of `$get-patient-procedures` for activities with a performer other than the Patient. It is available to user type `RELATED_PERSON` with `context.role` `related_person` or `power_of_attorney` holding the `CarePlan$get-performer-activities` privilege; the output Bundle contains the referenced ServiceRequest resources and Parameters rows but deliberately no CarePlan resource. See the [OperationDefinition](OperationDefinition--s-get-performer-activities.html) and the [operation example](POST_get-performer-activities.html).
- `$get-patient-procedures` now excludes ServiceRequests whose `performer` is present and references anyone other than the Patient in context, for instance a RelatedPerson. ServiceRequests without a performer are still included, the Patient being the assumed performer. **Note for vendors:** activities assigned to a related person no longer appear in the patient's own overview; they are reported by `$get-performer-activities` instead. No data migration is performed and no explicit performer is required on existing ServiceRequests.
- `$get-general-practitioner-info` on Organization now returns the most recently updated Organization when several share a provider number without a common parent, includes inactive Organizations as a fallback when none are active, and requires the provider number to be exactly 6 digits. The input parameter cardinality is corrected to 1..1. (CCR0347)
- Widened `ehealth-on-behalf-of` to accept `Reference(ehealth-patient)` in addition to `ehealth-careteam`, to support parent authority holders sending messages on behalf of a child (CCR0329).
- Widened `ehealth-message.sender` to accept `Reference(RelatedPerson)`, to support parent authority holders sending messages on behalf of a child (CCR0329).

#### Type operations
- Added `RelatedPerson/$create-managed-related-person`, which creates a managed RelatedPerson seeded from the national registry and marked with `data-governance|managed`. The relationship codes `POWATT` and `PARAUTH` are rejected.
- ServiceRequest search, previously available to system users only, is now available to Practitioner, Patient and RelatedPerson users holding the `CarePlan.search` privilege (CCR0345). **Note for vendors:** a practitioner must search with `episodeOfCare.team` matching the CareTeam in the user context, and a patient or related person with `subject` matching the Patient in the user context; an EpisodeOfCare or Patient in the user context must likewise be matched by `episodeOfCare` or `subject`. Otherwise the search is rejected with HTTP 403.

#### System operations

#### Instance operations

### Code systems
- Added `AFPA` (Access for Parent Authority / Adgang for forældremyndighedsindehavere) to `http://ehealth.sundhed.dk/cs/consent-category` used to block parental authority holders' access to a specific EpisodeOfCare (CCR0329).
- Added `RPCTEOC` (RelatedPerson Contributes to EpisodeOfCare) and `PORPI` (Processing of RelatedPerson Information) to `http://ehealth.sundhed.dk/cs/consent-category`, for the Patient's consent to a related person contributing to the episode of care and the related person's consent to processing of their information respectively (CCR0317). Both codes are included in `http://ehealth.sundhed.dk/vs/consent-category`.
- Added `contribution` to `http://ehealth.sundhed.dk/cs/ehealth-consent-scope`, included in `http://ehealth.sundhed.dk/vs/ehealth-consent-scope`, as the scope of an `RPCTEOC` consent (CCR0317).
- Added `questionnairelinkage` (Spørgeskemasammenknytning) to `http://ehealth.sundhed.dk/cs/basic-resource-type` (CCR0317).
- Added the `http://ehealth.sundhed.dk/cs/data-governance` CodeSystem with the `managed` code, used to mark RelatedPerson resources whose master data is synchronized and locked by the infrastructure.
- Added code `xd` to `http://ehealth.sundhed.dk/cs/ehealth-system`.
- Added code `telesaar` to `http://ehealth.sundhed.dk/cs/ehealth-program` for Telesår.

### ValueSets
- Added `PARAUTH` (parental authority, `http://hl7.dk/fhir/core/CodeSystem/dk-relatedperson-relationshipcodes`) to `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype` (CCR0329).
- Updated `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xa` to include all conditions by including `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-all-conditions`
- Updated `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xb` to include all conditions by including `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-all-conditions`
- Removed ValueSets: `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-1` (Mental disorders and mental health problems), `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-2` (Neurological diseases), `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-3` (Cardiovascular diseases), `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-4` (Pulmonary diseases), `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-5` (Somatic / metabolic diseases) and `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-6` (Functional ability & social circumstances), superseded by `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-7`.
- Added `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xd` which includes all conditions by including `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-all-conditions`

### ConceptMaps

### Resource/profile changes
- Added validation of `ServiceRequest.performer` when it references a `RelatedPerson`: on create and update the RelatedPerson must be managed (`meta.security` carries `http://ehealth.sundhed.dk/cs/data-governance#managed`), its `period` must include the current date, and its `patient` must equal `ServiceRequest.subject`; otherwise the request is rejected with HTTP 422. A performer that cannot be resolved is rejected likewise. See the [ehealth-servicerequest](StructureDefinition-ehealth-servicerequest.html) introduction.
- Documented the two consents for related persons performing activities in the [ehealth-consent](StructureDefinition-ehealth-consent.html) introduction, with examples [Consent/24](Consent-24.html) (category `PORPI`) and [Consent/25](Consent-25.html) (category `RPCTEOC`). The infrastructure stores but does not enforce these consents.
- Removed the constraints on scheduled pauses in the `ehealth-careplan-statusschedule`, `ehealth-episodeofcare-statusschedule` and `ehealth-servicerequest-statusSchedule` extensions: a scheduled `on-hold` status is no longer limited to a maximum of 30 days, and a scheduled `on-hold` status without a subsequent scheduled status change no longer has a change back to `active` inserted automatically 7 days later. The error message `STATUS_SCHEDULE_PAUSE_MAX_30_DAYS` has been removed. **Note for vendors:** a scheduled `on-hold` status now remains in effect until a further status change is scheduled or performed.
- Added new `ehealth-questionnairelinkage` profile (FHIR Basic based, like `ehealth-view` and `ehealth-actionguidance`) for linking questions across questionnaires or questionnaire versions (CCR0317). The profile carries the extensions `ehealth-questionnairelinkage-for` (the questionnaires participating in the linkage, as normal references – each questionnaire business version is a separate Questionnaire resource) and `ehealth-questionnairelinkage-item` (groups of linked questions, each question given as a questionnaire reference and a linkId).
- Added extension `ehealth-intendedQuestionnaireLinkage` to `ehealth-plandefinition` (on `action`, at any nesting level) and to `ehealth-servicerequest`, holding the QuestionnaireLinkage references intended for presenting the questionnaire responses of the action/service request (CCR0317). `PlanDefinition/$apply` copies the references from the action to the created ServiceRequest.

### Search parameters
- Corrected the `Communication` (`ehealth-material-communication`) entry in the [CarePlan service CapabilityStatement](CapabilityStatement-careplan.html): no `_include` or `_revinclude` is supported. `Communication:subject`, `Communication:recipient`, `Communication:payload`, `Communication:participant-actor` and `Communication:episodeOfCare` were previously listed as supported includes but could never be included, as the referenced resources are persisted in other services. **Note for vendors:** a search with an `_include` or `_revinclude` parameter is now rejected with HTTP 400 instead of the parameter being silently ignored.
- Added search parameter `questionnaireLinkageFor` on `ehealth-questionnairelinkage` to query linkages by a participating questionnaire (reference).
- Added search parameter `title` on `ehealth-questionnairelinkage` to query by title (string, startsWith matching). As the parameter is defined on Basic, it also applies to `ehealth-view` and `ehealth-actionguidance`.
- Added search parameters `occurrenceDateTime` (`occurrenceDateTime`), `occurrencePeriod` (`occurrencePeriod`) and `occurrencePeriodEnd` (`occurrencePeriod.end`) on `ehealth-servicerequest`, and support for the standard search parameters `instantiates-canonical` and `_tag` and the chained search `episodeOfCare.team` on ServiceRequest (CCR0345). ServiceRequest search now also supports `_count` to limit the number of ServiceRequests per page; the remaining ServiceRequests are retrieved by following the Bundle's `next` link. `_summary=count` returns only the total number of matching ServiceRequests. See the [CarePlan service CapabilityStatement](CapabilityStatement-careplan.html) and the [ehealth-servicerequest](StructureDefinition-ehealth-servicerequest.html) introduction.
- Added a `date` search parameter on RelatedPerson that searches `RelatedPerson.period`.

### Profiles
- Documented the update rules for ehealth-relatedperson, covering the managed variant and its locked master-data fields.

### Event messages

## 10.0.2 (2026-09-09)
### General changes
### Custom operations
#### System operations
#### Instance operations
### Code systems
### ValueSets
### ConceptMaps
### Resource/profile changes
Extension `ehealth-managing-organization` added by CCR0333 is mandatory (cardinality 1..*). 
### Search parameters
### Event messages

## 10.0.1 (2026-08-26)
### General changes
### Custom operations
#### System operations
#### Instance operations
### Code systems
- Changed danish designation text to `Fastende blodsukker` for `NPU02193` in code system `urn:oid:1.2.208.176.2.1`.
### ValueSets
- Updated `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xb` and `http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xc` ValueSets to specify includes as union rather than intersection, as specified by the fhir spec.
### ConceptMaps
### Resource/profile changes
### Search parameters
### Event messages


## 10.0.0 (2026-08-26)
### General changes
- Updated ehealth-media to allow patient and relatedPerson references in it's operator field.
- Updated description of UseContext sections for ehealth-actionguidance, ehealth-activitydefinition, ehealth-plandefinition, ehealth-questionnaire and ehealth-view.
- Updated the ehealth-consent introduction "Registration of Consent" section to document the `behavior-by-policy` consent category and how to record the decision of whether triage results may be displayed to the Patient (policy `display-triage-result`), including the required `category`, `scope`, `policy.uri`, `provision` elements and the affiliation level (CCR0198).
- Fixed the `Consent/23` example so `provision.code` uses `http://ehealth.sundhed.dk/cs/clinicalimpression-codes#TriagingResult` (a code valid against the required `provision.code` binding) and added `provision.type = permit`.
- Updated intro notes for ehealth-organization to clarify usage of contained endpoint resources for GLN/EAN identifiers.
- Updated intro notes for ehealth-practitioner to clarify usage of the `qualification` element for decentralized competences (CCR0298).
### Custom operations
#### System operations
#### Instance operations
- Added definition and example for the `-s-assigned-material-count` operation.
- Added `Appointment/$send-message` instance operation for sending an SMS reminder to a RelatedPerson participant of a video appointment (CCR0316). The recipient must be a RelatedPerson participant on the target Appointment; only the `sms` channel is currently supported. The operation returns the created [ehealth-message](StructureDefinition-ehealth-message.html) Communication, with `status` `completed` on success or `stopped` when the downstream gateway rejected the send. Validation preconditions (appointment profile/status, participant status, RelatedPerson active/period/telecom-purpose) are documented on the [OperationDefinition](OperationDefinition-Appointment-send-message.html).
### Code systems
- Re-added `http://ehealth.sundhed.dk/cs/poa-privilege` (Power of Attorney Privilege) CodeSystem. Content is `not-present` — codes are vendor-specific and externally governed.
- Added `http://ehealth.sundhed.dk/cs/telecom-purpose` for telecom contact point purpose codes.
- Added `http://ehealth.sundhed.dk/cs/ehealth-message-channel` for message channel codes (e.g. SMS).
- Added `DI48` (Atrieflagren og atrieflimren) to `urn:oid:1.2.208.176.2.4` (SKS) CodeSystem 
- Added `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193` to `urn:oid:1.2.208.176.2.1` 
- Added additional condition codes to `urn:oid:1.2.208.176.2.4` (SKS) CodeSystem: `DG834B` (Neurogen claudicatio intermittens), `DI340` (Mitralinsufficiens), `DI350` (Aortastenose), `DI511A` (Mitralklapinsufficiens ved chordaruptur), `DI719A` (Dilateret aorta), `DI739A` (Claudicatio intermittens), `DJ45` (Astma), `DM16` (Slidgigt i hofte), `DM17` (Slidgigt i knæ), `DM54` (Rygsmerter), `DQ231` (Medfødt aortaklapinsufficiens), `DQ231A` (Valvula aortae bicuspidalis), `DQ251` (Coarctatio aortae) and `DZ952` (Tilstand med kunstig hjerteklap).
- Added `MCS88214` (Rejse sætte sig testen(60 sek.)) to `urn:oid:1.2.208.184.100.8` 
- Updated `MCS88050` (Rejse sætte sig testen(30 sek.)) in `urn:oid:1.2.208.184.100.8` to be defined specific for 30 seconds, since the 60 second version has been added.
- Updated `http://ehealth.sundhed.dk/cs/ehealth-unit-code` to include new unit for 1/60sec for `MCS88214` 
- Updated `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement` to include new unit for 1/60sec for `MCS88214` 
- Added `http://ehealth.sundhed.dk/cs/ehealth-aggregation-mode-types`
- Added `http://ehealth.sundhed.dk/cs/device-platform` with codes `APN` (Apple Push Notification service) and `FCM` (Firebase Cloud Messaging) for identifying the push notification service used by a citizen's mobile device.
- Updated `http://ehealth.sundhed.dk/cs/participant-function` with codes `administrative`, `monitoring`, `supporting` and `informed`.
- Added `http://ehealth.sundhed.dk/cs/practitioner-competences` (Practitioner Competences) with codes `woundTeleCourse` and `woundDiploma` for decentralized practitioner competences (CCR0298).
- Added `http://ehealth.sundhed.dk/cs/oio-bpp-competences` (OIO-BPP Competences) with the wound telecourse/diploma competence codes, in both `urn:dk:sundhed:ehealth:competence:...` and `http://ehealth.seb.dk/roles/usersystemrole/competence_...` variants (CCR0298).
- Updated `http://ehealth.sundhed.dk/cs/ehealth-program` with 4 new `telma-konfiguration-x` codes.
### ValueSets
- Re-added `http://ehealth.sundhed.dk/cs/poa-privilege` as an include in `http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype`.
- Added `http://ehealth.sundhed.dk/vs/telecom-purpose`.
- Added `http://ehealth.sundhed.dk/vs/ehealth-message-channel`.
- Added `DI48` (Atrieflagren og atrieflimren) to `http://ehealth.sundhed.dk/vs/conditions`
- Added Snomed code `413307004` (Mental health problem) to `http://ehealth.sundhed.dk/vs/conditions`
- Added SKS codes `DG834B`, `DI340`, `DI350`, `DI511A`, `DI719A`, `DI739A`, `DJ45`, `DM16`, `DM17`, `DM54`, `DQ231`, `DQ231A`, `DQ251` and `DZ952` to `http://ehealth.sundhed.dk/vs/conditions`
- Added FSIII codes `I3.4`, `I6.4`, `I7.2` and `I9.3` (`http://kl.dk/fhir/common/caresocial/CodeSystem/FSIII`) to `http://ehealth.sundhed.dk/vs/conditions`
- Added `MCS88214` to `http://ehealth.sundhed.dk/vs/observation-codes`
- Added `MCS88214` to `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-eventcodelists-vs`
- Added `MCS88214` to `http://medcom.dk/terminologi/phmr-observation-vs`
- Added `http://ehealth.sundhed.dk/vs/ehealth-aggregation-mode-types`
- Added Snomed code `1187059002` (Smartphone) to `http://ehealth.sundhed.dk/vs/device-types`.
- Added `http://ehealth.sundhed.dk/vs/device-platform`
- Added `http://ehealth.sundhed.dk/vs/practitioner-competences` (includes the `practitioner-competences` CodeSystem).
- Added `http://ehealth.sundhed.dk/vs/oio-bpp-competences` (includes the `oio-bpp-competences` CodeSystem).
- Added `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193` to `http://ehealth.sundhed.dk/vs/observation-codes`
### ConceptMaps
- Updated `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type` to include mapping for `MCS88214`, `DNK05463`, `DNK05465`, `DNK05467`, `DNK05469` and `NPU02193`.
- Updated `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol` to include mapping for `MCS88214` and `mmol/L`.
- Added `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-competences-to-practitioner-competences` mapping OIO BPP competence codes to eHealth practitioner competence codes (`woundTeleCourse`, `woundDiploma`).
### Resource/profile changes
- Fixed the `identifier.system` pattern on the `YderNummer` slice of `ehealth-patient.generalPractitioner` from `urn:oid.1.2.208.176.1.4` to `urn:oid:1.2.208.176.1.4`, so Ydernummer references are correctly matched to the slice.
- Added extension `ehealth-managing-organization` to `ehealth-episodeofcare`, holding an organization reference and a period, to support multiple managing organizations (data controllers) over time (CCR0333). The period end is optional — an open-ended period marks the currently responsible data controller.
- Removed `EpisodeOfCare.managingOrganization` (constrained to `0..0`) from `ehealth-episodeofcare`, superseded by the `ehealth-managing-organization` extension (CCR0333). **Note for vendors:** this is a breaking change — the managing organization must now be read from and written to the extension instead of the standard element.
- Updated ehealth-media to allow patient and relatedPerson references in it's operator field.
- Added `video-appointment-reminder-sms` telecom slice on `ehealth-relatedperson` for storing the SMS number used for video appointment reminders to related persons (CCR0316).
- Added extension ehealth-clinicalimpression-otherItem to ehealth-clinicalimpression profile
- Added extension ehealth-aggregate-group-id to ehealth-plandefinition profile
- Added extension ehealth-aggregation-mode to ehealth-library profile bound to http://ehealth.sundhed.dk/vs/ehealth-aggregation-mode-types
- Added extension ehealth-device-registrationToken to ehealth-device profile for storing the registration token from a push notification service (FCM/APNs).
- Added extension ehealth-device-platform to to ehealth-device profile bound to http://ehealth.sundhed.dk/vs/device-platform for the push notification service
- Updated ehealth-deviceusestatement to relaxed the Context extension cardinality from 1..1 to 0..1. The conditional rule (context is required unless the referenced Device is a push-notification device) is enforced in the Device service Java code.
- Added a `decentralizedCompetence` slice on `ehealth-practitioner` `qualification` (0..*), fixing `qualification.identifier.system` to `http://ehealth.sundhed.dk/fhir/system/decentralized-competence` and adding a `required` binding on `qualification.code` to `http://ehealth.sundhed.dk/vs/practitioner-competences` (CCR0298).
### Search parameters
- Added search parameter "aggregate-input" for Provenance resource, to be able to query for Provenance resources intended for Aggregated Triage.
- Added search parameter "aggregation-mode" for Library resources, to be able to query Libaries with a specific aggregation rule applied.
- Added search parameter "qualification-code" for Practitioner resources, to be able to query Practitioners with a specific qualification code (CCR0298).
- Added search parameter "qualification-issuer" for Practitioner resources, to be able to query Practitioners with a specific qualification issuer (CCR0298).
- Added search parameter "qualification-period" for Practitioner resources, to be able to query Practitioners with a specific qualification period (CCR0298).
- Added search parameter "qualification-identifier" for Practitioner resources, to be able to query Practitioners with a specific qualification identifier (CCR0298).
- Added search parameter `careCommunicationSenderPractitioner` on `ehealth-communication` to query CareCommunication by the sending Practitioner (the `practitioner` sub-extension of the `ehealth-carecommunication-sender` extension).
- Added search parameter `careCommunicationSenderCareTeam` on `ehealth-communication` to query CareCommunication by the sending CareTeam (the `careTeam` sub-extension of the `ehealth-carecommunication-sender` extension).

### Event messages
- Tightened the `EHealthApplicationEvent` JSON schema (CCR0303 AC-7): the schema is now declared as JSON Schema draft-07; all message fields (`messageType`, `messageVersion`, `ehealth.system`, `eventType`, `payload`, `userReference`, `resourceReference`) are top-level required; `resourceReference` requires `minItems: 1` with each entry requiring both `label` and `reference`; and per-`eventType` `if`/`then`/`contains` rules assert the obligatory `resourceReference.label`. **Note for vendors:** producers must now emit both `label` and `reference` on every `resourceReference` entry and include the `eventType`-specific obligatory label.

## 9.0.2-SNAPSHOT (2026-05-04)
### Code systems
- Added http://ehealth.sundhed.dk/cs/ehealth-carecommunication-category for CareCommunication category codes.
- Added http://ehealth.sundhed.dk/cs/ehealth-carecommunication-priority for CareCommunication priority codes.
- Added http://ehealth.sundhed.dk/cs/message-type for CareCommunication message types (new-message, reply-message, forward-message).
### ValueSets
- Added http://ehealth.sundhed.dk/vs/ehealth-carecommunication-category.
- Added http://ehealth.sundhed.dk/vs/ehealth-carecommunication-priority.
- Added http://ehealth.sundhed.dk/vs/ehealth-carecommunication-mimetypes for allowed CareCommunication attachment MIME types.
- Added MessageType ValueSet for CareCommunication message types.
### ConceptMaps
- Added ConceptMap CareCommunication-Priority mapping CareCommunication priorities to MedCom equivalents.
- Added ConceptMap CareCommunucation-Category mapping CareCommunication categories to MedCom equivalents.
### Resource/profile changes
- Added new `ehealth-carecommunication` Communication profile with extensions for sender (PractitionerRole, Practitioner, optional CareTeam and ContactPoint), destination Organization, origin Organization, payload datetime, payload identifier, and message type.

## 9.0.1 (2026-05-05)
### ValueSets
- Removed http://ehealth.sundhed.dk/cs/poa-privilege CodeSystem and http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype ValueSet include of the CodeSystem, since they were causing some issues during release, and are not strictly needed until 2026.3.

## 9.0.0 (2026-05-05)
### General changes
- dk.core updated from 1.1.0 to 3.5.0
  - The only forced change to our implementation as a consequence of this, is that the generalPractitioner element must now contain a reference to an Organization, Practitioner or PractitionerRole. Instead of only being able to reference an Organization.
- dk.core updated from 3.5.0 to 3.6.0
  - BREAKING: The system for the extension dk-core-RegionalSubDivisionCodes has changed from "http://hl7.dk/fhir/core/CodeSystem/dk-core-regional-subdivision-codes" to "urn:iso:std:iso:3166:-2"
### Custom operations
#### System operations
- Bulk export (\$export) new parameters _until and _includeHistory
- Reindex operation (\$reindex) supports async protocol with polling status using \$hapi.fhir.reindex-status 
#### Instance operations
- Binary expunge (\$expunge) operation to support bulk export operations
### Code systems
- Added `fob` (Fællesoffentlig Behandlingsplatform) to http://ehealth.sundhed.dk/cs/ehealth-program
- Added `xc`  to http://ehealth.sundhed.dk/cs/ehealth-system
- Added http://ehealth.sundhed.dk/cs/poa-privilege for Power of Attorney privilege codes issued by NemLog-in. Content is `not-present` — codes are not enumerated in the IG.
- Added http://id.who.int/icd/release/11/mms CodeSystem ICD-11 MMS (using `icd11-foundation-entity-id` property to annotate concepts with the ICD-11 foundation entity ids)
- Added http://ehealth.sundhed.dk/icd/release/11/mms/supplement supplement CodeSystem for ICD-11 MMS http://id.who.int/icd/release/11/mms
- Added `icd11-foundation-entity-id` property to http://ehealth.sundhed.dk/cs/ehealth-property
- Updated 'urn:oid:1.2.208.176.2.4' SKS CodeSystem with wounds related codes
- Updated 'urn:oid:1.2.208.176.2.4' SKS CodeSystem with Anamneseoptagelse
- Added https://rn.dk/telemedicinsk-saarvurdering/fosa/terminologi/saar-typer CodeSystem for wound types
- Updated http://ehealth.sundhed.dk/cs/ehealth-usage-context-type to include to new codes: condition-qualification and body-site.
- Updated table in description for http://ehealth.sundhed.dk/vs/ehealth-usage-context-type to include the overridden binding for body-site and condition-qualification.
- Added new careteam participant role `clinicalPlanAdministrator` to http://ehealth.sundhed.dk/cs/careteam-participant-role
- Added new oio bpp role `clinical_plan_administrator` to http://ehealth.sundhed.dk/cs/oio-bpp-roles (both `urn` version and `ehealth.seb.dk` version)
### ValueSets
- Added `fob` (Fællesoffentlig Behandlingsplatform) to http://ehealth.sundhed.dk/vs/ehealth-program
- Added `xc` to http://ehealth.sundhed.dk/vs/ehealth-system
- Added http://ehealth.sundhed.dk/cs/poa-privilege as an include in http://ehealth.sundhed.dk/vs/relatedperson-relationshiptype
- Added new ValueSets http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xc for grouping treatment areas for FOB solution
- Added new ValueSets for individual treatment areas for including in the treatment areas ValueSets:
  - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xc-1 (Depression)
  - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xc-2 (Angst)
  - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xc-3 (Z-diagnosis)
- Added http://ehealth.sundhed.dk/vs/wound-conditions ValueSet for Wound Conditions
- Updated http://ehealth.sundhed.dk/vs/conditions to include http://ehealth.sundhed.dk/vs/wound-conditions.
- Added http://ehealth.sundhed.dk/vs/usage-context-workflow-tele-wound ValueSet for specific Tele-Wound workflows.
- Added http://ehealth.sundhed.dk/vs/usage-context-workflow ValueSet.
- Added http://ehealth.sundhed.dk/vs/usage-context-task-type-tele-wound ValueSet for specific Tele-Wound tasks.
- Added http://ehealth.sundhed.dk/vs/usage-context-task-type ValueSet.
- Added http://ehealth.sundhed.dk/vs/usage-context-body-site-tele-wound ValueSet for specific Tele-Wound body-sites.
- Added http://ehealth.sundhed.dk/vs/usage-context-body-site ValueSet.
- Added http://ehealth.sundhed.dk/vs/condition-qualification-tele-wound ValueSet for specific Tele-Wound condition qualification.
- Added http://ehealth.sundhed.dk/vs/condition-qualification ValueSet.
### ConceptMaps
- Updated ConceptMap http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type to target http://hl7.org/fhir/ValueSet/resource-types instead of http://hl7.org/fhir/resource-types
- Added mapping between new `clinical_plan_administrator` roles in http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles
### Resource/profile changes
- Added extension ehealth-provider-affiliation to practitioner.
- Added extension ehealth-code-qualification to Condition.
- Updated EhealthOrganization to be based on DKCore Organization.
- Added `ehealth-message-author` extension to `ehealth-message` (`Communication`). When an attorney (`RELATED_PERSON`) sends a message on behalf of a patient, `Communication.sender` must reference the grantor patient. The vendor application must populate the `ehealth-message-author` extension with a reference to the acting `RelatedPerson`. Patient Service validates this on every write by a `RELATED_PERSON` user.
### Search parameters
- Added search parameter `topic` on `ehealth-communication` to be able to query by topic

## 8.0.1 (2026-03-02)
### Custom operations
#### System operations
- Added operations for bulk export - \$export, \$poll and retrieving exported files (\$binary/Binary) - on patient service.

## 8.0.0 (2026-02-04)
### General changes (Documentation)
- Updated ehealth-consent introduction to clarify usage of affiliation extension and search parameters.
- Updated ehealth-communication introduction. The intro described that Communication.topic is the reference to the measurement. This was true in FHIR STU3, but in FHIR R4, the proper element is Communication.about.
- Added ehealth-access-consent/ehealth-access-provenance profiles incl. terminology.
- Align naming of general material (previously references as "generic material").
- Added ehealth-endpoint profile, to contain EAN identifiers for Organizations.
### Custom operations
- BREAKING: Added validation of Condition.code against treatment area for $create-episode-of-care
#### System operations
- Added operations for bulk export - \$export, \$export-poll-status and retrieving exported files (Binary) - on services careplan, device, document-transformation, library, measurement, organization, plan, questionnaire, task, and terminology.
- Updated EpisodeOfCare search operation to support searching across multiple CareTeams by excluding `team` search parameter. Requires chained search parameter on `condition.code`.
#### Instance operations
### Code systems
- Added http://ehealth.sundhed.dk/cs/ehealth-consent-policy
- Added http://ehealth.sundhed.dk/cs/ehealth-consent-scope
- Added new code behavior-by-policy to http://ehealth.sundhed.dk/cs/consent-category
- Added http://ehealth.sundhed.dk/cs/ehealth-access-provenance-activity
- Added http://ehealth.sundhed.dk/cs/ehealth-access-provenance-agent-role
- Added code 'system-treatment-area' to http://ehealth.sundhed.dk/cs/ehealth-usage-context-type
- Added new careteam participant role `data_scientist` to http://ehealth.sundhed.dk/cs/careteam-participant-role
- Added new careteam participant role `login_assistor` to http://ehealth.sundhed.dk/cs/careteam-participant-role
- Added new oio bpp role `data_scientist` to http://ehealth.sundhed.dk/cs/oio-bpp-roles (both `urn` version and `ehealth.seb.dk` version)
- Added new oio bpp role `login_assistor` to http://ehealth.sundhed.dk/cs/oio-bpp-roles (both `urn` version and `ehealth.seb.dk` version)

### ValueSets
- Added http://ehealth.sundhed.dk/vs/ehealth-consent-policy
- Added http://ehealth.sundhed.dk/vs/ehealth-consent-scope
- Added http://ehealth.sundhed.dk/vs/ehealth-consent-provision-class
- Added http://ehealth.sundhed.dk/vs/ehealth-consent-provision-code
- Added http://ehealth.sundhed.dk/vs/ehealth-access-provenance-activity
- Added http://ehealth.sundhed.dk/vs/ehealth-access-provenance-agent-role
- Added http://ehealth.sundhed.dk/vs/endpoint-connection-type-code
- Added http://ehealth.sundhed.dk/vs/endpoint-payload-type-code
### ConceptMaps
- Added mapping between new `data_scientist` roles in http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles
- Added mapping between new `login_assistor` roles in http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles

### Resource/profile changes
- Added extension ehealth-reference-careplan to Task
- BREAKING: Limited MaterialCommunication.payload cardinality to 1..1
- Added extension ehealth-consent-affiliation to ehealth-consent profile
- BREAKING: Changed ehealth-consent profile to require consent.policy.uri to be bound to http://ehealth.sundhed.dk/vs/ehealth-consent-policy
- BREAKING: Changed ehealth-consent profile to require consent.scope to be bound to http://ehealth.sundhed.dk/vs/ehealth-consent-scope
- BREAKING: Changed ehealth-consent profile to require consent.provision.code to be bound to http://ehealth.sundhed.dk/vs/ehealth-consent-provision-code
- BREAKING: Changed ehealth-consent profile to require consent.provision.class to be bound to http://ehealth.sundhed.dk/vs/ehealth-consent-provision-class
- Added new ValueSet http://ehealth.sundhed.dk/vs/ehealth-system so coexistence tags can be used in UsageContext
- Added new ValueSets http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xa and http://ehealth.sundhed.dk/vs/ehealth-treatment-area-collection-xb for grouping treatment areas for telemedicine solutions
- Added new ValueSets for individual treatment areas for including in the treatment areas ValueSets:
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xa-1 (All conditions)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-1 (Mental disorders and mental health problems)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-2 (Neurological diseases)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-3 (Cardiovascular diseases)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-4 (Pulmonary diseases)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-5 (Somatic / metabolic diseases)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-6 (Functional ability & social circumstances)
    - http://ehealth.sundhed.dk/vs/ehealth-treatment-area-xb-7 (Other)
- Added new ehealth-endpoint profile, based on FHIR R4 Endpoint resource. 
- Added reference of ehealth-endpoint to ehealth-organization profile.

### Search parameters
- Added search parameter `carePlan` on `ehealth-task` to be able to query by CarePlan

## 7.0.0
### CodeSystems
- Added 'http://ehealth.sundhed.dk/policy/dk/aeldreloven' to http://ehealth.sundhed.dk/cs/ehealth-provenance-policies
- Added 'elderly-act' to http://ehealth.sundhed.dk/cs/jurisdiction

### ValueSets
- Added new ValueSet http://ehealth.sundhed.dk/vs/ehealth-required-provenance-policies used for validation when creating ehealth-episiode-of-care resources
- BREAKING: Removed codes 'I3.4', 'I6.4', 'I7.2' and 'I9.3' from http://ehealth.sundhed.dk/vs/conditions (was included in 6.0.2 but has later been retracted, will continue in DEVENVCGI, EXTTEST environments)

## 6.0.2
### General changes
- Added description of transaction in list of supported operations 
### ValueSets
- Added codes 'I3.4', 'I6.4', 'I7.2' and 'I9.3' to http://ehealth.sundhed.dk/vs/conditions

## 6.0.1
### General changes
- Added operation examples for CCR0237 concerning transient apply and FHIR transaction

## 6.0.0
### General changes
- BREAKING: document-query and document-transformation service now requires and responds with document-reference resources with profile ehealth-transformation-documentreference
### Custom operations
#### System operations
- Updated $search-measurements-bundle-limit to use effective start/end date as search parameters for measurements instead of submitted date
- The $apply operation on careplan service now supports both a persisting mode and a transient mode. The persisting mode is executed with a POST request, and the transient mode is executed with a GET request. The parameters were previously of type Reference but should now be of type StringType. To avoid breaking changes, the use of Reference parameters is automatically converted to StringType. The transient mode returns a transaction bundle with CarePlan and ServiceRequest resources.
- The careplan service now supports FHIR transactions. Execution of FHIR transactions requires the new privilege, *FHIR.transaction*. Transaction bundles of type *batch* is not supported. Conditional create, update, or delete is not supported. Custom operations are not supported. Only resources stored in careplan service can be used in transactions. The number of requests in a transaction is limited to 100. and the operations can only be those tabulated below:
    * Provenance: Read, Search
    * CommunicationRequest:  Create, Update, Read.
    * Goal: Create, Update, Read.
    * Consent: Create, Update, Read, Search.
    * Condition: Create, Patch, Read.
    * ServiceRequest: Create, Update, Read.
    * CarePlan: Create, Update, Read, Search.
    * EpisodeOfCare: Patch, Read, Search.

#### Instance operations
- The $apply operation on PlanDefinition now supports both a persisting mode and a transient mode. The persisting mode is executed with a POST request, and the transient mode is executed with a GET request. The parameter was previously of type Reference but should now be of type StringType. To avoid breaking changes, the use of Reference parameter is automatically converted to StringType. The transient mode returns a transaction bundle with CarePlan and ServiceRequest resources.
### Code systems
- Added new CodeSystem http://ehealth.sundhed.dk/cs/clinicalimpression-decision-support-codes
- Added code 'DG20' to 'urn:oid:1.2.208.176.2.4'
- Added code 'telma-support-team' to http://ehealth.sundhed.dk/cs/ehealth-program
- Added new CodeSystem http://ehealth.sundhed.dk/cs/ehealth-document-reference-type
- Added new CodeSystem http://ehealth.sundhed.dk/cs/material-category
- Added new CodeSystem http://ehealth.sundhed.dk/cs/material-communication-category
- Added in-memory HL7 CodeSystem http://hl7.org/fhir/StructureDefinition/shareablecodesystem
### ValueSets
- Added codes from http://ehealth.sundhed.dk/cs/clinicalimpression-decision-support-codes to ValueSet http://ehealth.sundhed.dk/vs/clinicalimpression-finding-codes
- Added code 'DG20' to http://ehealth.sundhed.dk/vs/conditions
- Added ValueSet http://ehealth.sundhed.dk/vs/ehealth-document-reference-type
- Added ValueSet http://ehealth.sundhed.dk/vs/document-category
- Added ValueSet http://ehealth.sundhed.dk/vs/material-communication-category
- Added ValueSet http://ehealth.sundhed.dk/vs/material-assignment-participant-function
- Added ValueSet http://ehealth.sundhed.dk/vs/material-registration-participant-function
### ConceptMaps
### Resource/profile changes
- Requires ehealth-careplan CarePlan.instantiatesCanonical 1..1 only Canonical(ehealth-plandefinition)
- BREAKING: Updated ehealth-documentreference to be more precise on the intended usage
  - Removed ehealth-manually-deprecated extension
  - Added required binding for type to http://ehealth.sundhed.dk/vs/ehealth-document-reference-type
  - Added required binding for category to http://ehealth.sundhed.dk/vs/document-category
  - Added required modifier-role invariant for ehealth-documentreference used for material registration (category is 'general-material' or 'patient-specific-material')
- BREAKING: Updated ehealth-transformation-documentreference to inherit from R4 DocumentReference instead of ehealth-documentreference
  - Added ehealth-manuallydeprecated-type to the profile, since this was previously inherited from ehealth-documentreference
- Created new profile ehealth-material-communication used for assignment of materials to patients
### Search parameters

## 5.0.1
### General changes
- Resources have been updated to have a proper narrative generated by IG publisher

## 5.0.0
### Resource/profile changes
- BREAKING: ehealth-patient patient.generalPractitioner now must contain an YderNummer

## 4.0.1
### General changes
- CapabilityStatements have been updated to have a proper narrative generated by IG publisher
### Code systems
- In CodeSystem urn:oid:1.2.208.184.100.8 escape character in concept definitions to avoid the narrative generator adding offending html element attribute

## 4.0.0
### General changes
### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added new participant function to http://ehealth.sundhed.dk/cs/participant-function
- CodeSystems using property deprecated, is updated with definition of the property
- CodeSystems (supplements) published as HL7 must meet validation requirements (VALIDATION_HL7_WG_NEEDED)
- Added Audit Restriction Levels Code System http://ehealth.sundhed.dk/cs/audit-restriction-levels
- Updated CodeSystem urn:oid:1.2.208.148.100.8 to represent MedCom Measurement CodeSystem
- Updated phmr-unit property for NPU21692 to be valid against KIH
### ValueSets
- ValueSets must use display values from CodeSystem
- Removed codes MCS88019 and MCS88020 (CodeSystem urn:oid:1.2.208.184.100.8) from ValueSet http://ehealth.sundhed.dk/vs/observation-codes
- Added Audit Restriction Levels Value Set http://ehealth.sundhed.dk/vs/audit-restriction-levels
- Added ValueSet http://medcom.dk/terminologi/phmr-observation-vs to use for validation/transformation of Observation to PHMR
### ConceptMaps
- ConceptMaps using Y/N indicators is changed to use ValueSet/v2-0136 and CodeSystem/v2-0136 instead of v2-0532
- ConceptMaps must use display values from CodeSystem
- ConceptMap http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum fixed wrong mapping
- Changed ZZ3170 mapping from MCS88019 and MCS88020 to DNK05472 and DNK05473 in ConceptMap http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-observation-code
- Removed mappings for codes MCS88019 and MCS88020 in ConceptMaps:
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type
  - http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum
  - http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type
### Resource/profile changes
- Changed Questionnaire.item constraints to ensure logical consistency between Questionnaire.repeats, Questionnaire.required and questionnaire-minOccurs/questionnaire-maxOccurs extensions of Questionnaire.item.
- Updated binding for AuditEvent.entity.securityLabel to http://ehealth.sundhed.dk/vs/audit-restriction-levels

### Search parameters

## 3.5.1
### General changes (Documentation)
- Updated operation examples.
- Updated list of error messages.
- Updated CapabilityStatements.
### Custom operations
#### System operations
#### Instance operations
### Code systems
### ValueSets
### ConceptMaps
### Resource/profile changes
### Search parameters

## 3.5.0
### General changes
### Custom operations
- Added new custom operation $get-general-practitioner-info on Organization service. Custom operation is used to get organization information for a healthcare provider with provider number.
#### System operations
#### Instance operations
- Updated $match for patient
- Updated $create-patient for historical CPRs
### Code systems
- Added new participant function to http://ehealth.sundhed.dk/cs/participant-function
- Updated supplement values for http://ehealth.sundhed.dk/hl7.org/fhir/action-selection-behavior-supplement
- Added code `invalid-observation-code` to http://ehealth.sundhed.dk/cs/document-sharing-state
- Added new CodeSystem http://ehealth.sundhed.dk/cs/ehealth-designation-use
- Added new CodeSystem http://ehealth.sundhed.dk/cs/ehealth-property
- Added codes `DNK05472` and `DNK05473` to CodeSystem urn:oid:1.2.208.176.2.1
- Updated CodeSystem urn:oid:1.2.208.176.2.1 with phmr-unit property and phmr-short-name designations
- Updated CodeSystem urn:oid:1.2.208.184.100.8 with phmr-unit property and phmr-short-name designations
- Added code `urn:ad:dk:medcom:phmr-v2.1:full` to CodeSystem urn:oid:1.2.208.184.100.10
- Removed CodeSystems: http://ehealth.sundhed.dk/cs/medcom-device-types and urn:oid:1.2.208.184.100.3 (MedCom Instrument Codes) - (Previously used for transforming to/from old PHMR versions)
### ValueSets
- Added new ValueSet http://ehealth.sundhed.dk/vs/ehealth-designation-use
- Added new ValueSet http://ehealth.sundhed.dk/vs/ehealth-property
- Aligned ValueSet http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-eventcodelists-vs with DK-IHE_Metadata Value_sets 1.0.5
- Included code `urn:ad:dk:medcom:phmr-v2.1:full` to ValueSet http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-formatcode-vs
- Removed ValueSets: http://ehealth.sundhed.dk/vs/medcom-device-type and http://ehealth.sundhed.dk/vs/medcom-instrument-code-device-type (Previously used for transforming to/from old PHMR versions)
- Added codes `DNK05472` and `DNK05473` from CodeSystem urn:oid:1.2.208.176.2.1 to ValueSet http://ehealth.sundhed.dk/vs/observation-codes
### ConceptMaps
- Removed ConceptMap http://ehealth.sundhed.dk/ConceptMap/conceptmap-device-type-to-medcom-device-type (Previously used for transforming to/from old PHMR versions)
- Added mapping for codes DNK05472 and DNK05473 in ConceptMaps: 
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing
  - http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type
  - http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum
  - http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type
### Resource/profile changes
- Updated IG intro for ehealth-patient
- Requires ehealth-patient to have 0..1 generalPractitioner. If present, must be a reference to an organization.
- Added YderNummer NamingSystem
- ehealth-patient NemSMS' cardinality is now 0..1 (from 0..*) 
- ehealth-patient eBoks cardinality is now 0..1 (from 0..*)
### Search parameters

## 3.4.1 (2025-03-12)

### General changes
### Custom operations
- Updated $set-measurement-validity - add validation for ClinicalImpression.code = MeasurementValidityUpdate 
#### System operations
#### Instance operations
### Code systems
- Added supplement CodeSystem http://ehealth.sundhed.dk/hl7.org/fhir/action-selection-behavior-supplement
- Changed display name from K-PRO to Kommunal PRO for http://ehealth.sundhed.dk/cs/ehealth-program
- Added code MeasurementValidityUpdate to http://ehealth.sundhed.dk/cs/clinicalimpression-codes
### ValueSets
### ConceptMaps
### Resource/profile changes
#### ServiceRequest (ehealth-servicerequest)
### Search parameters

## 3.4.0 (2025-02-19)
### General changes
- Updated documentation for Media resource concerning wound assessment and measurements.
- Updated documentation for Observation resource concerning wound assessment and measurements.
### Custom operations
- Updated $get-patient-procedures to return information regarding invalidated measurements.
- Updated $submit-measurement to include validation of measurement status when submitting measurements. Allowed status are `completed` for Media/QuestionnaireResponse and `final` for Observation.
- Added new custom operation $set-measurement-validity on Task service. Custom operation is used to invalidate measurement and retract measurement invalidation.
#### System operations
### Code systems
- Added CodeSystem http://ehealth.sundhed.dk/cs/document-sharing-state
- Added http://ehealth.sundhed.dk/cs/media-usage-mode
- Added http://ehealth.sundhed.dk/cs/observation-method
- Added http://ehealth.sundhed.dk/cs/thumbnail-size-category 
- Added http://ehealth.sundhed.dk/cs/thumbnail-status
- Added codes cm, cm2, cm3 to http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement
- Added code ZZ7011 to urn:oid:1.2.208.176.2.4 (SKS)
- Added codes measurement-invalidated and measurement-invalidation-retracted to http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes
- Added codes invalidated-fulfills and invalidated-is-not-fulfillment to http://ehealth.sundhed.dk/cs/clinicalimpression-decision-codes
- Added code item-modified to http://ehealth.sundhed.dk/cs/clinicalimpression-investigation-item-codes
- Added http://ehealth.sundhed.dk/cs/ehealth-program
### ValueSets
- Added ValueSet http://ehealth.sundhed.dk/vs/document-sharing-state
- Added ALAL03 code from SKS CodeSystem (urn-oid-1.2.208.176.2.4) to ehealth-conditions ValueSet
- Added http://ehealth.sundhed.dk/vs/body-site
- Added http://ehealth.sundhed.dk/vs/media-codes
- Added http://ehealth.sundhed.dk/vs/media-modality
- Added http://ehealth.sundhed.dk/vs/media-usage-mode
- Added http://ehealth.sundhed.dk/vs/media-view
- Added http://ehealth.sundhed.dk/vs/observation-method
- Added http://ehealth.sundhed.dk/vs/thumbnail-size-category
- Added http://ehealth.sundhed.dk/vs/thumbnail-status
- Added codes ZZ7011, 446080005 to http://ehealth.sundhed.dk/vs/activitydefinition-code
- Added codes 72287-6, 39126-8, 39125-0, 39127-6, 89260-4, 94083-3 (wound size panel) to http://ehealth.sundhed.dk/vs/observation-codes
- Added codes measurement-invalidated and measurement-invalidation-retracted to http://ehealth.sundhed.dk/vs/clinicalimpression-finding-codes
- Added codes invalidated-fulfills and invalidated-is-not-fulfillment to http://ehealth.sundhed.dk/vs/clinicalimpression-decision-codes
- Added code item-modified to http://ehealth.sundhed.dk/vs/clinicalimpression-investigation-item-codes
- Added http://ehealth.sundhed.dk/vs/ehealth-program
- Changed description for http://ehealth.sundhed.dk/vs/ehealth-usage-context-type
- Added codes NPU08676, MCS88192, MCS88193, MCS88194 to http://ehealth.sundhed.dk/vs/observation-codes 
### ConceptMaps
- Added mapping for codes 72287-6, 39126-8, 39125-0, 39127-6, 89260-4, 94083-3, ZZ7011, 446080005 in: http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement, http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder, http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing
- Added mapping for codes 72287-6, 39126-8, 39125-0, 39127-6, 89260-4, 94083-3 in: http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type,http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum, http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type
- Added mapping for codes cm, cm2, cm3 in : http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol

### Resource/profile changes
- Changed validations for occurrence[x] in the ServiceRequest introduction.
- Added extensions ehealth-media-thumbnail, ehealth-media-usage-mode, ehealth-media-related-to, ehealth-media-series-id to Media
- Added invariant ehealth-media-usageMode-metadata-no-content to Media that ensures that content is not present when usageMode is metadata
- Added a new profile, ehealth-observation-wound-dimensions, for Observation to support wound assessment and measurements
- Added extension effectivePeriod to QuestionnaireResponse
- Added extension ehealth-clinicalimpression-assessor-other to ClinicalImpression
- Added ehealth-transformation-documentreference profile
- Added extension ehealth-document-sharing-state to ehealth-transformation-documentreference
- Updated IG intro for ehealth-activitydefinition to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-plandefinition to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-questionnaire to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-careteam to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-actionguidance to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-view to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-documentreference to describe the correct ValueSet for UsageContextType (useContext.code).
- Updated IG intro for ehealth-actionguidance to state that UsageContext has no update restrictions.
- Updated IG intro for ehealth-view to state that UsageContext has no update restrictions.
- Updated IG intro for ehealth-questionnaire to state that UsageContext has no update restrictions.
- Updated IG intro for ehealth-plandefinition to state that UsageContext has no update restrictions.
- Updated IG intro for ehealth-activitydefinition to state that UsageContext has no update restrictions.
- Changed useContext cardinality for ehealth-actionguidance and ehealth-view to 0..*
- Added ehealth-usecontext extension to ehealth-documentreference and ehealth-careteam.
- Added Governance principles section to ehealth-actionguidance and ehealth-view.
- Changed Governance principles section to ehealth-plandefinition.

#### ServiceRequest (ehealth-servicerequest)
- Changed cardinality of performer to 0..*
- Added ehealth-careteam as possible performer
### Search parameters
- Added search parameters `relatedTo`, `series` and `usageMode` on `ehealth-media` (`Media`).

## 3.3.0 (2024-11-07)

### General changes
- Added new Extension ehealth-participant, and made it searchable with composite search parameter
- Composite search parameters does not work with Reference, so we had to make a workaround where we use a string (actorref) instead of a reference.
- Included a reference to validations for occurrence[x] in the ServiceRequest introduction.
- Added description on ehealth-task intro page regarding handover of resources between CareTeams 
### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added http://ehealth.sundhed.dk/cs/participant-function
- Added http://ehealth.sundhed.dk/cs/task-handover-roles
- Added `HandoverNegotiation` code to http://ehealth.sundhed.dk/cs/task-category
### ValueSets
- Added http://ehealth.sundhed.dk/vs/participant-function
- Added `HandoverNegotiation` code to http://ehealth.sundhed.dk/vs/task-category
- Added `702916001`, `284546000`, `272511002`, `557891000005101` and `557901000005102` codes to http://ehealth.sundhed.dk/vs/facility-type-codes
### ConceptMaps
### Resource/profile changes
- Added new generic extension ehealth-participant to be used on all resources where a participant is involved
- Added ehealth-participant extension to CarePlan
- Added ehealth-participant extension to EpisodeOfCare
- Added extension ehealth-questionnaire-item-is-copyright to Questionnaire.item
- Added invariant to Questionnaire item that only allows isCopyright to be true for type 'group' or 'display'
### Search parameters
- Added search parameter `function` to `participant` (`CarePlan.participant`, `EpisodeOfCare.participant`). Can be used to search for CarePlans or EpisodesOfCare based on the function of the participant.
- Added search parameter `actor` to `participant` (`CarePlan.participant`, `EpisodeOfCare.participant`). Can be used to search for CarePlans or EpisodesOfCare based on the actor reference of the participant.
- Added search parameter `actorref` to `participant` (`CarePlan.participant`, `EpisodeOfCare.participant`). Can be used as composite searchParameter in combination with `function` to search for CarePlans or EpisodesOfCare based on the actor reference of the participant with a given function.

## 3.2.0 (2024-08-22)

### General changes
- Search functionality has been updated to use Bing search instead of Google search. 
### Custom operations
- Updated $get-patient-procedures behavior on input specifying the optional 'extra' parameter. When 'extra' is true, the operation returns a row for extra activities as determined by ServiceRequest.includeAsExtra.
- Updated behavior of custom operation "$apply" on Plan/CarePlan service to transfer the value of includeAsExtra element in PlanDefinition.action to the resulting ServiceRequests.includeAsExtra.
- Added custom operation "search-measurements-bundle-limit" on Measurement service
- Improved the export and import plan definition operations on Plan service
#### System operations
#### Instance operations
### Code systems
- Added missing NPU codes to urn:oid:1.2.208.176.2.1 used in concept maps
- Updated urn:oid:1.2.208.176.2.4 with 11 SKS codes ("DF00","DF10","DF20","DF30","DF40","DF50","DF60","DF70","DF80","DF90","DF99")
- Updated ehealth-sor-organization-type CodeSystem with new code 557881000005104
- Added missing title to code systems
- Added missing measurement types (MCS88192, MCS88193, MCS88194) to urn:oid:1.2.208.184.100.8
- Added two new codes to UCUM printSymbol supplement (/d and /wk)
### ValueSets
- Updated `http://ehealth.sundhed.dk/vs/sor-organization-specialty` with 8 new codes for the `http://snomed.info/sct` concept (658171000005102, 658161000005107, 658151000005105, 658191000005101, 658201000005103, 658141000005108, 658181000005104, 2903041000005106).
- Updated ehealth-conditions ValueSet with 11 SKS codes from the urn:oid:1.2.208.176.2.4 system ("DF00","DF10","DF20","DF30","DF40","DF50","DF60","DF70","DF80","DF90","DF99")
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-classcode-vs with 8 new specialty codes (658171000005102, 658161000005107, 658151000005105, 658191000005101, 658201000005103, 658141000005108, 658181000005104, 2903041000005106)
- Updated ehealth-sor-organization-type ValueSet with 3 new Snomed concepts (702916001, 284546000, 272511002)

### ConceptMaps
- Removed mapping for non-existing code 445988008 in http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing
- Added mapping for MCS88192, MCS88193, MCS88194 codes in ConceptMap: Activitydefinition-code to do missing measurement, Activitydefinition-code to do reminder and Activitydefinition-code-to-perform-sharing
- Added mapping for MCS88192, MCS88193, MCS88194 codes in ConceptMap: Activitydefinition-code to measurement resource type
- Added mapping for MCS88192, MCS88193, MCS88194 codes in ConceptMap: conceptmap-obs-code-to-value-type
- Added mapping for MCS88192, MCS88193, MCS88194 codes in ConceptMap: Observation code to UCUM mapping (Experimental)
- Added mapping for /d and /wk codes in ConceptMap: UCUM code to PrintSymbol mapping (Experimental)
### Resource/profile changes
- Expanded the `ehealth-organization-specialty` extension with `primaryIndicator` boolean to allow indication of whether a specialty is the primary for an organization.
- Added extension ehealth-include-as-extra to ServiceRequest
- Added extension ehealth-include-as-extra to PlanDefinition.action
### Search parameters
- Added search parameter `communicationRelatesTo` on `ehealth-message` (`Communication`). This search parameter can be used to search for Communications based on either participant or episodeOfCare.

## 3.1.0 (2024-05-14)

### General changes

### Custom operations
- Added custom operation "retrieve-and-transform-QRD" on DocumentQuery service
- Added custom operation "retrieve-and-transform-APD" on DocumentQuery service
- Added custom operation "retrieve-and-transform-PHMR" on DocumentQuery service
- Operation "retrieve-document" on DocumentQuery service has been extended with parameters `consentOverride` and `reason` to be able to specify if the operation should override the lack of consent from a patient to view their medical documents, and to indicate the reason for the override. 

#### System operations
#### Instance operations
### Code systems
### ValueSets
### ConceptMaps
### Resource/profile changes
- DkCorePractitioner set as parent for the ehealth-practitioner profile

### Search parameters
- Added search parameters `consentOverride` and `reason` on `ehealth-documentreference` (`DocumentReference`) search operation in DocumentQuery service, to be able to specify if the search should override the lack of consent from a patient to view their medical documents, and to indicate the reason for the override. 

## 3.0.0 (2024-01-08)

### General changes
- Publisher for all resources has been changed to "Den telemedicinske infrastruktur (eHealth Infrastructure)" instead of "Systematic | Trifork"

### Custom operations
- Added custom operation "deprecate-document" on DocumentTransformation service
- Added custom operation "upload-QFDD" on DocumentTransformation service
- Added custom operation "transform-from-QRD-based-on-questionnaire" on DocumentTransformation service
- Updated description of "import" operation on PlanDefinition service
- Updated description of "export" operation on PlanDefinition service
#### System operations
#### Instance operations
### Code systems
- Added http://ehealth.sundhed.dk/cs/measurement-sharing-approval-policies
- Updated urn:oid:1.2.208.176.2.1 with NPU22089 and NPU03963
- Updated urn:oid:1.2.208.176.2.4 with ALAL codes
- Added urn:oid:1.2.208.176.7.3.1
- Updated urn:oid:1.2.208.184.100.1 with CMR, PDC and MADC
- Updated urn:oid:1.2.208.184.100.10 with codes
- Added http://ehealth.sundhed.dk/cs/ehealth-questionnaire-elements
- Added http://ehealth.sundhed.dk/cs/clinicalimpression-investigation-item-codes
- Updated http://ehealth.sundhed.dk/cs/ehealth-usage-context-type with questionnaire-related code
### ValueSets
- Added http://ehealth.sundhed.dk/vs/measurement-sharing-approval-policies
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-classcode-vs to match DK-IHE_Metadata Value_sets 0.96.5
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-eventcodelists-vs to match DK-IHE_Metadata Value_sets 0.96.5
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-formatcode-vs to match DK-IHE_Metadata Value_sets 0.96.5
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-practicesettingcode-vs to match DK-IHE_Metadata Value_sets 0.96.5
- Updated ValueSet-sundhedsdatastyrelsen-dk-ihe-typecode-vs to match DK-IHE_Metadata Value_sets 0.96.5
- Updated ValueSet-ehealth-questionnaire-item-control to contain code `slider`
- Added http://ehealth.sundhed.dk/vs/clinicalimpression-investigation-item-codes
- Added http://ehealth.sundhed.dk/vs/ehealth-questionnaire-elements
- Removed 412776001 and 412777005 SNOMED CT codes from http://ehealth.sundhed.dk/vs/careplan-category due to codes being removed from SNOMED CT
### ConceptMaps
- Added http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-perform-sharing The map controls whether the sharingApprovalPolicy-field should be set on the given resource.
### Resource/profile changes
- Added extension ehealth-ext-sharingApprovalPolicy to ActivityDefinition and ServiceRequest
- Added extension ehealth-clinicalimpression-assesor-organization to ClinicalImpression
- Added invariant to Questionnaire that only allows one sliderStepValue at a time 
- Added extention ehealth-resolved-timing to Task
- Added extention ehealth-external-identifier to Questionnaire.QuestionnaireItem
- Updated binding for ClinicalImpression.investigation.code to http://ehealth.sundhed.dk/vs/clinicalimpression-investigation-item-codes (example)
- added a boolean flag extension to ehealth-document-reference detailing if the document has been manually deprecated.
### Search parameters
- Added search parameter `communicationParticipant` on `ehealth-message` (`Communication`) to be able to query either by CareTeam or Patient/Practitioner

## 2.10.0 (2023-11-09)

### General changes

### Custom operations
#### System operations
- Added description of `-s-execute-careplan-and-episode-of-care-stats` operation
- Added description of `-s-execute-careplan-customization-stats` operation
- Added description of `-s-execute-careplan-duration-stats` operation
- Added description of `-s-execute-careplans-by-patient` operation
- Added description of `-s-execute-careteam-stats` operation
- Added description of `-s-execute-measurement-stats` operation
- Added description of `-s-execute-patient-devices` operation
- Added description of `-s-execute-patient-gdpr` operation
- Added description of `-s-execute-patient-total` operation
- Added description of `-s-execute-patient-usage-stats` operation
- Added description of `-s-execute-practitioner-gdpr` operation
- Added description of `-s-execute-practitioner-stats` operation
- Added description of `-s-execute-questionnaireresponses` operation
- Added description of `-s-execute-ssl-orders` operation
- Added description of `-s-fetch-patient-usage-stats` operation
- Added description of `-s-fetch-questionnaireresponses` operation
- Added description of `-s-get-report-job-status` operation
- Added description of `-s-schedule-patient-usage-stats` operation
- Added description of `-s-schedule-questionnaireresponses` operation#### Instance operations
#### Instance operations
### Code systems
### ValueSets
### ConceptMaps
### Resource/profile changes
- Added ehealth-questionnaire-helpText to Questionnaire.QuestionnaireItem
- Added ehealth-enableBehavior-conditionId to EnableBehaviour in Questionnaire.QuestionnaireItem 
#### CarePlan (ehealth-careplan)
- Added search parameter 'condition'
- Added search parameter 'instantiates-canonical'

## 2.9.0 (2023-08-29)

### General changes
- Added missing documentation for group appointment/video appointment events

### Custom operations
#### System operations
- Added enforcement on Task (ehealth-task). Requires Task.for to contain Patient reference if Task.episodeOfCare is populated.
#### Instance operations
### Code systems
### ValueSets
### ConceptMaps
- Added `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-reminder`: The map controls whether an activity shall be able to result in the production of reminders.
- Added `http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-measurement-resource-type`: The map controls what measurement-resource-type is relevant as submission for a given activity.

### Resource/profile changes

## 2.8.0 (2023-06-01)

### General changes
- Added mention of dataAbsentReason to intro for Observation.

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added "MeasurementForAssessmentAbsentValue" to http://ehealth.sundhed.dk/cs/task-category
- Added "data-absent" to http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes
### ValueSets
- Added http://ehealth.sundhed.dk/vs/data-absent-reason
### ConceptMaps
### Resource/profile changes
- Added ehealth-servicerequest-statusHistory and ehealth-servicerequest-statusSchedule to ServiceRequest
- ehealth-observation dataAbsentReason changed to http://ehealth.sundhed.dk/vs/data-absent-reason (required)

## 2.7.0 (2023-03-29)

### General changes
- Changed the description in section "Automatic NemSMS Notifications" for Ehealth-message. This is related to "CCR0167 Ingen automatisk NemSMS for ehealth-message med kategori message" from Release 13.
- Changed the descriptions of ehealth-message category to reflect CCR0154 changes.
### Custom operations
#### System operations
#### Instance operations
### Code systems
- Two new codes "AppointmentReminder" and "VideoAppointmentReminder" added to "ehealth-message-reasonCode" code system.
### ValueSets
### ConceptMaps
### Resource/profile changes
- EpisodeOfCare is now optional on Ehealth-communication-request.
  - Changed intro text for Ehealth-communication-request.
- Clinical Impression Codes valueSet reference was accidentally deleted from Ehealth-clinicalImpression.code in last IG release. Has been reintroduced
- Ehealth-message changed to reflect CCR0154 changes. This includes the following:
  - Device-type sender is no longer allowed for category "message".
  - For categories "advice" and "notification", only Device-type senders are now allowed.

## 2.6.0 (2023-01-16)

### General changes
- Change ValueSet bindings from id to url (FUT1-6050)
- Fix broken SearchParameter links in patient CapabilityStatement
### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added http://ehealth.sundhed.dk/cs/message-reasonCode
- Change supplement link in v3-TimingEvent to R4 link: http://terminology.hl7.org/ValueSet/v3-TimingEvent (FUT1-7461) 
### ValueSets
- Updated http://ehealth.sundhed.dk/vs/message-reasonCode to include http://ehealth.sundhed.dk/cs/message-reasonCode
- Removed codesystem http://ehealth.sundhed.dk/cs/device-types from valueset http://ehealth.sundhed.dk/vs/device-types
### ConceptMaps
### Resource/profile changes
- telecom.system valueset binding updated in CareTeam and Organization.

## 2.5.0 (2022-10-25)

### General changes

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Updated http://ehealth.sundhed.dk/cs/task-category with new Danish descriptions.
### ValueSets
### ConceptMaps
- Added http://ehealth.sundhed.dk/ConceptMap/activitydefinition-code-to-do-missing-measurement The map controls whether an activity shall be subjected to missing measurements checks or not.
### Resource/profile changes

## 2.4.0 (2022-10-11)

### General changes

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added codesystem for tags: http://ehealth.sundhed.dk/cs/ehealth-system
- Added "DI50: Hjertesvigt" concept to SKS CodeSystem
- Moved "DZ76: Personer i kontakt med sundhedsvæsenet af andre årsager" to correct place in SKS CodeSystem hierarchi
### ValueSets
- Added "DI50: Hjertesvigt" to ehealth-conditions ValueSet
### ConceptMaps
### Resource/profile changes
- Updated life cycle descriptions for ehealth-device and ehealth-deviceusestatement.

## 2.3.0 (2022-09-27)

### General changes

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added codes to ehealth-clinicalimpression-finding-codes: no-effective-answer-significance and no-answer-significance-defined.
- Updated definition of green-question-answer and yellow-question-answer codes in ehealth-clinicalimpression-finding-codes.
### ValueSets
### ConceptMaps
### Resource/profile changes
- Added extension ehealth-questionnaireresponse-basis to ehealth-clinicalimpression for additional info regarding the finding.
### Search parameters
- Added search on 'about' on ehealth-message

## 2022.2 (2022-06-30)

### General changes

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added http://ehealth.sundhed.dk/cs/ehealth-clone-operation for Clone operation codes `major-version`, `minor-version` and `copy`
- Updated SKS with new concepts from exttest
- Updated some descriptions of DAK-E-Codes
### Naming systems
- Added http://ehealth.sundhed.dk/id/ehealth-environment as naming system for all ehealth environments
### ValueSets
- http://ehealth.sundhed.dk/vs/trigger-behavior now includes concept `one-or-more` instead of `any`
- Updated http://ehealth.sundhed.dk/vs/conditions with new conditions from exttest
### ConceptMaps
### Resource/profile changes
#### ActionGuidance
- Cardinality of ehealth-actionguidance-for changed to 0..*
#### View
- Cardinality of ehealth-view-for changed to 0..*
#### ActivityDefinition, PlanDefinition and Questionnaire
- Added extension ehealth-base as an Identifier to describe the first business-version of a resource for ehealth-activitydefinition, ehealth-plandefinition and ehealth-questionnaire in `ehealth-plandefinition.fsh`, `ehealth-activitydefinition.fsh` and `ehealth-questionnaire.fsh`
- Added extension ehealth-predecessor as Identifier to describe which business-version precessed the current resource for ehealth-activitydefinition, ehealth-plandefinition and ehealth-questionnaire in `ehealth-plandefinition.fsh`, `ehealth-activitydefinition.fsh` and `ehealth-questionnaire.fsh`
- Added extension ehealth-base-environment as Identifier to describe which ehealth environment a resource originate from for ehealth-activitydefinition, ehealth-plandefinition and ehealth-questionnaire in `ehealth-plandefinition.fsh`, `ehealth-activitydefinition.fsh` and `ehealth-questionnaire.fsh`
- Added extension ehealth-employee-title as title directed at clinicians for ehealth-activitydefinition, ehealth-plandefinition and ehealth-questionnaire in  `ehealth-activitydefinition.fsh`, `ehealth-plandefinition.fsh` and `ehealth-questionnaire.fsh`
#### Questionnaire
- Added extension ehealth-usage as description directed at clinicians for ehealth-activitydefinition in `ehealth-questionnaire.fsh`
- Added extension item.ehealth-questionnaire-shortText for ehealth-questionnaire in `ehealth-questionnaire.fsh`
- Added more detailed description of Answer Significance to the Questionnaire profile.
#### PlanDefinition
- Added description of group-actions and timing to PlanDefinition intro

## 2022.1 (2022-01-19)

### General changes
- Cleaned up some obselete references to ProcedureRequest
- Added link to Documentreference Search in operations list

### Custom operations
- Added description of output parameters for $get-patient-procedures
#### System operations
#### Instance operations
### Code systems
- Added CodeSystem `http://ehealth.sundhed.dk/cs/action-type`
- Added CodeSystem `http://ehealth.sundhed.dk/cs/action`
- Added CodeSystem `http://ehealth.sundhed.dk/cs/trigger-enablement-code`
- Added approved-view to CodeSystem: http://ehealth.sundhed.dk/cs/clinicalimpression-codes
- Added citizen-view-approved to CodeSystem: http://ehealth.sundhed.dk/cs/clinicalimpression-decision-codes

### ValueSets
- Added ValueSet `http://ehealth.sundhed.dk/vs/action`
- Added ValueSet `http://ehealth.sundhed.dk/vs/trigger-behavior`
- Added ValueSet `http://ehealth.sundhed.dk/vs/trigger-enablement-code`

### ConceptMaps
### Resource/profile changes
- Removed mediaInvestigationItem from `ehealth-clinicalimpression.fsh`
- Added ehealth-media as option for investigation.item in `ehealth-clinicalimpression.fsh`

#### ActionGuidiance and View
- Both ActonGuidance and View extends Basic FHIR resource. New added extensions common for both:
  - actionguidance-view-title - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-actionguidance-view-title
  - version - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-version
  - description - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-description
  - purpose - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-purpose
  - useContext - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-useContext
  - status - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-status
  - content - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-content
  - code - http://ehealth.sundhed.dk/fhir/StructureDefinition/basic-resource-type
- New extensions for ActionGuidance
  - actionguidance-type - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-actionguidance-type
  - actionguidance-for -http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-actionguidance-for
- New extensions for View
  - view-type - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-view-type
  - view-for - http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-view-for

#### ClinicalImpression
- Added extension: ehealth-clinicalimpression-viewInvestigationItem

#### Questionnaire
- added new xhtml extensions

#### QuestionnaireAdvanced
- QuestionnaireAdvanced extends EHealthQuestionnaire with new added extensions:
  - calculatedExpression - http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-calculatedExpression
  - UsageMode - http://hl7.org/fhir/StructureDefinition/questionnaire-usageMode
  - OrdinalValue - http://hl7.org/fhir/StructureDefinition/ordinalValue
  - Variable - http://hl7.org/fhir/StructureDefinition/variable

#### PlanDefinition
- added extensions to PlanDefinition to enable actions performed by the planDefinition along with the conditions for the action
  - Action ActionTrigger - Profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-actionTrigger
  - TriggerCondition - Profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-triggerCondition

#### ServiceRequest
- added extension to ServiceRequest to enable a reaction to trigger conditions expressed in other activities.
  - TriggerEnablementCode - profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-trigger-enablement-code

#### Task
- Clarified the use of Task.focus element
  
## 2021.3 (2021-10-28)
 
### General changes
The changes described here are those beyond changes made with the FHIR R4 migration (see section Changes with FHIR R4 Migration). 

### Custom operations
#### System operations
#### Instance operations
### Code systems
- Added CodeSystem `http://ehealth.sundhed.dk/cs/questionnaire-item-significance-indicator`

### ValueSets
- Added ValueSet `http://ehealth.sundhed.dk/vs/questionnaire-item-control`
- Added ValueSet `http://ehealth.sundhed.dk/vs/questionnaire-item-significance-indicator`
- Added ValueSet `http://ehealth.sundhed.dk/vs/questionnaire-item-image-format`

### ConceptMaps
### Resource/profile changes

#### Questionnaire
- Added extensions to Questionnaire Item to support small images on items and answer options, as well as item control, answer significance and answer conditions: 
    - Item Image - Profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-appointment
    - Item Control - Profile http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl
    - Item AnswerSignificance  - Profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-questionnaire-answerSignificance
    - AnswerCondition - Profile http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-answer-Condition
 
#### StructureDefinition ehealth-modifier-role and ehealth-recommendation
- Replaced TBD in StructureDefinitions ehealth-modifier-role and ehealth-recommendation
 
### Changes with FHIR R4 Migration
The entire eHealth Implementation Guide has been migrated from FHIR STU3 to FHIR R4. Core migration changes described in `https://www.hl7.org/fhir/r4/diff.html` are mentioned in the changelog entries below only when significant to eHealth use. For instance, such mentioning could be that another FHIR element, possible introduced with FHIR R4, is now used instead of a FHIR STU3 element. 

### Custom operations
#### System operations
#### Instance operations
### Code systems
### ValueSets
- Removed ValueSet with url http://ehealth.sundhed.dk/vs/it-selfreliance as not used and defined using system SNOMED CT but non-SNOMED CT concepts.
### ConceptMaps
### Resource/profile changes
- Added extension workflow-episodeOfCare to reintroduce reference to EpisodeOfCare (as removed with FHIR R4). This extension is added to all clinical resources that previously had a context reference. The episodeOfCare reference is now mandatory in all cases.  

#### Communication (ehealth-message)
- Added search parameter 'episodeOfCare' for querying extension http://hl7.org/fhir/StructureDefinition/workflow-episodeOfCare

#### Appointment
- Element 'reasonCode' is used instead of 'reason' as that har been removed in FHIR R4
- serviceType must now be set depending on the value of meta/profile (with system "http://ehealth.sundhed.dk/cs/appointment-servicetype" for all codes):
  
        Profile 'http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-appointment' => code = 'regular'
        Profile 'http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-videoappointment' => code = 'video'
        Profile 'http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-group-appointment' => code = 'group'
        Profile 'http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-group-videoappointment' => code = 'group-video'
  
#### Patient
- Now inherits from dk-core Patient: https://build.fhir.org/ig/hl7dk/dk-core//StructureDefinition-dk-core-patient.html
- This means that earlier ehealth-patient extensions are replaced by corresponding dk-core extensions
- Also, earlier CRN/CPR slicing on identifier, telecom, and address is replaced by the corresponding dk-core slicing

#### CarePlan

#### DeviceUseStatement
- No change: FHIR STU3 element whenUsed period to be modelled through element timing (as whenUsed removed in FHIR R4).

#### ProcedureRequest
- Removed in FHIR R4. Replaced by ServiceRequest

#### ServiceRequest
- Added and adapted as replacement for ProcedureRequest

## 2021.2 (2021-05-05)
#### System operations
- Added description and example of `-s-get-patient-procedures` operation

### Code systems
- Added new code `mg/L` to `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
- Added new code `Cel` to `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
- Added new code `1/min` to `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
- Added new code `percentpoint` to `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
- Added new code `percentpoint` to `http://ehealth.sundhed.dk/cs/ehealth-unit-code`
- Added concept 'ExpectedDelivery' to `http://ehealth.sundhed.dk/cs/task-category`
- Added concept 'MeasurementForAssessmentNotTriaged' to `http://ehealth.sundhed.dk/cs/task-category`
- Changed content value from 'fragment' to 'complete' in `urn:oid:1.2.208.184.100.1`
- Changed content value from 'fragment' to 'complete' in `urn:oid:1.2.208.176.2.4`
- Changed content value from 'fragment' to 'complete' in `urn:ietf:bcp:47`
- Added relative reference values to `http://ehealth.sundhed.dk/cs/reference-range-type`
- Added new code system: `http://ehealth.sundhed.dk/cs/goal-description`
- Added new code system: `http://ehealth.sundhed.dk/cs/resolved-timing-type`
- Added new code system: `http://ehealth.sundhed.dk/cs/ehealth-provenance-policies`
- Removed offending HTML from display: `urn:oid:1.2.208.176.2.1`
- Removed offending HTML from display: `urn:oid:1.2.208.184.100.8`
- Removed concepts marked as deprecated from code system `http://ehealth.sundhed.dk/cs/careteam-participant-role`
- Removed concepts marked as deprecated from code system `http://ehealth.sundhed.dk/cs/oio-bpp-roles`
### ValueSets
- Added new valueSet: `http://ehealth.sundhed.dk/vs/goal-description`
- Added new valueSet: `http://ehealth.sundhed.dk/vs/goal-target-measure`
- Added new valueSet: `http://ehealth.sundhed.dk/vs/resolved-timing-type`
- Changed valueSet: `http://ehealth.sundhed.dk/vs/ehealth-provenance-policies`
- Changed valueSet: `http://ehealth.sundhed.dk/vs/facility-type-codes`
### ConceptMaps
- Added mapping for code `mg/L` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`
- Added mapping for code `Cel` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`
- Added mapping for code `/min` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`
- Added mapping for code `percentpoint` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`
- Added mapping for code `NPU08676` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`
- Added mapping for code `NPU19748` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`
- Changed mapping for code `MCS88023` in `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`
- Added mapping for code `NPU08676` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type`
- Added mapping for code `NPU19748` to `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:supporter` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:team_administrator` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:administrator` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:report_generator` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:treatment_responsible` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:monitoring_responsible` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:healthcare_professional` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:administrative_personnel` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:tele_medicine_actor` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:incident_locator` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
- Removed mapping for code `urn:dk:sundhed:ehealth:role:user_administrator` in `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`
### Resource/profile changes
- Added ehealth-goal profile. Used to specify reference base values for relative reference ranges.
- Added new extension: ehealth-resolved-timing to Observation, QuestionnaireResponse, Media 

## 2020.8 (2021-01-12)

### Code systems
- Added `http://ehealth.sundhed.dk/cs/ehealth-usage-context-type`
### ValueSets
- Added `http://ehealth.sundhed.dk/vs/ehealth-usage-context-type`
- Expanded `http://ehealth.sundhed.dk/vs/clinicalimpression-finding-codes` with `http://ehealth.sundhed.dk/vs/observation-codes`
### ConceptMaps
- Added `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-value-type`

### Resource/profile changes

#### Appointment (ehealth-appointment)
- Added search parameter intended-audience
- Added performing organization to appointments in order to support export of CDA's. Use is required when stating legal basis

#### Video appointment (ehealth-videoappointment)
- Added performing organization to appointments in order to support export of CDA's. Use is required when stating legal basis

#### Group appointment (ehealth-group-appointment)
- Initial version

#### Group video appointment (ehealth-group-videoappointment)
- Initial version

#### Creator (ehealth-creator)
- Initial version

#### Assigning careteam (ehealth-assigning-careteam)
- Initial version

#### Registration deadline (ehealth-registration-deadline)
- Initial version

#### Min participants (ehealth-min-participants)
- Initial version

#### Library (eHealth-library)
- Changed valueset binding for useContext to `http://ehealth.sundhed.dk/vs/ehealth-usage-context-type`

## 2020.7 (2020-10-28)

### Code systems
- Added `http://ehealth.sundhed.dk/cs/overviewUsageMode`
### ValueSets
- Added `http://ehealth.sundhed.dk/vs/overviewUsageMode`

### Resource/profile changes
- Added extension `OverviewUsageMode`

#### Appointments (ehealth-appointment)
- Removed organization as an option for being listed as responsible on all appointments

#### Video appointments (ehealth-videoappointment)
- Made responsible mandatory on video appointments
- Removed organization as an option for being listed as responsible on all appointments

#### Questionnaire
- Added extension OverviewUsageMode to item

#### PlanDefinition
- Added extension OverviewUsageMode to action

#### Defined question (ehealth-definedquestion)
- Initial version
 
### Code systems
- Added new code `1/30sec` to `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
- Added new system `http://ehealth.sundhed.dk/cs/ehealth-unit-code` with code `1/30sec`
- Added new code `RequiredQuestionAnswerMissing` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `RefBaseFixingNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `RefBaseNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `RefRangeFixingNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `RefRangeNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `LibraryUseMismatchFixingNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `MeasurementForAssessmentFailureInAutoProcessing` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `red-question-answer` to `http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes`
- Added new code `yellow-question-answer` to `http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes`
- Added new code `green-question-answer` to `http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes`

### ValueSets
- Added new valueSet `http://ehealth.sundhed.dk/vs/ehealth-unit` to include the valueSets `http://ehealth.sundhed.dk/vs/ehealth-unit-code` and `http://hl7.org/fhir/ValueSet/ucum-common`
- Added new valueSet `http://ehealth.sundhed.dk/vs/ehealth-unit-code` to include the system `http://ehealth.sundhed.dk/cs/ehealth-unit-code`
- Changed includes in `http://ehealth.sundhed.dk/vs/task-category` to include the system `http://ehealth.sundhed.dk/cs/task-category` instead of the concepts individually

### ConceptMaps
- Added new group in `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`
- Added new group in `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`

### Resource/profile changes

#### Reference range (ehealth-referenceRange)
- ehealth-referenceRange, used in ActivityDefinition and ProcedureRequest, definitions have been added to clarify that low and high values are inclusive, just like they are on Observation.referenceRange 

#### Questionnaire
- Updated introduction to describe use of minOccurs and maxOccurs.

## 2020.6.1 (2020-09-04)

### Code systems
- Added `http://ehealth.sundhed.dk/cs/ehealth-ucum-printsymbol-supplement`
### ValueSets
- Added `http://ehealth.sundhed.dk/vs/ehealth-ucum-printsymbol-supplement`
### ConceptMaps
- Added `http://ehealth.sundhed.dk/ConceptMap/conceptmap-obs-code-to-ucum`
- Added `http://ehealth.sundhed.dk/ConceptMap/conceptmap-ucum-to-printsymbol`

## 2020.6 (2020-08-20)

### General changes

### Custom operations
- added plandefinition-export and plandefinition-import
### Code systems
- Added new code `CalibrationNeeded` to `http://ehealth.sundhed.dk/cs/task-category`
- Added new code `OpenSSLOrder` to `http://ehealth.sundhed.dk/cs/task-category`
### ValueSets
- Added new code `CalibrationNeeded` to `http://ehealth.sundhed.dk/vs/task-category`
- Removed code `313299006` from `http://ehealth.sundhed.dk/vs/conditions`
- Added new code `OpenSSLOrder` to `http://ehealth.sundhed.dk/vs/task-category`
### SearchParameters
- added careteamParticipant as search parameter on Appointments
### Resource/profile changes
- added minimum requirement of 1 identifier for eHealth-Organization
- added administrative-status required on eHealth-Message
- DeviceMetric.type and DeviceMetric.unit strength changed from 'preferred' to 'required'

## 2020.5 (2020-06-25)

### Resource/profile changes

#### Patient
- Fixed krs profile name and slicing on identifier
- Opened up that patients does not necessarily have an address (the case for patients with name and address protection)

#### Careplan 
- Added teamSchedule and statusSchedule

#### EpisodeOfCare 
- Added teamSchedule and statusSchedule

#### CommunicationRequest 
- Changed cardinality of BasedOn to 0..1

## 2020.4 (2020-05-25)

### Custom operations
#### System operations
- Changed description and example of `-s-persist-login` operation

### Resource/profile changes

#### Appointment (ehealth-appointment / ehealth-videoappointment)
- Changed binding to correct jurisdiction valueset is now enforced

#### Organization (ehealth-organization)
- Added description of extension organization-source  to intro

## 2020.3 (2020-04-30)

### Custom operations
#### Instance operations
- Updated descriptions for reporting operations
- Added traverse-to-sor instance operation

## 2020.2 (2020-03-27)

### Custom operations
#### System operations
- Added description and example of `-s-persist-login` operation

#### Instance operations
- Changes to CodeSystem, ValueSet, ConceptMap and NamingSystem are limited to those not entirely defined through the terminology administration application. 

### Resource/profile changes

#### Device (ehealth-device)
- Changed so status is mandatory

#### Observation (ehealth-observation)
- Changed so device is not mandatory

#### Task (ehealth-task)
- Changed introduction to reflect Task elements for resources created by automated processing.

## 2020.1 (2020-02-04)

### General changes

- Changed wording in Reader's Guide on value sets and code systems
- Added capability statement for Document Query Service
- Added capability statement for Reporting Service 
- Changed typos on UCUM in General Guidance
 

Example operations updated.

### Custom operations

#### System operations

#### Instance operations

### Code systems
- Added `urn:oid:1.2.208.184.100.9`
- Added `urn:oid:1.2.208.184.100.10`
- Added `http://ehealth.sundhed.dk/cs/jurisdiction`
- Added `http://ehealth.sundhed.dk/cs/message-category`
- Added `http://ehealth.sundhed.dk/cs/message-medium`
- Added `http://snomed.info/sct/554471000005108/version/20150731`
- Added `http://snomed.info/sct/554471000005108/version/20180331`
- Added `http://snomed.info/sct/554471000005108/version/20180930`
- Changed `http://ehealth.sundhed.dk/cs/careteam-participant-role`
- Changed `http://ehealth.sundhed.dk/cs/oio-bpp-roles`
- Changed `http://ehealth.sundhed.dk/cs/organization-relation-type`
- Changed `https://www.iso.org/obp/ui/#iso:code:3166:DK`
- Changed `urn:oid:1.2.208.184.100.8`
- Changed `urn:oid:1.2.208.176.2.1`
- Removed `http://ehealth.sundhed.dk/cs/document-class`
- Removed `http://ehealth.sundhed.dk/cs/document-type`
- Removed `http://www.example.com/medcom/document-class`
- Added `urn:oid:1.2.208.176.2.4`
- Updated `urn:oid:1.2.208.176.2.1`
- Updated `urn:oid:1.2.208.184.100.8`
- Removed `http://ehealth.sundhed.dk/cs/practitioner-role`

### ValueSets
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-eventcodelists-vs`
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-classcode-vs`
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-formatcode-vs`
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-healthcarefacilitytypecode-vs`
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-practicesettingcode-vs`
- Added `http://sundhedsdatastyrelsen.dk/terminologi/dk-ihe-typecode-vs`
- Added `http://ehealth.sundhed.dk/vs/jurisdiction`
- Added `http://ehealth.sundhed.dk/vs/message-reasonCode`
- Changed `http://ehealth.sundhed.dk/vs/document-class`
- Changed `http://ehealth.sundhed.dk/vs/document-type`
- Changed `http://ehealth.sundhed.dk/vs/event-type-codes`
- Changed `http://ehealth.sundhed.dk/vs/facility-type-codes`
- Changed `http://ehealth.sundhed.dk/vs/format-codes`
- Changed `http://ehealth.sundhed.dk/vs/organization-specialty`
- Changed `http://ehealth.sundhed.dk/vs/practice-setting-codes`
- Changed `http://ehealth.sundhed.dk/vs/reference-range-type`
- Changed `http://ehealth.sundhed.dk/vs/regional-subdivision-codes`
- Changed `http://ehealth.sundhed.dk/vs/sor-organization-specialty`
- Changed `http://ehealth.sundhed.dk/vs/sor-organization-type`
- Included ValueSet  `http://ehealth.sundhed.dk/vs/observation-codes` in ValueSet `http://ehealth.sundhed.dk/vs/reference-range-type`
- Included ValueSet  `http://ehealth.sundhed.dk/vs/observation-codes` in ValueSet `http://ehealth.sundhed.dk/vs/activitydefinition-code`
- Removed `http://ehealth.sundhed.dk/vs/practitioner-role`

### NamingSystems
- Added ehealth-identifier - _An identifier used internally in eHealth, possibly used for identifiers when transforming to CDA document representations of resources_

### ConceptMaps
- Removed `http://fhir.ch/ig/ch-core/ConceptMap/maritalstatus-ech11-to-fhir`
- Added `http://ehealth.sundhed.dk/ConceptMap/oio-bpp-roles-to-careteam-participant-roles`

### Resource/profile changes
 - Added deceased extension for use on `Person` when doing `Person$match`
 - Removed `http://ehealth.sundhed.dk/cs/practitioner-role` profile
 - Added PractitionerRole structure definition

 #### CareTeam (ehealth-careteam)
 - Added extension `telecom`

#### ActivityDefinition (ehealth-activitydefinition)
- ActivityDefinition.jurisdiction bound to ValueSet "http://ehealth.sundhed.dk/vs/jurisdiction"

#### Appointment (ehealth-appointment)
- Updated introduction to describe group-id
- Added
  - Appointment.extionsion:responsible.value[x]:valueReference
  - Appointment.extension:groupId
  - Appointment.extension:legalBasis
  - Appointment.extionsen:releasableResource
- Changed
  - Appointment.supportingInformation
    - Cardinality max 1
    - Reference to ehealth-episodeofcare
  - Appointment.participant.extension:careteam
    - Cardinality max 1

#### AppointmentResponse (ehealth-appointmentresponse)
- Removed

#### EpisodeOfCare (ehealth-episodeofcare)
- Updated introduction to mention correct initial status

#### CommunicationRequest (ehealth-communication-request)
- Added introduction

#### DeviceMetric (ehealth-devicemetric)
- Changed valueset binding for type/unit to http://ehealth.sundhed.dk/vs/device-measurement-unit

#### Library (ehealth-library)
- Library.jurisdiction bound to ValueSet `http://ehealth.sundhed.dk/vs/jurisdiction`

#### Message (ehealth-message)
- Updated introduction to explain use of group-id
- Added
  - Communication.extension:threadId.valueString:valueString
  - Communication.extension:groupId
- Profiled
  - Communication.reasonCode.coding

#### Organization (ehealth-organization)
- Updated introduction to mention organizations not maintained by SOR or STS-ORG registries

#### Observation (ehealth-observation)
- Changed element `Observation.component.code` value set binding to `http://ehealth.sundhed.dk/vs/observation-codes`
- Changed strength of `Observation.component.code` value set binding to "required"
- `Observation.component.referenceRange.type` was changed to `http://ehealth.sundhed.dk/vs/reference-range-type`
- `Observation.component.value[x]` was changed to contain either `Quantity` or `CodeableConcept`

#### PlanDefinition (ehealth-plandefinition)
- PlanDefinition.jurisdiction bound to ValueSet `http://ehealth.sundhed.dk/vs/jurisdiction`

#### Questionnaire (ehealth-questionnaire)
- Profiled
  - Questionnaire.jurisdiction

#### Task (ehealth-task)
- Updated intro description

#### VideoAppointment (ehealth-videoappointment)
- Updated introduction to mention vmr-uri, host pin code, group id
- Added
  - Appointment.extension.value[x]
  - Appointment.extension.groupId
- Changed
  - Appointment.responsible
    - cardinality 0..1
  - Appointment.participant.careteam
    - cardinality 0..1

### Events
- Added description of EHealthContextEvent

## 2019.6.1 (2019-12-04)

### Code systems
- All `CodeSystem` migrated to `active` status
- Added `http://ehealth.sundhed.dk/cs/oio-organization-type`
- Added `http://ehealth.sundhed.dk/cs/oio-bpp-roles`

### ValueSets
- All `ValueSet` migrated to `active` status
- Added `http://ehealth.sundhed.dk/vs/oio-organization-type`
- Added `http://ehealth.sundhed.dk/vs/oio-bpp-roles`
- Changed include of `http://hl7.org/fhir/ValueSet/practitioner-role` in `ehealth-practitioner-role` to be of type `valueSet` instead of `system`
- Included ValueSet `http://hl7.org/fhir/ValueSet/metric-category` in ValueSet `http://ehealth.sundhed.dk/vs/ssl-catalogue-item-annotations`  

### ConceptMaps
- All `ConceptMap` migrated to `active` status
- Added `oiobpp-roles-to-participant-role`

### Resource/profile changes
- Added CommunicationRequest profile

#### Appointment (ehealth-appointment)
- Max. one CareTeam per participant (0..n by mistake)
- Organization no longer possible as responsible
- Added extension for (optional) group-id to correlate different appointments
- Added search parameter for group-id

#### VideoAppointment (ehealth-videoappointment)
- Max. one CareTeam per participant (0..n by mistake)
- At most one responsible party (was 0..n by mistake)
- Organization no longer possible as responsible
- Added extension for (optional) group-id to correlate different video appointments
- Added search parameter for group-id

#### Message (ehealth-message)
- Added "title" extension to allow message "subject"
- Maximum allow 1 senderCareTeam/recipientCareTeam (multiple were allowed earlier by error)
- ReasonCode extended to allow task-category codes
- Added extension for (optional) group-id to correlate different messages
- Fixed search parameter for restriction-category
- Added search parameter for group-id

## 2019.6 (2019-11-08)

### General changes
- Added list of error messages
- Added missing operations in operations tables for capability statements (issue fixed by new release of IG Publisher tool used for generating this Implementation Guide)
- Added capabilitystatement for `CarePlan Service`, `Device Service`, `Library Service`, `Document Transformation Service`, `Task Service` and `Plan Service`
- Removed capabilitystatement for `Clinical Domain Stub - Systematic`
- Updated `-s-create-episode-of-care` operation examples for `ehealth-episodeofcare`
- Added description of message broker event messages
- Changed extension `modifierRole` to contain only `ehealth-organization` type reference
- Added page containing operation examples for all custom operations
- Update all operation examples
- Restructured `Operations and Search parameters` section
- Added specification of how Quantity and its defined variations should be used to General Guidance
- Emptied FHIR Resources Slated for Use or Profiling on page Profiles
- Removed descriptions of unused extensions `ehealth-author`, `ehealth-questionnaire-author`, and `ehealth-questionnaire-custodian`. 
- Removed ehealth-appointmentresponse profile
- Removed ehealth-detached-provenance (FUT1-2623 and FUT1-2734)

### Custom operations
#### System operations
- Changed description of `-s-create-episode-of-care`
- Added description and example of `-s-is-context-allowed` operation
- Changed description of `Library-i-evaluate`
- Changed description of `createPatient`
- Added description of `match` on Person

#### Instance operations
### Code systems
- Added `http://ehealth.sundhed.dk/cs/library-type` defining code `automated-processing`
- Added `http://ehealth.sundhed.dk/cs/device-safety`
- Added `http://ehealth.sundhed.dk/cs/device-calibration-period`
- Added `http://ehealth.sundhed.dk/cs/device-calibration-actor`
- Added `http://ehealth.sundhed.dk/cs/device-service-type`
- Added `http://ehealth.sundhed.dk/cs/clinicalimpression-decision-codes`
- Added `http://ehealth.sundhed.dk/cs/restriction-category`
- Added `http://ehealth.sundhed.dk/cs/organization-source`
- Added `http://ehealth.sundhed.dk/cs/sor-organization-type`
- Added `http://ehealth.sundhed.dk/cs/sor-organization-specialty`
- Added `http://ehealth.sundhed.dk/cs/organization-synchronization-status`
- Added `http://ehealth.sundhed.dk/cs/fs3-citizen-importance-scores`
- Added `http://ehealth.sundhed.dk/cs/fs3-citizen-performance-scores`
- Added `http://ehealth.sundhed.dk/cs/fs3-group-communitylife`
- Added `http://ehealth.sundhed.dk/cs/fs3-group-mentalfunctions`
- Added `http://ehealth.sundhed.dk/cs/fs3-group-mobility`
- Added `http://ehealth.sundhed.dk/cs/fs3-group-practicaltasks`
- Added `http://ehealth.sundhed.dk/cs/fs3-group-selfcare`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-communication`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-excretion-of-waste-materials`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-function-level`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-knowledge-and-development`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-musculoskeletal`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-nutrition`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-pain-and-sensory-impressions`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-psychosocial-conditions`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-respiration-and-circulation`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-sexuality`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-skin-and-mucous-membranes`
- Added `http://ehealth.sundhed.dk/cs/fs3-health-sleep-and-rest`
- Added `http://ehealth.sundhed.dk/cs/fs3-scores`
- Added `http://ehealth.sundhed.dk/cs/percentage-codes`
- Added `http://ehealth.sundhed.dk/cs/ehealth-communication-category`
- Added new code `SSLPCI` to `http://ehealth.sundhed.dk/cs/consent-category`
- Added new codes `550891000005100`, `398070004`, `550811000005108`, `557511000005107`, `550411000005105`, `264372000`, `557501000005109`, `554851000005102`, `557531000005103`, `20078004`, `722173008`, `554221000005108`, `554031000005103`, `546821000005103`, `702871004`, `554061000005105`, `276037005`, `550861000005106`, `547011000005103`, `546811000005109`, `554881000005108`, `554861000005100`, `554821000005109`, `550621000005101`, `702824005`, `557591000005104`, `554411000005101`, `550631000005103`, `550641000005106`, `557521000005101`, `557561000005105`, `557541000005106`, `550651000005108`, `550661000005105`, `557581000005102`, `557671000005101`, `42665001`, `554211000005102`, `554871000005105`, `550711000005101`, `556841000005105`, `550821000005102`, `550671000005100`, `264361005`, `554041000005106`, `554021000005101`, `703069008`, `550681000005102`, `550691000005104`, `550701000005104`, `554231000005106`, `554051000005108`, `550871000005101`, `554241000005103`, `309964003`, `550841000005107`, `309904001`, `551611000005102`, `309939001`, `225728007`, `554071000005100`, `550831000005104`, `255203001`, `449171008`, `448225001` to `http://snomed.info/sct`
- Added new specialty codes `394537008`, `394577000`, `394579002`, `394580004`, `394581000`, `394582007`, `394583002`, `394584008`, `394585009`, `394587001`, `394588006`, `394589003`, `394591006`, `394592004`, `394594003`, `394596001`, `394600006`, `394601005`, `394603008`, `394604002`, `394605001`, `394608004`, `394609007`, `394610002`, `394611003`, `394612005`, `394801008`, `394803006`, `394805004`, `394807007`, `394809005`, `394810000`, `394811001`, `394812008`, `394821009`, `394914008`, `394915009`, `408443003`, `408448007`, `408454008`, `408463005`, `408472002`, `418112009`, `419192003`, `421661004`, `551411000005104`, `554011000005107`, `773568002` to `http://snomed.info/sct`
- Changed `http://ehealth.sundhed.dk/cs/derived-quality-base` so the codes are not in all caps

### ValueSets
- Added `http://ehealth.sundhed.dk/vs/library-type` including code `automated-processing`
- Added `http://ehealth.sundhed.dk/vs/device-measurement-unit` 
- Added `http://ehealth.sundhed.dk/vs/device-safety`
- Added `http://ehealth.sundhed.dk/vs/device-calibration-type` 
- Added `http://ehealth.sundhed.dk/vs/device-calibration-period` 
- Added `http://ehealth.sundhed.dk/vs/device-calibration-actor` 
- Added `http://ehealth.sundhed.dk/vs/device-service-types`
- Added `http://ehealth.sundhed.dk/vs/ssl-catalogue-item-annotations`
- Added `http://ehealth.sundhed.dk/vs/clinicalimpression-decision-codes`
- Added `http://ehealth.sundhed.dk/vs/restriction-category`
- Added `http://ehealth.sundhed.dk/vs/sor-organization-type`
- Added `http://ehealth.sundhed.dk/vs/sor-organization-specialty`
- Added `http://ehealth.sundhed.dk/vs/organization-source`
- Added `http://ehealth.sundhed.dk/vs/organization-specialty`
- Added `http://ehealth.sundhed.dk/vs/organization-synchronization-status`
- Added `http://ehealth.sundhed.dk/vs/fs3-categories`
- Added `http://ehealth.sundhed.dk/vs/fs3-citizen-importance-scores`
- Added `http://ehealth.sundhed.dk/vs/fs3-citizen-performance-scores`
- Added `http://ehealth.sundhed.dk/vs/fs3-health`
- Added `http://ehealth.sundhed.dk/vs/fs3-scores`
- Added `http://ehealth.sundhed.dk/vs/itcompetencelevel-codes`
- Added `http://ehealth.sundhed.dk/vs/ehealth-communication-category`
- Added `http://ehealth.sundhed.dk/vs/ehealth-administrative-status`
- Changed `http://ehealth.sundhed.dk/vs/organization-type`
- Added new code `http://ehealth.sundhed.dk/policy/ehealth/organization-administration` to `http://ehealth.sundhed.dk/vs/ehealth-provenance-policies`
- Changed `http://ehealth.sundhed.dk/vs/contactpoint-system` to include `http://hl7.org/fhir/ValueSet/contact-point-system`
- Added new code `PITEOC` to `http://ehealth.sundhed.dk/vs/consent-category`
- Added SNOMED CT codes `449171008` and `448225001` to `http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes`
- Changed `http://ehealth.sundhed.dk/vs/ehealth-provenance-policies` added new policy : `http://ehealth.sundhed.dk/policy/ehealth/reuse-of-measurement-chosen-by-citizen`

### Resource/profile changes

#### ActivityDefinition (ehealth-activitydefinition)
- Added ehealth-reuseCriteria extension
- Added sharingPolicy extension

#### Appointment (ehealth-appointment & ehealth-videoappointment)
- Location is no longer required
- Changed description due to new cardinalities
- Added CodeSystem for appointmentType, updated example accordingly
- Added ValueSet "ehealth-appointment-reason"
- Added 'responsible' extension
- Added careteam as possible participant
- Added FhirPath constraint that assert responsible is always part of the participants
- Updated intro

#### CarePlan (ehealth-careplan)
- Removed extension `responsibilitySummary`
- Removed extension `responsibleHistory`
- Removed extension `responsible`
- Added extension `careTeamHistory`
- Updated intro

#### CareTeam (ehealth-careteam)
- Added `reasonCode`
- Changed cardinality of element `subject` to 0..0
- Changed cardinality of element `context` to 0..0
- Changed cardinality of element `reasonReference` to 0..0
- Changed cardinality of element `status` to 1..1
- Updated intro

#### ClinicalImpression (ehealth-clinicalimpression)
- Added extension `careplan`
- Added extension `decisionContext`
- Added extension `decision`
- Added option "Observation" as contained element to `finding.item`
- Removed extension `decisionRule`
- Removed option "Encounter" from `context`
- Removed option "Group" from `subject`
- Removed option "eHealth-Observation" from `finding.item`
- Updated intro

#### Communication (ehealth-communication)
- Added extension `senderCareTeam`
- Added extension `restrictionCategory`
- Changed category to 'http://ehealth.sundhed.dk/vs/communication-category'
- Changed cardinality of element `sender` to 0..1
- References to organization were removed from 'sender' and 'recipient'
- Added context reference to Encounter
- Added PATCH example
- Possible to use CareTeam as recipient using extension
- Updated intro

#### Composition (ehealth-composition)
- Change so references can be bundled or contained
- Updated intro

#### Consent (ehealth-consent)
- Added general resource description

#### EpisodeOfCare (ehealth-episodeofcare)
- Removed extension `careManagers`
- Removed extension `careManagersHistory`
- Removed extension `responsible`
- Removed extension `responsibleHistory`
- Added extension `caremanagerOrganization`
- Added extension `teamHistory`
- Updated intro

#### Library (ehealth-library)
- Removed extension `basedOn`
- Removed extension `parameterBinding`
- Removed extension `parameterName`
- Updated general resource description
- Changed `Library.type` value set reference to `http://ehealth.sundhed.dk/vs/library-type` - to allow value `automated-processing`. Changed to be required.

#### Media (ehealth-media)
- Removed sharingPolicy extension
- Changed cardinality of element `occurence[x]` to 1..1

#### Message (ehealth-message)
- Added CareTeam as recipient/sender option and changed sender/recipient requirement to 0
- Only one recipient is allowed
- Device added as possibility for sender
- CareTeam removed as possible recipient (profiling defect, extension must be used instead)
- Legal PATCH operations described
- Available search parameters added
- Added administrative-status and period (part of discarding detached-provenance)
- Restricted value set for status (ehealth-status)
- Added "priority" extension with value set as specified in R4 spec (but not included in R3)

#### Observation (ehealth-observation)
- Observation.referenceRange.type was changed to `http://ehealth.sundhed.dk/vs/reference-range-type`
- Observation.context reference to Encounter was added
- Removed sharingPolicy extension
- Updated intro

#### Organization (ehealth-organization)
- Added extension `cvrNumber`
- Added extension `regionCode`
- Added extension `municipalityCode`
- Added extension `source` (mandatory)
- Added extension `synchronizationStatus` (mandatory)
- Added extension `providerIdentifier`
- Added extension `specialty`
- Changed referenced ValueSet for `type`
- Changed type of extension element `contact.telecom.custodian` from `code` to `CodeableConcept`
- Changed type of extension element `contact.telecom.system` from `code` to `CodeableConcept`
- Renamed extension element `contact.telecom.system` to `contact.telecom.telecomSystem` 
- Renamed extension element `contact.telecom.value` to `contact.telecom.telecomValue` 
- Changed cardinality of extension element `contact.telecom.telecomValue` inside extension to min 1

#### Patient (ehealth-patient)
- Added PATCH example
- Added municipality code CodeSystem (DK: kommunekoder)
- Changed it-competence-level multiplicity from 0-1 to 0-*, and added ValueSet (ehealth-itcompetencelevel-codes)
- Added it-competence-level support for device-type and description data
- Removed managingOrganization
- Legal PATCH operations described
- Changed referenced resources to use aggregation type "referenced"
- Removed functional-capacity extension (not to be used for now)

#### PlanDefinition (ehealth-plandefinition)
- Removed `role`
- Updated intro

#### ProcedureRequest (ehealth-procedurerequest)
- Added ehealth-reuseCriteria extension
- Added sharingPolicy extension
- Updated intro

#### Provenance (ehealth-provenance)
- Added value set link for element `Provenance.agent.role` (issue fixed by new release of IG Publisher tool used for generating this Implementation Guide) 
- Added optional dateTimeOfReusedEntity
- Updated intro

#### Questionnaire (ehealth-questionnaire)
- Removed `reuseCriteria` extension

#### Questionnaire reuseCriteria (ehealth-questionnaire-reuseCriteria)
- Renamed to `ehealth-reuseCriteria`

#### QuestionnaireResponse (ehealth-questionnaireresponse)
- Changed cardinality of element `authored` to 1..1

#### ReuseCriteria (ehealth-reuseCriteria)
- Removed `dataActuality` (integer) & `dataActualityUnit` (timing)
- Added `dataActuality` (1 .. 1) consisting of a FHIR Duration.
- Renamed `operationQuality` to `usageQuality`
- Renamed `dataQuality` to `deviceMeasuringQuality`

#### Task (ehealth-task)
- Added extension `restriction-category`
- Remove Organization as possible task-responsible

## 2019.5.3 (2019-06-07)

### General changes
- Titles and headlines made more homogeneous

### Resource/profile changes

#### ActivityDefinition (ehealth-activitydefinition)
- Added general resource description

#### Condition (ehealth-condition)
- Added general resource description

#### Media (ehealth-media)
- Enhanced resource description

#### Patient (ehealth-patient)
- Added general resource description

#### Practitioner (ehealth-practitioner)
- Added general resource description

#### ProcedureRequest (ehealth-procedurerequest)
- Added general resource description

#### RelatedPerson (ehealth-relatedperson)
- Added general resource description

## 2019.5.2 (2019-05-29)

### General changes
- Added note to General Guidance on Coding code and system must be provided despite being optional in FHIR

### Code systems
- Added new codes `22232009`, `394761003`, `550881000005103`, `547211000005108`, `550851000005109` to `http://snomed.info/sct`
- Updated description of values in `http://ehealth.sundhed.dk/cs/ehealth-quality-types` to define relation to valid quality codes. 

### ValueSets
- Added `http://ehealth.sundhed.dk/vs/organization-type`

### Resource/profile changes
#### ActivityDefinition (ehealth-activitydefinition)
- Added definition of `minimumQuality` 
- Added definition of `modifierRole` 
- Changed definition of `reference`
- Changed referenced resources to use aggregation type "referenced"

#### Appointment (ehealth-appointment)
- Changed referenced resources to use aggregation type "referenced"

#### AppointmentResponse (ehealth-appointmentresponse)
- Changed referenced resources to use aggregation type "referenced"

#### CarePlan (ehealth-careplan)
- Changed referenced resources to use aggregation type "referenced"

#### CareTeam (ehealth-careteam)
- Changed description, reflecting that current use of CareTeam is not tied to patient
- Changed referenced resources to use aggregation type "referenced"

#### Communication (ehealth-communication)
- Changed referenced resources to use aggregation type "referenced"

#### Composition (ehealth-composition)
- Changed referenced resources to use aggregation type "referenced"

#### Provenance (ehealth-detached-provenance)
- Changed referenced resources to use aggregation type "referenced"

#### Device (ehealth-device)
- Updated resource description
- Updated description of `privatelyOwned`
- Updated description of `suppliers`
- Changed cardinality for `patient` to 0..0
- Changed referenced resources to use aggregation type "referenced"

#### DeviceMetric (ehealth-devicemetric)
- Updated resource description

#### DeviceUseStatement (ehealth-deviceusestatement)
- Added resource description
- Added extension `context` reference to CarePlan

#### DocumentReference (ehealth-documentreference)
- Added resource description
- Changed referenced resources to use aggregation type "referenced"

#### GuidanceResponse (ehealth-guidanceresponse)
- Added introduction
- Changed referenced resources to use aggregation type "referenced"
- Changed element `module` to use aggregation types "referenced" and "contained"

#### Library (ehealth-library)
- Added extension `modifierRole`

#### Organization (ehealth-organization)
- Added description of `telecomCustodian`, `telecomSystem` and `telecomValue`
- Updated introduction
- Updated description of `relatedTo.target`
- Changed element `type` value set binding to `http://ehealth.sundhed.dk/vs/organization-type`

#### Media (ehealth-media)
- Added Encounter as possible reference type for `context`

#### RelatedPerson (ehealth-patient-relatedPerson)
- Changed referenced resources to use aggregation type "referenced"

#### PlanDefinition (ehealth-plandefinition)
- Added definition of `modifierRole` 
- Added definition of `role` 
- Changed referenced resources to use aggregation type "referenced"

#### Provenance (ehealth-provenance)
- Added resource description
- Changed referenced resources to use aggregation type "referenced"

#### QuestionnaireResponse (ehealth-questionnaireresponse)
- Updated descriptions of `quality.qualityType` and `quality.qualityCode`.
- Changed referenced resources to use aggregation type "referenced"

#### RelatedPerson (ehealth-relatedperson)
- Changed referenced resources to use aggregation type "referenced"

#### Task (ehealth-task)
- Updated resource description

## 2019.5.1 (2019-05-15)

### Code systems
- Removed `http://ehealth.sundhed.dk/cs/careplan-status`

### ValueSets
- Added new codes `250554003`, `445988008` to `http://ehealth.sundhed.dk/vs/ehealth-activitydefinition-code`.
- Removed `http://ehealth.sundhed.dk/vs/careplan-status`

### Resource/profile changes

#### CarePlan (ehealth-careplan)
- Changed element `CarePlan.statusHistory.status` value set binding to `http://hl7.org/fhir/care-plan-status`

#### PlanDefinition (ehealth-plandefinition)
- Changed element `topic` value set binding to `http://ehealth.sundhed.dk/vs/topic-type`

## 2019.5 (2019-05-07)

### General changes

- Updated operation examples for most of the resources

### Resource/profile changes

#### ActivityDefinition (ehealth-activitydefinition)
- Changed element `code` to be mandatory
- Added definition of `modifierRole` 

#### PlanDefinition (ehealth-plandefinition)
- Added definition of `modifierRole` 
- Added definition of `role` 

#### ProcedureRequest (ehealth-procedurerequest)
- Changed element `code` to require code from value set `http://ehealth.sundhed.dk/vs/activitydefinition-code`
- Changed element `code.coding` removed value set binding

## 2019.5 (2019-05-07)

### General changes

- Added operations examples for `ehealth-activitydefinition`, `ehealth-careplan`, `ehealth-careteam`, `ehealth-clinicalimpression`, `ehealth-communication`, `ehealth-message`, `ehealth-condition`, `ehealth-consent`, `ehealth-device`, `ehealth-devicemetric`, `ehealth-deviceUseStatement`, `ehealth-episodeofcare`, `ehealth-library`, `ehealth-media`, `ehealth-observation`, `ehealth-organization`, `ehealth-plandefinition`, `ehealth-practitioner`, `ehealth-practitionerRole`, `ehealth-procedurerequest`, `ehealth-provenance`, `ehealth-questionnaire` and `ehealth-questionnaireresponse`.
- Added custom operations for transformations between `DK-HL7 QRD/eHealth QuestionnaireResponse`, `DK-HL7 APD/eHealth Appointment` and `DK-HL7 PHRM/eHealth Observation`.
- Added `http://ehealth.sundhed.dk/fhir/` as base-url to intra-IG links
- Added operation examples for most of the resources 
- Changed `DK CRN Identifier`, `Identifier.assigner` marked Referenced
- Changed strength of all value bindings to "required"
- Added capabilitystatements for `Measurement Service`, `Organization Service`, `Questionnaire Service` and `Terminology Service`
- Updated capabilitystatement for `Patient Service`

### Custom operations

#### System operations
- Added description of `-s-submit-measurement`
- Added description of `-s-transformToObservation`
- Added description of `-s-transformToPHMR`
- Added description of `-s-transformToAppointment`
- Added description of `-s-transformToAPD`
- Added description of `-s-transformToQuestionnaireResponse`
- Added description of `-s-transformToQRD`
- Changed description of `-s-search-measurements`, parameter `period` now required
- Changed description of `-s-create-episode-of-care`
- Deleted `fetch-external-organizations`
- Deleted `fetch-external-practitioners`
- Deleted `search-organization-and-practitioner-external`

#### Instance operations
- Added description of `Library-i-evaluate` 
- Added description of `PlanDefinition-i-apply`
- Changed return value of `Library-i-evaluate` to `Parameters`

### Code systems
- Added `http://www.example.com/medcom/document-class`
- Added `http://snomed.info/sct`
- Added `http://www.example.com/medcom/message-codes`
- Added `http://ehealth.sundhed.dk/cs/reference-range-type`  
- Added `http://ehealth.sundhed.dk/cs/modifier-role`
- Added `http://ehealth.sundhed.dk/cs/conditions`
- Added `http://ehealth.sundhed.dk/cs/device-use-reason`
- Changed `http://ehealth.sundhed.dk/cs/careplan-status`
- Changed `http://ehealth.sundhed.dk/cs/careteam-participant-role`
- Changed `http://ehealth.sundhed.dk/cs/clinicalimpression-codes`
- Changed `http://ehealth.sundhed.dk/cs/clinicalimpression-finding-codes`
- Changed `http://ehealth.sundhed.dk/cs/decision-rule-codes`
- Changed `http://ehealth.sundhed.dk/cs/device-types`
- Changed `http://ehealth.sundhed.dk/cs/plandefinition-recommendation` 
- Changed `http://ehealth.sundhed.dk/cs/quality-types`
- Changed `http://ehealth.sundhed.dk/cs/questionnaire-recommendation`
- Changed `http://ehealth.sundhed.dk/cs/questionnaire-types`
- Changed `http://ehealth.sundhed.dk/cs/usage-quality`
- Changed (renamed) `http://ehealth.sundhed.dk/cs/submission-sharing-policy` to `http://ehealth.sundhed.dk/cs/submission-sharing-policies`  
- Changed (renamed) `http://ehealth.sundhed.dk/cs/submission-sharing-policies` to `http://ehealth.sundhed.dk/cs/measurement-sharing-policies`  
  
### ValueSets
- Added `http://ehealth.sundhed.dk/vs/clinicalimpression-codes`
- Added `http://ehealth.sundhed.dk/vs/device-use-reason`
- Added `http://ehealth.sundhed.dk/vs/event-type-codes`, referenced by
  - `ehealth-composition`
  - `ehealth-documentreference`
- Added `http://ehealth.sundhed.dk/vs/facility-type-codes`, referenced by
  - `ehealth-documentreference`
- `http://ehealth.sundhed.dk/vs/format-codes`, referenced by
  - `ehealth-documentreference`
  - `ehealth-plandefinition-role`      
- Added `http://ehealth.sundhed.dk/vs/modifier-role`
- Added `http://ehealth.sundhed.dk/vs/practice-setting-codes`, referenced by
  - `ehealth-documentreference`
- Added `http://ehealth.sundhed.dk/vs/reference-range-type`
- Changed `http://ehealth.sundhed.dk/vs/activitydefinition-code`
- Changed `http://ehealth.sundhed.dk/vs/careplan-category`
- Changed `ehealth-careplan-status`
- Changed `http://ehealth.sundhed.dk/vs/careteam-participant-role`
- Changed `http://ehealth.sundhed.dk/vs/clinicalimpression-finding-codes`
- Changed `http://ehealth.sundhed.dk/vs/decision-rule-codes`
- Changed `http://ehealth.sundhed.dk/vs/device-types`
- Changed `http://ehealth.sundhed.dk/vs/document-class`
- Changed `http://ehealth.sundhed.dk/vs/document-type`
- Changed `http://ehealth.sundhed.dk/vs/plandefinition-recommendation`
- Changed `http://ehealth.sundhed.dk/vs/ehealth-provenance-policies`
- Changed `http://ehealth.sundhed.dk/vs/quality-types`
- Changed `http://ehealth.sundhed.dk/vs/questionnaire-recommendation`
- Changed `http://ehealth.sundhed.dk/vs/questionnaire-types`
- Changed `http://ehealth.sundhed.dk/vs/topic-type`
- Changed `http://ehealth.sundhed.dk/vs/usage-quality`
- Changed (renamed) `http://ehealth.sundhed.dk/vs/submission-sharing-policies` to `http://ehealth.sundhed.dk/vs/measurement-sharing-policies`

### Resource/profile changes

#### ActivityDefinition (ehealth-activitydefinition)
- Added extension `modifierRole` as a replacement for elements `author` and `owner`
- Changed extension element `minimumQuality` to be of type `ehealth-quality`
- Deleted element `author`
- Deleted element `owner`

#### CarePlan (ehealth-careplan)
- Added extension `responsibilitySummary`
- Changed referenced resources to use aggregation type "referenced"
- Changed element `CarePlan.category` value set binding to `http://ehealth.sundhed.dk/vs/careplan-category`
- Deleted extension `monitoringResponsible`
- Deleted extension `monitoringResponsibleHistory`
 
#### CareTeam (ehealth-careteam)
- Changed referenced resources to use aggregation type "referenced"
- Changed element `documentation`

#### ClinicalImpression (ehealth-clinicalimpression)
- Changed referenced resources to use aggregation type "referenced"
- Changed resource description
- Changed element `ClinicalImpression.action` to support `ehealth-appointment`
- Changed element `ClinicalImpression.code` value set binding to `http://ehealth.sundhed.dk/vs/clinicalimpression-codes`

#### Condition (ehealth-condition)
- Changed referenced resources to use aggregation type "referenced"
- Changed element `Condition.note.author[x]` to support `ehealth-relatedperson`

#### Consent (ehealth-consent)
- Changed referenced resources to use aggregation type "referenced"
- Changed element `category` value set binding to `http://ehealth.sundhed.dk/vs/consent-category`

#### Communication (ehealth-correspondance)
- Changed referenced resources to use aggregation type "referenced"
- Changed element `category` to require code from value set `http://hl7.org/fhir/ValueSet/communication-category`

#### Communication (ehealth-message)
- Changed referenced resources to use aggregation type "referenced"
- Changed element `medium` is now optional (not always relevant)

#### Composition (ehealth-composition)
- Added resource and relevant ValueSets

#### Device (ehealth-device)
- Changed referenced resources to use aggregation type "referenced"

#### DeviceMetric (ehealth-devicemetric)
- Changed referenced resources to use aggregation type "referenced"

#### DeviceUseStatement (ehealth-deviceusestatement)
- Changed referenced resources to use aggregation type "referenced"
- Changed indication to require code from value set `http://ehealth.sundhed.dk/vs/device-use-reason`

#### DocumentReference (ehealth-documentreference)
- Added resource and relevant ValueSets

#### EpisodeOfCare (ehealth-episodeofcare)
- Changed referenced resources to use aggregation type "referenced"

#### GuidanceResponse (ehealth-guidanceresponse)
- Added the profile as it is used as return parameter in `library$evaluate` operation

#### Library (ehealth-library)
- Changed referenced resources to use aggregation type "referenced"
- Changed (renamed) element `parameterbinding.name` to `boundParameterName`

#### Media (ehealth-media)
- Changed referenced resources to use aggregation type "referenced"
- Changed the type of extension element `qualityType` and `qualityCode` to CodeableConcept
- Changed the type of extension element `ehealth-sharingPolicy` to CodeableConcept
- Removed `ehealth-careplan` from `Media.basedOn` element

#### Observation (ehealth-observation)
- Added element `specimen` referencing FHIR Specimen
- Changed referenced resources to use aggregation type "referenced"
- Changed the type of extension element `qualityType` and `qualityCode` to CodeableConcept
- Changed the type of extension element `ehealth-sharingPolicy` to CodeableConcept

#### Organization (ehealth-organization)
- Added extensions for `system` and `value` to be used inside `organization.contact.telecom`
- Changed referenced resources to use aggregation type "referenced"
- Changed element `contact.telecom.extension.system` to be mandatory

#### PlanDefinition (ehealth-plandefinition)
- Added extension `modifierRole` as a replacement for elements `author` and `owner`
- Deleted element `author`
- Deleted element `owner` 

#### Practitioner (ehealth-practitioner)
- Changed referenced resources to use aggregation type "referenced"

#### PractitionerRole (ehealth-practitionerrole)
- Changed referenced resources to use aggregation type "referenced"

#### ProcedureRequest (ehealth-procedurerequest)
- Changed referenced resources to use aggregation type "referenced"
- Deleted extension `responsible`
- Deleted extension `responsibleHistory`

#### Provenance (ehealth-detached-provenance)
- Added as an unchanged copy of the existing `ehealth-provenance` to allow `provenance` to exist on multiple HAPI FHIR instances

#### Provenance (ehealth-provenance)
- Changed referenced resources to use aggregation type "referenced".

#### Questionnaire (ehealth-questionnaire)
- Added extension `modifierRole` as a replacement for elements `author` and `custodian`
- Added element `type` as replacement of element `code`
- Added extension `QuestionnaireType`
- Changed referenced resources to use aggregation type "referenced"
- Changed element `code` to default with 0-0 cardinality
- Changed `recommendation` extension from Coding to CodeableConcept 
- Changed extension `QuestionnaireReuseCriteria` from Coding to CodeableConcept for elements `situationQuality`, `operationQuality` and `dataQuality`
- Changed extension `QuestionnaireRecommendation` from Coding to CodeableConcept 
- Deleted element `author`
- Deleted element `custodian`

#### QuestionnaireResponse (ehealth-questionnaireresponse)
- Changed referenced resources to use aggregation type "referenced"
- Changed the type of extension element `qualityType` and `qualityCode` to CodeableConcept
- Changed element `context` to be mandatory
- Changed element `subject` to be mandatory

#### RelatedPerson (ehealth-relatedperson)
- Added resource definition
- Changed element `relationship` value set should not be a ResourceReference
- Changed (renamed) `related-person` to `relatedperson` 
- Added description for contactNote

#### Task (ehealth-task)
- Changed referenced resources to use aggregation type "referenced"
- Changed `ehealth-task-category` to CodeableConcept type
- Added extension `responsible`

## v1.0.0 - 2019-03-06
