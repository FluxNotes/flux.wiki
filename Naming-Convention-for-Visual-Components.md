So that we may be more precise in our descriptions of FluxNotes' many components, I propose the following ontology of visual components on a given FluxNotes Application in Patient mode: 

For a current visualization of component breakdown on current mockups, see the [design pdf](https://github.com/standardhealth/flux/blob/master/designPlans/shr_fluxnotes_concept_v11.3_screens_components_v1.pdf) maintained in the project repository.

1. **"Views"** are collections of one or more "panels" organized and displayed to the user based on:
   1. The selected clinical event (e.g. pre-encounter, encounter, post-encounter, etc...)
   2. The user's role (e.g. surgical oncologist, nurse practitioner, etc...)
2. **"Panels"** are collections of "sub-panels" or "components" grouped together by functional and/or ontological similarities. Originally many of our "panels" contained only one "component", and our original implementation blurred the line between these.  
3. **"Sub-Panels"** are children of a parent "panel" that themselves are collections one or more "components" grouped together by functional and/or ontological similarities. For example, our context tray is an example of a "sub-panel" that is contained within the EditorPanel,  grouped together due to their functional similarity (i.e. our inserter buttons all interact with the editor the same way).
4. **"Components"** are the smallest unit of functionality in our application. It should go without saying that "components" are react components, but so are all the other visual elements described above. A "component" is distinct in terms of the functionality and information it provides. For example, our Timeline is a "component" and our editor is a "component". 

Additionally, the Summary "panel" can be further subdivided into **"summary sections"** These "summary sections" are defined in SummaryMetaData. Each summary section will have a summary section type that dictates its appearance and therefore the data it expects. We initially will have summary section types for tabular and timeline but could add others in the future like line graph or bar graph ones. For example, the summary panel has a Overall Overall Summary "summary section", a Timeline "summary section", and will in the future have "summary sections" for labs, protocols, etc... 

Furthermore, these "summary sections" are implemented in the form of **"summary components"**. The OverallSummarySection is implemented with a "table summary component", the TimelineSummarySection with a "timeline summary component". In the future, we will build out other types of "summary components" like "narrative summary components", "graph summary components", and so on. 

When creating a new component, ask yourself whether or not the component can be broken down into a view, panel and section. This encapsulation will help our ability to modularize our components as the code-base matures and facilitate iteration on our design approach as time progresses.