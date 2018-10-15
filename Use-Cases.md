[Use Case 1: US 01.01.01](#use-case-1) Record Problem  
[Use Case 2: US 01.01.02](#use-case-2) Max Problem Title Length  
[Use Case 3: US 01.01.03](#use-case-3) Max Problem Description Length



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

<h4 id="use-case-2">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.01.02 |
| Name |Max Problem Title Length |
| Participating Actors | Patient |
| Goal | Problem title can be no longer than 30 characters. |
| Trigger | Patient attempts to enter any more than 30 characters in the problem title field. |
| Precondition | Logged in as a patient. Patient is creating or editing a problem. Patient has already entered 30 characters into the problem title field. |
| Postcondition | The problem title is no more than 30 characters long. |
| Basic flow |  1. Hint in text box tells patient “Enter Title (Max 30 characters)” <br /> 2. Patient attempts to enter  31st character. <br /> 3. Keyboard input does not change title |
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 1](#use-case-1)|

<h4 id="use-case-3">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.01.03 |
| Name |Max Problem Description Length |
| Participating Actors | Patient |
| Goal | Problem description can be no longer than 300 characters. |
| Trigger | Patient attempts to enter any more than 300 characters in the problem description field. |
| Precondition | Logged in as a patient. Patient is creating or editing a problem. Patient has already entered 300 characters into the problem description field. |
| Postcondition | The problem description is no more than 300 characters long. |
| Basic flow |  1. Hint in text box tells patient “Enter Description (Max 300 characters)” <br /> 2. Patient attempts to enter 301st character. <br /> 3. Keyboard input does not change description |
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 1](#use-case-1)|
