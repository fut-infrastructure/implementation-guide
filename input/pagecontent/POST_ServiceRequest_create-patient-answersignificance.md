`POST [base]/ServiceRequest/1002/$create-patient-answersignificance`

__Request Headers__
```
Authorization: Bearer eyJhbGciOiJub25lIn0.eyJ1c2VyX2lkIjoiaHR0cHM6Ly9vcmdhbml6YXRpb24ubG9jYWwuZWhlYWx0aC5zdW5kaGVkLmRrL2ZoaXIvUHJhY3RpdGlvbmVyLzc3MDQxIiwicmVhbG1fYWNjZXNzIjp7InJvbGVzIjpbIlNlcnZpY2VSZXF1ZXN0JGNyZWF0ZS1wYXRpZW50LWFuc3dlcnNpZ25pZmljYW5jZSJdfSwiY29udGV4dCI6eyJ0ZWFtX29uX2VvYyI6ZmFsc2UsInVzZXJfaWQiOiJodHRwczovL29yZ2FuaXphdGlvbi5sb2NhbC5laGVhbHRoLnN1bmRoZWQuZGsvZmhpci9QcmFjdGl0aW9uZXIvNzcwNDEifSwidXNlcl90eXBlIjoiU1lTVEVNIiwic2NvcGUiOiJvcGVuaWQgaHR0cDovL2VoZWFsdGguc3VuZGhlZC5kay9jcy9laGVhbHRoLXN5c3RlbXx4YSJ9.
Accept: application/fhir+json;q=1.0, application/json+fhir;q=0.9
User-Agent: HAPI-FHIR/8.6.5 (FHIR Client; FHIR 4.0.1/R4; apache)
Accept-Encoding: gzip
Content-Type: application/fhir+json; charset=UTF-8
```

__Body__:
```json
{
  "resourceType": "Parameters"
}
```

__Response Headers__
```
date: Fri, 13 Nov 2026 10:12:23 GMT
x-request-id: 24a84c24-c467-4b58-af31-cd61b168410d
server: istio-envoy
x-envoy-upstream-service-time: 1403
expires: 0
x-frame-options: DENY
pragma: no-cache
last-modified: Fri, 13 Nov 2026 10:12:23 GMT
x-content-type-options: nosniff
x-xss-protection: 0
x-powered-by: HAPI FHIR 8.6.5 REST Server (FHIR Server; FHIR 4.0.1/R4)
content-location: https://careplan.local.ehealth.sundhed.dk/fhir/Questionnaire/1005/_history/1
content-type: application/fhir+json; charset=UTF-8
location: https://careplan.local.ehealth.sundhed.dk/fhir/Questionnaire/1005/_history/1
cache-control: no-cache, no-store, max-age=0, must-revalidate
```

__Response__
```json
{
  "resourceType": "Questionnaire",
  "id": "1005",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2026-11-13T10:12:23.574+00:00",
    "source": "#24a84c24-c467-4b58-af31-cd61b168410d",
    "profile": [
      "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-patient-answersignificance"
    ]
  },
  "extension": [
    {
      "url": "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-patient-answersignificance-subject",
      "valueReference": {
        "reference": "https://patient.local.ehealth.sundhed.dk/fhir/Patient/92229"
      }
    },
    {
      "url": "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-patient-answersignificance-episodeOfCare",
      "valueReference": {
        "reference": "https://careplan.local.ehealth.sundhed.dk/fhir/EpisodeOfCare/1001"
      }
    },
    {
      "url": "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-patient-answersignificance-carePlan",
      "valueReference": {
        "reference": "https://careplan.local.ehealth.sundhed.dk/fhir/CarePlan/1004"
      }
    }
  ],
  "derivedFrom": [
    "https://questionnaire.local.ehealth.sundhed.dk/fhir/Questionnaire/49929/_history/3"
  ],
  "status": "active",
  "item": [
    {
      "linkId": "Q1",
      "type": "integer"
    },
    {
      "extension": [
        {
          "url": "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-questionnaire-answerSignificance",
          "extension": [
            {
              "url": "http://ehealth.sundhed.dk/fhir/StructureDefinition/ehealth-answer-Condition",
              "extension": [
                {
                  "url": "operator",
                  "valueCode": ">="
                },
                {
                  "url": "value",
                  "valueInteger": 4
                }
              ]
            },
            {
              "url": "significance",
              "valueCoding": {
                "system": "http://ehealth.sundhed.dk/cs/questionnaire-item-significance-indicator",
                "code": "yellow"
              }
            }
          ]
        }
      ],
      "linkId": "Q2",
      "type": "integer"
    },
    {
      "linkId": "GROUP",
      "type": "group",
      "item": [
        {
          "linkId": "Q3",
          "type": "integer"
        }
      ]
    }
  ]
}
```