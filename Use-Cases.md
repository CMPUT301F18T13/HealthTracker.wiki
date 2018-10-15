[Use Case 1: US 01.01.01](#use-case-1) Record a problem with a title, date started, and description



<h4 id="use-case-1">

| Type          | Description   | 
| ------------- |-------------|
| ID | 01.01.01 |
| Name | Record Problem |
| Participating Actors | Patient |
| Goal | Add a problem which must include title, starting date, and description. |
| Trigger | Patient presses “Add Problem” button. |
| Precondition | Logged in as a patient. Patient has a new medical problem to record. |
| Postcondition | A new problem appears in problem list. |
| Basic flow |  1. User selects “add problem” button <br /> 2. User enters title of max 30 characters, starting date, and description of max 300 characters <br /> 3. User selects save button |
| Alternative flow | |
| Exception Flow | 3.1 Any of the title, date, or description fields are empty <br /> 3.2 Display error  message <br /> 3.3 Return to step 2 |
| Related | [Use Case 2](#use-case-2), [Use Case 3](#use-case-3) |