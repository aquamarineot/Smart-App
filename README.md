# SMART Student Check-In

A SMART  FHIR app for caregivers, school personnel, and students/patients aged 14 or older to monitor attention, impulsivity, and sleep.
This app runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds synthetic patients only.

App: https://aquamarineot.github.io/Smart-App/

Repository: https://github.com/aquamarineot/Smart-App/


## Launch Instructions

1. Open [the app](https://aquamarineot.github.io/Smart-App/). The **Student Record** screen appears.
2. Click **Sign In**.
3. Click **Continue to sign in**.
4. On **Patient Login**, the patient **Jorge Brekke** is selected in the drop-down menu.
5. Click **Login**.
6. On **Authorize App Launch**, review the requested permissions:
   - Read all data about the selected patient
   - Read profile information
   - Read patient information of type Demographic
   - Read patient information of type Observation
   - Read patient information of type MedicationRequest
   - Read patient information of type CarePlan
7. Click **Approve** to accept the permissions and continue. If you click **Deny**, the app displays:
   `{"error":"invalid_request","error_description":"Unauthorized"}`
8. After approval, the student record appears with recent care plans and medication information. Scroll down to the check-in form and enter:
   - Date
   - Attention (1 = very difficult; 5 = going well)
   - Impulsivity (1 = very difficult; 5 = going well)
   - Sleep last night (1 = very difficult; 5 = restful)
   - Optional notes in the text box
9. Click **Save check in**. Ratings are plotted under **Rating History**, and the notes and ratings appear under **Past Check Ins**.
10. Click **Sign Out** to leave the app; saved check-ins remain in that browser. Click **Clear checkins from this browser** to erase them.

## Requirement 1: Working App and Clear Purpose

### Who it is for

Caregivers and school personnel of children with ADHD, and students/patients themselves (if over the age of 14). School personnel may include teachers, counselors, nurses, and occupational therapists.

### Problem and purpose

Students with ADHD may have difficulty with attention, impulsivity, and sleep. This app lets caregivers, school personnel, and eligible students track these areas to support communication between school and home about factors that may affect classroom performance. The information can show patterns and be shared with the patient's healthcare providers.

The app can address the Pediatric Care Health IT Functional Profile (PCHIT FP) goal of promoting school-based links between the health care system caring for a child and the child's school, including appropriate medical record access for school-based clinicians.

### What users can do

- School personnel can chart behaviors and add notes.
- School personnel can view students' plans of care, including medication information.
- School personnel can use the app to communicate behavior information to caregivers and outside therapies.

### Changes from the Starter Application

The starter app was a patient standalone app that showed one signed-in patient's demographics, observations, and a health link. This app is also a patient standalone launch, but focuses on CarePlan and MedicationRequest. It adds buttons to different pages, a calming color scheme on most pages, and browser-local storage for attention, impulsivity, and sleep ratings, with notes and graphing.

## Requirement 2: FHIR Data Retrieval and Use

The app connects to the SMART Health IT R4 launch simulator. The `iss` value is set in `launch.html` to:

`https://launch.smarthealthit.org/v/r4/sim/WzMsIjI3MjUzOWMyLWU1MTYtNGYxNi04ZjQ3LTU3MzkyM2JmOTkyNCIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir`

The server URL is passed to the SMART client as `iss`. The SMART client uses the FHIR server's SMART configuration to find the authorization and token endpoints.

After sign-in, `index.html` requests CarePlan and MedicationRequest resources. Both searches include `patient=` with `client.patient.id`, so results are scoped to the patient in the SMART launch context.

### CarePlan

```js
client.request("CarePlan?patient=" + encodeURIComponent(client.patient.id) + "&_count=100")
```

The app reads CarePlan resources for the signed-in patient and displays their title/category, status, period dates, and activity descriptions.

### MedicationRequest

```js
client.request("MedicationRequest?patient=" + encodeURIComponent(client.patient.id) + "&_count=100")
```

The app reads MedicationRequest records for the signed-in patient and shows medication names, status, and dosage text when present.

Although the authorization scopes include `patient/Observation.read`, this page does not make an Observation request. The caregiver's attention, impulsivity, and sleep ratings are stored in browser `localStorage`; they are not FHIR Observations and are not uploaded to the server.

## Requirement 3: SMART Workflow and Settings

This is a standalone launch. The user starts it by submitting the sign-in form in `launch.html`. The app already knows the FHIR server because `sandboxIss` is hard-coded there; it does not receive `iss` from an EHR launch.

- **Launch type:** Standalone (type 3, patient-facing). The form starts authorization, and `launch/patient` requests patient context for this standalone launch.
- **FHIR server base URL (`iss`):** `sandboxIss` is the SMART Health IT R4 simulator's FHIR base URL. The SDK uses SMART discovery for that server to locate its authorization configuration.
- **Client ID:** `my_web_app` identifies the registered app. It is not a client secret or access token. The registration must recognize this ID.
- **Scopes:** `launch/patient` requests patient context; `openid` and `fhirUser` request user identity information; `patient/Patient.read`, `patient/Observation.read`, `patient/MedicationRequest.read`, and `patient/CarePlan.read` request patient-scoped read access to those resource types. The page uses the CarePlan and MedicationRequest permissions, but does not currently use the Observation permission. The server may grant fewer scopes than requested.
- **Redirect URI:** `index.html` is the configured return page. It must resolve to the same URL registered for this client. In a recording, show the fully resolved URL and its registration entry.
- **Starting authorization:** `FHIR.oauth2.authorize()` sends the browser to the server's authorization endpoint. The authorization server returns the browser to the redirect URI with an authorization code.
- **Completing authorization:** In `index.html`, `FHIR.oauth2.ready()` handles the return. The SDK uses the code to obtain an access token when needed and provides the authorized client. The app then uses that client for patient-scoped FHIR requests.

## Requirement 4: Accurate and Understandable Information

### Missing Information and Data Limitations

Care plans and medication requests show a loading message while a request is pending. An empty successful result says no matching records were found; a failed request says the information could not be loaded. Missing medication names get a fallback label, and missing dosage text is omitted. An empty result or failed request is not evidence that the patient has no medication or care plan. Although MedicationRequest is displayed, that does not mean the patient is currently taking the medication.

The app displays selected fields only. It requests at most 100 entries and does not handle additional pages. Check-ins are device-local and do not sync across devices. The app describes those ratings as pattern tracking, not diagnosis or treatment.

Because this standalone launch uses the SMART Health IT R4 simulated EHR, only one patient can be chosen at a time. I initially chose three patients with access to each through a drop-down. Although each patient's MedicationRequest and CarePlan were separate, one patient's check-in results were then extrapolated to the other patients' check-ins. To use a different simulated patient, make a standalone launch in the SMART App Launcher and replace this base URL with the generated FHIR base URL.

There are privacy issues to address, which may differ by state or jurisdiction:

- Under Pennsylvania Act 65 of 2020, a student aged 14 or older can consent on their own to outpatient mental health treatment, including school-based therapy or contracted mental health counseling.
- Consent must be given by the caregiver and student for access by school personnel when the student is over the age of fourteen.
- When the student gives consent, the student controls the release of those treatment records, and the provider cannot notify parents or share records with them without the student's written consent.
- If a parent consents to mental health treatment for a teen aged 14–17 (which parents still have the right to do in Pennsylvania), the parent is entitled to basic information needed to inform their consent, such as diagnosis, medications, and treatment plan, and can authorize direct provider-to-provider record releases.
- However, the teen still controls broader record releases.
- **School Counselor/IEP/504 records:** General educational notes, IEP evaluations, or behavioral plans kept by school staff as part of a student's official educational file fall under FERPA, not clinical mental health law. For those educational records, parents hold the right to access and consent until the student turns 10, regardless of whether the student is 14 or older.
- To ensure confidentiality, this information should be accessed in the nurse's office or on a staff member's school-issued, password-protected device.

Information is saved in a local browser and does not sync across different browsers, even though no password is used. Different individuals may log information about the same day, but their entries will not be combined in one central area.

## Requirement 5: Responsible Development

The configured server is the SMART Health IT R4 simulator, which is used for synthetic patient data.

- No password, client secret, real patient information/PHI, or access token is written into the shown HTML.
- The browser app uses a client ID, while the SDK handles the SMART authorization flow and token use.
- The SDK temporarily stores access tokens. The app includes a button to clear check-ins from the browser.

This app is not to be used for diagnosis or treatment. When live, it must follow local and federal guidelines regarding health and educational privacy.

## Requirement 6: Kill the Clipboard Initiative

This app could support the initiative because it is patient/caregiver-facing:

- An individual could use a QR code with the student's information instead of asking for caregiver consent each time or waiting for the nurse to receive information. Caregivers may also find it easier to keep information in one centralized location instead of telling each person who works with the student each day.
- Older students could take a more active part in their medical and mental health plan.
- The app can promote use of the [HL7 Pediatric Care Health IT Functional Profile](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=593). Based on the HL7 EHR-S Functional Model R2.1, this profile defines EHR requirements for patients under 21 and explicitly includes school-based links between healthcare providers and educational institutions, particularly for children with special healthcare needs.

Potential impediments to using this type of app through the Kill the Clipboard Initiative include:

- **Privacy and consent alignment (HIPAA vs. FERPA):** Data moving from a healthcare provider to a school crosses from HIPAA-governed clinical systems into FERPA-governed educational records. Because sending student demographics in an HL7 query to an external registry can trigger FERPA disclosure rules, schools generally must obtain explicit parental consent before querying healthcare providers' electronic health records.
- **Workflows: query-only vs. bidirectional:** Most school-to-EHR integrations rely on query-only interfaces or web portals to verify vaccination compliance, as bidirectional data submission requires heavier technical maintenance and clinical validation.
- **District-level aggregation:** Because connecting individual schools at scale is resource-intensive, interoperability interfaces are typically built at the school district or student information system (SIS) vendor level rather than per school.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the patient sign-in flow with the SMART on FHIR sandbox. |
| `index.html` | Main app and sign-in return page. It loads the patient record, symptom tracker, and sharing features after authorization. |
| `health.html` | Static hosting check. |
| `prompts/` | Holds prompt documentation for development; the app doesn't load it. |
| `.nojekyll` | Tells GitHub Pages to serve the site files directly without running Jekyll processing. |

## References

- [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 Pediatric Care Health IT Functional Profile](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=593)
- [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)
- [Pennsylvania General Assembly Act No. 65 of 2020 page](https://www.palegis.us/statutes/unconsolidated/law-information?sessYr=2020&sessInd=0&actNum=65)
