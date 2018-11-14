The following items should be manually tested in the application before a release to fluxnotes.org is made. Ideally, each item is tested on each of the endpoints.

This document can evolve over time as features are changed and added.

### Application loads
- [ ] `/demo1` loads
- [ ] `/demo2` loads
- [ ] `/pilot1` loads
- [ ] `/ccp` loads
- [ ] `/pilot1np` loads

### Targeted Data Panel
- [ ] Each section can be loaded
- [ ] Sections can toggle between their different visualizations
- [ ] Timeline loads correctly and can pan/zoom in time.
- [ ] Filters can be applied to sections (Timeline - filter Over the Counter Meds)
- [ ] Clicking the minimap scrolls to the correct location in TDP
- [ ] Minimap can be edited and sections can be added and removed.
    - The TDP reloads all sections correctly when done editing.

### Note Taking
- [ ] Insert follow up template and choose GIST
- [ ] Insert @recent labs
- [ ] Insert #disease status #progressing.
- [ ] Confirm TDP updates with new disease status value in summary with dashed line and line chart has new point plotted.
- [ ] Sign the note. Confirm new data has solid underline.
- [ ] Open the source note (your new note) for new disease status value.
- [ ] Insert a placeholder. Switch to Point of Care and fill in placeholders. Confirm selections are added to note.

- placeholders
- inserters
- creators
    update TDP

### Search
- [ ] All 5 endpoints can be searched
- [ ] Search for 'complete'
- [ ] Search for 'section'
- [ ] Search for 'ibuprofen'
- [ ] Search for 'remission'
- [ ] Search for 'status'

### Condition selection
- [ ] Changing condition selection to Fracture updates TDP. Can change back to cancer condition.

### Commands
- [ ] Run the following commands and confirm updates:
    - `flux_command('insert-structured-phrase', {phrase:'toxicity', fields: [{name:'adverseEvent', value: 'nausea'}, {name:'grade', value: 'grade 2'}]})`
    - `flux_command('insert-structured-phrase', {phrase:'disease status', fields: [{name:'status', value: 'Stable'}, {name:'reasons', value: ['Physical exam', 'Symptoms']}]})`

(TODO: Other places to pull info from: user manual, demo scripts, general app use)