# Notes on updating the generated SHR ES6 Classes

## Update as of 2019-06-06
PR #667 changes the approach for updating the generated classes. Once that PR is merged everything below the horizontal line will be deleted.

The SHR ES6 Generator uses a "Class Registry" in order to minimize the effort needed for users to maintain their modifications across re-generations of the same spec. Rather than modifying the generated classes directly and having to reimplement those changes across re-generations of the spec, affected classes should instead be subclassed, and then added to the registry in the slot of the class they are subclassing.

The ClassRegistry class defines a map of [namespace][name] => class object, and is initialized in the `init.js` file to avoid circular dependencies. In Flux, any "fix classes" will be stored in the `src/model/fluxExtensions folder`. Each time the classes are re-generated these classes should be reviewed to ensure the modifications are still applicable. If a specific modification is no longer relevant, it should be removed and "unregistered" in init.js. 

### init.js

`src/model/init.js` is the main entry point that initializes the SHR model classes. The function here is now also used to register the appropriate subclasses in the class registry:

```js
function init() {
  setObjectFactory(FluxObjectFactory);

  ClassRegistry.initialize();
  ClassRegistry.set('shr.base', 'Entry', EntryFix);
  ClassRegistry.set('shr.encounter', 'Encounter', EncounterFix);
  ClassRegistry.set('shr.core', 'Coding', CodingFix);
  ClassRegistry.set('shr.core', 'CodeableConcept', CodeableConceptFix);
  ClassRegistry.set('shr.base', 'Reason', ReasonFix);
  ClassRegistry.set('shr.medication', 'MedicationRequested', MedicationRequestedFix);
}
```

---

## json-helper.js
1. Flux has added the following line to `createInstance()` in order to handle null values in JSON:
```
  if (value == null) return null;
```
Insert this line before the `if (typeof value === 'object')` block (as of 5/3/2018, this is line 134). The additional line allows you to set { "Value": null } properly.

## ES6 Classes
1. Flux created SourceClinicalNote while it is still in development in the SHR. Due to this, some manual edits to the generated classes is needed:
  - Manually create the `src/model/shr/base/SourceClinicalNote.js` file.
  - Add `get` and `set` methods for SourceClinicalNotes in `src/model/shr/base/Entry.js`.
    - Add code below to the `toJSON` function in `src/model/shr/base/Entry.js`.
```js
  if (this.sourceClinicalNote != null) {
    inst['SourceClinicalNote'] = typeof this.sourceClinicalNote.toJSON === 'function' ? this.sourceClinicalNote.toJSON() : this.sourceClinicalNote;
  }
```

2. Until this issue is resolved: https://github.com/standardhealth/shr-es6-export/issues/37 the generated Coding and CodeableConcept classes do not support implicit mapping from codes. Current workaround is to manually update the fromFHIR methods in these 2 classes, and add a case where the `fhir` parameter is a string instead of the expected object:
Coding.js
```js
  static fromFHIR(fhir, shrId=uuid(), allEntries=[], mappedResources={}, referencesOut=[], asExtension=false) {
    const inst = new Coding();
    if (typeof fhir === 'string') {
        inst.code = FHIRHelper.createInstanceFromFHIR('shr.core.Code', fhir, shrId, allEntries, mappedResources, referencesOut, false);
        inst.displayText = FHIRHelper.createInstanceFromFHIR('shr.core.DisplayText', fhir, shrId, allEntries, mappedResources, referencesOut, false);
    } else {
      if (fhir['system'] != null) {
        inst.codeSystem = FHIRHelper.createInstanceFromFHIR('shr.core.CodeSystem', fhir['system'], shrId, allEntries, mappedResources, referencesOut, false);
      }
      if (fhir['version'] != null) {
        inst.codeSystemVersion = FHIRHelper.createInstanceFromFHIR('shr.core.CodeSystemVersion', fhir['version'], shrId, allEntries, mappedResources, referencesOut, false);
      }
      if (fhir['code'] != null) {
        inst.code = FHIRHelper.createInstanceFromFHIR('shr.core.Code', fhir['code'], shrId, allEntries, mappedResources, referencesOut, false);
      }
      if (fhir['display'] != null) {
        inst.displayText = FHIRHelper.createInstanceFromFHIR('shr.core.DisplayText', fhir['display'], shrId, allEntries, mappedResources, referencesOut, false);
      }
    }
    return inst;
  }
```

CodeableConcept.js
```js
  static fromFHIR(fhir, shrId=uuid(), allEntries=[], mappedResources={}, referencesOut=[], asExtension=false) {
    const inst = new CodeableConcept();
    if (typeof fhir === 'string') {
      inst.coding = inst.coding || [];
      const inst_coding = FHIRHelper.createInstanceFromFHIR('shr.core.Coding', fhir, shrId, allEntries, mappedResources, referencesOut, false);
      inst.coding.push(inst_coding);

      inst.displayText = FHIRHelper.createInstanceFromFHIR('shr.core.DisplayText', fhir, shrId, allEntries, mappedResources, referencesOut, false);
    } else {
      for (const fhir_coding of fhir['coding'] || []) {
        inst.coding = inst.coding || [];
        const inst_coding = FHIRHelper.createInstanceFromFHIR('shr.core.Coding', fhir_coding, shrId, allEntries, mappedResources, referencesOut, false);
        inst.coding.push(inst_coding);
      }
      if (fhir['text'] != null) {
        inst.displayText = FHIRHelper.createInstanceFromFHIR('shr.core.DisplayText', fhir['text'], shrId, allEntries, mappedResources, referencesOut, false);
      }
      if (asExtension) {
        inst.value = fhir['valueCodeableConcept'];
      }
    }

    return inst;
  }
```

3. Until this issue is resolved: https://github.com/standardhealth/shr-es6-export/issues/39  certain fields in fromFHIR need to be updated:
   - ConditionPresentAssertion
     - `fhir['code']` should map to `inst.findingTopicCode` not `inst.conditionOrDiagnosisCode`