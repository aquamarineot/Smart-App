# SMART Patient App

A provider-facing SMART on FHIR app that helps caregivers, school personnel, and students monitor their behaviors during the day. These behaviors are attention, impulsivity, and sleep. This is to provide data on the effectiveness of medication, lifestyle changes, and school environmental modifications and accomodations in regards to ADHD symptoms.

Launch Instructions

1. To launch the app, enter https://aquamarineot.github.io/Smart-App/ . You will then see a screen labeled “Student Record”.
2. Click the “Sign In” link.
3. Push button labeled “Continue to sign in”
4. The screen “Patient Login” will appear, with the patient “Jorge Brekke” already selected on the drop down menu.
5. Click Login button
6. The Authorize App Launch page will appear. This gives the user permission to do the following:
Read all data about the selected patient
Read our profile information
Read your information of type “demographic”
Read your information of type “Observation”
Read your information of type “MedicationRequest”
Read your information of type “Care Plan”
The user must click the “Approve” button to accept these permissions and continue on. If the user presses “Deny” then they will move to a screen, with the following displayed in Pretty-print
{"error":"invalid_request","error_description":"Unauthorized"}.
7. After pushing the “Approve” button on the Authorize App Launch page, the student record, which includes Recent Care Plans and Medication Information will be displayed. The user will scroll down to where the user can enter the following:
Date
Attention (using a drop down menu, with options ranging from 1=very difficult, 5=going well)
Impulsivity (using a drop down menu, with options ranging from 1=very difficult, 5=going well)
Sleep last night (using a drop down menu, with options ranging from 1=very difficult to 5=restful)
They can also add additional information in their own words in the box below
8. The user will then click the “save check in” button, where the results are plotted in a graph under rating history and also, in addition to the additional information, written under the label “past check ins”
9. The user can choose to click the sign out link, where the information will still be saved, or push the “Clear checkins from this browser” button, where all entered information will be erased.  




Requirement 1-Working App and Clear Purpose

Who it is for: caregivers and school personnel of children with ADHD  and students/patients themselves (if over the age of 14) to monitor attention, impulsivity, and sleep. School personnel includes teachers, counselors, nurses, and occupational therapists. 

Problem: students with ADHD frequently have difficulty with attention, impulsivity, and sleep. This app is made for caregivers and school personnel of children with ADHD  and students/patients themselves (if over the age of 14) to track these areas. This is to ensure better communication between school and home regarding any factors that may have had an effect on said student’s/patient’s performance in the classroom. In addition, this information can be used to display trends and show to the patient’s healthcare providers. 

This app can address the Pediatric Care Health IT Functional Profile (PCHIT FP) standard in the promotion of school based linkages to support communication between the health care system caring for the child with their school and appropriate medical record access for school based-clinicians.

What the user can do:
School personnel can chart behaviors and add additional information
School personnel can see students’ plan of care, including any use of medication
School personnel can use this app to communicate behaviors to caregivers and outside therapies


Changes from the Starter Application

The starter app was a patient standalone that showed one signed-in patient’s demographics, observations, then observations, and a health link. This app is also a patient standalone launch, but includes only CarePlan and MedicationRequest. Buttons to different pages were also added, in addition to a calming color scheme for most pages of the app. Also, attention, impulsivity, and sleep ratings are included in the browser's local storage, along with additional information and graphing capabilities. 

Requirement 2-FHIR Data Retrieval and Use
This app connects to the SMART Health IT R4 launch simulator. The iss value is set in launch.html to: https://launch.smarthealthit.org/v/r4/sim/WzMsIjI3MjUzOWMyLWU1MTYtNGYxNi04ZjQ3LTU3MzkyM2JmOTkyNCIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir
The server URL is passed to the SMART client as iss. The SMART client uses that FHIR server’s SMART configuration to find the authorization and token endpoints.
After sign-in, index.html requests CarePlan and MedicationRequest resources. Both searches include patient= with client.patient.id, so the results are scoped to the patient in the SMART launch context.
CarePlan
client.request("CarePlan?patient=" +encodeURIComponent(client.patient.id) + "&_count=100").then(function(bundle) {var items = ((bundle && bundle.entry) || []).map(function(entry) { return entry.resource; }).filter(Boolean);)
Reads CarePlan resources for this signed-in patient and displays their title/category, status, period dates, and activity descriptions.
MedicationRequest
client.request("MedicationRequest?patient=" +encodeURIComponent(client.patient.id) + "&_count=100")
Reads MedicationRequest records for the signed-in patient and shows medication names, status, and dosage text when present.
Although the authorization scopes include patient/Observation.read, this page does not make an Observation request. The caregiver’s attention, impulsivity, and sleep ratings are stored in browser localStorage; they are not FHIR Observations and are not uploaded to the server.

Requirement 3-SMART Workflow and Settings
This is a standalone launch. The user starts it by submitting the sign-in form in launch.html. The app already knows the FHIR server because sandboxIss is hard-coded there; it does not receive iss from an EHR launch.
Launch type: Standalone (type 3-patient facing). The form starts authorization, and launch/patient requests patient context for this standalone launch.
FHIR server base URL (iss): sandboxIss is the SMART Health IT R4 simulator’s FHIR base URL. The SDK uses SMART discovery for that server to locate its authorization configuration.
Client ID: my_web_app identifies the registered app. It is not a client secret or an access token. The registration must recognize this ID.
Scopes: launch/patient requests patient context; openid and fhirUser request user identity information; patient/Patient.read, patient/Observation.read, patient/MedicationRequest.read, and patient/CarePlan.read request patient-scoped read access to those resource types. This page uses the CarePlan and MedicationRequest permissions. It does not currently use the Observation permission. The server may grant fewer scopes than requested.
Redirect URI: index.html is the configured return page. It must resolve to the same URL registered for this client. In the recording, show the fully resolved URL and its registration entry.
Starting authorization: FHIR.oauth2.authorize() sends the browser to the server’s authorization endpoint. The authorization server returns the browser to the redirect URI with an authorization code.
Completing authorization: In index.html, FHIR.oauth2.ready() handles the return. The SDK uses the code to obtain an access token when needed and provides the authorized client. The app then uses that client for the patient-scoped FHIR requests.

Requirement 4-Accurate and Understandable Information


Missing Information and Data Limitations

Care plans and medication requests show a loading message while the request is pending. An empty successful result says no matching records were found; a failed request says the information could not be loaded. Missing medication names get a fallback label, and missing dosage text is omitted. An empty result or failed request is not evidence that the patient has no medication or care plan. Although MedicationRequest is displayed, it does not mean that the patient is taking the medication at the present time. 
The app displays selected fields only. It requests at most 100 entries and does not handle additional pages. Check-ins are device-local and do not sync across devices. The app describes those ratings as pattern tracking, not diagnosis or treatment.
In addition, because this standalone launch is against the SMART Health IT R4 simulated EHR, only one patient can be chosen at a time. I initially chose three patients with access to each one through a drop down. Although each individual patient’s MedicationRequest and CarePlan, one patient’s check-in results were then extrapolated to the other patients’ check-ins. To use a different simulated patient, make a standalone launch in the SMART App Launcher and replace this base URL with the generated FHIR base URL.
There are also privacy issues that need to be addressed. These may differ by state/jurisdiction.
Under Pennsylvania Act 65 of 2020, a student aged 14 or older can consent on their own to outpatient mental health treatment (including school-based therapy or contracted mental health counseling).

Consent must be given by caregiver and student for access by school personnel due when the student is over the age of fourteen. 
 When the student gives consent, the student controls the release of those treatment records, and the provider cannot notify parents or share records with them without the student’s written consent. 
If a parent consents to mental health treatment for a teen aged 14-17 (which parents still have the right to do in Pennsylvania, the parent is entitled to basic information needed to inform their consent (such as diagnosis, medications, and treatment plan), and can authorize direct provider-to-provider record releases.
 However, the teen still controls broader record releases. School Counselor/IEP/504 Records: 
General educational notes, IEP evaluations, or behavioral plans kept by school staff as part of a student’s official educational file fall under FERPA, not clinical mental health law. For those educational records, parents hold the right to access and consent until the student turns 10, regardless of whether the student is 14 or older. 
To ensure confidentiality, this information should be accessed in the nurse’s office or on the staff member’s school issued, password protected device. 
Information is saved on a local browser, does not populate and save across different browsers, even though there is no password used. In other words, different individuals may log about the same day, but their information would not be combined into one central area.
Requirement 5-Responsible Development
The configured server is the SMART Health IT R4 simulator, which is used for synthetic patient data. 
No password, client secret, real patient information and PHI, or access token is written into the shown HTML. 
The browser app uses a client ID, while the SDK handles the SMART authorization flow and token use. 
The SDK temporarily stores access tokens, but the app contains a button where you can choose to clear check-ins from the browser. 
This app is not to be used for diagnosis or treatment
This app, when live, must follow local and federal guidelines regarding health and educational privacy
Requirement 6-Kill the Clipboard Initiative 
This app could meet the requirement due to it being a patient/caregiver facing app. 
An individual could use a QR code with the student’s information instead of asking for consent from the caregiver each time or waiting for the nurse to receive information. In addition, the caregivers may find it easier to have information in one centralized location instead of telling each individual who works with the student on a daily basis. 
Older students could use this app to play a more active part in their medical and mental health plan 
This app can promote the use of HL7 Pediatric Care Health IT Functional Profile (PCHIT FP). Based on the HL7 EHR-S Functional Model R2.1, this profile defines EHR requirements for patients under 21 and explicitly includes school-based linkages to support communication between healthcare providers and educational institutions, particularly for children with special healthcare needs
However, there are a few impediments to using this type of app through the Kill the Clipboard Initiative. They include the following:
Privacy & Consent Alignment (HIPAA vs. FERPA). Data moving from a healthcare provider to a school crosses from HIPAA-governed clinical systems into FERPA-governed educational records. Because sending student demographics in an HL7 query to an external registry can trigger FERPA disclosure rules, schools generally must obtain explicit parental consent before querying healthcare providers' Electronic Health Records.
Workflows: Query-Only vs. Bidirectional. Most school-to-EHR integrations rely on query-only interfaces or web portals to verify vaccination compliance, as bidirectional data submission requires heavier technical maintenance and clinical validation.
District-Level Aggregation. Because connecting individual schools at scale is resource-intensive, interoperability interfaces are typically built at the school district or student information system (SIS) vendor level rather than per school.
Files

File
Purpose
launch.html
Starts the patient sign-in flow with the SMART on FHIR sandbox.
index.html
Main app and sign-in return page. It loads the patient record, symptom tracker, and sharing features after authorization.
health.html
Static hosting check.
prompts/
Holds prompt documentation for development; the app doesn’t load it.
.nojekyll
Tells GitHub Pages to serve the site files directly without running Jekyll processing.


References: 
SMART Health IT R4 sandbox 
FHIR R4  
HL7 SMART App Launch 
HL7 Pediatric Care Health IT Functional Profile
 CMS Kill the Clipboard 
Pennsylvania General Assembly Act No. 65 of 2020 page.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://aquamarineot.github.io/aquamarineot/Smart-App/` |
| Health check | `https://aquamarineot.github.io/aquamarineot/Smart-App/health.html` |
| Patient sign-in | `https://aquamarineot.github.io/aquamarineot/Smart-App/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
