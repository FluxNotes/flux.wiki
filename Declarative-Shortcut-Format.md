# Declarative Shortcut
Shortcuts are defined via a JSON file now. Only slim mode forms now require coding and a future update should make that optional by generating a form for a shortcut at runtime based on its declaration. This document describes the current JSON format for declaring shortcuts.

## Overall Declarative Shortcut File Structure
The declarative shortcut file is in JSON format and consists of a list of shortcut definition objects. Each shortcut definition object has a type property and an id property.

## Id Property
Each shortcut definition has an Id property which must be unique across all defined shortcuts in the file. Relationships between shortcuts are defined using the id properties.

## Types of Shortcuts
Currently, 4 different shortcut types are supported. The shortcut definition's type property specifies which type each shortcut is. The types are each described below.

Two high-level types of shortcuts exist, however. Insert shortcuts put structured information from the patient record into a clinical note. Creator shortcuts indicate new structured pieces of information that should be added to the patient's record. Insert shortcuts use the @ symbol as a prefix while creator shortcuts use #.

In general, shortcuts exist within a context hierarchy. Many shortcuts require some context to make sense. For example, specifying disease progression only makes sense within the context of a specific condition for a specific patient. The patient is always at the root of the context hierarchy. Insert and creator shortcuts can establish a context for subsequent shortcuts. When humans read narrative clinical note, they also require context. A clinician would indicate disease progression only if the condition it applied to was already established within the text of the note. Saying "The patient's disease is stable" only makes sense after establishing that the text is talking about the patient's lobular carcinoma of the breast condition for example.

### Insert Value
Insert Value shortcuts have a type of "InsertValue". Insert Value shortcuts are used to insert structured pieces of information from the patient's record. The properties supported within the declaration of an Insert Value shortcut (other than Id and Type) are each described below.

#### getData

    "getData": {"object": "patient", "method": "getMRN"},
    "getData": {"string": "${name} is a ${age} year old ${gender}",
                "params":{"age": {"object": "patient", "method": "getAge"},
                          "gender": {"object": "patient", "method": "getGender"},
                          "name": {"object": "patient", "method": "getName"}
                         }
               }
    "getData": {"object": "patient", "method": "getConditions", "itemKey": "entryInfo.entryId", "itemContext":"specificType.value.coding.0.displayText.value"},
    "getData": {"object": "parent", "attribute": "stage"},

#### isContext

#### stringTriggers
    "stringTriggers": [{"name":"@mrn", "description": "Medical Reference Number for patient"}],

#### knownParentContexts
    "": "Patient",

#### disabled
If left out, shortcut is not disabled.

### Creator Base
Creator Base shortcuts have a type of "CreatorBase". Creator base shortcuts don't have parents other than the patient and typically establish their own context as well.

#### Name
    "name": "staging",

#### valueObject
    "": "http://standardhealthrecord.org/oncology/TNMStage",

#### valueObjectAttributes
    "": [  {"name":"T", "attribute":"t_Stage", "isSettable":"true", "setMethod":"t_Stage", "childShortcut": "StagingTCreator"},
                                {"name":"N", "attribute":"n_Stage", "isSettable":"true", "setMethod":"n_Stage", "childShortcut": "StagingNCreator"},
                                {"name":"M", "attribute":"m_Stage", "isSettable":"true", "setMethod":"m_Stage", "childShortcut": "StagingMCreator"},
                                {"name":"stage", "attribute":"stage", "isSettable":"false"} ],

#### updatePatient
    "": [{"object":"$parentValueObject", "listAttribute": "observation", "args": [ "$valueObject" ]}],

#### isContext
    "isContext": true,

#### stringTriggers
    "stringTriggers": [{ "name": "#staging", "description": "The stage of a cancer, assessed according to the standard established by American Joint Committee on Cancer (AJCC). TNM Stage Grouping categorizes the progression of cancer using the Roman Numeral system."}],

#### regexpTrigger

#### form
    "form": "StagingForm",

#### structuredPhrase
    "": "#staging #${T} #${N} #${M}",

#### contextValueObjectEntryType
    "": "http://standardhealthrecord.org/oncology/BreastCancer",

#### knownParentContexts
    "": "ConditionInserter",

#### description
    "": "The stage of a cancer, assessed according to the standard established by American Joint Committee on Cancer (AJCC). TNM Stage Grouping categorizes the progression of cancer using the Roman Numeral system.",

#### structuredPhraseDocumentation
    "": "stagingSheet.pdf"
NOT USED YET but will be when form generation is included?

### Creator Intermediary
Creator Intermediary shortcuts have a type of "CreatorIntermediary". Creator intermediary shortcuts can only exist within a parent context and also are always their own context and can therefore have other creator intermediaries or creator child shortcuts as children to them.

### Creator Child
Creator Child shortcuts have a type of "CreatorChild". Creator child shortcuts can only exist within a parent context and never establish their own context.

  { "type": "CreatorBase",
    "id": "StagingCreator",
  },
  { "type": "CreatorChild",
    "id": "StagingTCreator",
    "parentAttribute": "T",
    "stringTriggers": {"category":"staging", "valueSet":"T", "args":"7", "prefix": "#"},
    "knownParentContexts": "StagingCreator",
    "description":"Describes the original (primary) tumor.",
    "shortcutGroupName":"Tumor Size"
  },
  { "type": "CreatorChild",
    "id": "StagingNCreator",
    "parentAttribute": "N",
    "stringTriggers": {"category":"staging", "valueSet":"N", "args":"7", "prefix": "#"},
    "knownParentContexts": "StagingCreator",
    "description":"Describes the degree to which the cancer has reached nearby lymph nodes.",
    "shortcutGroupName":"Node Size"
  },
  { "type": "CreatorChild",
    "id": "StagingMCreator",
    "parentAttribute": "M",
    "stringTriggers": {"category":"staging", "valueSet":"M", "args":"7", "prefix": "#"},
    "knownParentContexts": "StagingCreator",
    "description":"Whether or not the cancer has spread to other parts of the body.",
    "shortcutGroupName":"Metastasis"
  },
  { "type": "CreatorBase",
    "id": "ProgressionCreator",
    "name": "disease status",
    "getData": null,
    "valueObject": "http://standardhealthrecord.org/oncology/Progression",
    "valueObjectAttributes": [  {"name":"status", "attribute":"status", "isSettable":"true", "setMethod": "status", "childShortcut": "ProgressionStatusCreator"},
                                {"name":"reasons", "attribute":"evidence[]", "isSettable":"true", "setMethod": "evidence", "childShortcut": "ProgressionReasonsCreator"},
                                {"name":"referenceDate", "childShortcut": "ProgressionReferenceDateCreator"},
                                {"name":"referenceDateDate", "attribute":"clinicallyRelevantTime", "isSettable":"true", "setMethod": "clinicallyRelevantTime" },
                                {"name":"asOfDate", "childShortcut": "ProgressionAsOfDateCreator"},
                                {"name":"asOfDateDate", "attribute":"asOfDate", "isSettable":"true", "setMethod": "asOfDate"} ],
    "updatePatient": [  {"object":"$valueObject", "method": "setAssessmentFocusReference", "args": [ "$parentValueObject"]},
                        {"object":"patient", "method": "addEntryToPatientWithPatientFocalSubject", "args": [ "$valueObject" ]}],
    "isContext": true,
    "stringTriggers": [{ "name": "#disease status", "description": "Determination of disease status is based on a number of complex variables which include objective measures like tumor growth, symptomatic criteria, patient reports information, and subjective evaluations."}],
    "regexpTrigger": null,
    "form": "ProgressionForm",
    "formSpec": {   "title": "Disease Status",
                    "attributes": [ {   "title":"Status", "type":"radioButtons", "values": {"category":"progression", "valueSet":"status"} },
                                    {   "title":"Rationale for status", "type":"checkboxes", "values": {"category":"progression", "valueSet":"reason"}}
                                  ]
                },
    "structuredPhrase": "#disease status is #${status} #based on #${reasons}${% relative to #reference date #${referenceDateDate}}${% #as of #${asOfDateDate}}",
    "contextValueObjectEntryType": "http://standardhealthrecord.org/oncology/BreastCancer",
    "knownParentContexts": "ConditionInserter",
    "description": "Determination of disease status is based on a number of complex variables which include objective measures like tumor growth, symptomatic criteria, patient reports information, and subjective evaluations.",
    "structuredPhraseDocumentation": "diseaseStatusSheet.pdf"
  },
  { "type": "CreatorChild",
    "id": "ProgressionStatusCreator",
    "parentAttribute": "status",
    "stringTriggers": {"category":"progression", "valueSet":"status", "prefix": "#"},
    "knownParentContexts": "ProgressionCreator",
    "description":"Based on on the patient data available to the clinician at the time of evaluation.",
    "shortcutGroupName":"Status"
  },
  { "type": "CreatorChild",
    "subtype": "list",
    "id": "ProgressionReasonsCreator",
    "parentAttribute": "reasons",
    "stringTriggers": {"category":"progression", "valueSet":"reason", "prefix": "#"},
    "knownParentContexts": "ProgressionCreator",
    "description":"Rationale for the choice of status.",
    "shortcutGroupName":"Reason"
  },
  { "type": "CreatorIntermediary",
    "id": "ProgressionAsOfDateCreator",
    "name": "as of",
    "valueObjectAttributes": [  {"name":"date", "toParentAttribute":"asOfDateDate","childShortcut":"DateCreator"} ],
    "parentAttribute": "asOfDate",
    "isContext": true,
    "stringTriggers": [{ "name": "#as of", "description": "The date as of when the disease status was assessed."}],
    "knownParentContexts": "ProgressionCreator",
    "description":"The date as of when the disease status was assessed.",
    "shortcutGroupName":"As Of Date"
  },
  { "type": "CreatorIntermediary",
    "id": "ProgressionReferenceDateCreator",
    "name": "reference date",
    "valueObjectAttributes": [  {"name":"date", "toParentAttribute":"referenceDateDate","childShortcut":"DateCreator"} ],
    "parentAttribute": "referenceDate",
    "isContext": true,
    "stringTriggers": [{ "name": "#reference date", "description": "The date relative to which the diseases status is assessed."}],
    "knownParentContexts": "ProgressionCreator",
    "description":"The date relative to which the diseases status is assessed.",
    "shortcutGroupName":"Reference Date"
  },
  { "type": "CreatorBase",
    "id": "ToxicityCreator",
    "name": "toxicity",
    "getData": null,
    "valueObject": "http://standardhealthrecord.org/oncology/ToxicReactionToTreatment",
    "valueObjectAttributes": [  {"name":"grade", "attribute":"adverseEventGrade", "isSettable":"true", "setMethod": "adverseEventGrade", "childShortcut": "ToxicityGradeCreator"},
                                {"name":"adverseEvent", "attribute":"adverseEvent", "isSettable":"true", "setMethod": "adverseEvent", "childShortcut": "ToxicityAdverseEventCreator"},
                                {"name":"attribution", "attribute":"causeCategory", "isSettable":"true", "setMethod": "causeCategory", "childShortcut": "ToxicityAttributionCreator"} ],
    "isContext": true,
    "stringTriggers": [{ "name": "#toxicity", "description": "Side effects to treatment, important for effective evaluation of disease and treatment, based on Common Terminology Criteria for Adverse Events (CTCAE) version 4.03 (June 14, 2010)."}],
    "regexpTrigger": null,
    "form": "ToxicityForm",
    "structuredPhrase": "#toxicity of #${grade} #${adverseEvent}${% related to #${attribution}}",
    "contextValueObjectEntryType": "http://standardhealthrecord.org/oncology/BreastCancer",
    "knownParentContexts": "ConditionInserter",
    "description": "Side effects to treatment, important for effective evaluation of disease and treatment, based on Common Terminology Criteria for Adverse Events (CTCAE) version 4.03 (June 14, 2010).",
    "structuredPhraseDocumentation": "toxicitySheet.pdf"
  },
  { "type": "CreatorChild",
    "id": "ToxicityGradeCreator",
    "parentAttribute": "grade",
    "stringTriggers": {"category":"toxicity", "valueSet":"grade", "prefix": "#"},
    "knownParentContexts": "ToxicityCreator",
    "description":"The severity of the adverse event. The CTCAE displays Grades 1 through 5 with unique clinical descriptions of severity for each adverse event.",
    "shortcutGroupName":"Grade"
  },
  { "type": "CreatorChild",
    "id": "ToxicityAdverseEventCreator",
    "parentAttribute": "adverseEvent",
    "stringTriggers": {"category":"toxicity", "valueSet":"adverseEvent", "prefix": "#"},
    "knownParentContexts": "ToxicityCreator",
    "description":"Any unfavorable and unintended sign, symptom, or disease temporally associated with the use of a medical treatment or procedure that may or may not be considered related to the medical treatment or procedure.",
    "shortcutGroupName":"Adverse Event"
  },
  { "type": "CreatorChild",
    "id": "ToxicityAttributionCreator",
    "parentAttribute": "attribution",
    "stringTriggers": {"category":"toxicity", "valueSet":"attribution", "prefix": "#"},
    "knownParentContexts": "ToxicityCreator",
    "description":"The relationship of the event or cause to the adverse event.",
    "shortcutGroupName":"Attribution"
  },
  { "type": "CreatorBase",
    "id": "ClinicalTrialCreator",
    "name": "clinical trial",
    "getData": null,
    "valueObject": "http://standardhealthrecord.org/base/Study",
    "valueObjectAttributes": [  {"name":"title", "attribute":"title", "isSettable":"true", "setMethod": "title", "childShortcut": "ClinicalTrialTitleCreator"},
                                {"name":"enrollmentDate", "childShortcut": "ClinicalTrialEnrollmentDateCreator"},
                                {"name":"enrollmentDateDate", "attribute":"enrollmentDate", "isSettable":"true", "setMethod": "enrollmentDate"},
                                {"name":"endDate", "childShortcut": "ClinicalTrialEndDateCreator"},
                                {"name":"endDateDate", "attribute":"endDate", "isSettable":"true", "setMethod": "endDate"}
                             ],
    "isContext": true,
    "stringTriggers": [{ "name": "#clinical trial", "description": "Support specifying the enrollment or end date for the patient in a clinical trial."}],
    "regexpTrigger": null,
    "form": "ClinicalTrialForm",
    "structuredPhrase": "#clinical trial #${title}${% #enrolled on #${enrollmentDateDate}}${% #ended on #${endDateDate}}",
    "knownParentContexts": "Patient",
    "description": "Support specifying the enrollment or end date for the patient in a clinical trial.",
    "structuredPhraseDocumentation": "clinicalTrialSheet.pdf"
  },
  { "type": "CreatorIntermediary",
    "id": "ClinicalTrialEnrollmentDateCreator",
    "name": "enrolled on",
    "valueObjectAttributes": [  {"name":"date", "toParentAttribute":"enrollmentDateDate", "childShortcut":"DateCreator"} ],
    "parentAttribute": "enrollmentDate",
    "isContext": true,
    "stringTriggers": [{ "name": "#enrolled on", "description": "The date the patient was enrolled in the clinical trial."}],
    "knownParentContexts": "ClinicalTrialCreator",
    "description":"The date the patient was enrolled in the clinical trial.",
    "shortcutGroupName":"Enrollment Date"
  },
  { "type": "CreatorIntermediary",
    "id": "ClinicalTrialEndDateCreator",
    "name": "ended on",
    "valueObjectAttributes": [  {"name":"date", "toParentAttribute":"endDateDate", "childShortcut":"DateCreator"} ],
    "parentAttribute": "endDate",
    "isContext": true,
    "stringTriggers": [{ "name": "#ended on", "description": "The date when the patient's involvement in clinical trial ended."}],
    "knownParentContexts": "ClinicalTrialCreator",
    "description":"The date when the patient's involvement in clinical trial ended.",
    "shortcutGroupName":"End Date"
  },
  { "type": "CreatorBase",
    "id": "DeceasedCreator",
    "name": "deceased",
    "getData": null,
    "valueObject": "http://standardhealthrecord.org/actor/Deceased",
    "valueObjectAttributes": [  {"name":"date", "attribute":"dateOfDeath", "isSettable":"true", "setMethod": "dateOfDeath", "childShortcut": "DateCreator"} ],
    "updatePatient": [{"object":"patient", "method": "setDeceased", "args": [ "$valueObject" ]}],
    "isContext": true,
    "stringTriggers": [{ "name": "#deceased", "description": "An indication that the person is no longer living, given by a date"}],
    "regexpTrigger": null,
    "form": "DeceasedForm",
    "structuredPhrase": "#deceased #${date}",
    "knownParentContexts": "Patient",
    "description": "An indication that the person is no longer living as of the specified date.",
    "structuredPhraseDocumentation": "deceasedSheet.pdf"
  },
  { "type": "CreatorChild",
    "id": "DateCreator",
    "parentAttribute": "date",
    "stringTriggers": [{ "name": "#date", "description": "A date"}],
    "regexpTrigger": "(#\\d{1,2}\\/\\d{1,2}\\/\\d{4})",
    "picker": "date-id",
    "description":"Allows entry of a date.",
    "shortcutGroupName":"Date"
  },
  { "type": "CreatorChild",
    "id": "ClinicalTrialTitleCreator",
    "parentAttribute": "title",
    "stringTriggers": [ {"category":"clinicalTrial", "valueSet":"clinicalTrials", "prefix": "#"},
                        { "name": "#title", "description": "Pick list for clinical trial"}],
    "picker": { "category": "clinicalTrial", "valueSet": "clinicalTrials", "prefix": "#"},
    "knownParentContexts": "ClinicalTrialCreator",
    "description":"Allows selection of the clinical trial.",
    "shortcutGroupName":"Clinical Trial"
  }