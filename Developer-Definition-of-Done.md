When completing an assigned JIRA task or sub-task involving coding, the following checklist must all be complete in order to move the item to done in JIRA.

1. JIRA item moved to In Progress when started
2. Coded within feature branch
3. Unit Tested (automated ideal, manual at minimum). Make sure unit testing is done with browser console open and resolve any warnings/errors that appear
4. Demonstration script updated and fully tested with changes in place
5. Documented (comments in code, separate documentation on approach/api if will be reused)
5a. cheat sheets should be updated if a structured phrase is changed
6. Feature branch pushed to github and pull request issued and reviewers recommended or assigned.
7. Git pull request reviewed, all issues identified have been addressed, and pull request merged (after rebasing if master has changed) by a reviewer
8. Additional technical components/libraries pulled in are documented on wiki (https://github.com/standardhealth/flux/wiki/Flux-Capture-Prototype-%28Flux-Notes%29 under Technologies Used)
9. Note parsing updated if structured phrases change. Note parsing should always be tested if shortcut classes changed at all
10. Make sure all date formatting and parsing is done using moment library instead of custom formatting functions. If you see any legacy cases of this in code you are editing, please replace them or add a JIRA to do it at least.