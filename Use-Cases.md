[Use Case 1: US 01.01.01](#use-case-1) Record Problem  
[Use Case 2: US 01.01.02](#use-case-2) Max Problem Title Length  
[Use Case 3: US 01.01.03](#use-case-3) Max Problem Description Length  
[Use Case 4: US 01.02.01](#use-case-4) Patient Views Problems  
[Use Case 5: US 01.03.01](#use-case-5) Edit Problem  
[Use Case 6: US 01.04.01](#use-case-6) Delete Problem  
[Use Case 7: US 01.05.01 and US 2.02.01](#use-case-7) Add Record  
[Use Case 8: US 02.01.01](#use-case-8) View Records  
[Use Case 9: US 02.03.01](#use-case-9) Add a Geo-location to a Record  
[Use Case 10: US 02.04.01](#use-case-10) Add a Body Location to a Record  
[Use Case 20: US 03.02.01](#use-case-20) Edit the contact information  
[Use Case 21: US 03.03.01](#use-case-21) Retrieve and view contact information  
[Use Case 22: US 04.01.01](#use-case-22) Search by Keywords and Show Results  
[Use Case 23: US 04.02.01](#use-case-23) Search by Geo-location and Show Results  
[Use Case 24: US 04.02.01](#use-case-24) Search by Body-location and Show Results  
[Use Case 25: US 06.01.01](#use-case-25) View the list of patients  
[Use Case 26: US 07.01.01](#use-case-26) Add  patients  
[Use Case 27: US 07.01.01](#use-case-27) Browse patients problems  
[Use Case 28: US 07.01.01](#use-case-28) Add Comment  
[Use Case 29: US 08.01.01](#use-case-29) Offline working  
[Use Case 30: US 09.01.01](#use-case-30) Optionally attach photographs to a record  
[Use Case 31: US 09.01.02](#use-case-31) Maximum number of photographs attached to a record  
[Use Case 32: US 09.02.01](#use-case-32) View attached photograph for a record  
[Use Case 33: US 09.03.01](#use-case-33) Maximum size of photograph  
[Use Case 34: US 10.01.01](#use-case-34) Specify a geo location  

 
 
 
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
| Basic flow |  1. User selects “add problem” button <br /> 2. User enters title of max 30 characters, starting date, and description of max 300 characters <br /> 3. User selects “save” button |
| Alternative flow | 2.1 User selects “home” button or android back button without selecting “save”  <br /> 2.2 Dialog box asks patient “Save changes to this problem?” and gives the options “Yes” and “No” <br /> 2.3 App returns to home screen, without saving the problem if the patient selected “No” or saves the problem then returns to home screen if the patient selected “Yes”|
| Exception Flow | 2.3.1 User selects “Yes” when any of the title, date, or description fields are empty or invalid <br /> 2.3.2 Display error  message <br /> 2.3.3 Return to step 2 <br /> 3.1 Any of the title, date, or description fields are empty or invalid <br /> 3.2 Display error  message <br /> 3.3 Return to step 2|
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
 
 
<h4 id="use-case-4">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.02.01 |
| Name |Patient Views Problems |
| Participating Actors | Patient |
| Goal | Patient can view a list of all of the problems they have added. |
| Trigger |Patient selects “View” button. |
| Precondition | Logged in as a patient. Patient has added at least one problem. |
| Postcondition | A scrollable list of all of the problems that the patient has added appears on the screen. |
| Basic flow |  1. Patient adds any number of problems <br /> 2. Patient selects “View” button <br /> 3. Patient is taken to a new activity which shows a scrollable list of their problems. The title, date, and number of records for each problem are displayed in the list|
| Alternative flow | |
| Exception Flow | 2.1 User selects “View” button when no problems are stored <br /> 2.2 A toast message tells patient “No problems to view” and the app stays on the current activity with no change on the screen|
| Related | [Use Case 1](#use-case-1)|
 
 
<h4 id="use-case-5">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.03.01 |
| Name |Edit Problem |
| Participating Actors | Patient |
| Goal | Patient can edit the details of any of their problems. |
| Trigger |Patient selects a problem in the problem listview then selects the “edit” option. |
| Precondition | Logged in as a patient. At least one problem is stored. |
| Postcondition | Any number of details (i.e. title, date or records) of a problem have been changed. |
| Basic flow |  1. Patient adds any number of problems <br /> 2. Patient selects “View” button <br /> 3. Patient selects any problem from the problem list <br /> 4. A dialog box appears and asks patient “What would you like to do?”. Patient is given the options “edit”, “delete”, and “cancel” <br /> 5. Patient selects “edit” option <br /> 6. Patient makes changes to details in new activity <br /> 7. Patient selects “save” button <br /> 8. The problem is updated with any changes made and the app returns to problem list screen  |
| Alternative flow | 4.1 Patient selects “cancel” option <br /> 4.2 Dialog box disappears and nothing changes <br /> 6.1. Patient selects “Problem List” button or android back button without selecting “save” <br /> 6.2 Dialog box asks patient “Save changes to this problem?” and gives the options “Yes” and “No” <br /> 6.3 App returns to problem list, with the problem unchanged if the patient selected “No” or with the updated problem if the patient selected “Yes”|
| Exception Flow |6.3.1 User selects “Yes” when any of the title, date, or description fields are empty or invalid <br /> 6.3.2 Display error  message <br /> 6.3.3 Return to step 6 <br /> 7.1 Any of the title, date, or description fields are empty or invalid <br /> 7.2 Display error  message <br /> 7.3 Return to step 6|
| Related | [Use Case 1](#use-case-1),  [Use Case 4](#use-case-4)|
 
 
<h4 id="use-case-6">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.04.01 |
| Name |Delete Problem |
| Participating Actors | Patient |
| Goal | Patient can delete any of their problems. |
| Trigger |Patient selects a problem in the problem listview then selects the “delete” option. |
| Precondition | Logged in as a patient. At least one problem is stored. |
| Postcondition | A selected problem has been permanently deleted. The problem no longer appears in the problem listview. |
| Basic flow |  1. Patient adds any number of problems <br /> 2. Patient selects “View” button <br /> 3. Patient selects any problem from the problem list <br /> 4. A dialog box appears and asks patient “What would you like to do?”. Patient is given the options “edit”, “delete”, and “cancel” <br /> 5. Patient selects “delete” option <br /> 6. Problem is permanently deleted and disappears from listview|
| Alternative flow | 4.1 Patient selects “cancel” option <br /> 4.2 Dialog box disappears and nothing changes <br />|
| Exception Flow ||
| Related | [Use Case 1](#use-case-1),  [Use Case 4](#use-case-4)|
 
 
<h4 id="use-case-7">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.05.01 and 2.02.01 |
| Name | Add Record |
| Participating Actors | Patient |
| Goal | Patient can add records (geo-location, body location, notes, photos ) to problems. |
| Trigger | When editing or adding a problem the patient selects the “add record” button. |
| Precondition | Logged in as a patient. At least one problem is stored. Patient is editing or adding a problem.|
| Postcondition | The selected or newly added problem has a new record. |
| Basic flow | 1. Patient selects “add record” button <br /> 2. Patient adds 1 or more details to the record <br /> 3. Patient selects “save” button <br /> 4. The new record is added to the problem. The number of records shown for the problem in the problem listview will update. The new record will appear in the edit problem screen for the problem that is being added or edited.|
| Alternative flow | 2.1. Patient selects “back to problem” button or android back button without selecting “save” <br /> 2.2 Dialog box asks patient “Save this record?” and gives the options “Yes” and “No” <br /> 2.3 App returns to the related problem, with no changes present if the patient selected “No” or with the the updated record present if the patient selected “Yes” <br />|
| Exception Flow |1.1 Patient selects “save” without adding at least 1 detail to the record <br /> 1.2 A toast message will inform the patient that they must add at least 1 detail before saving the record. No change appears on screen <br /> 2.3.1 Patient selects “Yes” without having added at least 1 detail to the record <br /> 2.3.2 A toast message will inform the patient that they must add at least 1 detail before saving the record. Dialog box disappears. No further change appears on screen|
| Related | [Use Case 1](#use-case-1),  [Use Case 5](#use-case-5)|
 
 
<h4 id="use-case-8">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 02.01.01 |
| Name | View Records |
| Participating Actors | Patient, Care provider |
| Goal | Patient and care provider can view all of the details of every record associated with a particular problem. |
| Trigger | Patient or care provider navigates selects a problem from the problems list then when prompted selects “edit”. |
| Precondition |The patient or care provider is viewing the list of problems.|
| Postcondition |The patient or care provider can view all of the record details associated with a particular problem. |
| Basic flow | 1. User selects a problem from their problems list <br /> 2. User selects “edit” in dialog box <br /> 3. In the edit screen a list of records associated with that problem is shown, with each record having its own drop down arrow <br /> 4. The user selects the drop down arrow next to any record to see all of the details of that record|
| Alternative flow | |
| Exception Flow ||
| Related | [Use Case 4](#use-case-4),  [Use Case 5](#use-case-5)|
 

 
<h4 id="use-case-9">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 2.03.01 |
| Name | Add geo-location to record |
| Participating Actors | Patient |
| Goal | Patient can add a geo-location to a record. |
| Trigger | When editing or adding a record the patient selects the “geo-location” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. The record does not already have a geo-location.|
| Postcondition | The selected or newly added record has a new geo-location. |
| Basic flow | 1. Patient selects “geo-location” button from record screen <br /> 2. Patient drags a pin onto a gps map to indicate geo-location or enters an address into address field <br /> 3. Patient selects “save” button <br /> 4. The new geo-location is added to the record. A map showing the chosen geo-location will appear on the record screen|
| Alternative flow | 3.1. Patient selects “back to record” button or android back button without selecting “save” <br /> 3.2 Dialog box asks patient “Save this geo-location?” and gives the options “Yes” and “No” <br /> 3.3 App returns to the related record, with no changes present if the patient selected “No” or with the the updated geo-location present if the patient selected “Yes” <br />|
| Exception Flow |1.1 Patient selects “save” button without choosing a geo-location <br /> 1.2 A toast message informs the patient that they must choose a geo-location before saving. No further changes on screen <br /> 3.3.1 Patient selects “Yes” without having chosen a geo-location <br /> 3.3.2 A toast message informs the patient that they must choose a geo-location before saving. Dialog box disappears. No further changes on screen |
| Related | [Use Case 7](#use-case-7),  [Use Case 8](#use-case-8)|
 
 
 
<h4 id="use-case-10">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 2.04.01 |
| Name | Add a body location to a record |
| Participating Actors | Patient |
| Goal | Patient can add a body location to a record. |
| Trigger | When editing or adding a record the patient selects the “body location” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. The record does not already have a body location. The patient has uploaded a front and back body picture.|
| Postcondition | The selected or newly added record has a new body location. |
| Basic flow | 1. Patient selects “body location” button from record screen <br /> 2. Patient selects a body part on either the front body or back body picture of themself <br /> 3. Patient selects “save” button <br /> 4. The new body location is added to the record.The front or back body picture with an arrow indicating the body location point will appear on the record screen.|
| Alternative flow | 2.1. Patient selects “back to record” button or android back button without selecting “save” <br /> 2.2 Dialog box asks patient “Save this body location?” and gives the options “Yes” and “No” <br /> 2.3 App returns to the related record, with no changes present if the patient selected “No” or with the the updated body location present if the patient selected “Yes” <br />|
| Exception Flow |1.1-1 Patient selects “body location” button without having uploaded a front and back body picture of themself. 1.2-1 A toast message informs the patient that they must upload a front and back body picture before choosing a body location. App remains on record screen. No changes <br /> 1.1-2 Patient selects “save” button without choosing a body location <br /> 1.2-2 A toast message informs the patient that they must choose a body location before saving. No further changes on screen <br /> 2.3.1 Patient selects “Yes” without having chosen a body location <br /> 2.3.2 A toast message informs the patient that they must choose a body location before saving. Dialog box disappears. No further changes on screen |
| Related | [Use Case 7](#use-case-7),  [Use Case 8](#use-case-8)|



<h4 id="use-case-20">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 03.02.01  |
|  Name  |  Edit the contact information  |
|  Participation Actors|  Patient  |
|  Goal  |  Patient can edit the contact information in the profile page.  |
|  Trigger  |  Patient presses “User Setting” button.  |
|  Precondition  |  Logged in as patient and profile is stored  |
|  Postcondition  |  Any change in profile page will be saved.  |	
|  Basic Flow |  1. Patient presses “User Setting” button<br /> 2. Patient enters new email, and new phone number<br /> 3. Patient presses  “Save” button<br /> 4.The profile is updated with any changes made and the app returns to the patient’s Home page |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 Patient enters illegal-format email or phone number<br /> 2.2 profile fields are empty when presses “Save” button |
|  Includes  |  TODO  |



<h4 id="use-case-21">

|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.03.01  |
|  Name  |  Retrieve and view contact information  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Patient or care provider can retrieve and see the contact information of given username.   |
|  Trigger  |  view profiles button  |
|  Precondition  |  TODO  |
|  Postcondition  |  TODO  |	
|  Basic Flow |  TODO  |
|  Alternative Flow  |  TODO  |
|  Exception Flow  |  TODO  |
|  Includes  |  TODO  |



<h4 id="use-case-22">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 04.01.01  |
|  Name  |  Search by Keywords and Show Results  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Get all problems or records that have all the keywords specified  |
|  Trigger  |  User presses the “Search” Button  |
|  Precondition  |  Some keywords are typed in the search box and search type is selected “Keyword”  |
|  Postcondition  |  All problems or records that contain the keywords situated in the search box will be shown to the user in a list.  |	
|  Basic Flow |  1. User presses the “Search” button in the Home page<br /> 2. Some keywords are typed in the search box and search type is selected “Keyword”<br /> 3. User presses the “Search” button in the search page<br /> 4. All problems or records that contain the keywords situated in the search box will be shown to the user in a list.<br />5. User presses “Back” button and starts a new search |
|  Alternative Flow  |    |
|  Exception Flow  |    |
|  Includes  |  TODO  |



<h4 id="use-case-23">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 04.02.01  |
|  Name  |  Search by Geo-location and Show Results  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Get all problems or records that have all the keywords specified  |
|  Trigger  |  User presses the “Search” Button  |
|  Precondition  |  Some keywords are typed in the search box and search type is selected “Geo-Loc”  |
|  Postcondition  |  All problems or records that contain the keywords situated in the search box will be shown to the user in a list.  |	
|  Basic Flow |  1. User presses the “Search” button in the Home page<br /> 2. Some keywords are typed in the search box and search type is selected “Geo-Loc”<br /> 3. User presses the “Search” button in the search page<br /> 4. All problems or records that contain the keywords situated in the search box will be shown to the user in a list.<br />5. User presses “Back” button and starts a new search |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 User enters a set of keywords that don’t include a geo-location and then select “Geo-Loc”  |
|  Includes  |  TODO  |



<h4 id="use-case-24">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 04.02.01  |
|  Name  |  Search by Keywords and Show Results  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Get all problems or records that have all the keywords specified  |
|  Trigger  |  User presses the “Search” Button  |
|  Precondition  |  Some keywords are typed in the search box and search type is selected “Body-Loc”  |
|  Postcondition  |  All problems or records that contain the keywords situated in the search box will be shown to the user in a list.  |	
|  Basic Flow |  1. User presses the “Search” button in the Home page<br /> 2. Some keywords are typed in the search box and search type is selected “Body-Loc”<br /> 3. User presses the “Search” button in the search page<br /> 4. All problems or records that contain the keywords situated in the search box will be shown to the user in a list.<br />5. User presses “Back” button and starts a new search |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 User enters a set of keywords that don’t include a geo-location and then select “Body-Loc”  |
|  Includes  |  TODO  |



<h4 id="use-case-25">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 06.01.01  |
|  Name  |  View the list of patients  |
|  Participation Actors| Care provider  |
|  Goal  |  Care provider can view a list of patients he is assigned to. |
|  Trigger  |  User presses the “View Patients” button  |
|  Precondition  |  User logged in as a care provider.  |
|  Postcondition  |  A list of patients will be shown.  |	
|  Basic Flow |  1. User presses the “View Patients” button in Home page<br /> 2. A list of patients will be shown.  |
|  Alternative Flow  |  d  |
|  Exception Flow  |  2.1 There is no patient assigned to user  |
|  Includes  |  US 07.01.02  |



<h4 id="use-case-26">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.01  |
|  Name  | Add patients |
|  Participation Actors| Care provider  |
|  Goal  |  Care provider can add more patients. |
|  Trigger  |  User presses the “Add Patients” button  |
|  Precondition  |  User logged in as a care provider.  |
|  Postcondition  |  A new patient is added every time |	
|  Basic Flow |  1. User presses the “Add Patients” button in the Home page<br /> 2. User enters the new patient’s patientID<br /> 3. User presses the “Add” button in Add page  |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 The entered patientID does not exist |
|  Includes  |  TODO  |



<h4 id="use-case-27">

|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.02  |
|  Name  |  Browse patients problems  |
|  Participation Actors| Care provider  |
|  Goal  |  Care provider can browse patients problems. |
|  Trigger  |  User selects a curtain patient from patients list |
|  Precondition  |  Care provider enters the list of patients.  |
|  Postcondition  |  A list of the selected patient’s problems will be shown.  |	
|  Basic Flow |  1. User selects a certain patients in patients list page<br /> 2. A list of the selected patient’s problems will be shown.  |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 The selected patient has no problem uploaded. |
|  Includes  |  US 06.01.01  |



<h4 id="use-case-28">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.01  |
| Name |  Add Comment  |
| Participating Actors |  Care Provider  |
| Goal |  Add comment records to patients' problems.  |
| Trigger |  Care Provider presses “Add comment” button.  |
| Precondition |  1. Logged in as a Care Provider. <br /> 2. Patient has a medical problem already.  |
| Postcondition |  New comment is added by Care Provider.  |
| Basic flow |  1. User presses “Add comment” button. <br /> 2. System prompts user for title and comment. <br /> 3. User enters title of max 30 characters and a comment. <br /> 4. User presses “+” button to add more comments. <br /> 5. User presses “Save” button and system back to the problem details page.  |
|  Alternative Flow  |     |
|  Exception Flow  |  4.1 User presses “+” button to add new one without save current edition. <br /> 5.1 Any of the title or comment fields are empty.  |
|  Includes  |  Use case 2, Use case 3  |



<h4 id="use-case-29">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 08.01.01  |
|  Name  |  Offline work  |
|  Participation Actors|  Patient  |
|  Goal  | User can add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.  |
|  Trigger  |  TODO  |
|  Precondition  |  1. User already logged in as a patient. <br /> 2. The network is offline state.  |
|  Postcondition  |  All edition on problems and records which are saved locally will be upload to the database once the network is online state.  |	
|  Basic Flow |  1. System prompts user that the network is offline. <br /> 2. User adds or edits problems and records offline. 3. System saves new data locally. <br /> 4. Once connected to the Intenet, system updates database.  |
|  Alternative Flow  |  TODO  |
|  Exception Flow  |  2.1 User logged out as a patient when offline.  |
|  Includes  |  Use Case 1, Use Case 5, Use Case 7, Use Case 9, Use Case 10, US 02.05.01, US 02.06.01, US 02.07.01, US 02.08.01  |



<h4 id="use-case-30">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 09.01.01 |
| Name | Optionally attach photographs to a record|
| Participating Actors | Patient |
| Goal | A record can be no longer attach more than 10 photographs|
| Trigger | When editing or adding a record the patient selects the “plus photograph” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. Patient is available to take a picture.|
| Postcondition | One photographs attach to a record. |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. Patient selects circle in the center of the screen to take a photograph, then save button appear <br /> 3. Patient selects “save” button <br /> 4. The new photograph is added to the record.|
| Alternative flow | 2.1. Patient selects “back to record” button or android back button without selecting “save” <br /> 2.2 Dialog box asks patient “Save this picture?” and gives the options “Yes” and “No” <br /> 2.3 App returns to the related record, with no changes present if the patient selected “No” or add a new photo attach to the related record if the patient selected “Yes” <br />|
| Exception Flow |1.1 Patient select “back button” or android back button without taking a picture <br /> |
| Related | [Use Case 7](#use-case-7)|



<h4 id="use-case-31">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 09.01.02 |
| Name | Maximum number of photographs attached to a record|
| Participating Actors | Patient |
| Goal | Patient can optionally attach one or more photographs as further viewable details to a record.|
| Trigger | Patient tries to attach one more photograph to the record by selecting the “plus photograph” button. |
| Precondition | At least one record exists. Patient is adding one more photograph to the record.There are 10 photographes attached already |
| Postcondition | Number of photograph attached no more than 10  |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. Toast message will inform the patient that the maximum number of photographs is 10|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7), [Use Case 30](#use-case-30)|



<h4 id="use-case-32">
 
| Type          | Description  | 
| ------------- |-------------|
| ID | 09.02.01 |
| Name | View attached photograph for a record|
| Participating Actors | Patient or care provider|
| Goal | Patient or care provider can view photograph for a record|
| Trigger | When editing or adding a record the patient selects the “view photograph” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. There is at least one photograph attached|
| Postcondition | Every photograph attached to the record can be viewed |
| Basic flow | 1. Patient or care provider selects “view photograph” button from record screen <br /> 2. photographs attached to the record shown <br /> 3. Patient or care provider can scroll to see previous and following photograph |
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7)|



<h4 id="use-case-33">

| Type          | Description   | 
| ------------- |-------------|
| ID | 09.03.01 |
| Name | Maximum size of photograph|
| Participating Actors | Sys admin |
| Goal | A photograph can be no longer bigger than 65536 bytes in size|
| Trigger | After a patient taking a photograph and select save button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. Patient is already took a picture.|
| Postcondition | Oversized new photograph is not attached to the record |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. Patient selects circle in the center of the screen to take a photograph, then save button appear <br /> 3. Patient selects “save” button <br /> 4. A toast shown, tell the patient that the photograph is oversized and let patient retake the photo.|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7), [Use Case 30](#use-case-30)|



<h4 id="use-case-34">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 10.01.01 |
| Name | Specify a geo location|
| Participating Actors | Patient |
| Goal | Patient can specify a geo location on a map of a record|
| Trigger | When editing or adding a record the patient select the “geo location” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record.|
| Postcondition | A geo location has been specified. |
| Basic flow | 1. Patient selects “geo location” button from record screen <br /> 2. Patient selects a geo location from the map <br /> 3. Patient selects “save” button <br /> 4. The new geo location is added to the record.|
| Alternative flow | |
| Exception Flow |2.1 Patient select “back button” or android back button without selecting a location <br /> 3.1 Patient select “save” button without selecting a location, then the default location has been saved|
| Related | |
