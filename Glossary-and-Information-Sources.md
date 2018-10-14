### The HealthTracker app helps users document their various medical conditions such as skin blemishes or areas of physical discomfort.
***

### **Terms**

**Problem:**

  A problem is a skin or medical issue that the patient is experiencing. Patients are able to add and 
  view their own problems while a care provider is only able to view all their patient's problems, but not add new 
  problems. When a patient adds a new problem it will initially have a:
   1. Title: Entered by the user when they document a new medical issue.
   2. Date Started: Entered by the user upon user's creation of a new note.
   3. Description: Entered by the user. Intended to contain the description of the medical issue the user is experiencing.
  
  Each of these 3 components is visible to both the patient and the care provider.

  Patient's can add many forms of records to their problem's. Care provider's can only add comment record's to a patient's 
  problem.

**Record:**

  A patient may add a record, consisting of several pieces of information, to a documented problem. A patient record 
  can consist of a:
   * Photo - Taken by the patient, an image of a skin issue. Records are limited to having a max of 10 photos and each  
             photo must be under 65536 bytes in size.
   * Geographic Location - Entered by the patient as a geographic location denoted in address form.
   * Body Location - Selected by the patient from a drop down list of possible body locations.
   * Comment - A description for the record entered by the patient.
   * Title - Entered by the user to provide record with a title.
   * Timestamp - Entered by the user denoting the time the record may have been recorded or issue first noticed.

  A care provider may add only a comment record to their patient's problems. A Care Provider record can consist of a:
   * Comment - A comment entered by the Care Provider to be associated with a patient's particular problem.

  A patient may view all of their own problems records and their components. A care provider may view all of his patient's
  problem's records and all of the components of these records.

**Slide Show:**

 A slide show displays the users photographic records for a problem in chronological order via the user clicking
 on the screen. This will allow the user to view progressive changes to their medical issues. Patient's can access the
 slide show by clicking a button in the p.

**Notification:**

 A notification reminds the patient to document their skin condition by taking a photographic record on a routinely basis.
 The patient can add notifications to a problem when they are in the problem view. 

**Body Map:**

 A visual display of a simple human body diagram with Patient health entries mapped to specific bodily locations. 
 Patient's can view the map of their body as well as click on certain body sections to record that body locations. Care 
 providers may only view a patients body map.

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

 The user must either be in a Patient or Care Provider view when using the app. -------------. The actions and UI for each 
 user type is listed below.

 * **Patient View**: The app actions and UI associated with the Patient user state.

   **UI Views**
    * Patient Login View: The UI visible to the patient when logging into their account.
    * Patient Account View: The UI visible when creating a new account or editing their accounts contact details.
    * Patient Home View: The UI shown containing 
    * Patient Add Problem View: The UI 
    * Patient Problem List View:
    * Patient Edit Problem View:
    * Patient Problem View:
    * Patient Notification View: The UI shown 
    * Patient Search List View:
    * Patient Body Map View: A view of a body diagram 
    * user Geo Location View: A map view where the user can either see a single geo-location of a record or 
    * User Profile Info View: A view showing a patient's contact information.

   **Patient Actions**
    * Create Account
    * Login
    * Add Problem
    * View Problems
    * Edit Problem Details
    * Delete Problem
    * Add Record to Problem
    * View Problem Records
    * Manage Notifications
    * View Geo Location
    * Get User Contact Information
    * Search

  * Care Provider View: The app actions and UI associated with the Care Provider user state.
  

   **Care Provider Actions**
    * View Problem Records
    * Add New Comment
    * Get User Contact Information
    * Search Problems
    * Search Geo-location
    * Search Body-location
    * View Patients
    * Add Patient
    * Browse Patients Problems
    * View Photograph
    * View Geo Location

### **System Admin Actions**
* Restrict Photo Size

### **Wow Factor**

### **Medical Resources**
* [WebMD](https://www.webmd.com/)
* [Symptom Checker](https://symptomchecker.isabelhealthcare.com/suggest_diagnoses_advanced/landing_page)
* [Mayo Clinic](https://www.mayoclinic.org/symptom-checker/select-symptom/itt-20009075)


**Copyright (c) 2018 Tyler Watson, Chenlin Cao, Fei Yang, Ningbo ----, Michael Boisvert, Jori Romans**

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