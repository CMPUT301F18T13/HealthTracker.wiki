### The HealthTracker app helps users document their various medical conditions such as skin blemishes or areas of physical discomfort.
***

### **Terms**

**Problem:**

  A problem is a skin or medical issue that the user is experiencing. Each problem will initially have a:
   1. Title: Entered by the user when they document a new medical issue.
   2. Date Started: Entered by the user upon user's creation of a new note.
   3. Description: Entered by the user. Intended to contain the description of the medical issue the user is experiencing.

**Record:**

  A record may be added to a documented problem. It can consist of a:
   --Photo
   --Geographic Location
   --Body Location
   --Comment
   --Title
   --Timestamp

**Slide Show:**

 A slide show displays the users photographic records for a problem in chronological order via the user clicking
 on the screen. This will allow the user to view progressive changes to their medical issues.

**Notification:**

 A notification reminds the user to document their skin condition by taking a photographic record on a routinely basis.

**Photo:**

 A photo is taken by the user when they would like to document a skin issue they may are experiencing.

**Body Map:**

 A visual display of a simple human body diagram with user health entries mapped to specific bodily locations

**Geographic Map:**

 A map showing documented geographic locations where a problem has been recorded.

**User:**

 An individual who uses the HealthTracker app and has an account. A user is either a:
  * Patient - A state where the user can create new problems and add records to these problems. 
  * Care Provider - A state where the user can view, comment on, and search their patient's problems. In this state
  the user can also manage their current patients.

 The user must either be in a Patient or Care Provider view when using the app. -------------. The actions and UI for each 
 user type is listed below.

 * **Patient View**: The app actions and UI associated with the Patient user state.

   **UI Views**
    * Patient Home View
    * Patient Add Problem View
    * Patient Problem List View
    * Patient Edit Problem View
    * Patient Search List View
    * Patient Body Map View
    * Patient Geo Location View
    * Patient Profile View

   **Patient Actions**
    * Add Problem
    * View Problems
    * Edit Problem Details
    * Delete Problem
    * Add Record to Problem
    * View Problem Records
    * Notify??
    * View Geo Location
    * Get User Contact Information
    * Search Problems
    * Search Geo-location
    * Search Body-location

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