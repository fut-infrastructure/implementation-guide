# Introduction
A Questionnaire is a structured set of questions intended to guide the collection of answers from end-users. Questionnaires provide detailed control over order, presentation, phraseology and grouping to allow coherent, consistent data collection.

# Scope and Usage
In the eHealth Infrastructure the Questionnaire resource is used in line with this. Questionnaires are built and maintained by Practitioners and presented to Patients by client applications in order to gather input and answers from Patients in the form of QuestionnaireResponse resources.

### Setting minimal and maximal number of permitted choices
A question where possible answers are given as a list of options (of `item.type` set to `choice`) can allow multiple choices by setting `item.repeats` to `true`. When no further constraints are set, `item.repeats` set to `true` means that any number of the options can be provided as answer to the question in a QuestionnaireResponse. The standard extensions `item.questionnaire-minOccurs` and `item.questionnaire-maxOccurs` can be used to set such further constraints.
* `item.questionnaire-minOccurs` sets the minimum number of answers allowed, for instance 2 (of the number of options, say, 5). The element shall be set only when its value is greater than one. 
* `item.questionnaire-maxOccurs` sets the maximum number of answers allowed, for instance 3 (of the number of options, say 5). The element shall be set only when its value is greater than one.

 When exactly one answer shall be required, `item.requied` shall be set to `true` and `item.repeats` shall be set to `false`. When exactly one answer is permitted, `item.requied` shall be set to `false` and `item.repeats` shall be set to `false`. In these cases, the `minOCcurs` and `maxOccurs` shall not be used.

### Feedback to the Patient
The Questionnaire resource supports the Question Feedback Pattern from [DK QFDD questionnaires](http://svn.medcom.dk/svn/releases/Standarder/HL7/PRO/QFDD/Dokumentation/DK-QFDD-v1.1.pdf). This enables immediate feedback to the patient upon answering a question.

The feedback is pre-defined in the Questionnaire resource using the `item.feedback` element, so that for each item a patient feedback can be prepared. The feedback will be shown to the patient if the patient's answer to an item lies within a given interval. The mechanism only works for questions which can be answered with a numeric value. The interval is defined by the `min` and a `max` elements of the feedback extension. If the Patient answers the item with a numeric value in the interval given by min-max then the `value` of the feedback extension is intended to be shown to the Patient.

### Recommendation
In the `recommendation` element, a questionnaire can optionally hold a "degree of recommendation" intended to aid the Practitioner in deciding whether or not the Questionnaire should be associated with an ActivityDefinition and used in one or more PlanDefinition.

### Images for items and answerOptions
For each `item` and `item.answerOption` in a Questionnaire, a small image can be associated through extensions `item.ehealth-questionnaire-image` and `item.answerOption.ehealth-questionnaire-image`, respectively. Both extensions are based on [Binary](https://www.hl7.org/fhir/binary.html) containing the image data base64 encoded.
 
 In the service, the `Binary.contentType` is verified against a ValueSet with `uri` `http://ehealth.sundhed.dk/vs/questionnaire-item-image-format` while the size of `Binary.data` must not exceed a configurable size, currently 266Kb (base64 encoded). 
 
### Answer significance
The `item.ehealth-questionnaire-answerSignificance` element functions as a triaging indicator, describing the importance of answers to respective questions.

Answer significance is a colour. Currently the possible values are red, yellow, green. Answer condition specifies the conditions that must be fulfilled for the answer to result in the given colour.
  
`answerSignificance` has two sub elements:
* The `answerSignificance.significance` element which states the triaging color
* The `answerSignificance.answerCondition` contains the value or interval limits for comparison against the given answer. 
    * `answerCondition.value[x]` is the value to compare with an answer and contains various type depending on the need.
    * `answerCondition.operator` determines the relationship between the `answerCondition.value[x]` and a given answer. When a single `answerSignificance.answerCondition` is given, it represents a precise match or possibly open ended interval. Two `answerSignificance.answerCondition` can specify an interval. To check that a written answer exists, use `answerCondition.operator = exists` and `answerCondition.valueBoolean = true`.
    
### Individualisation lock
The `ehealth-individualisation-locked` extension set to `true` forbids individualised triage indicators ([PatientAnswerSignificance](StructureDefinition-ehealth-patient-answersignificance.html)) for this questionnaire. When absent or `false`, clinicians can individualise the answer significance for a patient, unless the ActivityDefinition is locked. The value can only be changed while the questionnaire is in draft.

### Item control
The `item.questionnaire-itemControl` element enables indication of what sort of user interface control type, for instance radio buttons, to use when displaying an item.

### Formatted text
The elements `item.text`, `item.answerOption.value`, and `item.inital.value` supports formatted text for valueString using the standard extension: http://hl7.org/fhir/extension-rendering-xhtml.html .
Note that the original text without formatting must be added to the elements `item.text`, `item.answerOption.value`, and `item.inital.value`, respectively, for those where the formatted extension has been used.

The extension rendering-styleSensitive indicates if clients must be able to display the formatted text for this Questionnaire, or if not capable to do this, at least indicate to the user that rendering is not appropriate.  

### Title and description
A Questionnaire has two sets of titles and desriptions. `title` and `description` are intended for the citizens and should be of a natural language. Whereas `ehealth-employee-title` and `ehealth-usage` are intended for clinicians and should be of a specific and professional language.

### Help text
The `item.helpText` element supports adding additional descriptions and help for a question. The element must contain a `helpText.text` string value, and can additionally hold a xhtml formatted equivalent in the `helpText.xhtml` string value.
The `helpText.xhtml` value should follow the same standards as http://hl7.org/fhir/extension-rendering-xhtml.html.

### ConditionId
The `item.enableBehavior.conditionId` can be used to identify conditions. This property is primarily used when modeling Questionnaires which should be transformed to CDA documents.

### External identifier
The `item.externalIdentifier` can be used to identify either questionnaire groups or questionnaire questions. This property is primarily used when modeling Questionnaires which should be transformed to CDA documents.

### Copyright
The `item.isCopyright` can be used to indicate a copyright structure.
`item.isCopyright` is a boolean value, and if set to true, the item must have either `item.type`: 'group' or 'display'. Furthermore, for `item.type` 'group', the isCopyright is only allowed on root items. For items with type 'display', the `item.isCopyright` is only allowed true if:
* The parent item is of type 'group'
* isCopyright equals true
* The group item is on root level

Example of one copyright structure with two copyrights
* item.type: 'group', item.isCopyright: true, item.text = 'Copyright title'. (root item)
  * item.type: 'display', item.isCopyright: true, item.text = 'Copyright 1' (child item)
  * item.type: 'display', item.isCopyright: true, item.text = 'Copyright 2' (child item)

### UseContext
The `useContext` element specifies the context in which the Questionnaire is applicable. It consists of:

- **`useContext.code`** – Defines the context type.
- **`useContext.valueCodeableConcept`** – Defines the context value (e.g., a specific condition when `useContext.code` is `focus`).

When using `useContext.code` from [http://ehealth.sundhed.dk/vs/ehealth-usage-context-type](https://ehealth.sundhed.dk/fhir/ValueSet-ehealth-usage-context-type.html), the `useContext.valueCodeableConcept` is validated against the ValueSet outlined for the chosen `useContext.code` as described in the description sections on [ehealth-usage-context-type ValueSet page](https://ehealth.sundhed.dk/fhir/ValueSet-ehealth-usage-context-type.html).

> **Note:** The `useContext` element can be updated at any time, regardless of the Questionnaire status.

**Example:** An Questionnaire applicable only to a specific intended solution (codes are fictional):

```
{
  "useContext": [
    {
      "code": {
        "system": "http://terminology.hl7.org/CodeSystem/usage-context-type",
        "code": "program"
      },
      "valueCodeableConcept": {
        "system": "http://ehealth.sundhed.dk/cs/ehealth-program",
        "code": "some-intended-solution",
        "display": "Some Intended Solution"
      }
    }
  ]
}
```

### ApprovalDate
The date when the Questionnaire's `status` is set to `active`, whether it is initially created as active or changed to active, will be recorded in the `approvalDate` field.

### Quality assurance and copy restriction
Owners and co-authors of a Questionnaire (modifier-role `owner` or `co-author`) can record that the Questionnaire has passed their quality assurance and restrict who may copy it. Both can be set, changed and removed by an ordinary update in any status (`draft`, `active` and `retired`), without a new business version (`version` is unchanged; only a new technical version is created).

- **`locked`** (`ehealth-questionnaire-locked`) – when `true`, a copy with `$create-clone` (`clone-operation` `copy`) requires modifier-role `owner` or `co-author`, in any status. An absent value means not locked. The value is carried over to new versions and copies.
- **`qualityAssurance`** (`ehealth-questionnaire-qualityAssurance`) – a quality marking from [http://ehealth.sundhed.dk/vs/quality-assurance](ValueSet-ehealth-quality-assurance.html), and who added it. A client sends only `code`; `practitioner` and `organization` are set by the infrastructure from the security ticket when a marking is added or its code changes, and a client value is ignored. A Questionnaire can hold each code only once. Quality markings belong to one version: they are not carried over to new versions or copies created by `$create-clone`, and are removed from Questionnaires created by PlanDefinition `$import`.
