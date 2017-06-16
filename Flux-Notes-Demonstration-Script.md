# Scenario 1a
User enters clinical note by typing only including ".staging T2N0M0" with text before it and after it. The clinical notes should include .NAME, .AGE, and .GENDER. Actual note to type TBD.

### Pre-demo:
1. Clear clinical notes editor panel
### Demo:
1. Enter heading "Assessment of Pathology Report" and make it bold.
2. Type "Reviewed pathology report for .NAME who is a .AGE .GENDER with Lobular carcinoma of the breast as diagnosed on _click on diagnosis date summary item insert button_"
3. Type "Assessed clinical .staging T2N0M0"

# Scenario 1b
User enters clinical note by dictating using Dragon Naturally Speaking including ".staging T2N0M0". Also dictate .NAME, .AGE, and .GENDER.

# Scenario 1c
User enters clinical note by typing ".staging " and then using form-entry on right to choose T N and M values (2,0,0)

# Scenario 1d
User enters clinical note by typing ".stage " and then using right panel to choose TNM values and determining the stage (e.g., IIA) which gets put in clinical note.

# Scenario 1e
User enters clinical note by inserting a template and filling in fields

# Scenario 1f
User enters clinical note and inserts existing summary items from summary into clinical note.

# Scenario 2a
User reviews current patient pre-encounter using summary and corresponding clinical notes (ability to open clinical note containing a value from summary?)

# Scenario 2b
User reviews existing clinical notes, summary (including timeline) on a tablet while talking to patient

# Scenario 2c
User reviews existing clinical notes by going to notes from summary items where values were provided

# Scenario 2d
User searches for diagnostic date in existing clinical notes. Once found, user turns it into structured data appearing in summary.

# Demo Clinical Note 1
REASON FOR VISIT
Surgical oncology consultation

HISTORY OF PRESENT ILLNESS
.NAME is a .AGE .GENDER whose detailed oncologic history is as follows:
* Presentation: ***
* Imaging: CT of the *** on *** demonstrated ***. I have reviewed the available imaging and report(s).
* ***Our pathologists have reviewed the pathology and concur with the diagnosis.
* ***Our pathologists have not yet reviewed the pathology slides.
* Subsequent evaluation: ***
* Subsequent treatment: ***

PAST MEDICAL HISTORY
.PASTMEDICALHISTORY

PAST SURGICAL HISTORY
.PASTSURGICALHISTORY

MEDICATIONS
.MEDICATIONS

ALLERGIES
.ALLERGIES

FAMILY HISTORY
.FAMILYHISTORY

SOCIAL HISTORY
.SOCIALHISTORY