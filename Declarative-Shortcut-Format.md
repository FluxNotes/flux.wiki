# Declarative Shortcut
Shortcuts are defined via a JSON file now. The file is in the flux project's src/shortcuts folder. Only slim mode forms now require coding and a future update should make that optional by generating a form for a shortcut at runtime based on its declaration. This document describes the current JSON format for declaring shortcuts that can be used in slim and full modes (with the exception of the forms in slim mode as noted).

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
Specifies how the insert value shortcut should get the value it will insert. The value is an object in one of two forms. 

##### Form 1
    "getData": {"object": "patient", "method": "getMRN"},

In form 1, object and method properties are supplied. The method is invoked on the specified object. The object can be "patient" to invoke a method on the patient.

##### Form 2
    "getData": {"string": "${name} is a ${age} year old ${gender}",
                "params":{"age": {"object": "patient", "method": "getAge"},
                          "gender": {"object": "patient", "method": "getGender"},
                          "name": {"object": "patient", "method": "getName"}
                         }
               }

In form 2, 

##### Form 3
    "getData": {"object": "patient", "method": "getConditions", "itemKey": "entryInfo.entryId", "itemContext":"specificType.value.coding.0.displayText.value"},

In form 3, 

##### Form 4
    "getData": {"object": "parent", "attribute": "stage"},

In form 4, the object property has a value of "parent" to get the value of a property of the value object (an object in the model based on the SHR) associated with the parent context. The attribute property specifies the name of the property to get.

#### isContext
For this shortcut to establish as a context for other shortcuts, this property must be true.

#### stringTriggers
    "stringTriggers": [{"name":"@mrn", "description": "Medical Reference Number for patient"}],

#### knownParentContexts
    "": "Patient",

#### disabled
If this property is specified with a true value, the shortcut will not be included in any FullApp instances. If left out, shortcut is not disabled and can appear in any FullApp instances.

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

    "updatePatient": [  {"object":"$valueObject", "method": "setAssessmentFocusReference", "args": [ "$parentValueObject"]},
                        {"object":"patient", "method": "addEntryToPatientWithPatientFocalSubject", "args": [ "$valueObject" ]}],

#### isContext
    "isContext": true,

#### stringTriggers
    "stringTriggers": [{ "name": "#staging", "description": "The stage of a cancer, assessed according to the standard established by American Joint Committee on Cancer (AJCC). TNM Stage Grouping categorizes the progression of cancer using the Roman Numeral system."}],

#### regexpTrigger

#### form
    "form": "StagingForm",

#### formSpec
Will be implemented in the future to auto-generate a form for a shortcut at runtime unless valueObjectAttributes can be expanded to support it instead.

#### structuredPhrase
    "": "#staging #${T} #${N} #${M}",
    "structuredPhrase": "#disease status is #${status} #based on #${reasons}${% relative to #reference date #${referenceDateDate}}${% #as of #${asOfDateDate}}",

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

#### name
    "name": "as of",

#### valueObjectAttributes
    "": [  {"name":"date", "toParentAttribute":"asOfDateDate","childShortcut":"DateCreator"} ],

#### parentAttribute
    "": "asOfDate",

#### isContext
    "": true,

#### stringTriggers
    "": [{ "name": "#as of", "description": "The date as of when the disease status was assessed."}],

#### knownParentContexts
    "": "ProgressionCreator",

#### description
    "":"The date as of when the disease status was assessed.",

#### shortcutGroupName
    "":"As Of Date"

### Creator Child
Creator Child shortcuts have a type of "CreatorChild". Creator child shortcuts can only exist within a parent context and never establish their own context.

#### subtype
    "subtype": "list",

#### parentAttribute
    "parentAttribute": "T",

#### stringTriggers
    "": {"category":"staging", "valueSet":"T", "args":"7", "prefix": "#"},

#### regexpTrigger
    "": "(#\\d{1,2}\\/\\d{1,2}\\/\\d{4})",

#### picker
    "": "date-id",
    "": { "category": "clinicalTrial", "valueSet": "clinicalTrials", "prefix": "#"},

#### knownParentContexts
    "": "StagingCreator",

#### description
    "":"Describes the original (primary) tumor.",

#### shortcutGroupName
    "":"Tumor Size"