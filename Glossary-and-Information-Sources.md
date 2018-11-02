### The HealthTracker app helps Patients document their various medical conditions such as skin blemishes or areas of physical discomfort. Care Providers are able to monitor their patients problems and records as well as comment on these problems. We discussed the map view used by Uber while planning our app's ability to mark and show geographic locations.
***

Testing

### **Terms**

**Problem:**

  A problem is a skin or medical issue that the patient is experiencing. Patients are able to add and 
  view their own problems while a care provider is only able to view all their patient's problems, but not add new 
  problems. When a patient adds a new problem it will initially have a:
   1. Title: Entered by the user when they document a new medical issue.
   2. Date Started: Entered by the user upon user to document the date when the issue started
   3. Description: Entered by the user. Intended to contain the description of the medical issue the user is experiencing.
  
  Each of these 3 components is visible to both the patient and the care provider.

  Patient's can add many forms of records to their problem's. Care provider's can only add comment record's to a patient's 
  problem.

**Record:**

  A patient may add a record, consisting of several pieces of information, to a documented problem. A patient record 
  can consist of a:
   * Photo - Taken by the patient, an image of a skin issue. Records are limited to having a max of 10 photos and each photo must be under 65536 bytes in size.
   * Geographic Location - Created by the patient by dragging a pin onto a GPS map.
   * Body Location - A reference to a body photo (uploaded by the patient) and a point location on that photo.
   * Comment - A description for the record entered by the patient.
   * Title - Entered by the user to provide record with a title.
   * Timestamp - Entered by the user denoting the time the record may have been recorded or issue first noticed.

  A care provider may add only a comment record to their patient's problems. A Care Provider record can consist of a:
   * Comment - A comment entered by the Care Provider to be associated with a patient's particular problem.

  A patient may view all of their own problems records and their components. A care provider may view all of his patient's
  problem's records and all of the components of these records.

**Slide Show:**

 A slide show displays the users photographic records for a problem in chronological order via the user interacting with 
 the screen. This will allow the user to view progressive changes to their medical issues. Patient's can access the
 slide show by selecting a button in the problem view.

**Notification:**

 A notification reminds the patient to document their skin condition by taking a photographic record on a routinely basis.
 The patient can add notifications to a problem when they are in the problem view. 

**Body Map:**

 A photograph of a Patient's body part with health records mapped to specific point locations on the photograph. 
 Patient's can upload photogtaphs of different parts of their body then select a point on the photograph to record that body location as a part of a record. Care 
 providers may only view a patient's saved body locations in the patient's records.

**Geographic Map:**

 A map showing Patient documented geo-locations where a medical issue has been recorded. The geo-map has two modes:
   * Record Location - Allows user to see the view any geo location for a record, on a map.
   * Global Record Map - Allows user to see a map of all records, which have a location, for a patient.
 
 Patient's may add geo-locations locations and view these geo-locations in both modes. Care providers may only view a 
 patient's record's geo-locations in both modes.

**User:**

 An individual who uses the HealthTracker app and has an account. A user is either a:
  * Patient - A state where the user can create new problems and add records to these problems. 
  * Care Provider - A state where the user can view, comment on, and search their patient's problems. In this state
  the user can also manage their current patients.

 The user must either be in a Patient or Care Provider view when using the app. The different types of user views will be distinguishable by the red cross at the top left of the screen when in the care provider view. The actions and UI for each 
 user type is listed below. The user can switch views by logging into the appropriate type of account in the login screen.

 * **Patient View**: The app actions and UI associated with the Patient user state.

   **UI Views**
    * Patient Login View: The UI and fields visible to the patient when in the app's login screen
    * Patient Account View: The UI and fields visible when creating a new account or editing the accounts contact info.
    * Patient Home View: The UI shown in the home screen with several selectable buttons visible which launch activities.
    * Patient Add Problem View: The UI and fields shown the patient upon creating a new problem.
    * Patient Problem List View: A listview of the patient's documented problems.
    * Patient Edit Problem View: The UI and fields visible to the patient when editing a problems details.
    * Patient Problem View: The view showing a problems details.
    * Patient Add Record View: The UI and fields shown the patient upon creating a new record.
    * Patient Record View: The UI and fields shown to the patient when viewing a problem's records.
    * Patient Slideshow View: A view showing a record's photos in a selectable slideshow format.
    * Patient Body Map View: A view of a selectable body diagram for adding body location records.
    * Patient Notification View: The UI shown when adding or editing a problem's notification settings.
    * User Contact Info List View: A listview showing user ID's and their contact info.
    * User Photo View: A view showing a user choosen photo attached to a record.
    * User Search View: The UI and fields shown when adding keywords to search
    * User Search List View: The listview of search results from keywords specified in the Patient Search View
    * User Geo Location View: A map view where the user can either see a single geo-location of a record or view a map
                              with all of the patient's record's documented geo-locations
    * User Settings View: A view showing a patient's own editable contact information and a logout button.
    * Medical Resources View: A view showing likes to external medical resources.

   **Patient Actions**
    * Create Account: The button click in the "Patient Login View" to bring the patient to a "Patient Account View" where they can create a new account. 
    * Login: The button click in the "Patient Login View" to bring the patient to the "Patient Home View".
    * Add Problem: The button click in the "Patient Home view" to bring the patient to the "Patient Add Problem View" where they can add a new problem.
    * View Problems: The button click in the "Patient Home view" to bring the patient to the "Patient Problem List View" containing the patients documented problems in a list view format.
    * Edit Problem Details: The neutral button click in the alert dialog that appears on click of any problem in the "Patient Problem List View"
    * Delete Problem: The negative button click in the alert dialog that appears on click of any problem in the "Patient Problem List View"
    * Add Record to Problem: The button click in the "Patient Problem View" to add a record to a problem.
    * View Problem Records: Patient clicks on record in the "Patient Problem View" to view a problems records in "Patient Record View".
    * Add Notification: Button click in "Patient Problem View" that brings patients to the "Patient Notification View" so they can set notification alerts to a problem.
    * View Geo Location: Action item in the "Patient Problem View" that shows the patient the "User Geo Location View"
    * Search: Button click in the "Patient Home view" that brings user to "User Search View" where they can enter keywords to search and choose the search category. Upon completing their query users are shown the "User Search List View".
    * View Medical Resources: Button click in the "Patient Home view" that brings the patient to "Medical Resources View" where they are provided with clickable links to external resources.
    * Edit Contact Info: Button click in "Patient Home view" that brings the patient to the "User Settings view" where they can logout and edit their contact information.
    * Logout: Button click in the "User Settings view" which will log the user out of their account and bring them to the "Login view"

  * **Care Provider View**: The app actions and UI associated with the Care Provider user state.

    **UI Views**
    * Care Provider Home View: The UI shown in the home screen with several selectable buttons visible which launch 
                               activities.
    * Care Provider Problem List View: A listview of the Care Provider's patient's documented problems to browse.
    * Care Provider Problem View: The view showing a patient's problem's details.
    * Care Provider Patients View: Shows a list view of the patient's the care provider is assigned to
    * Care Provider Comment View: The UI and fields visible to the care provider when adding a comment record to a 
                                  patient's problem.
    * Care Provider Record View: The UI and fields shown to the Care Provider when viewing a problem's records.
    * User Photo View: A view showing a user choosen photo attached to a record.
    * User Contact Info List View: Shows a listview showing user ID's and their contact info.
    * User Search View: The UI and fields shown when adding keywords to search
    * User Search List View: The listview of search results from keywords specified in the Patient Search View
    * User Geo Location View: A map view where the user can either see a single geo-location of a record or 
    * User Settings View: A view showing a patient's own editable contact information and a logout button.

 
    **Care Provider Actions**
    * View Problem Records: Care provider selects item in the "Care Provider Problem View" that shows a problems records in the "Care Provider Record View".
    * Add New Comment: Button click in the "Care Provider Problem View" that allows a care provider to add a comment record to a patient's problem.
    * Search: Button click in the "Care Provider Home view" that brings user to "User Search View" where they can enter keywords to search and choose the search category. Upon completing their query users are shown the "User Search List View".
    * View Patients: Button click in the "Care Provider Home view" that shows the Care giver a list view of their assigned patients in "Care Provider Patients View".
    * Add Patient: Button click in the "Care Provider Home view" that adds a patient to the Care giver's assigned patients.
    * View Patients Problems: Button click in the "Care Provider Home view" that shows the "Care Provider Problem List View" containing the all the patient's, assigned to the Care Provider, documented problems in a list view format.
    * View Geo Location: User selects item in the "Care Provider Problem View" that shows the patient the "User Geo Location View"
    * Edit Contact Info: Button click in "Patient Home view" that brings the patient to the "User Settings view" where they can logout and edit their contact information.
    * Logout: Button click in the "User Settings view" which will log the user out of their account and bring them to the "Login view"

### **System Admin Actions**
* Restricts Photo Size to less than 65536 bytes

### **Wow Factor**
 * Password Protection: Patients and caregivers will have a password associated with their user ID that must be entered to log in. This is necessary to protect patients' confidential medical information.
 * User's are able to logout of their account from the user settings screen.
 * Patients can select links to external resources within the medical resources screen that will bring them to trusted websites where they can search for medical issues associated with their symptoms.



### **Medical Resources**
* [WebMD](https://www.webmd.com/)
* [Symptom Checker](https://symptomchecker.isabelhealthcare.com/suggest_diagnoses_advanced/landing_page)
* [Mayo Clinic](https://www.mayoclinic.org/symptom-checker/select-symptom/itt-20009075)


**Copyright (c) 2018 Tyler Watson, Chenlin Cao, Fei Yang, Ningbo Zhu, Michael Boisvert, Jori Romans**

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.