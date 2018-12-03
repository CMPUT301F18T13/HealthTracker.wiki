[Use Case 1: US 01.01.01](#use-case-1) Record Problem  
[Use Case 2: US 01.01.02](#use-case-2) Max Problem Title Length  
[Use Case 3: US 01.01.03](#use-case-3) Max Problem Description Length  
[Use Case 4: US 01.02.01](#use-case-4) Patient Views Problems  
[Use Case 5: US 01.03.01](#use-case-5) Edit Problem  
[Use Case 6: US 01.04.01](#use-case-6) Delete Problem  
[Use Case 7: US 01.05.01 and US 2.02.01](#use-case-7) Add Record  
[Use Case 8: US 02.01.01](#use-case-8) View Records  
[Use Case 9: US 02.03.01](#use-case-9) Add a Geo-location to a Record  
[Use Case 10: US 02.04.01](#use-case-10) Add a title and comment to a record  
[Use Case 11: US 02.05.01](#use-case-11) Add a photo to a record  
[Use Case 12: US 02.06.01](#use-case-12) Add comment records to a problem   
[Use Case 13: US 02.08.01](#use-case-13) Notify user to take consistent photos  
[Use Case 14: US 02.09.01](#use-case-14) Slide show the photo records of a problem  
[Use Case 15: US 02.010.01](#use-case-15) Create a profile  
[Use Case 16: US 03.01.01 & 03.01.02 & 03.01.03](#use-case-16) Add a Body Location to a Record  
[Use Case 17: US 03.02.01](#use-case-17) Edit the contact information  
[Use Case 18: US 03.03.01](#use-case-18) Retrieve and view contact information   
[Use Case 19: US 03.04.01](#use-case-19) Deny password usage  
[Use Case 20: US 03.05.01](#use-case-20) Multi-device profile usage  
[Use Case 21: US 03.06.01](#use-case-21) Share profile code with CareProvider  
[Use Case 22: US 03.07.01](#use-case-22) Share profile code with myself  
[Use Case 23: US 04.01.01 and US 04.02.01 and US 04.02.01](#use-case-23) Search by Keywords and Show Results  
[Use Case 24: US 06.01.01](#use-case-24) View the list of patients  
[Use Case 25: US 07.01.01](#use-case-25) Add  patients  
[Use Case 26: US 07.01.02](#use-case-26) Browse patients problems  
[Use Case 27: US 07.01.03 and US 02.07.01](#use-case-27) Add Comment to problems  
[Use Case 28: US 08.01.01](#use-case-28) Offline working  
[Use Case 29: US 09.01.01](#use-case-29) Optionally attach photographs to a record  
[Use Case 30: US 09.01.02](#use-case-30) Maximum number of photographs attached to a record  
[Use Case 31: US 09.02.01](#use-case-31) View attached photograph for a record  
[Use Case 32: US 09.03.01](#use-case-32) Maximum size of photograph  
[Use Case 33: US 10.01.01](#use-case-33) Specify a geolocation  
[Use Case 34: US 10.02.01](#use-case-34) View geolocation  
[Use Case 35: US 10.03.01](#use-case-35) Geolocations map  
[Use Case 36: US 11.01.01](#use-case-36) Upload front and back body location photos  
[Use Case 37: US 11.02.01](#use-case-37) Add point location to body photo and save as body location   
[Use Case 38: US 11.03.01](#use-case-38) More body location pictures   
[Use Case 39: US 11.04.01](#use-case-39) Body location indicator points  
[Use Case 40: US 11.05.01](#use-case-40) Choose available body location for photo  
[Use Case 41: US 11.06.01](#use-case-41) Add body location photo  
[Use Case 42: US 11.07.01](#use-case-42) Remove body location photo  
[Use Case 43: US 11.08.01](#use-case-43) Label body location photo  
[Use Case 44: US 11.09.01](#use-case-44) Store body-location photos locally  
[Use Case 45: US 12.01.01](#use-case-45) Restrict app online usage to Free/Libre Open Source Software  
 

 
 
 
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
| Basic flow |  1. User selects “add problem” button <br /> 2. System shows user the edit/add problem screen <br /> 3. User enters title of max 30 characters, starting date, and description of max 300 characters <br /> 4. System shows user entered information on screen <br /> 5. User selects “save” button <br /> 6. System saves the new problem in a database|
| Alternative flow | 2.1 User selects “home” button or android back button without selecting “save”  <br /> 2.2 System prompts user with a dialog box which asks patient “Save changes to this problem?” and gives the options “Yes” and “No” <br /> 2.3 User selects "Yes" or "No" 2.4 System returns to home screen, without saving the problem if the patient selected “No” or saves the problem then returns to home screen if the patient selected “Yes”|
| Exception Flow | 2.3.1 User selects “Yes” when any of the title, date, or description fields are empty or invalid <br /> 2.3.2 System displays error  message <br /> 2.3.3 Return to step 2 <br /> 3.1 Any of the title, date, or description fields are empty or invalid <br /> 3.2 System displays error message <br /> 3.3 Return to step 2|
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
| Basic flow |  1. System shows hint in text box which tells patient “Enter Title (Max 30 characters)” <br /> 2. Patient attempts to enter  31st character. <br /> 3. System does not register keyboard input |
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
| Basic flow |  1. System shows hint in text box which tells patient “Enter Description (Max 300 characters)” <br /> 2. Patient attempts to enter 301st character. <br /> 3. System does not register keyboard input |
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
| Trigger |Patient selects “View Problems” button. |
| Precondition | Logged in as a patient. Patient has added at least one problem. |
| Postcondition | A scrollable list of all of the problems that the patient has added appears on the screen. |
| Basic flow |  1. Patient adds any number of problems <br /> 2. Patient selects “View Problems” button <br /> 3. System goes to to a new activity which shows a scroll-able list of their problems. The title, date, and number of records for each problem are displayed in the list|
| Alternative flow | |
| Exception Flow | 2.1 Patient selects “View Problems” button when no problems are stored <br /> 2.2 System shows a toast message which tells patient “No problems to view” and the app stays on the current activity with no change on the screen|
| Related | [Use Case 1](#use-case-1)|
 
 

<h4 id="use-case-5">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.03.01 |
| Name |Edit Problem |
| Participating Actors | Patient |
| Goal | Patient can edit the details of any of their problems. |
| Trigger |Patient selects "edit" button from problem view screen. |
| Precondition | Logged in as a patient. At least one problem is stored. |
| Postcondition | Any number of details (i.e. title, date or records) of a problem have been changed. |
| Basic flow |  1. Patient adds any number of problems <br /> 2. Patient selects “View Problems” button <br /> 3. System shows the user a list of their problems <br /> 4. Patient selects any problem from the problem list <br /> 5. System goes to view problem screen where all of the details of this particular problem are shown. An "edit" button will appear on this screen <br /> 5. Patient selects “edit” button <br /> 6. System takes patient to edit problem screen <br /> 7. Patient makes changes to details in new activity <br /> 8. Patient selects “save” button <br /> 9. System saves the problem with the new changes and the app returns to problem list screen  |
| Alternative flow | 6.1. Patient selects “Problem View” button or android back button without selecting “save” <br /> 6.2 System opens a dialog box which asks the patient “Save changes to this problem?” and gives the options “Yes” and “No” <br /> 6.3 Patient selects "Yes" or "No" <br /> 6.4 System returns to problem view screen, with the problem unchanged if the patient selected “No” or with the updated problem if the patient selected “Yes”|
| Exception Flow |6.3.1 Patient selects “Yes” when any of the title, date, or description fields are empty or invalid <br /> 6.3.2 System displays error  message <br /> 6.3.3 Return to step 6|
| Related | [Use Case 1](#use-case-1),  [Use Case 4](#use-case-4)|
 
 
<h4 id="use-case-6">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 01.04.01 |
| Name |Delete Problem |
| Participating Actors | Patient |
| Goal | Patient can delete any of their problems. |
| Trigger |Patient navigates to the edit screen for a particular problem, then selects the “delete” option. |
| Precondition | Logged in as a patient. At least one problem is stored. |
| Postcondition | A selected problem has been permanently deleted. The problem no longer appears in the problem list. |
| Basic flow |  1. Patient adds any number of problems <br />2. System adds the problems to the problem list <br /> 3. Patient selects “View Problems” button <br /> 4. System shows list of patient's problems <br /> 5. Patient selects any problem from the problem list <br /> 6. System opens view individual problem screen <br /> 7. Patient selects “edit” button <br /> 8. System opens edit problem screen <br /> 9. Patient selects "delete" button <br /> 10. System permanently deletes the problem|
| Alternative flow ||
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
| Basic flow | 1. Patient selects “add record” button <br /> 2. System goes to add/edit record screen <br /> 3. Patient adds 1 or more details to the record <br /> 4. Patient selects “save” button <br /> 5. System saves the record in a database. The new record is associated to the problem. The number of records shown for the problem in the problem list will update. The new record will appear in the edit problem screen for the problem that is being added or edited.|
| Alternative flow | 2.1. Patient selects “back to problem” button or android back button without selecting “save” <br /> 2.2 System opens a dialog box which asks the patient “Save this record?” and gives the options “Yes” and “No” <br /> 2.3 System returns to the related problem, with no changes present if the patient selected “No” or with the the updated record present if the patient selected “Yes” <br />|
| Exception Flow |3.1 Patient selects “save” without adding at least 1 detail to the record <br /> 3.2 System opens a toast message which will inform the patient that they must add at least 1 detail before saving the record. No change appears on screen <br /> 2.3.1 Patient selects “Yes” without having added at least 1 detail to the record <br /> 2.3.2 System opens a toast message which will inform the patient that they must add at least 1 detail before saving the record. Dialog box disappears. No further change appears on screen|
| Related | [Use Case 1](#use-case-1),  [Use Case 5](#use-case-5)|
 
 
<h4 id="use-case-8">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 02.01.01 |
| Name | View Records |
| Participating Actors | Patient, Care provider |
| Goal | Patient and care provider can view all of the details of every record associated with a particular problem. |
| Trigger | Patient selects a record from the record list in the view problem screen. |
| Precondition |The patient or care provider is viewing an individual problem.|
| Postcondition |The patient or care provider can view all of the record details associated with a particular problem. |
| Basic flow | 1. System shows a scroll-able list of records on the problem screen <br /> 2. User selects any record from the list <br /> 3. System goes to a record screen which will show the details for that record|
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
| Basic flow | 1. Patient selects “geo-location” button from record screen <br /> 2. System goes to geo-location which shows and interactive gps map and address bar <br /> 2. Patient drags a pin onto the 0gps map to indicate geo-location or enters an address into address field <br /> 3. Patient selects “save” button <br /> 4. System adds the new geo-location to the record. A map showing the chosen geo-location will appear on the record screen|
| Alternative flow | 3.1. Patient selects “back to record” button or android back button without selecting “save” <br /> 3.2 System opens a dialog box which asks patient “Save this geo-location?” and gives the options “Yes” and “No” <br /> 3.3 System returns to the related record, with no changes present if the patient selected “No” or with the the updated geo-location present if the patient selected “Yes” <br />|
| Exception Flow |1.1 Patient selects “save” button without choosing a geo-location <br /> 1.2 System opens a toast message which informs the patient that they must choose a geo-location before saving. No further changes on screen <br /> 3.3.1 Patient selects “Yes” without having chosen a geo-location <br /> 3.3.2 System opens a toast message which informs the patient that they must choose a geo-location before saving. Dialog box disappears. No further changes on screen |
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
| Basic flow | 1. Patient selects “body location” button from record screen <br /> 2. System goes to choose/add body photo screen <br /> 3.  Patient selects a body part from drop down list <br /> 4. System opens new screen with the body part photo and an add pin button 5. Patient selects add pin button then selects location on body part to place pin <br /> 5. System shows pin on the body photo <br /> 6. User selects save button <br /> 7. System saves body location photo in database <br />
| Alternative flow | 2.1 Patient has not uploaded a body photo which shows the problem area <br /> 2.2 Patient selects add body photo button <br /> 2.3 System prompts user to enter which which body part the photo is of <br /> 2.4 User enters body part name and selects "ok" <br /> 2.5 System prompts user to choose photo or take new photo <br /> 2.6 User selects existing photo or takes a new photo <br /> 2.7 System saves body location in database <br /> 2.8 Go to step 3 <br /> 5.1. Patient selects “back to record” button or android back button without selecting “save” <br /> 5.2 System opens a dialog box which asks patient “Save this body location?” and gives the options “Yes” and “No” <br /> 5.3 System returns to the related record, with no changes present if the patient selected “No” or with the the updated body location present if the patient selected “Yes” <br />|
| Exception Flow | |
| Related | [Use Case 7](#use-case-7),  [Use Case 8](#use-case-8)|


<h4 id="use-case-11">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 02.05.01 |
|  Name  | Add a title and comment to a record |
|  Participation Actors |  Patient  |
|  Goal  | Patient can add a title and a comment |
|  Trigger  | When adding or editing a record, the patient selects the “title” and “comment” input box  |
|  Precondition  | At least one problem exists. Patient is adding or editing a specific record. |
|  Postcondition  |  The newly added or selected record has a new title and comment |	
|  Basic Flow | 1. System provides space for the patient to fill in a title and comment. <br /> 2. Patient enters a title in the “title” input box, then enters a comment in the “comment” input box <br /> 3. Patient selects “ save” button <br /> 4. System notifies the patient that the newly added title and comment is saved  |
|  Alternative Flow  | |
| Exception | |
| Related | [Use Case 7](#use-case-7),  [Use Case 8](#use-case-8)|
 
 
<h4 id="use-case-12">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 02.06.01 |
|  Name  | Add a photo to a record |
|  Participation Actors |  Patient  |
|  Goal  | Patient can add a photo |
|  Trigger  | When adding or editing a record, the patient selects “add a photo” option  |
|  Precondition  | At least one problem exists. Patient is adding or editing a specific record. |
|  Postcondition  |  The newly added or selected record has a new title and comment |	
|  Basic Flow | 1. System gives user the option to choose a photo <br /> 2. User has two options, one for taking a photo, the other for choosing a photo from the local file/photo album. <br /> 3. If user chose the first option, system would open the camera. If user chose the second option, system would direct user to the album. <br /> 4.User either takes a photo or selects a photo, and then selects “Upload” button <br /> 5. System saves the picture and brings user back to the record screen. <br /> |
|  Alternative Flow  | |
| Exception | Photo Too Big Exception:<br /> 4. User either takes a photo or selects a photo, and then selects “upload” button <br /> 4.1 System informs the user that the picture uploaded is too big and is not under 65536 bytes <br /> 4.2 User is allowed to select another picture and goes back to step 1 of the basic flow <br /> Too Many Photos Exception:<br /> 4.1 System informs user the number of photo that can be added to a problem has reached maximum <br /> 4.2 System brings user back to the record screen <br />|
| Related | [Use Case 7](#use-case-7),  [Use Case 8](#use-case-8)|

 
 
<h4 id="use-case-13">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 02.08.01 |
|  Name  | Record a timestamp |
|  Participation Actors | Patient  |
|  Goal | A timestamp is added for a record |
|  Trigger  | When adding or editing a record, user presses "Save" button|
|  Precondition | At least a problem exists. Patient is adding or editing a specific record.|
|  Postcondition  | The timestamp is saved for the record. |	
|  Basic Flow |1. User presses "Save" <br /> 2. System gets current time <br /> 3. System saves the timestamp associated with the record.|
|  Alternative Flow  | |
| Exception | |
| Related | |
 
 
<h4 id="use-case-14">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 02.09.01 |
|  Name  | Notify user to take consistent photos |
|  Participation Actors | Patient |
|  Goal | User is notified to take photos consistently at time specified by themselves |
|  Trigger | User turn notifications on |
|  Precondition  | At least a problem exists.|
|  Postcondition  | Notifications are all set for the problem |	
|  Basic Flow |1. User turn notifications on for a specific problem <br /> 2. System displays a “add notification” button and all other previously added notification time <br /> 3. User selects “add notification” button <br /> 4. System brings user to a new screen and provides space for user to fill in - start date, time, repeat <br /> 5.User selects “save” button <br /> 6. System saves the notification preference and displays the timestamp of the next notification <br /> |
|  Alternative Flow  |User cancels notification: <br />4.1 User selects “home” button or android back button without selecting “save”  <br /> 4.2 System prompts user with a dialog box which asks patient “Save changes to this problem?” and gives the options “Yes” and “No” <br /> 4.3 User selects "Yes" or "No" 4.4 System returns to problem screen, without saving the notification if the patient selected “No” or saves the notification then returns to problem screen if the patient selected “Yes" <br /> User deletes a specific notification time: <br /> 2. System displays a “add notification” button and all other previously added notification time <br />  2.1 User taps a specific notification time <br /> 2.2 System brings user to notification edit screen <br /> 2.3 User selects the “ Delete” button <br /> 2.4 System brings user back to problem screen and displays the updated notifications <br /> User turns off notification: <br /> 1. User turn notifications off for a specific problem <br /> 2. System hides the “add notification” button and all other previously added notification time|
| Exception |  |
| Related | |
 
 
 
 
<h4 id="use-case-15">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 02.10.01 |
|  Name  | Slide show the photo records of a problem |
|  Participation Actors | Patient |
|  Goal  | A full-size, high-resolution photo is displayed on the screen  |
|  Trigger  | Select the “photos” button on the top right corner of the edit problem screen |
|  Precondition  | At least a problem and a photo record exist |
|  Postcondition  | Photo record is displayed explicitly on the screen |	
|  Basic Flow |1. System displays a full-size, high-resolution photo on the screen, shadowing all other information <br /> 2. System displays all of the photos in chronological order. <br /> |
|  Alternative Flow  | |
| Exception | |
| Related | [Use Case 11](#use-case-11)|
 
 


<h4 id="use-case-16">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 03.01.01 & 03.01.02 & 03.01.03  |
|  Name  |  Create a profile  |
|  Participation Actors |  User  |
|  Goal  |  Profile created for the user with a unique id and contact information (phone and email) |
|  Trigger  |  User selects “Create Account”  |
|  Precondition  |  User has a user ID and contact information (phone and email) |
|  Postcondition  |  An account/profile is created for the user |	
|  Basic Flow |  1. System prompts the user to choose an identity (Patient or Care Taker)  <br /> 2. User selects an identity <br /> 3. System provides space for user to fill in - password, phone and email <br /> 4. User fills in  password, phone and email, and selects the button “ Save” <br /> 5. System assigns a unique user ID and notifies the user that the account/profile is created successfully and their assigned user ID <br /> 6. System directs user to the main menu with the user account already logged in |
|  Alternative Flow  ||
|  Exception Flow  | Invalid Input Exception: <br /> 4. User fills in - password, phone and email and selects the button “ Sign Up” <br /> 4.1 System highlights any essential fields that is blank or in wrong format <br /> 4.2 User goes back to step 4 <br />  |
| Related | [Use Case 17](#use-case-17) |




<h4 id="use-case-17">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 03.02.01  |
|  Name  |  Edit contact information  |
|  Participation Actors|  Patient  |
|  Goal  |  Users can edit their contact information in the profile page.  |
|  Trigger  |  User presses “User Setting” button.  |
|  Precondition  |  User already logged in as patient and profile was stored  |
|  Postcondition  |  Any change in profile page will be saved.  |	
|  Basic Flow |  1. User presses “User Setting” button. <br /> 2. System takes user to user settings screen <br /> 3. System prompts User for email and phone number. <br /> 4. User enters new email, and new phone number<br /> 5. User presses  “Save” button. <br /> 6.System updates database and returns to the patient’s Home page. |
|  Alternative Flow  |    |
|  Exception Flow  |  3.1 User input is illegal. <br /> 3.2 System prompts user for input email and phone number again. <br />  3.3 System returns to Step 2. <br /> 4.1 Any of the email or phone number fields are empty. <br /> 4.2 System prompts user to fill request field. <br /> 4.3 System returns to Step 2. |
|  Related  |    |
 
 
 
<h4 id="use-case-18">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.03.01  |
|  Name  |  Retrieve and view contact information  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Patient or care provider can retrieve and see the contact information of given username.   |
|  Trigger  |  User presses view users button.  |
|  Precondition  |  User is logged in and on the home screen.  |
|  Postcondition  |  User is shown a list of users in a list view and can select any user to view their contact information.  |	
|  Basic Flow |  1. User selects view users button in home screen <br /> 2. User is shown a list of users in the system <br /> 3. User selects any username displayed <br /> 4. Dialog box opens showing users contact information  |
|  Alternative Flow  |  |
|  Exception Flow  |  |
|  Related  |  |



<h4 id="use-case-19">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.04.01  |
|  Name  |  Deny password usage  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Users cannot use a password for their account   |
|  Precondition  |  User is at the login screen  |
|  Postcondition  |  User's cannot use a password |	



<h4 id="use-case-20">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.05.01  |
|  Name  |  Multi-device profile usage  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |   Allow users to access their app data for their HealthTracker profile on multiple or new devices.  |
|  Trigger  |  User logs into their account on a new device.  |
|  Precondition  |  User has an account with the HealthTracker app and they are logging into that account on a new device.  |
|  Postcondition  |  User gains access to all of their profile data on the new device.  |	
|  Basic Flow | 1. User opens app on a new device<br /> 2. System brings user to the login screen<br /> 3. User enters login information into text fields<br /> 4. User selects “Login” button <br /> 5. System loads user's data from the ElasticSearch database and user is brought to appropriate user home screen  |
|  Alternative Flow  | 2.1 User selects "Create Account" button <br /> 2.2 System brings user to the create account screen <br /> 4.1 User without an account attempts to login <br /> 4.2 System displays a "Invalid Account Credentials" message <br /> 4.3 User has the option to create a new account |
|  Exception Flow  | 4.1.1 User attempts to login while not connected to internet <br /> 4.1.2 System displays "No Internet Connection" message <br /> 4.1.3 User returns to step 3 <br /> 4.2.1 User doesn't fill in a login field and tries to login <br /> 4.2.2 System displays a "Field left blank" message <br /> 4.2.3 User returns to step 3 <br /> 4.3.1 User enters incorrect login info and tries to login <br /> 4.3.2 System displays a "Invalid Account Credentials" message <br /> 4.3.3 User returns to step 3  |
|  Related  | [Use Case 15](#use-case-15), [Use Case 21](#use-case-21), [Use Case 22](#use-case-22) |



<h4 id="use-case-21">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.06.01  |
|  Name  |  Share profile code with CareProvider  |
|  Participation Actors|  Patient  |
|  Goal  |  Share a code with a Care Provider that they can use to add a Patient's account.   |
|  Trigger  |    |
|  Precondition  |  Logged in as a CareProvider. Patient desires to share their account code with a Care Provider.  |
|  Postcondition  |  Care Provider add's the patient's account using the shared code. |	
|  Basic Flow | 1. CareProvider selects the "Add Patient" button in the CareProvider home screen<br /> 2. System brings brings CareProvider to the AddPatientView <br /> 3. CareProvider enters Patient's account code into text field<br /> 4. User selects “Add Patient” button <br /> 5. System loads the Patient's data connected to the entered account code from the ElasticSearch database and brings to CareProvider back to the CareProvider home screen  |
|  Alternative Flow  | 2.1 User selects the android back button <br /> 2.2 System brings CareProvider to the CareProvider screen <br /> 4.1 CareProvider entered incorrect or non-existing account code into the text field <br /> 4.2 System displays a "Invalid Account Code" alert dialogue <br /> 4.3 User selects "Ok" in the alert dialogue. <br /> 4.4 CareProvider returns to step 3. |
|  Exception Flow  | 4.1 CareProvider attempts to add account while not connected to internet <br /> 4.1.2 System displays "No Internet Connection" message <br /> 4.1.3 CareProvider returns to step 3 <br /> 4.2.1 CareProvider doesn't fill in the account code field and tries to login <br /> 4.2.2 System displays a "Invalid Account Code" alert dialogue <br /> 4.2.3 User returns to step 3 <br /> 4.3.1 User enters incorrect login info and tries to login <br /> 4.3.2 System displays a "Invalid Account Credentials" message <br /> 4.3.3 User selects "Ok" in the alert dialogue. 4.4.4 CareProvider returns to step 3.  |
|  Related  | |


<h4 id="use-case-22">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 03.07.01  |
|  Name  |  Share profile code with myself  |
|  Participation Actors|  Patient  |
|  Goal  |  Share a code with themselves so the patient can add their account on a new device and browse within it.   |
|  Trigger  |    |
|  Precondition  |  Patient desires to share their account code with themselves on a new device and is the login screen.  |
|  Postcondition  |  Patient adds their account onto the new device allowing them access to browse their account information. |	
|  Basic Flow | 1. Patient fills in the " " text field at the login screen <br /> 2. Patient selects the "Login" button. <br /> 3. System loads the Patient's data connected to the entered account code from the ElasticSearch database <br /> 4. System brings brings Patient to the Patient home screen   |
|  Alternative Flow  | 1.1 Patient fills in the "UserID" text field instead <br /> 1.2 If the user ID is correct the system will log the patient in, bringing the Patient to their home screen. |
|  Exception Flow  | 4.1 Patient attempts to login to their old account while not connected to internet <br /> 4.1.2 System displays "No Internet Connection" toast message <br /> 4.1.3 Patient returns to step 3 <br /> 4.2.1 Patient doesn't fill in the account code field and tries to login <br /> 4.2.2 System displays a "Invalid Account Code" toast message <br /> 4.2.3 Patient returns to step 3 <br /> 
|  Related  | [Use Case 20](#use-case-20) |
 
 
 
<h4 id="use-case-23">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 04.01.01 and US 04.02.01 and US 04.02.01  |
|  Name  |  Search by Keywords and Show Results  |
|  Participation Actors|  Patient or care provider  |
|  Goal  |  Get all problems or records that have all the keywords specified  |
|  Trigger  |  User presses the “Search” Button.  |
|  Precondition  |  Some keywords are typed in the search box and search type is selected “Keyword”, “Geo-Loc”, or “Body-Loc”  |
|  Postcondition  |  All problems or records that contain the keywords situated in the search box will be shown to the user in a list.  |	
|  Basic Flow |  1. User presses the “Search” button in the Home page<br /> 2. System prompts user for keywords and search type. <br />3. User input a set of keywords in the search box and search type is selected “Keyword”, “Geo-Loc”, or “Body-Loc”. <br /> 4. User presses the “Search” button in the search page <br /> 5. System filtrates all problems or records that contain the keywords and show results to the user in a list.<br />6. User presses “Back” button and starts a new search. |
|  Alternative Flow  |    |
|  Exception Flow  |  5.1 No match results are found.<br /> 5.2 System displays "no matches found" message. <br /> 5.3 System returns to Step 2.  |
|  Related  |  |
 
 
 
<h4 id="use-case-24">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 06.01.01  |
|  Name  |  View the list of patients  |
|  Participation Actors| Care provider  |
|  Goal  |  Care provider can view a list of patients he is assigned to. |
|  Trigger  |  User presses the “View Patients” button.  |
|  Precondition  |  User logged in as a care provider.  |
|  Postcondition  |  A list of patients will be shown.  |	
|  Basic Flow |  1. User presses the “View Patients” button in Home page. <br /> 2. System shows a list of patients.  |
|  Alternative Flow  |    |
|  Exception Flow  |  2.1 No patient assigned to user. 2.2 System displays "no patients found" message. <br /> 2.3 System returns to Home page.   |
|  Related  |  [Use Case 26](#use-case-26) |
 
 
 
<h4 id="use-case-25">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.01  |
|  Name  | Add patients |
|  Participation Actors| Care provider  |
|  Goal  |  User can add more patients. |
|  Trigger  |  User presses the “Add Patients” button.  |
|  Precondition  |  User logged in as a care provider.  |
|  Postcondition  |  A new patient is added every time. |	
|  Basic Flow |  1. User presses the “Add Patients” button in the Home page. <br /> 2. System prompts user for a patientID. <br /> 3. User inputs the new patient’s patientID. <br /> 3. User presses the “Add” button in Add page and system back to the Home page.  |
|  Alternative Flow  |    |
|  Exception Flow  |  3.1 The entered invalid patientID. <br /> 3.2 System displays "The Id is invalid" message. <br /> 3.3 System returns to Step 2.  |
|  Related  |   |
 
 
 
<h4 id="use-case-26">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.02  |
|  Name  |  Browse patients problems  |
|  Participation Actors| Care provider  |
|  Goal  |  User can browse patients problems. |
|  Trigger  |  User selects a certain patient from patients list |
|  Precondition  |  User is viewing the list of patients.  |
|  Postcondition  |  The details of the selected patient’s problems will be shown.  |	
|  Basic Flow |  1. User selects a certain patient in patients list page. <br /> 2. System shows the title, date, and number of records of the selected patient’s problems.  |
|  Alternative Flow  |   |
|  Exception Flow  |  2.1 The selected patient has no problem uploaded. <br /> 2.2 System displays "No problems and records found" message. <br /> 2.3 System returns to patients list page.  |
|  Related  |  [Use Case 24](#use-case-24)  |
 
 
 
<h4 id="use-case-27">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 07.01.03 and US 02.07.01  |
| Name |  Add Comment to problems |
| Participating Actors |  Care Provider  |
| Goal |  User can add comment records to patients' problems.  |
| Trigger |  User presses “Add comment” button.  |
| Precondition |  1. User logged in as a Care Provider. <br /> 2. User’s patient has a medical problem already.  |
| Postcondition |  New comment is added by User.  |
| Basic flow |  1. User presses “Add comment” button. <br /> 2. System prompts user for title and comment. <br /> 3. User enters a title of max 30 characters and a comment. <br /> 4. User presses “Save” button and system back to the problem details page.  |
|  Alternative Flow  |     |
|  Exception Flow  | 4.1 Any of the fields are empty. <br /> 4.2 System prompts user to fill request field. <br /> 4.3 System returns to Step 2.  |
|  Related  |  [Use Case 8](#use-case-8) |
 
 
 
<h4 id="use-case-28">
 
|   Type    |  Description   |
| -------- | -------- |
|  ID  |  US 08.01.01  |
|  Name  |  Offline work  |
|  Participation Actors|  Patient  |
|  Goal  | User can add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.  |
|  Trigger  |  Internet connection lost  |
|  Precondition  |  1. User already logged in as a patient. <br /> 2. The network is offline state.  |
|  Postcondition  |  All edition on problems and records which are saved locally will be upload to the database once the network is online state.  |	
|  Basic Flow |  1. System prompts user that the network is offline. <br /> 2. User adds or edits problems and records offline. 3. System saves new data locally. <br /> 4. Once connected to the Internet, system updates database.  |
|  Alternative Flow  |  |
|  Exception Flow  |  2.1 User logged out as a patient when offline. <br /> 2.2 System saves changes locally. <br /> 2.3 User logs in with same user ID that they were logged in with previously. <br /> 2.4 Systen uploads local changes to database. <br /> 2.2.1. User logs in with a different user ID than they previously used. <br /> 2.2.2 System warns user that their local changes will be overwritten. <br /> 2.2.3 User confirms "okay". <br /> 2.2.4 System overwrites local changes with the data for the new user ID|
|  Related  |  [Use Case 1](#use-case-1),  [Use Case 5](#use-case-5), [Use Case 7](#use-case-7),  [Use Case 9](#use-case-9), [Use Case 10](#use-case-10),  [Use Case 11](#use-case-11), [Use Case 12](#use-case-12),  [Use Case 13](#use-case-13), [Use Case 14](#use-case-14) |



<h4 id="use-case-29">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 09.01.01 |
| Name | Optionally attach photographs to a record|
| Participating Actors | Patient |
| Goal | A record can be no longer attach more than 10 photographs|
| Trigger | When editing or adding a record the patient selects the “plus photograph” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. Patient is available to take a picture.|
| Postcondition | One photograph attach to a record. |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. The system goes to a photo taking screen. <br /> 3. Patient selects circle in the center of the screen to take a photograph. <br /> 4. System opens a dialog box with the options "save photo" and "take photo again". <br /> 5. Patient selects “save” button <br /> 6. System saves the new photograph to the record.|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7)|



<h4 id="use-case-30">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 09.01.02 |
| Name | Maximum number of photographs attached to a record|
| Participating Actors | Patient |
| Goal | Patient can optionally attach one or more photographs as further viewable details to a record.|
| Trigger | Patient tries to attach one more photograph to the record by selecting the “plus photograph” button. |
| Precondition | At least one record exists. Patient is adding one more photograph to the record.There are 10 photographes attached already |
| Postcondition | Number of photograph attached no more than 10  |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. System opens a toast message that will inform the patient that the maximum number of photographs is 10|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7), [Use Case 29](#use-case-29)|



<h4 id="use-case-31">
 
| Type          | Description  | 
| ------------- |-------------|
| ID | 09.02.01 |
| Name | View attached photograph for a record|
| Participating Actors | Patient or care provider|
| Goal | Patient or care provider can view photograph for a record|
| Trigger | When viewing a record the user selects the “view photograph” button. |
| Precondition | User is viewing a record. There is at least one photograph attached|
| Postcondition | Every photograph attached to the record can be viewed |
| Basic flow | 1. Patient or care provider selects “view photograph” button from record screen <br /> 2. System shows the photographs attached to the record. <br /> 3. Patient or care provider can scroll to see previous and following photograph |
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7)|



<h4 id="use-case-32">

| Type          | Description   | 
| ------------- |-------------|
| ID | 09.03.01 |
| Name | Maximum size of photograph|
| Participating Actors | Sys admin |
| Goal | A photograph can be no longer bigger than 65536 bytes in size|
| Trigger | After a patient uploads a photo. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record. Patient is already took a picture.|
| Postcondition | Oversized new photograph is not attached to the record |
| Basic flow | 1. Patient selects “plus photograph” button from record screen <br /> 2. Patient selects "upload" button <br /> 3. System shows photographs that are available to upload <br /> 4. Patient selects a photo to upload that is larger than 65536 bytes. <br /> System opens a toast, telling the patient that the photograph is oversized and returns to step 2.|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 7](#use-case-7), [Use Case 29](#use-case-29)|



<h4 id="use-case-33">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 10.01.01 |
| Name | Specify a geolocation|
| Participating Actors | Patient |
| Goal | Patient can specify a geolocation on a map of a record|
| Trigger | When editing or adding a record the patient select the “geolocation” button. |
| Precondition | At least one problem exists. Patient is adding or editing a particular record.|
| Postcondition | A geolocation has been specified. |
| Basic flow | 1. Patient selects “geolocation” button from record screen <br /> 2. System shows the user a gps map to select a geo-location. <br /> 3. Patient selects a geolocation from the map <br /> 4. System shows the gps map with the chosen location. <br /> 5. Patient selects “save” button <br /> 6. System adds the new geolocation to the record.|
| Alternative flow | |
| Exception Flow |2.1 Patient select “back button” or android back button without selecting a location <br /> 3.1 Patient select “save” button without selecting a location, then the default location has been saved|
| Related | [Use Case 7](#use-case-7), [Use Case 8](#use-case-8)|



<h4 id="use-case-34">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 10.02.01 |
| Name | View geolocation |
| Participating Actors | Patient or care provider |
| Goal | Patient and care provider can view a geo location on a map of a record|
| Trigger | When viewing the record patient selects the “geolocation” button. When care provider view a record from a patient select the “view geolocation” button. |
| Precondition | At least one problem exists. Patient is viewing a particular record. Care provider is viewing a record from a patient. |
| Postcondition | A geolocation has been showed. |
| Basic flow | 1.1 Patient selects “geolocation” button from record screen <br /> 1.2 System shows a geo location saved before for the record. <br /> 2.1 The care provider selects “view geolocation” button from record screen.<br /> 2.2 System shows a geo location saved before for the record. |
| Alternative flow | |
| Exception Flow | 1.1.2 System opens a toast message which tells user that no geolocation is saved.|
| Related |  |
 
 

<h4 id="use-case-35">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 10.03.01 |
| Name | Geolocations map |
| Participating Actors | Patient or care provider |
| Goal | Patient and care provider can see a map of all records for a patient.|
| Trigger | When patient editing a problem select “show map” button. When care provider viewing a patient’s problem select “show map” button. |
| Precondition | At least one problem exists. The problem has at least one record with a geolocation specified.  Patient is editing a particular problem. Care provider is viewing a problem from a patient. |
| Postcondition | A map has all geolocation of all records has been showed. |
| Basic flow | 1.1 Patient selects “show map” button from menu screen <br /> 1.2 System shows a map has all geolocation saved of all records. <br /> 1.3 Patient selects “back” button <br /> 2.1 The care provider selects “view map” button from menu screen.<br /> 2.2 System shows a list of the care provider's patients. <br /> 2.3 Care provider selects a patient from the list. <br /> 2.4 System shows a map that has all geolocation saved of all records of the patient. |
| Alternative flow | |
| Exception Flow | 1.1.1 There is no record bounds to the problem. <br />1.1.2 There is no geolocation specified of any records. <br /> 1.1.3 System opens a toast message which tells the user that there is no geolocation available <br /> 2.1.1 There is no record bounds to the problem. <br /> 2.1.2 There is no geolocation specified of any records. 2.1.3 System opens a toast message which tells the user that there is no geolocation available |
| Related |  [Use Case 1](#use-case-1) |




<h4 id="use-case-36">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 11.01.01 |
| Name | Upload a body location photo |
| Participating Actors | Patient |
| Goal | Patient can upload front and back or additional body location photos. |
| Trigger | When patient adding or editing a record they select "body location". |
| Precondition | At least one problem exists. Patient is editing or adding a record. |
| Postcondition | A body location photo has been added to the record. |
| Basic flow | 1. Patient selects “body location” button from edit record screen <br /> 2. System opens a screen with a drop down list of body parts. <br /> 3. Patient select “add body photo” button. <br /> 4. The system prompts the patient to enter the name of the body part they are photographing <br /> 5. Patient enters a body part <br /> 6. System asks user to take photo or upload exisiting photo <br /> 7. Patient selects take photo. <br /> 8. System goes to photo taking screen <br /> 9. Patient takes a photo. <br /> 10. System propmts patient to save photo or take another photo. <br /> 11. Patient saves the photo. <br /> 12. System saves photo. |
| Alternative flow | 6.1 Patient selects upload photo. <br /> 6.2 System shows user a list of photos that are available to be uploaded. <br /> 6.3 User selects a photo to upload. <br /> 6.4 System saves this photo as a body location photo.|
| Exception Flow |  |
| Related | [Use Case 1](#use-case-1), [Use Case 37](#use-case-37) |
 
 
 
 
 
<h4 id="use-case-37">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 11.02.01 |
| Name | Add point location to body photo and save as body location |
| Participating Actors | Patient |
| Goal | Save a body location which will be a reference to a body photo and point location on that photo. |
| Trigger | Patient selects "add body location" button from edit or add record screen.|
| Precondition | At least one problem exists. Patient is adding or edditing a record.|
| Postcondition | A new body location is saved to a record. |
| Basic flow | 1. User selects "add body location" in edit/add record screen. <br /> 2. System goes to choose body part screen. A drop down list of body parts and an add body photo button will appear here. <br /> 3. User selects a body part from drop down list. <br /> 4. System shows the chosen body part in the add point location screen. <br /> 5. User selects "add pin" button. <br /> 6. System prompts user to select a point on the picture to mark. <br /> 7. User seelcts a point on the photo. <br /> 8. System shows point location on photo. <br /> 9. User selects save button <br /> 10. System saves body location to record.|
| Exception Flow | |
| Related | [Use Case 36](#use-case-36)|
 
 
 
 
<h4 id="use-case-38">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 11.03.01 |
| Name | More body location pictures |
| Participating Actors | Patient |
| Goal | Patient can upload more than one body location photos. |
| Trigger | When patient adding or editing  a record select “body part” in body location. |
| Precondition | At least one problem exists. Patient is adding a body location. |
| Postcondition | More than one photo of body location photo has been added to the record. |
| Basic flow | 1. Patient saves a body location photo <br /> 2. System saves the body location to the record alongside the previously added body location. |
| Alternative flow ||
| Exception Flow | |
| Related | [Use Case 37](#use-case-37), [Use Case 36](#use-case-36) |
 
 
 
 

 
<h4 id="use-case-39">
 
| Type          | Description   | 
| ------------- |-------------|
| ID | 11.04.01 |
| Name | Body location indicator points |
| Participating Actors | Patient |
| Goal | When patient choose a body part in body location, patient can see one or more clear indicator of a point on a body location picture. |
| Trigger | When patient selects a body part in view record screen. |
| Precondition | At least one problem exists. Patient is viewing a record. |
| Postcondition | One or more point indicator of body part has shown |
| Basic flow | 1. Patient choose a body part from record screen <br /> 2. The system shows patient a body location picture with a point indicator of the chosen body part.|
| Alternative flow | |
| Exception Flow | |
| Related | [Use Case 1](#use-case-1), [Use Case 38](#use-case-38) |



<h4 id="use-case-40">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 11.05.01  |
|  Name  |  Choose available body location for photo  |
|  Participation Actors|  Patient  |
|  Goal  |  Choose an available    |
|  Trigger  |  Patient selects the spinner and enters a body location.  |
|  Precondition  |  Patient is at the choose body location screen and desires to choose a location.  |
|  Postcondition  | The choosen body location is documented to the record  |	
|  Basic Flow | 1. Patient selects the spinner and enters a body part <br /> 2. Patient selects the "Choose a bodylocation option" and selects their added location. <br /> 3. Patients selects the "save" button to save their choosen body location.  |
|  Alternative Flow  | 1. Patient selects the android back button at any time before saving. <br /> 2. System displays a warning dialogue informing patient their changes will be lost if the exit <br /> 3.1 Patient choose exit and system returns the patient to the add record activity view without saving changes <br /> 3.2.1 Patient chooses return 3.2.1 Alert dialogue closes, return to basic flow step patient was on.  |
|  Exception Flow  |  |
|  Related  | [Use Case 7](#use-case-7) |


<h4 id="use-case-41">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 11.06.01  |
|  Name  |  Add body location photo  |
|  Participation Actors|  Patient  |
|  Goal  |  Add a patient's taken or chosen body-location photo to both local and remote storage.   |
|  Trigger  |    |
|  Precondition  | Patient wants to add a body-location photo to a problem and they are in add body location screen.   |
|  Postcondition  | The selected body-location photo is added to both the local and remote storage sites.  |	
|  Basic Flow | 1. Patient selects the "Change body graphic" button <br /> 2. Patient selects the "Choose a bodylocation option" and selects their added location. <br /> 3. Patients selects the "save" button to save their choosen body location.   |
|  Alternative Flow  |  |
|  Exception Flow  |  |
|  Related  | [Use Case 40](#use-case-40), [Use Case 44](#use-case-44) |



<h4 id="use-case-42">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 11.07.01  |
|  Name  |  Remove body location photo  |
|  Participation Actors|  Patient  |
|  Goal  |  Delete a patient's stored body-location photo from both local and remote storage.   |
|  Trigger  |    |
|  Precondition  |  Patient has a body-location photo documented that they want to delete.  |
|  Postcondition  |  The selected body-location photo is deleted from both the local and remote storage sites. |	
|  Basic Flow |   |
|  Alternative Flow  |  |
|  Exception Flow  |  |
|  Related  | [Use Case 44](#use-case-44) |



<h4 id="use-case-43">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 11.08.01  |
|  Name  |  Label body-location photo  |
|  Participation Actors|  Patient  |
|  Goal  |  Attach a label to a body-location photo.  |
|  Trigger  |    |
|  Precondition  |  Patient is adding or editing a body location.  |
|  Postcondition  |  A body-location photo is labelled with the text input provided by the patient. |	
|  Basic Flow | 1. Patient adds a body part using the drop down spinner. <br /> 2. Patient selects "save". <br /> 3. System saves the photo and label.  |
|  Alternative Flow  |  |
|  Exception Flow  | 2.1 Patient selects save without setting a pin on the body location photo. <br /> 2.2 System prompts patient to select a body location. |
|  Related  |  |



<h4 id="use-case-44">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 11.09.01  |
|  Name  |  Store body-location photos   |
|  Participation Actors|  Patient  |
|  Goal  |  Store a patients's body-location photos both online and offline to provide fast universal access.   |
|  Trigger  |    |
|  Precondition  |  Patient has a body-location photo that they wish to store.  |
|  Postcondition  | System saves patient's body-location both locally and remotely.  |	
|  Basic Flow | 1. Patient selects "save" from add body location activity. <br /> 2. System saves body location remotely and locally. |
|  Alternative Flow  |  |
|  Exception Flow  | 1.1 Patient selects save without setting a pin on the body location photo or selecting a body part label. <br /> 1.2 System prompts patient to select a body location. |
|  Related  | [Use Case 30](#use-case-30), [Use Case 32](#use-case-32), [Use Case 36](#use-case-36), [Use Case 41](#use-case-41),[Use Case 42](#use-case-42) |



<h4 id="use-case-45">
 
|   Type   |   Description   |
| -------- | -------- |
|  ID  |  US 12.01.01  |
|  Name  |  Restrict app online usage to Free/Libre Open Source Software  |
|  Participation Actors|  Sys Admin  |
|  Goal  |  Restrict the app's online usage to Free/Libre Open Source Software.   |
|  Trigger  | System online activity is implemented.  |
|  Precondition  |  System is running.  |
|  Postcondition  | System is restricted to using the implemented Free/Libre Open Source Software.  |	
|  Basic Flow | 1. User creates a new problem, record, or account. <br /> 2. The new data is saved remotely using ElasticSearch.  |
|  Alternative Flow  | 1. User edits an existing problem, record, or account. <br /> 2. The new data is saved remotely using ElasticSearch and the old data is overwritten. |
|  Exception Flow  |  |
|  Related  |  |
 

