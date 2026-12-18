# SAHSHA NWO Epic Descriptions and Acceptance Criteria

Prepared 18 December 2026 for LGYSAH (SAHSHA Modernization, LGYINTAKE-51). One section per epic, 47 in all, in New World Order sequence. Each epic replaces a cancelled feature; the child tickets are unchanged. In each section, paste Summary into the Jira Summary, Description into Description and Acceptance Criteria into Acceptance Criteria. The traceability table and open questions can go in a comment.

Test data (SSNs, names, emails) has been left out. UN.1 and UN.3 had no linked tickets; their stories come from the Dec 18 workbook mapping and still need to be linked in Jira.

## Contents

| # | Epic | Summary |
|---|---|---|
| 1 | LGYSAH-19131 | [NWO R1] Application received (Intake) |
| 2 | LGYSAH-19130 | [NWO UN.1] Sensitive Veteran handling (Cross-cutting) |
| 3 | LGYSAH-19129 | [NWO A2] Suspend and Resume (reusable pattern) (Cross-stage) |
| 4 | LGYSAH-19128 | [NWO A3] Stop and Tell (reusable pattern) (Cross-stage) |
| 5 | LGYSAH-19127 | [NWO R2] Eligibility and entitlement decided (Intake) |
| 6 | LGYSAH-19126 | [NWO R8] Price tested; grant amount calculated (Final Approval) |
| 7 | LGYSAH-19125 | [NWO A4] Side Quest With a Bookend (reusable pattern) (Cross-stage) |
| 8 | LGYSAH-19124 | [NWO R7] Scope settled: plans, builder and price (Final Approval) |
| 9 | LGYSAH-19123 | [NWO A1] Request and Follow Up (reusable pattern) (Cross-stage) |
| 10 | LGYSAH-19122 | [NWO G1] Intake exit check (Intake) |
| 11 | LGYSAH-19121 | [NWO R3] Case assigned and the Veteran contacted (Intake) |
| 12 | LGYSAH-19120 | [NWO R9] Payment terms agreed (Final Approval) |
| 13 | LGYSAH-19119 | [NWO R12] Progress inspected; payment released (Project Management) |
| 14 | LGYSAH-19118 | [NWO R4] Interview held; grant type and plan set (Conditional Approval) |
| 15 | LGYSAH-19117 | [NWO R11] Construction starts (Project Management) |
| 16 | LGYSAH-19116 | [NWO L-R2] Eligibility and subsequent-use letters (Intake) |
| 17 | LGYSAH-19115 | [NWO L-R1] Intake letters (acknowledgment within 7 days, application pending, pre-interview) (Intake) |
| 18 | LGYSAH-19114 | [NWO L-R6] Conditional approval and denial letters (Conditional Approval) |
| 19 | LGYSAH-19113 | [NWO R10] Final approval decided; money committed (Final Approval) |
| 20 | LGYSAH-19112 | [NWO R14] Account settled; case closed (Final Accounting) |
| 21 | LGYSAH-19111 | [NWO R6] Conditional approval decided (Conditional Approval) |
| 22 | LGYSAH-19110 | [NWO L-R13] Satisfaction letter (Project Management) |
| 23 | LGYSAH-19109 | [NWO L-R10] Final approval letters, package and voucher (Final Approval) |
| 24 | LGYSAH-19108 | [NWO R13] Completion confirmed; final payment released (Project Management) |
| 25 | LGYSAH-19107 | [NWO R5] Home examined; ownership established (Conditional Approval) |
| 26 | LGYSAH-19106 | [NWO V-FAc] Final Accounting exception wiring (R14) (Final Accounting) |
| 27 | LGYSAH-19105 | [NWO EN-1] Builder and Compliance Inspector registration (Final Approval) |
| 28 | LGYSAH-19104 | [NWO A6] Hand Off the Case (reusable pattern) (Cross-stage) |
| 29 | LGYSAH-19103 | [NWO V-IN-1] Intake exception wiring, part 1 (R1 and R2) (Intake) |
| 30 | LGYSAH-19102 | [NWO G2] Conditional approval gate ('Grant conditional approval') (Conditional Approval) |
| 31 | LGYSAH-19101 | [NWO G3] Final approval gate ('Submit for grant approval') (Final Approval) |
| 32 | LGYSAH-19100 | [NWO L-R14] Close-out letters (Final Accounting) |
| 33 | LGYSAH-19099 | [NWO UN.3] Timeliness clocks and reasons (interview and suitability) (Cross-cutting) |
| 34 | LGYSAH-19098 | [NWO V-IN-2] Intake exception wiring, part 2 (R3) (Intake) |
| 35 | LGYSAH-19097 | [NWO UX.7] Independent Living variant: VR&E referral, scope changes and concurrence (Cross-stage) |
| 36 | LGYSAH-19096 | [NWO A9] Update a Document, Tied to a Step (reusable pattern) (Cross-stage) |
| 37 | LGYSAH-19095 | [NWO V-CA] Conditional Approval exception wiring (R4 to R6) (Conditional Approval) |
| 38 | LGYSAH-19094 | [NWO BP-1] Plan or property change (B path) (Conditional Approval) |
| 39 | LGYSAH-19093 | [NWO EN-2] Reusable upload component (LWC): multi-file drag and drop, captions, grouped by inspection (Cross-stage) |
| 40 | LGYSAH-19092 | [NWO V-FA] Final Approval exception wiring (R7 to R10) (Final Approval) |
| 41 | LGYSAH-19091 | [NWO A7] Request an Exception, Path C (reusable pattern) (Cross-stage) |
| 42 | LGYSAH-19090 | [NWO A5] Record the Contact (reusable pattern) (Cross-stage) |
| 43 | LGYSAH-19089 | [NWO G4] Close-out gate (final accounting hard stop) (Final Accounting) |
| 44 | LGYSAH-19088 | [NWO UN.2] Task outcomes and event log as the audit trail (Cross-cutting) |
| 45 | LGYSAH-19087 | [NWO V-PM] Project Management exception wiring (R11 to R13) (Project Management) |
| 46 | LGYSAH-19086 | [NWO A8] Escalate to Central Office on a 60-Day Cycle (reusable pattern) (Cross-stage) |
| 47 | LGYSAH-19085 | [NWO BP-2] Change orders and supplemental funds (B3: X54, X55, X56) (Project Management) |

---

## LGYSAH-19131: [NWO R1] Application received (Intake)

_NWO R1. Replaces cancelled feature LGYSAH-19038; the child stories are unchanged._

### Summary

[NWO R1] Application received (Intake)

### Description

As a SAH user, I want every grant application, referral and new SAHSHA entitlement decision to be received, validated and turned into one grant case for the veteran, so that intake can begin without duplicate cases or re-keyed data.

**Business Context:**
- A grant case can start in four ways:
  1. An external application (VA.gov; RES for VR&E staff) submits a grant application through the SAHSHA API.
  1. A SAH user submits a SAH/SHA Grant Application or a VR&E - Independent Living Grant Referral from the home page, including a paper 26-4555 received by mail.
  1. The daily Load Corporate Ratings batch job finds a new SAHSHA entitlement decision, and the system creates an inferred grant case.
  1. An Agent creates the Grant Application Record on an assigned case that has no application on file.
- Every path uses the same Grant Application data set (AC 1) and the same workable case check (AC 3), and ends with the Coordinator "Claim Review" task.

**Definitions:**
- **Workable case:** the veteran has a related case record where Grant Type = AH or PH AND ( Grant Status = Active, Inactive or Suspended OR Status = Closed-Inactive or Closed-Withdrawn ).
- **Ancillary Decision Type Codes:** ESAH = Entitled for SAH grant; ESHA = Entitled for SHA grant; NESAH = Not Entitled for SAH grant; NESHA = Not Entitled for SHA grant. Grant Type = PH when ESAH and AH when ESHA.

**Referenced, not restated:**
- Grant Application validation: LGYSAH-3268, LGYSAH-3629
- Case Owner and Region assignment rules: LGYM-21813
- Coordinator "Claim Review" task: LGYM-24535 / LGYSAH-3239
- "Request 26-4555 from Veteran" letter: LGYSAH-7974
- "26-4555 Review" task: LGYSAH-3495
- 26-4555 generation trigger: LGYSAH-3526

**Out of scope:**
- Submitting an EP290 (not required for entitlement updates)
- Validation rules owned by the stories referenced above

**Consolidates:** LGYSAH-3147, 3550, 3256, 3175, 3514, 12526, 3190, 3315, 3303, 3203, 3297, 5711, 5712, 8835, 12530. LGYSAH-11982 (Path to UAT - Intake Process) tracked UAT readiness tasks only and adds no functionality.

### Acceptance Criteria

**AC 1: The system captures one Grant Application data set for every source**

**GIVEN** a grant application or referral is entered in the SAHSHA app or received through the API

**THEN** the system captures the following data, required (R) or optional (O) by source:

| Field | SAH/SHA application (home page or Agent task) | VR&E - IL referral | API |
|---|---|---|---|
| Name: First, Last (Middle, Suffix optional) | R | R | R |
| Social Security Number | R | R | R |
| Date of Birth | R | R | R |
| Address Line 1, City, County, State, Zip Code, Country | R | R | O |
| Address Line 2 | O | O | O |
| At least one of: Daytime Phone, Evening Phone, Cell Phone | R | R | O |
| Email Address; VA File/Claim Number; Remarks | O | O | O |
| Any prior SAH/SHA applications? (if Yes: date and place) | R | - | O |
| Any prior HISA applications? (if Yes: date and place) | R | - | O |
| Confinement in nursing/medical facility? (if Yes: facility name and address) | R | - | O |
| Date Signed | R | - | O |
| Notes | R | - | - |
| VR&E Case ID; Veteran Readiness and Employment Counselor; Veteran Readiness and Employment Officer | - | O | - |

**AND** Date Signed, Date of Previous SAH/SHA Application and Date of Previous HISA Application cannot be future dates

**AND** the military address indicator is not displayed to the user and is left blank in the callout

**AND** the Grant Application Type Code is sent as SAH (not SH) or IL

**AC 2: External applications can submit a grant application through the API**

**GIVEN** an external application (VA.gov or RES) is authenticated to post data to the SAHSHA app

**WHEN** it calls the endpoint with the AC 1 data set and application metadata (source application, application timestamp, source application ID, created by)
```
POST {baseURL}/v1/grantApplication
```
**THEN** the system validates the payload against the schema, runs the workable case check (AC 3) and returns one of:
- a success response when a new grant case is created
- a warning when a workable case is found: "Grant case with Case ID {Case ID} matches information provided in the submitted grant application. SAHSHA personnel has been notified on this existing case and will reach out to the veteran and/or veteran representative. A new grant case has not been created."
- an error message listing the specific issues when the payload fails the schema
- an appropriate error message in any other scenario where the request cannot complete

**AND** intake and entitlement events are processed in bulk, since the integration layer can deliver many records in one payload

**AC 3: The system prevents duplicate grant cases**

**GIVEN** a grant application or referral has been received from any source

**WHEN** the veteran already has a workable case

**THEN** the system does not create a new grant case

**AND** the SAHSHA user on the existing case is notified that a matching application was received

**WHEN** the veteran has no workable case

**THEN** the system creates a new grant case per AC 8

**AC 4: Users with sufficient permissions can submit an application or referral from the home page**

**GIVEN** a LGY SAH Agent, LGY SAH Coordinator, LGY SAH Assistant Adaptation Officer, LGY SAH Adaptation Officer, LGY SAH Assistant Director or LGY SAH Central Office user is on the SAHSHA home page

**WHEN** they click the action button to create a SAH/SHA Grant Application or a VR&E - Independent Living Grant Referral

**THEN** they are presented a UI with the AC 1 fields for that type

**AND** after entering the required data and clicking "Submit", the system:
- sends the data for validation (LGYSAH-3268) and the workable case check (AC 3)
- sets Grant Type = IL for a VR&E - Independent Living Grant Referral
- records the current date/time as Veteran contact

**AND** users without these permission sets do not see the action buttons

**AND** document upload is hidden on both forms until files can be linked back to the application and veteran

**AC 5: The system retrieves new SAHSHA entitlement decisions daily**

**GIVEN** the Load Corporate Ratings batch job is enabled (Enterprise Setting "SAH Load Corporate Ratings Setting" is active and within its start and end dates)

**WHEN** the job runs daily at 3:00 AM ET

**THEN** the system calls the "FindLgyRba" BEP webservice to retrieve the participant IDs of veterans with new SAHSHA entitlement decisions, authenticating with:
- Preprod & Production: mutual SSL certificates
- Lower environments: User ID, Application Name, Station Number

**AND** handles the response:
- Success with one or more veterans: update each veteran profile per AC 6
- Success with an empty list: do NOT create any new grant cases
- Failure: do NOT create any new grant cases; retry up to 3 times; if the retries fail, send an in-app notification to all SAH Admins: "The Load Corporate Ratings batch job has failed. Please review the Failure Message. {link to batch job settings for Load Corporate Ratings batch job}"

**AND** every run is recorded in the batch job log (Nebula Logger, with a UUID transaction ID passed to the API); log messages never contain business information, only quantities processed, job information or system errors

**AND** if the job is inactive or outside its date range, the log records that the job did not execute and the job ends

**AC 6: The system refreshes the veteran profile and establishes the veteran scenario**

**GIVEN** a veteran has been identified in the "FindLgyRba" success payload

**THEN** the system uses the Participant ID to call the Fetch Person Data API on SPR to create the veteran record (when the profile does not exist) or update it (when it exists)

**WHEN** the Fetch Person request is successful

**THEN** the system sets the Entitlement State from the Ancillary Decision Type Codes on the veteran profile:
- Change In Entitlement: a workable case exists with Grant Type = PH or null AND the code is ESHA, OR a workable case exists with Grant Type = AH or null AND the code is ESAH
- Entitled: the code is ESAH or ESHA
- Not Entitled: the code is NESAH or NESHA
- Unexpected: none of ESAH, ESHA, NESAH or NESHA

**AND** sets the Workable Case State: None (no workable case), Found (one) or Multiple Found (more than one)

**AC 7: The system processes the veteran scenario**

**GIVEN** the system has established the Entitlement State and Workable Case State

**THEN** the system processes the scenario as follows:

| Entitlement State | Workable Case State | System action |
|---|---|---|
| Change In Entitlement | Found or Multiple Found | On the most recent grant case: set Grant Status = Active and set Grant Type from the Ancillary Decision Type. IF Grant Approved Date = null, reset existing tasks back to the Coordinator "Claim Review" task and clear Plan Type, TRA, the Cost Analysis values on the Processing tab and Grant Plan Calculation (Grant Property Address is kept). IF Grant Approved Date is set, the project proceeds as is. |
| Change In Entitlement | None | Do nothing: no grant case is created or updated |
| Entitled | None | Create a new grant case per AC 8 |
| Entitled | Found or Multiple Found | On the most recent grant case: set Grant Status = Active, set Grant Type from the Ancillary Decision Type and start the Coordinator "Claim Review" task |
| Not Entitled | None | Do nothing: no grant case is created or updated |
| Not Entitled | Found or Multiple Found | Assign the Coordinator the "Coordinator Review of Entitlement Severance" task (LGYSAH-3258) |
| Unexpected | Any | Create the "Coordinator Review of Empty Entitlement Scenario" task for the Coordinator queue (LGYSAH-3141) |

**AC 8: The system creates the grant case and starts the Coordinator Claim Review**

**GIVEN** a new application with no workable case (AC 3), OR Entitlement State = Entitled AND Workable Case State = None (AC 7)

**THEN** the system creates a grant case and sets:
- Contact Name = Name from the veteran profile in SPR
- Status = Intake
- Grant Status = Active
- Case Owner and Region per LGYM-21813
- Grant Type = PH when ESAH, AH when ESHA, IL for a VR&E - Independent Living Grant Referral
- Email Address, Phone Number and Address = primary values from SPR (for a case started from an application, the values submitted with the application)

**AND** links the Grant Application Record when the case started from an application

**AND** the Coordinator receives the "Claim Review" task (LGYM-24535)

**AC 9: For inferred grant cases, the system checks the veteran's eFolder for a 26-4555**

**GIVEN** a grant case was created from a new SAHSHA entitlement decision (not from VA.gov or the SAHSHA app)

**WHEN** there is a need to check for a 26-4555 application in the veteran's eFolder in VBMS

**THEN** the system queries the eFolder through the Claims Evidence API with the Claim ID, File Number and Participant ID, and looks for a Document Type Label like "26-4555"

**AND** returns the result to the grant case so the system can determine the next steps

**AC 10: Initial assignment actions run only once**

**GIVEN** a case with Record Type = Grant Case

**WHEN** the Case Owner changes

**THEN** the actions for the initial Coordinator assignment and the initial Agent assignment run only the first time each assignment happens (tracked by "Coordinator Assigned" and "Agent Assigned" flags on the grant case)

**AND** later reassignments do not trigger them again

**AND** assigning a Coordinator from the Coordinator queue does not create a "26-4555 Review" task

**AC 11: The Agent creates the Grant Application Record when none exists**

**GIVEN** a Coordinator has confirmed the assigned Agent (LGYSAH-3424)

**WHEN** Grant Type != IL AND the "26-4555 Review" task has not been completed AND no Grant Application Record exists (LGYSAH-3439)

**THEN** the system creates the "Create Grant Application Record" workbucket task and notifies the Agent through an in-app notification

**WHEN** the Agent opens the task AND no 26-4555 is found in the files related to the case or in the veteran's eFolder

**THEN** the task displays:
- "Generate the "Request 26-4555 from Veteran" letter and send it to the Veteran." with a button that generates the letter (LGYSAH-7974) and saves it to the case
- "Your letter will take a few seconds to generate. Once your letter is generated, it will be available in the Files list. Click the "Go To Files" button to navigate to the list of files where you can download the generated "Request 26-4555 from Veteran" letter to send to the Veteran." with a "Go to Files" button that opens the files related to the workbasket
- "Contact the Veteran to request Form 26-4555. Once you have received the completed application, create a Grant Application Record by inputting 26-4555 data in the fields below:" followed by the AC 1 fields for a SAH/SHA application

**WHEN** all required fields are complete

**THEN** the task displays "Submitting will resolve this task." and enables "Submit"; on click the task is resolved, the Agent is assigned the "26-4555 Review" task (LGYSAH-3495) and any open "Request 26-4555 Exception" task (LGYSAH-3462) is closed

**AND** if the fields are not entered, the case can be suspended (LGYSAH-3217) or will go inactive (LGYSAH-3375)

**AC 12: Users with sufficient permissions can generate VA Form 26-4555**

**GIVEN** a need to generate the VA 26-4555 form

**WHEN** the system is invoked to generate it (LGYSAH-3526)

**THEN** the system generates the VBA-26-4555-ARE form populated from the Grant Application Record fields in AC 1

**AND** saves the document with:
- Document Name: {contact name} {grant number} 26-4555
- Document Category: Application Data
- Document Type: SAH 26-4555 (legacy document type code 1118)

**AC 13: System administrators can create intake test data**

**GIVEN** a system administrator is on the SAHSHA home page

**WHEN** they open the Intake Event test data link (visible only to system administrators)

**THEN** they can configure veteran, case and application data and send Intake Event platform events (Grant Case/Grant Application and Entitlement)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3147 | Story | Submit Grant Application / Referral from the home page | AC 1, AC 4 |
| LGYSAH-3550 | Story | Submit Grant Application via API | AC 1, AC 2, AC 3 |
| LGYSAH-5711 | Task | Platform event-triggered flow for Intake API | AC 2 (bulk processing) |
| LGYSAH-3256 | Story | Manually Create Grant Application Record | AC 1, AC 11 |
| LGYSAH-3175 | Story | Load Corporate Ratings batch job | AC 5 |
| LGYSAH-3514 | Story | BEP webservice for new entitlement decisions | AC 5 |
| LGYSAH-12526 | Task | Call "FindLgyRba" daily | AC 5 |
| LGYSAH-3190 | Story | Update veteran profile for new entitlement | AC 6 |
| LGYSAH-3315 | Story | Evaluate SAHSHA entitlement state | AC 6, AC 7 |
| LGYSAH-3303 | Story | Create new grant case for a veteran | AC 8 |
| LGYSAH-3203 | Story | Check veteran eFolder for 26-4555 | AC 9 |
| LGYSAH-5712 | Task | Record-triggered flow when Case Owner changes | AC 10 |
| LGYSAH-12530 | Task | Defect: "26-4555 Review" task created on Coordinator assignment | AC 10 |
| LGYSAH-3297 | Story | Generate VA Form 26-4555 | AC 12 |
| LGYSAH-8835 | Task | Intake Event data utility | AC 13 |
| LGYSAH-11982 | Epic | Path to UAT - Intake Process | None (UAT readiness tracking only) |

### Open questions for PO review

1. Duplicate handling: LGYSAH-3550 AC 3.2 says to upload the data to the existing case and create a task for the assigned agent. The Nov 24, 2025 UAT note says only a duplicate notification is returned to the SAHSHA user, with no new workbasket. AC 3 follows the UAT note. Which is the requirement?
2. Batch run time: LGYSAH-3175 AC 1 says 3:00 AM ET; the Jun 13, 2025 test note says the scheduled flow runs at 1:15 AM. AC 5 keeps 3:00 AM ET. Which is correct?
3. Notes field: LGYSAH-3147 and LGYSAH-3256 list Notes under Required. Should it be optional?
4. VR&E lookups: in LGYSAH-3147 the Counselor lookup points to the Officer permission set group and the Officer lookup to the Counselor group. Should these be swapped?
5. Workable case for IL: LGYSAH-3315 defines workable for AH and PH only; a refinement comment on LGYSAH-3550 adds Grant Type = IL with the same statuses. Should IL cases count as workable?
6. Document upload: hidden on both home page forms since Jun 2025. In this epic, or a later one?
7. Date of death: refinement comments asked to exclude veterans with a date of death. That rule lives in LGYSAH-3629 (and decision DN-01). Confirm it stays there.
8. Test data utility (AC 13): should the link exist in production, or only in lower environments?

---

## LGYSAH-19130: [NWO UN.1] Sensitive Veteran handling (Cross-cutting)

_NWO UN.1. Replaces cancelled feature LGYSAH-19039. No tickets were linked to the old feature; the tickets below come from the Dec 18 workbook mapping and need to be linked in Jira._

### Summary

[NWO UN.1] Sensitive Veteran handling (Cross-cutting)

### Description

As a SAH user, I want Veterans with special handling needs (a high sensitivity level, a date of death, a special address, a natural disaster grant) to be flagged and handled the same way at every stage, so that their information is protected and no payment or decision is made without the user knowingly accepting the condition.

**Business Context:**
- Cross-cutting: shared by every stage. MVP, PI 1 / Sprint 1. 1 point (placeholder).
- Veterans marked with sensitivity level 6 or higher in the corporate database do not come over to SAHSHA today. They must arrive as inferred cases, with access limited to a designated group.
- Enrollment in Common Security Services (CSS) is a dependency for SAH users to work sensitive records with eMPWR.
- A date of death or a special address on file must be confirmed by the user at submission and again at approval.
- System administrators can reverse death case changes made in error.

**Definitions:**
- Sensitivity level: the corporate database access level for a Veteran's record; 6 or higher is restricted.
- Designated SAHSHA group: the users allowed to see sensitive Veterans' PII.

**Referenced, not restated:**
- Grant number suffix for Natural Disaster grants: R2 (LGYSAH-19127), LGYSAH-3187
- Prior use rules that leave out Natural Disaster grants: R2, LGYSAH-3139

**Consolidates (from the workbook mapping):** LGYSAH-18211, LGYSAH-18871, LGYSAH-19002, LGYSAH-9199, LGYSAH-2095.

### Acceptance Criteria

**AC 1: Sensitive Veterans arrive as restricted inferred cases**

**GIVEN** a Veteran eligible for SAHSHA benefits has a sensitivity level of 6 or higher

**WHEN** the Veteran's record is received through the corporate API

**THEN** the system detects the sensitivity level, creates an inferred case and classifies it as sensitive

**AC 2: Only the designated group sees sensitive PII**

**GIVEN** a sensitive case exists

**WHEN** a user in the designated SAHSHA group opens it

**THEN** the user can view the case and the PII their permissions allow

**WHEN** a user outside the group opens it, searches, uses a list view or a lookup

**THEN** no PII or identifying case information for the sensitive Veteran is shown

**AC 3: Sensitive cases count in reports without exposing them**

**GIVEN** sensitive cases exist

**THEN** they are included in grant and operational totals

**AND** reports seen by users outside the designated group are de-identified

**AC 4: Users confirm a date of death or special address before acting**

**GIVEN** a date of death is on file for the Veteran, OR the special address indicator is true

**WHEN** a SAH user submits a transaction, and again when an approver approves it

**THEN** a confirmation prompt is shown, and the transaction continues only if the user confirms

**AND** if the user declines either prompt, the transaction is not submitted or approved

**AND** the special address confirmation does not apply to 75C transactions

**AC 5: A natural disaster grant can be flagged**

**GIVEN** a case is for a natural disaster use

**THEN** a SAH user can select "Natural Disaster" in the Veteran/Case Flags field

**AC 6: Administrators can reverse death case changes**

**GIVEN** death case processing changed "Date of Death" or "Veteran Case Flags" in error

**THEN** a VBA-VHB System Administrator can update or remove the Date of Death and select or deselect "Deceased" on the Grant Case with standard admin tools

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-18211 | Feature | SAHSHA system needs to receive inferred cases where Veterans are marked with a higher sensitivity level in corp | AC 1, AC 2, AC 3 |
| LGYSAH-18871 | Story | SAHSHA Integration into CSS to meet necessary sensitivity levels | AC 2 (dependency) |
| LGYSAH-19002 | Story | Prompt for confirmation when the veteran has a date of death or a special address | AC 4 |
| LGYSAH-2095 | Story | SAH Grant Page Layout UI: Natural Disaster Flag | AC 5 |
| LGYSAH-9199 | Story | System Administrators can manually update "Date of Death" and "Veteran Case Flags" | AC 6 |

### Open questions for PO review

1. These five tickets are not yet linked to this epic in Jira. Link them?
2. LGYSAH-18211 is a Feature in Refinement and notes it may need to split into two, with some ACs dependent on Intake-83 and others needing clarification. Which ACs are MVP?
3. Sensitive case reporting: how are reports set up, and who may pull them (open in 18211)?
4. Who is in the designated SAHSHA group, and who maintains it?
5. 18871 (CSS enrollment) is marked "dependency, not a requirement". Track it here or as an external dependency?
6. 1 point is a placeholder. 18211 alone looks larger; re-size?

---

## LGYSAH-19129: [NWO A2] Suspend and Resume (reusable pattern) (Cross-stage)

_NWO A2. Replaces cancelled feature LGYSAH-19040; the child tickets are unchanged._

### Summary

[NWO A2] Suspend and Resume (reusable pattern) (Cross-stage)

### Description

As a SAH user, I want one way to pause a grant case (suspended or inactive) and later resume it from the same point, with the Veteran told at each step, so that paused cases do not lose their work or their deadlines, and cases that never resume are closed on schedule.

**Business Context:**
- A case can be paused in two ways:
  1. Suspended: a manager pauses the case (for example, waiting on a claim). Resuming ("unsuspending") reopens the on-hold tasks with new due dates.
  1. Inactive: the Veteran asks to pause, or has not responded for 90 business days. An inactive case that stays inactive for 90 business days is closed.
- Resume picks up from the same point. Nothing restarts.
- This epic absorbs the old inactivity row (UX.2). It also holds the annual contact letter for eligible Veterans with no active case.
- Covers exceptions X7, X11, X13 and X14.

**Letters and timing (business days):**

| When | What |
|---|---|
| 90 days with no Veteran contact | Inactive Case Letter; Grant Status = Inactive (A5 clock) |
| Inactive for 60 days | Closing Due to Inactivity Letter (case closes in 30 days) |
| Inactive for 90 days, after the closing letter | Grant Status = Closed, Status = Closed - Inactive |
| 365 days since last contact, no active case | Annual Contact Letter (batch) |

**Referenced, not restated:**
- Suspend case action: LGYSAH-3217
- Contact clocks and the 30- and 60-day letters: A5 (LGYSAH-19090), A1 (LGYSAH-19123), LGYSAH-3521
- "Mail Letter" task: LGYSAH-3529
- Batch job settings: LGYM-25132; Print Center decision: LGYM-29952
- Former change request: LGYDSO-4570 (now LGYSAH-18561, MVP must-have)

**Consolidates:** LGYSAH-18561, LGYSAH-3375, LGYSAH-3218, LGYSAH-3299, LGYSAH-3513, LGYSAH-3155. LGYSAH-3521 is traced to A1.

### Acceptance Criteria

**AC 1: A paused case resumes from the same point**

**GIVEN** a case is suspended or inactive

**WHEN** it is resumed

**THEN** Grant Status = Active, the tasks that were on hold reopen, and completed tasks stay complete

**AND** the pause and resume are written to the event log (UN.2)

**AC 2: Managers can unsuspend a case, and due dates reset**

**GIVEN** a Coordinator, AAO, AO, AD or CO user is viewing a suspended case

**WHEN** they click "Unsuspend Case"

**THEN** a pop-up shows the earlier "Reason for Suspending", a required "Reason for Unsuspending", "Clicking the cancel button will cancel this action without saving any changes." and "Clicking the save button will update the grant status to Active and reopen any tasks currently on hold."

**WHEN** they click "Cancel"

**THEN** nothing is saved and the pop-up closes

**WHEN** they click "Save" (enabled once a reason is entered)

**THEN** Grant Status = Active, every on-hold task on the case reopens with a new due date counted from the reopen date, and the case team is notified: "<Grant Number> has been unsuspended. Reason for unsuspending: <Reason for Unsuspending>. <link to case>"

**AC 3: Permitted users can make a case inactive**

**GIVEN** an Agent, Coordinator, AAO, AO, AD or CO user opens a case

**THEN** an "Inactivate Case" action is available

**WHEN** they use it

**THEN** they must pick a Reason for Inactivity: Veteran is not interested at this time; not pursuing due to inability to find a builder; due to financial reasons; due to medical reasons; due to adaptability of property; or Other (with a required description)

**AND** Grant Status = Inactive and the inactivation date is recorded

**AC 4: The Veteran gets the Inactive Case Letter after 90 business days without contact**

**GIVEN** no Veteran contact has been recorded for 90 consecutive business days

**THEN** the system generates the Inactive Case Letter (approved email; letter template pending approval) with: Date, Veteran Full Name, Veteran Mailing Address Block, State Abbreviation, Grant Number, SAH Agent Email, RLC Mailing Address Block, SAH Agent Phone Number, Ext Number and SAH Agent Name

**AND** sends it by the Veteran's preferred contact method; otherwise by secure email if the email is validated; otherwise through a "Mail Letter" task for the Agent (LGYSAH-3529)

**AND** saves it as {Veteran First Name} {Veteran Last Name} Inactive Case Letter.pdf, Category Veteran Data, Type Inactive Case Letter

**AC 5: The Veteran is warned 30 days before an inactive case closes**

**GIVEN** Grant Status = Inactive for 60 consecutive business days

**THEN** the system generates the approved "Closing Due to Inactivity" letter and email with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, Grant Type, SAH Agent Email, SAH Agent Phone Number, Ext Number and SAH Agent Name

**AND** sends it the same way as AC 4 and saves it as {Veteran Full Name} Closing Due to Inactivity.pdf, Category Veteran Data, Type Closing Due to Inactivity Letter

**AC 6: An inactive case closes after 90 business days**

**GIVEN** Grant Status = Inactive for 90 consecutive business days AND the Closing Due to Inactivity Letter was sent

**THEN** the system sets Grant Status = Closed and Status = Closed - Inactive

**AC 7: Eligible Veterans with no active case get the annual contact letter**

**GIVEN** the Annual Contact Letter batch job runs (enabled through its SAH Admin setting)

**THEN** it selects Veterans where: 365 days have passed since the Last Veteran Contact on their most recent grant case; no date of death; Ancillary Decision Type = ESHA or ESAH; Available Grant Amount > 0; Available Grant Uses > 0; and no active grant case (one letter per Veteran)

**AND** for each, generates the approved "No recent contact to veteran - annual letter" with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, Ext Number, SAH Agent Email and SAH Agent Name

**AND** saves it to the most recently closed case as {Veteran First Name} {Veteran Last Name} Annual Contact Letter.pdf, Category Veteran Data, Type Annual Contact Letter, and sets Last Veteran Contact to the send date

**AND** emails it when the contact method is Electronic; queues it to the Print Center when the contact method is Paper Mail or there is no email

**AC 8: Admins can see each annual contact run**

**GIVEN** a SAH Admin opens the batch job settings (LGYM-25132)

**THEN** the Annual Contact Letter job shows in the list with its last run time and configuration

**AND** each run's details list, for every letter: Veteran Name, Grant Case ID, Contact Method (email or print center), Print Center Queue ID and Sent Time

**AND** job logs never contain business information, only counts, job information and system errors

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-18561 | Feature | Adjust Task Due Dates After Case is Unsuspended (former CR LGYDSO-4570) | AC 1, AC 2 |
| LGYSAH-3375 | Story | Managing Inactive cases | AC 3, AC 6 |
| LGYSAH-3218 | Story | Managing Inactive Cases: Inactive Case Letter | AC 4 |
| LGYSAH-3299 | Story | Managing Inactive Cases: Closing Due to Inactivity Letter | AC 5 |
| LGYSAH-3513 | Story | Annual contact letter to all Veterans who meet the requirements | AC 7 |
| LGYSAH-3155 | Story | Log Annual Contact Letter results to Batch Jobs history | AC 8 |
| LGYSAH-3521 | Story | Managing Inactive Cases: Request for Veteran to Contact SAH Agent Letter | See A1 |

### Open questions for PO review

1. Reactivating an inactive case: no child ticket covers resuming an inactive case (only unsuspending). Is there a "Reactivate Case" action, and who can use it?
2. The suspend action itself (LGYSAH-3217) is not linked to this epic. Link it?
3. The Inactive Case Letter template is still "pending approval" in LGYSAH-3218. Is it approved?
4. Closing letter delivery: a January 2025 comment says LGYSAH-3299 was missed when the "Mail Letter" fallback was added to other letters. AC 5 adds it. Update the ticket?
5. LGYSAH-18561 is planned as a January 2027 deliverable (Oct 19, 2026 PO review). Confirm it fits the new sprint plan.
6. Print Center cost: comments say the Print Center is budgeted for annual contact letters only. Confirm no other letter uses it.

---

## LGYSAH-19128: [NWO A3] Stop and Tell (reusable pattern) (Cross-stage)

_NWO A3. Replaces cancelled feature LGYSAH-19041; the child tickets are unchanged._

### Summary

[NWO A3] Stop and Tell (reusable pattern) (Cross-stage)

### Description

As a SAH user, I want one consistent way to stop a grant case (close, withdraw, deny or revoke) and tell the people who need to know, so that every stopped case ends with the right status, no open work and a clear record of why.

**Business Context:**
- "Stop and Tell" is a reusable pattern. Every stop follows the same steps: record the reason, set the case and grant status, cancel open work, and send or log the communication.
- Two stops exist in the child tickets today:
  1. A permitted user withdraws a case before eligibility is established.
  1. The system closes a case when no disability claim exists.
- The same pattern is used for the other stops in the epic scope: hard denials (with Central Office review first) and revocations, across exceptions X4, X8, X9, X13, X27 and X44.

**Definitions:**
- **Cancel open work:** every open or on-hold workbucket task on the case is set to Cancelled, not Completed, so reports never show work as done when it was not.

**Referenced, not restated:**
- Eligibility Established Date: LGYSAH-3278, LGYSAH-3462, LGYSAH-3495
- Case assignment rules: LGYM-22936, LGYM-21813
- VBMS disability claim check: LGYM-24917

**Out of scope:**
- The letters for each stop: owned by the letter epics (L-R1, L-R2, L-R6, L-R14)
- Reopening a stopped case

**Consolidates:** LGYSAH-3398, LGYSAH-3213

### Acceptance Criteria

**AC 1: Every stop sets the status, records the reason and cancels open work**

**GIVEN** a grant case is stopped by any path in this epic

**THEN** the system:
- saves the reason for the stop on the case
- sets Grant Status = Closed and Status to the value for that stop (for example, Closed – Withdrawn)
- sets every open or on-hold workbucket task on the case to Cancelled
- records who stopped the case and when

**AC 2: Permitted users can withdraw a case before eligibility is established**

**GIVEN** a Coordinator, Assistant Adaptation Officer, Adaptation Officer, Assistant Director or Central Office user is working on a case

**WHEN** Eligibility Established Date = null

**THEN** the user can access a "Withdraw Case" action on the case

**AND** other roles do not see the action, and it is not available once eligibility is established

**AC 3: The user records a reason before the withdrawal is saved**

**GIVEN** a permitted user selects "Withdraw Case"

**THEN** a pop-up displays:
- a required text field "Reason for Withdrawal"
- "Contact VSC of jurisdiction to withdraw Veteran application and close case."
- "Clicking the cancel button will cancel this action without saving any changes."
- "Clicking the save button will update the case status to Closed - Withdrawn, the grant status to Closed, and close any open tasks."
- "Cancel" and "Save" buttons

**WHEN** the user clicks "Cancel"

**THEN** nothing is saved and the pop-up closes

**WHEN** the user clicks "Save" (enabled only after a reason is entered)

**THEN** the system saves the reason and stops the case per AC 1 with Status = Closed – Withdrawn

**AC 4: The system closes the case when no disability claim exists**

**GIVEN** a grant case is created with Grant Type != IL

**WHEN** the case is assigned to a Coordinator under the assignment rules AND no disability claim is found when VBMS is queried

**THEN** the system does not notify the Coordinator of the assignment

**AND** stops the case per AC 1 with Status = Closed – Withdrawn

**AND** does not send a letter to the Veteran (the VSC handles that communication)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3398 | Story | Case Withdrawal | AC 1, AC 2, AC 3 |
| LGYSAH-3213 | Story | Grant Case Processing: Intake: Close case when Claim Does Not Exist | AC 1, AC 4 |

### Open questions for PO review

1. No-claim letter: LGYSAH-3213 AC 1 still says the system sends a letter (LGYM-27285). Comments from January 2025 say no letter is sent because the VSC handles it. AC 4 follows the comments. Should the ticket be updated?
2. VBMS claim check: a January 2025 comment says the VBMS query was not integrated when the story was tested. Is the check live now, or is AC 4 still blocked?
3. Denials and revocations: the epic scope includes hard denials (with CO review) and revocations, but no child tickets cover them yet. Should stories be added here, or do those stops live in the stage epics?
4. Reason on system stops: AC 1 asks for a reason on every stop. For the automatic no-claim close, should the system write a standard reason (for example, "No disability claim found")?

---

## LGYSAH-19127: [NWO R2] Eligibility and entitlement decided (Intake)

_NWO R2. Replaces cancelled feature LGYSAH-19042; the child tickets are unchanged._

### Summary

[NWO R2] Eligibility and entitlement decided (Intake)

### Description

As a SAH Coordinator, I want the system to check the Veteran's claim, entitlement and prior grant use before a case is worked, and to route each result to the right review, so that only eligible Veterans move forward and the rest are suspended, closed or helped to file.

**Business Context:**
- Part of the first intake loop with R1 (swarm).
- The system reads the Veteran's SAHSHA entitlement from the profile. When there is none, it checks VBMS for claims:

| Claim State | Meaning | Next step |
|---|---|---|
| Entitled (ESAH, ESHA) | SAHSHA entitlement granted | Coordinator Claim Review |
| Pending | A SAHSHA claim is in progress | Coordinator "Claim in Progress" task |
| EP290 needed | Other claims exist, none for SAHSHA | System submits an EP290 (290HUSG) to VBMS; then Pending |
| 526ez needed with SAHSHA | No claim ever filed | Case closed and the no-claim letter sent (A3, L-R2) |

- The Coordinator confirms the claim and the Section 202 indicator. Claims that need correction go to the AAO.
- Prior use: before the 26-4555 review, the system checks the Veteran's prior grants against the usage and dollar limits. Subsequent use is exception X10.
- Grant numbers are generated at creation and set to the grant type sequence at eligibility.

**Definitions:**
- Section 202: a flag that sends first-time-use conditional approvals to CO review.
- Natural Disaster grants do not count toward usage or dollar limits.

**Referenced, not restated:**
- Profile refresh and entitlement scenarios: R1 (LGYSAH-19131), LGYSAH-3315, LGYSAH-3203, LGYSAH-3256
- Case assignment and Agent confirmation: R3 (LGYSAH-19121), LGYSAH-3247, LGYSAH-3415, LGYSAH-3424
- Close when no claim exists: A3 (LGYSAH-19128), LGYSAH-3213; no-claim and eligibility letters: L-R2 (LGYSAH-19116), LGYSAH-3432, LGYSAH-3222
- Empty entitlement review: V-IN-2 (LGYSAH-19098), LGYSAH-3141
- Prior use denial letters: L-R6 (LGYSAH-19114)
- Suspend pattern: A2 (LGYSAH-19129)
- VBMS upload: LGYSAH-3352

**Consolidates:** LGYSAH-3372, LGYSAH-3582, LGYSAH-3373, LGYSAH-3150, LGYSAH-3239, LGYSAH-3293, LGYSAH-3139, LGYSAH-3403, LGYSAH-3439, LGYSAH-3526, LGYSAH-3495, LGYSAH-3388, LGYSAH-3187.

### Acceptance Criteria

**AC 1: The system finds the Veteran's claim state**

**GIVEN** a Coordinator is assigned a case AND Grant Type is not IL

**THEN** the system refreshes the Veteran's profile; ESAH or ESHA means entitled, NESAH or NESHA means not entitled

**AND** when neither is on the profile, the system queries VBMS for claims (a claim in status PEND, RC, RDC, RFD, RW or SRFD is in progress) and sets the SAHSHA Claim State as in the table above

**AND** when an EP290 is needed, the system submits a 290HUSG End Product to VBMS for the Veteran and sets the state to In Progress; failed calls are handled and reported

**AC 2: The Coordinator sees a claim in progress**

**GIVEN** a SAHSHA claim is in progress or an EP290 was submitted

**THEN** the Coordinator gets the "Claim in Progress" task (in-app notification) showing the claim status

**AND** when the entitlement later arrives (R1), the Claim Review task is created

**AC 3: The Coordinator reviews the claim and Section 202**

**GIVEN** the Veteran is entitled

**THEN** the Coordinator gets the "Claim Review" task (in-app notification; due in 7 business days), showing "Confirm whether the Veteran's claim meets requirements"

**AND** must answer "Does Section 202 apply to this claim?" (Yes sets the Section 202 flag on the case) and "Is the claim sufficient and adequate for SAHSHA entitlement?"

**AND** Yes resolves the task; No asks "Do corrections need to be made to the claim?", and Yes sends it to the AAO

**AC 4: The AAO suspends or closes a case whose claim needs correction**

**GIVEN** the Coordinator sends a claim for correction

**THEN** the AAO gets the "AAO Claim Review" task (in-app notification; due in 5 business days), showing "This claim has been flagged as needing correction. Review the case and respond with your decision.", with "Can the case proceed if the rating is corrected?" and a required rationale

**WHEN** the AAO answers Yes ("Submitting will resolve this task and suspend this case while claim corrections are pending.")

**THEN** Grant Status = Suspended, the Coordinator is notified, the suspension is logged and the Service Center is emailed

**WHEN** the AAO answers No ("Submitting will resolve this task and close this case.")

**THEN** the case is closed

**AC 5: The system checks prior use, and the AAO reviews Veterans at the limit**

**GIVEN** the Coordinator confirms the assigned Agent

**THEN** the system checks prior use: the Veteran is at the limit when approved grants reach the maximum number of uses, or (without TRA) prior PH, AH or IL grant dollars reach the maximum for the type; Natural Disaster grants are left out

**WHEN** the Veteran is at a limit

**THEN** the AAO on the Agent's case team gets the "Prior Use Review" task (in-app notification), showing "Review Veteran's prior grant use" and "Based on the Veteran's prior grant usage(s), can the case proceed?"

**AND** Yes ("Submitting will resolve this task.") creates the 26-4555 Review or Create Grant Application Record task; "No. Maximum amount reached." or "No. Maximum usages reached." denies the case with the letter for the grant type (L-R6)

**AC 6: The system finds or files the 26-4555**

**GIVEN** the Coordinator confirms the assigned Agent AND Grant Type is PH or AH

**THEN** the system checks for a Grant Application record and a 26-4555 on the case, and the most recent 26-4555 in the Veteran's eFolder (retrieving it when only the eFolder has it)

**AND** when the case has the application but the eFolder does not, the system generates the 26-4555 from the record (or uses the uploaded document) and uploads it to the eFolder

**AND** when neither exists, the Agent is prompted to reach out to the Veteran to complete a 26-4555

**AC 7: The Agent reviews the 26-4555**

**GIVEN** the 26-4555 and Grant Application record exist (or the Agent created the record) AND prior use is clear (or the AAO allowed the case to proceed)

**THEN** the Agent gets the "26-4555 Review" task (in-app notification; due in 7 business days) and indicates whether the application is sufficient to move on to the interview

**AC 8: Grant numbers follow the grant type and use**

**GIVEN** a grant case is created

**THEN** Grant Number = SAH or IL plus the case number

**WHEN** the Eligibility Date is first saved

**THEN** Grant Number becomes the grant type code plus the next number in that type's sequence (PH and IL share one sequence; AH has its own), with subsequent use handled by type

**WHEN** the grant reaches Final Approval (AO, or VR&E Officer for IL)

**THEN** a "-Y" suffix is added for the Veteran's count of approved grants, or "-ND" when the grant is a Natural Disaster grant

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3372 | Story | Intake: Validation checks prior to Coordinator claim review task assignment | AC 1 |
| LGYSAH-3582 | Story | Integration - Check for pending Claim | AC 1 |
| LGYSAH-3373 | Story | Integration - Submit EP290 on behalf of veteran | AC 1 |
| LGYSAH-3150 | Story | Intake: Coordinator Task when Claim In Progress | AC 2 |
| LGYSAH-3239 | Story | Intake: Coordinator Claim Review For SAH/SHA/TRA Grants | AC 3 |
| LGYSAH-3293 | Story | Intake: AAO Claim Review | AC 4 |
| LGYSAH-3139 | Story | Intake: Validate Prior Use | AC 5 |
| LGYSAH-3403 | Story | Intake: AAO Prior Use Review | AC 5 |
| LGYSAH-3439 | Story | Intake: 26-4555 Existence Validation | AC 6 |
| LGYSAH-3526 | Story | Intake: Upload 26-4555 to Veteran eFolder | AC 6 |
| LGYSAH-3495 | Story | Intake: 26-4555 Review | AC 7 |
| LGYSAH-3388 | Story | Intake: Generating a grant number | AC 8 |
| LGYSAH-3187 | Story | Grant Approval Concurrence: Append Grant Number with Suffix | AC 8 |
| LGYSAH-3213 | Story | Intake: Close case when Claim Does Not Exist | See A3 |
| LGYSAH-3432 | Story | Intake: Generate letter if no claim exists | See L-R2 |
| LGYSAH-3222 | Story | Intake: Send Eligibility Letter | See L-R2 |
| LGYSAH-3424 | Story | Intake: Confirm or Override Agent Case Assignment | See R3 |
| LGYSAH-3141 | Story | SAHSHA Entitlement: Coordinator review empty entitlement scenario | See V-IN-2 |
| LGYSAH-12566 | Task | EP290HUSG is not being created when a claim exists in VBMS | AC 1 (fix) |
| LGYSAH-4166 | Task | Sdocs: Generate letter if no claim exists | See L-R2 (build) |
| LGYSAH-18077 | Task | Dev Task: Update the "No Claim Exists" email signature block | See L-R2 (build) |
| LGYSAH-7449 | Task | SF Dev - PDF-Upload 26-4555 | AC 6 (build) |
| LGYSAH-15677 | Task | Data Migration - Map Grant Number data to SAH Grant Application Sequence records | AC 8 (migration) |
| LGYSAH-7872 | Task | SF Dev: Data field updates (External Id, Originating Application) | None (migration) |
| LGYSAH-4285 | Task | Intake Data Migration - Data Storage Evaluation and Tables | None (migration) |
| LGYSAH-3904 | Task | SF Dev - Generate Conditional Approval Letter - Master PDF Letter Template | None (belongs with L-R6) |
| LGYSAH-3781 | Task | Worked on auditing Letter user stories | None (analysis task) |

### Open questions for PO review

1. The Section 202 indicator is part of this epic's scope. Confirm the Coordinator Claim Review is the only place it is set.
2. AAO Claim Review: the task outcome for the suspend path is "to be confirmed" in LGYSAH-3293. What is it, and how does the case resume when the rating is corrected (A2)?
3. Subsequent use (X10) is in scope. Is there a story for the subsequent use eligibility path beyond the grant number and letter?
4. LGYSAH-3150 still references old LGYM story numbers. Update the references?
5. Unlink the migration, analysis and letter-template tasks (7872, 4285, 3904, 3781), or move 3904 to L-R6?

---

## LGYSAH-19126: [NWO R8] Price tested; grant amount calculated (Final Approval)

_NWO R8. Replaces cancelled feature LGYSAH-19043; the child tickets are unchanged._

### Summary

[NWO R8] Price tested; grant amount calculated (Final Approval)

### Description

As a SAH Agent, I want to compare the builder's price with the VA estimate and then calculate the grant for the Veteran's plan, so that the Veteran is not over or under charged and the grant amount is correct, within the funds available, and shown step by step.

**Business Context:**
- Cost analysis compares the agreed price and cost breakdown with the VA estimate. If the difference is significant, the Veteran gets a letter and decides how to proceed.
- The grant plan calculation then works out the grant from the plan type and the funds the Veteran has left, and the Agent records the amount the Veteran requests.
- Veteran funds above the grant must be verified as liquid before approval (exception X36).
- Plan 4 (PH) and Plan 5 (AH) skip cost analysis and go to the grant calculation at Final Approval.

**Definitions:**
- Grant Funds Available: the most the Veteran can still receive for this grant type, after funded and closed grants.
- Total Grant Amount = Original Grant Amount + approved Supplemental Grant Amounts - Refund Amount.
- Allowable fees: Architect's Fee, Attorney's Fee, up to 10 Other Allowable Costs and Fees, and Allowable Closing Costs.

**Referenced, not restated:**
- Builder document approval: LGYSAH-3326; Review Bids: LGYSAH-3527
- Overcharge and undercharge letters: LGYSAH-3335, LGYSAH-3395
- Conditional Approval reviews: LGYSAH-3617, LGYSAH-3540
- Calculation rules: VA M26-12, Appendix C, section 4.d

**Consolidates:** LGYSAH-3602, LGYSAH-3453, LGYSAH-3421, LGYSAH-3575, LGYSAH-3212, LGYSAH-18407.

### Acceptance Criteria

**AC 1: The Agent performs a cost analysis**

**GIVEN** the builder documents are approved (LGYSAH-3326) AND the grant is PH (not Plan 4), AH (not Plan 5) or IL

**THEN** the Agent is assigned the "Perform Cost Analysis" task (in-app notification; due in 5 business days; reminder on day 6), showing the approved builder documents

**AND** the Agent picks "Cost Estimator Utilized" (VA Cost Estimator, or Contractor Itemized Cost Breakdown by default), answers "Itemize and Calculate Project Costs?", and enters builder and VA costs (materials, labor, overhead/admin, plans and permits)

**AND** when itemized, each Total Project Cost is the sum of its parts and read-only; when not, both totals are entered and required

**AC 2: The system shows the cost difference and the Agent judges it**

**GIVEN** both totals are entered

**THEN** "Cost Difference" = Builder Total - VA Total (red when above 0, green when below 0) and "Percentage Difference" = Cost Difference / Builder Total are shown and saved to the case

**AND** the Agent must answer "Is there significant overcharging?" (difference above 0) or "Is there significant undercharging?" (below 0); Yes sets the matching indicator on the case

**AC 3: The Veteran is told of significant over or undercharging and decides**

**GIVEN** the Agent marks significant over or undercharging

**THEN** a "Send Letter to Veteran" button sends the overcharge (LGYSAH-3335) or undercharge (LGYSAH-3395) letter by the preferred contact method and shows that it was sent

**AND** the Agent can upload the Veteran's decision (Category Construction Data, Type Veteran Acknowledgment Charging) and must record "How does the veteran wish to proceed?"

**AC 4: The cost analysis ends by the Veteran's decision**

**GIVEN** the Agent submits the "Perform Cost Analysis" task

**WHEN** there is no significant issue, OR the Veteran chooses "Continue with project costs as-is"

**THEN** the builder is notified that the cost analysis is complete and the "Perform Grant Plan Calculation" task is created

**WHEN** the Veteran chooses "Work with builder to address issues"

**THEN** a new "Review Builder Documents" task is assigned to the Agent

**WHEN** the Veteran chooses "Search for a new builder" ("Submitting will remove the builder from the case.")

**THEN** a new "Review Bids" task is assigned to the Agent, the Veteran is emailed to tell the builder, and the builder is removed from the case and loses portal access to it

**AC 5: The Agent completes the grant plan calculation**

**GIVEN** the cost analysis allows it to proceed (AC 4), OR a PH Plan 4 or AH Plan 5 case reaches Final Approval

**THEN** the Agent is assigned the "Perform Grant Plan Calculation" task (due in 5 business days), showing the fields for the grant type and plan (IL: Total Project Cost; AH: Cost of Adaptations; PH: plan costs, mortgage balance and allowable fees), the Grant Funds Available, and the Calculated Grant Amount

**AND** the Agent enters the Requested Grant Amount (no more than the Calculated Grant Amount) and, for PH and AH, any reimbursement and PBR amounts requested

**WHEN** the Agent submits ("Submitting will resolve this task and save all values entered.")

**THEN** Original Grant Amount = the lower of the Calculated and Requested Grant Amounts, and all values are saved

**AC 6: The system calculates the grant for the plan**

**GIVEN** the Agent is on the grant plan calculation

**THEN** the Calculated Grant Amount is worked out as follows, never above Grant Funds Available:

| Grant | Calculation |
|---|---|
| PH Plan 1 | ½ (housing or construction cost + land) + allowable fees |
| PH Plan 2 | lower of ½ (construction + land) and unpaid mortgage + ½ construction, + allowable fees |
| PH Plan 3 | Grant Funds Available when remodeling cost is at or above it; otherwise the lower of ½ remodeling + ½ (land + housing) and ½ remodeling + unpaid mortgage, at least the remodeling cost, + allowable fees |
| PH Plan 4 | lower of ½ (housing + land) and the unpaid mortgage, each + allowable fees |
| AH | cost of adaptations + allowable fees |
| IL | Total Project Cost |

**AC 7: The system calculates the funds available**

**GIVEN** a grant case

**THEN** Grant Funds Available =
- PH or AH, no TRA and no natural disaster: the maximum for the type - funded and closed grants of that type (no TRA, no natural disaster) - this case's Total Grant Amount
- PH or AH with TRA: the maximum temporary grant amount for the type
- PH or AH, natural disaster without TRA: the maximum for the type
- IL: the maximum IL amount - funded and closed IL grants

**AND** the maximums come from the enterprise grant usage limit settings

**AC 8: The calculation steps are shown and match the saved amount**

**GIVEN** an Agent, Coordinator, AO or AAO opens the Review step of "Perform Grant Plan Calculation"

**THEN** a read-only "Grant Calculation Steps" panel shows numbered sections, each option with its formula, "✓ Used" on the option used, the allowable fees, the calculated grant, the maximum, and the Approved grant amount

**AND** every value matches the stored calculation, the approved amount equals the Calculated Grant Amount, and rerunning the calculation refreshes the panel

**AND** section titles are headings, every amount has a text label, and "✓ Used" is text, not color alone

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3602 | Story | Cashflow Analysis: Agent Perform Cost Analysis | AC 1 to AC 4 |
| LGYSAH-3453 | Story | Cashflow Analysis: Grant Plan Calculation | AC 5 |
| LGYSAH-3421 | Story | Calculation Scenarios: Grant Plan Calculation | AC 6 |
| LGYSAH-3575 | Story | Calculation Scenarios: Grant Funds Available | AC 7 |
| LGYSAH-3212 | Story | Calculation Scenario: Total Grant Amount | AC 7 (definition) |
| LGYSAH-18407 | Story | Show Calculation Steps: Perform Calculation | AC 8 |

### Open questions for PO review

1. X36 (Veteran funds above the grant verified as liquid before approval) has no story here. Story needed, or is it covered in G3?
2. PH Plan 1: 3421 uses "Construction Costs + Land Cost", but the Plan 1 inputs list Housing Unit Cost. Testing on 18407 also questioned the Plan 1 result (defect LGYSAH-18775). Confirm which cost Plan 1 uses.
3. AH: the 3421 formula text shows edits in progress ("-+"). Confirm whether allowable fees are added for AH, and whether AH has fees at all, since fee fields are shown only for PH.
4. Grant Funds Available for PH with natural disaster ignores prior use. Confirm that is the intended rule.
5. "Search for a new builder": should the builder bid be marked not selected, or unlinked from the case? (Open in 3602 comments.)
6. Can the funds available calculation run on the AWS side, as raised in 3575?

---

## LGYSAH-19125: [NWO A4] Side Quest With a Bookend (reusable pattern) (Cross-stage)

_NWO A4. Replaces cancelled feature LGYSAH-19044; the child tickets are unchanged._

### Summary

[NWO A4] Side Quest With a Bookend (reusable pattern) (Cross-stage)

### Description

As a SAH Agent, I want work that runs alongside the main path (a "side quest") to start when it is needed and be checked at a fixed point later (its "bookend" gate), so that the case keeps moving while the side work is done, and cannot pass the gate until it is finished.

**Business Context:**
- A side quest runs in parallel with the main path. It does not block the next step, but it must be finished before its bookend gate (for example, G1 to G4).
- Each side quest, its trigger, owner and bookend gate are listed on the Side Quests sheet of the epic sequence workbook.
- The first side quest with a child ticket is POA gathering and review (X17): when the Veteran has a fiduciary or competency indicator, or the Agent starts it manually, the Agent gathers a power of attorney and gets it approved by NPG.
- The pattern covers exceptions X11, X17, X21, X25, X28, X34 and X35.

**Definitions:**
- **Valid POA document:** Category = Veteran Data, Type = Power of Attorney, Status = Accepted, and Expiration Date later than today or blank.
- **NPG:** the National Practice Group that reviews and approves POAs.

**Referenced, not restated:**
- Confirm Case Assignment task: LGYSAH-3424 (the side quest starts after it)
- Other intake tasks that run in parallel: LGYSAH-3495, LGYSAH-3256, LGYSAH-3439, LGYSAH-3139
- NPG SharePoint pending list (VA SharePoint)

**Consolidates:** LGYSAH-3242

### Acceptance Criteria

**AC 1: A side quest runs in parallel and is enforced at its bookend gate**

**GIVEN** a side quest listed on the Side Quests sheet is started on a case

**THEN** its task runs in parallel with the main path tasks and does not block them

**WHEN** the case reaches the bookend gate for that side quest

**THEN** the gate blocks the move until the side quest is resolved

**AC 2: The POA side quest starts automatically or manually**

**GIVEN** the Confirm Case Assignment task (LGYSAH-3424) is complete

**WHEN** the Veteran's profile has a fiduciary indicator OR a competency indicator, OR the case owner clicks the "Start POA Gathering" case action

**THEN** the system creates the "POA Gathering and Review" task for the Agent, with an in-app notification and a due date 5 business days from creation, running in parallel with the other intake tasks

**AC 3: The system reuses a valid POA from the Veteran's other cases**

**GIVEN** the task is created AND the Veteran has other grant cases

**WHEN** a valid POA document exists on another of the Veteran's grant cases

**THEN** the system copies it to this case

**AC 4: The Agent confirms whether a POA is required**

**GIVEN** the Agent opens the task

**THEN** the task shows any valid POA documents, "Veteran has a fiduciary indicator." and/or "Veteran has a competency indicator." when they apply, and the required question "Is a power of attorney required?"

**WHEN** the Agent answers No

**THEN** "Submitting will resolve this task."; on submit the task is resolved

**WHEN** the Agent answers Yes

**THEN** the task displays "Check VBMS for an applicable POA document and upload to the case. If a POA is not available from VBMS, contact the Veteran to request the document.", an upload (Category = Veteran Data, Type = Power of Attorney, Status = Review Requested, with Expiration Date) and "Does the Veteran wish to proceed with POA process?"

**AND** if the Veteran does not wish to proceed, the Agent can submit to resolve the task

**AND** "Send to NPG" and "Is the POA approved by NPG?" appear only when a POA is required

**AC 5: The Agent sends the POA to NPG and records the decision**

**GIVEN** at least one POA document is uploaded

**THEN** the task displays "Review POA document before submitting to NPG." and a "Send to NPG" button

**WHEN** the Agent clicks "Send to NPG"

**THEN** the task shows the details to enter in the NPG SharePoint list (Veteran's name, Review Type = POA Review, Grant Number and the Veteran's mailing address, city, state and zip), a link to the list, and the required question "Is the POA approved by NPG?"

**WHEN** NPG approves (Yes)

**THEN** the POA document Status = Accepted, the Agent enters a required "Date POA Approved", and adds or updates the POA agent as a point of contact (Alternate Contact record type) with "POA Approved" checked; "Submit" is enabled once at least one point of contact has "POA Approved" and resolves the task

**WHEN** NPG does not approve (No)

**THEN** "Address issues raised by NPG before submitting." is shown, the POA document Status = Returned, and the task displays "Work with the Veteran to resolve the issues identified by NPG and upload a revised power of attorney." with an upload; once a revised POA is uploaded, "Send to NPG" starts AC 5 again

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3242 | Story | POA Gathering and Review | AC 2 to AC 5 |

### Open questions for PO review

1. AC 1 (parallel side quest enforced at its bookend gate) comes from the epic scope. Which gate is the bookend for the POA side quest, and which side quests need stories next (X11, X21, X25, X28, X34, X35)?
2. Data source: an April 2025 comment says the source of the fiduciary and competency indicators was not found, and "POA Needed" does not exist in SPR. Are both indicators available from SPR now?
3. LGYSAH-3242 was returned to development in May 2025 (fields showing when they should not). Confirm the fix matches AC 4.
4. A July 2024 comment lists fields to save on the case: POA Needed, POA Expiration Date, POA Approval Date. Are these still needed?

---

## LGYSAH-19124: [NWO R7] Scope settled: plans, builder and price (Final Approval)

_NWO R7. Replaces cancelled feature LGYSAH-19045; the child tickets are unchanged._

### Summary

[NWO R7] Scope settled: plans, builder and price (Final Approval)

### Description

As a SAH Agent, I want to record the Veteran's bids and chosen builder, confirm the builder is registered and able to work, and collect and check the builder's plans, contract and documents, so that the project scope and price are settled before the cost analysis.

**Business Context:**
- Final Approval starts with bids. The Veteran needs 3 bids or an approved bid waiver.
- The builder list is a starting point only; the Veteran is free to choose any builder.
- The chosen builder must be registered with VA and able to work. Builder accounts, contacts and payment accounts are kept in SAHSHA (EN-1).
- The Agent picks which plans and documents the builder must submit, then checks them against the requirements and contract elements.
- Exception X31 applies.

**Referenced, not restated:**
- Conditional Approval decision: G2 (LGYSAH-19102), LGYSAH-3617
- Grant calculation for the preliminary grant amount: R8 (LGYSAH-19126), LGYSAH-3421
- Builder registration, contacts and portal: EN-1 (LGYSAH-19105), LGYSAH-5313, LGYSAH-3309
- Special equipment and MPR waivers that hold the review: V-FA (LGYSAH-19092)
- Cost analysis after the documents are approved: R8, LGYSAH-3602

**Consolidates:** LGYSAH-3527, LGYSAH-3345, LGYSAH-3251, LGYSAH-3450, LGYSAH-8425, LGYSAH-3497, LGYSAH-3326. Also traced: LGYSAH-18573 to LGYSAH-18580 (contacts and payment accounts; see open questions).

### Acceptance Criteria

**AC 1: The Agent records the bids and the Veteran's choice**

**GIVEN** a case moves from Conditional Approval to Final Approval (Coordinator or CO approval)

**THEN** the Agent is assigned the "Review Bids" task, showing the Veteran's scenario, where the Agent can upload bids on the Veteran's behalf and record builder name, email and bid amount

**AND** the system shows a Preliminary Grant Amount for each bid, using the bid amount in the grant calculation (LGYSAH-3421)

**AND** the Agent selects the bid the Veteran chose

**WHEN** 3 or more bids are complete (document, builder name, email and amount) ("Submitting will take you to the "Confirm Builder Account" task.")

**THEN** the "Confirm Builder Account" task is created

**WHEN** fewer than 3 bids are complete

**THEN** the "Bid Waiver" task is created

**AC 2: A bid waiver is reviewed when there are fewer than 3 bids**

**GIVEN** the Agent selects a bid with fewer than 3 bids

**THEN** the Agent gets the "Bid Waiver" task (in-app; due in 5 business days), uploads the waiver and answers "Is the bid waiver sufficient for higher level review?"

**AND** Yes ("Submitting will create a review for concurrence task for the AAO.") gives the AAO the "AAO Bid Waiver Review" task, showing "A bid waiver has been submitted. Review the case and respond with your decision." and "Is the bid waiver sufficient?"

**AND** the AAO approves (Confirm Builder Account is created), returns it for more information (the Agent can continue the waiver), or rejects it (the Agent returns to Review Bids)

**AC 3: The system looks up the builder**

**GIVEN** the Agent searches for the chosen builder

**THEN** the system looks for an exact match by Builder ID, then email, then name, address and phone together; with no exact match it links to a list of close matches

**AND** for a found builder it returns the builder's details and whether the builder is able to work (active registration and license)

**AC 4: The Agent confirms the builder account and contacts**

**GIVEN** 3 complete bids were recorded, or the AAO approved the bid waiver

**THEN** the Agent gets the "Confirm Builder Account" task to select the Builder Account matching the bid and one or more Builder Contacts to link to the case

**AC 5: The Agent selects the documents the builder must submit**

**GIVEN** the builder account is confirmed AND builder registration is complete

**THEN** the Agent gets the "Select Builder Documents" task, showing "Select documents that are required from the builder in addition to the contract, VA addendum, cost breakdown, and disbursement schedule." and a checklist of plans and specifications (for example plot, foundation and floor plans, elevations, electrical and mechanical plans, VA Form 26-1852 Description of Materials, manufacturer's specification sheets)

**AND** the selected documents show as required in the builder's portal

**AC 6: The Agent reviews the builder documents**

**GIVEN** the builder uploads documents (Category Construction Data)

**THEN** the Agent gets the "Review Builder Documents" task, with the required documents and the contract elements as checklists, each with a note

**AND** the Agent can send feedback to the builder; the task reopens when the builder resubmits

**WHEN** "Are the builder documents complete and sufficient?" = Yes AND all MPR waiver and special equipment requests are resolved

**THEN** on submit ("Submitting will resolve this task.") the builder is notified in the portal that the documents are accepted, and the cost analysis starts (R8)

**AND** when a condition is not met, the task shows which one

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3527 | Story | Establish Builder and Collect Builder Docs: Review Bids | AC 1 |
| LGYSAH-3345 | Story | Establish Builder and Collect Builder Docs: Bid Waiver | AC 2 |
| LGYSAH-3251 | Story | Establish Builder and Collect Builder Docs: AAO Bid Waiver Review | AC 2 |
| LGYSAH-3450 | Story | Establish Builder and Collect Builder Docs: Lookup Builder ID | AC 3 |
| LGYSAH-8425 | Story | Establish Builder and Collect Builder Docs: Confirm Builder Account | AC 4 |
| LGYSAH-3497 | Story | Establish Builder and Collect Builder Docs: Select Required Builder Docs | AC 5 |
| LGYSAH-3326 | Story | Establish Builder and Collect Builder Docs: Review Builder Documents | AC 6 |
| LGYSAH-8719 | Task | Salesforce - Updates to Review Bids | AC 1 (build) |
| LGYSAH-9160 | Task | Salesforce - Updates to Review Bids - Improved UX | AC 1 (build) |
| LGYSAH-6547 | Task | SF Dev: Final Approval - Action Plan Templates | AC 1 to AC 6 (build) |
| LGYSAH-18573 | Story | Creation of a Builder Contact from "Create New Builder Account" | See EN-1 |
| LGYSAH-18574 | Story | Creation of a Builder Contact from "Create Contact" on the Account page | See EN-1 |
| LGYSAH-18575 | Story | Creation of a Compliance Inspector Contact from "Create New Compliance Inspector" | See EN-1 |
| LGYSAH-18576 | Story | Edit Compliance Inspector Contact from "Edit Contact" | See EN-1 |
| LGYSAH-18577 | Story | Single Contact can log in to both CI and Builder portals | See EN-1 |
| LGYSAH-18578 | Story | Enter Payment Account Info from Create New Builder Account | None (see open questions) |
| LGYSAH-18579 | Story | Manage Payment Accounts from the Builder Record Page | None (see open questions) |
| LGYSAH-18580 | Story | Manage Payment Accounts from the Builder Portal Profile Page | None (see open questions) |
| LGYSAH-12579 | Task | Product Test: CI Portal - CI Metrics appear in Closed tab | None (CI portal; see EN-1) |
| LGYSAH-3791 | Task | Update Builder/CI Registration workflows in Mural | None (analysis task) |
| LGYSAH-4089 | Task | Find PPM PROD Access for Registration Wireframes | None (analysis task) |
| LGYSAH-4115 | Task | Portal Task Additions for po_dor Stories | None (analysis task) |
| LGYSAH-4137 | Task | Refreshing Builder Registration Stories | None (analysis task) |
| LGYSAH-4172 | Task | Adding User Stories and ACs for updated builder registration flows | None (analysis task) |
| LGYSAH-4240 | Task | Manage Complaint flow paired with Builder Process | None (analysis task) |
| LGYSAH-4291 | Task | CI Registration Story updates | None (analysis task) |

### Open questions for PO review

1. The builder and CI contact stories (18573 to 18577) are linked to both R7 and EN-1, and the payment account stories (18578 to 18580) only here. Move all eight to EN-1, which owns builder and CI registration?
2. The payment account stories handle bank routing and account numbers and allow unmasking. Confirm the roles allowed to unmask and that field history is kept.
3. The contact stories search by full SSN to find matching Veteran contacts. Confirm this is approved and who can run it.
4. "Freedom of choice" (the builder list is only a starting point) has no story. Is any screen text or Veteran notice needed?
5. Unlink the eight analysis and registration tasks (3791, 4089, 4115, 4137, 4172, 4240, 4291) and the CI portal test (12579)?

---

## LGYSAH-19123: [NWO A1] Request and Follow Up (reusable pattern) (Cross-stage)

_NWO A1. Replaces cancelled feature LGYSAH-19046; the child tickets are unchanged._

### Summary

[NWO A1] Request and Follow Up (reusable pattern) (Cross-stage)

### Description

As a SAH user, I want one reusable way to request something, wait for it and follow up on a set schedule, so that no request is forgotten and the case moves on (or stops) when the deadline passes.

**Business Context:**
- "Request and Follow Up" is the pattern from the dev team's working-session demo: log the request, send it, wait, and repeat until the item arrives, 90 days pass, or the request is stopped.
- One generic task is used for every request, with a specific subject and description for each use (for example, "Submit request to SSD to fund the internal escrow").
- The task records who the case is waiting on in a structured "holding party" field, so hold-ups can be reported on later.
- The first concrete use in the child tickets is the non-responsive Veteran: the system sends the "Request for Veteran to Contact SAH Agent" letter at 30 and 60 business days without contact.
- Managers can change follow-up due dates; Agents cannot change due dates on tasks the workflow created.
- The pattern covers exceptions X14, X24, X26, X30, X33 and the others listed on the Exceptions sheet.

**Definitions:**
- **Veteran contact:** a contact recorded on the case under the Record the Contact pattern (A5).
- **Holding party:** who the case is waiting on (for example, Veteran, builder, Regional Counsel, another VA office).

**Referenced, not restated:**
- Recording a contact: A5 Record the Contact (LGYSAH-19090)
- "Mail Letter" task: LGYM-30289
- Letter date source (VA Form 26-39 create date): LGYSAH-3222
- Making the case inactive after 90 days: LGYSAH-3375

**Out of scope:**
- Hold-up reports by holding party (deferred D-06)
- The inactive process itself, after the final follow-up

**Consolidates:** LGYSAH-3521, LGYSAH-3364

### Acceptance Criteria

**AC 1: One generic follow-up task serves every request**

**GIVEN** a SAH user or the workflow needs something from another party

**WHEN** a request is made

**THEN** the system creates a follow-up task with a subject and description specific to the request, a due date and a "Holding party" value

**AND** the request and each follow-up are recorded on the case

**AND** the task repeats on its follow-up schedule until the item is received, the request is stopped, or 90 days pass

**AC 2: The system sends the "Request for Veteran to Contact SAH Agent" letter at 30 and 60 business days**

**GIVEN** a grant case where no Veteran contact has been recorded

**WHEN** 30 consecutive business days pass without a recorded Veteran contact, and again when 60 consecutive business days pass

**THEN** the system populates the approved letter and email templates with: Date, State Abbreviation, Grant Number, Veteran Full Name, Date Letter Sent (create date of VA Form 26-39, LGYSAH-3222), SAH Agent Name, SAH Agent Phone Number and SAH Agent Email

**AC 3: The letter goes by the Veteran's preferred method, with a mail fallback**

**GIVEN** the letter in AC 2 has been generated

**THEN** the system sends it:
- by the Veteran's preferred contact method, if one is set
- otherwise by secure email from a no-reply sender, if the Veteran has a validated email address
- otherwise by creating a "Mail Letter" task (LGYM-30289) for the Agent assigned to the case, with an in-app notification

**AC 4: The letter is saved to the grant case**

**GIVEN** the system has generated the letter

**THEN** it is saved to the grant case with:
- Document Name: {Veteran First Name} {Veteran Last Name} Request for Veteran to Contact SAH Agent Letter.pdf
- Document Category: Veteran Data
- Document Type: Request for Veteran to Contact SAH Agent Letter

**AC 5: Managers can change task due dates; Agents cannot change workflow due dates**

**GIVEN** a user opens a task

**WHEN** the user is an Assistant Adaptation Officer, Adaptation Officer, Assistant Director or Central Office user

**THEN** they can edit the task's due date

**WHEN** the user is an Agent AND the task was not created manually by that Agent

**THEN** they cannot edit the due date

**AND** Coordinators cannot edit task due dates

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3521 | Story | Managing Inactive Cases: Request for Veteran to Contact SAH Agent Letter | AC 2, AC 3, AC 4 |
| LGYSAH-3364 | Story | SAH Management Users Can Update Task Due Dates | AC 5 |

### Open questions for PO review

1. AC 1 (generic follow-up task with a holding party) comes from the epic scope and the working-session demo. No child ticket builds it yet. A story is needed before this epic can be built as a reusable pattern.
2. LGYSAH-3521 lists both the 30- and 60-day triggers with "AND" in one WHEN clause. AC 2 reads them as two separate sends. Confirm.
3. An October 2024 comment on LGYSAH-3521 says fields are missing from the letter. Has the template been finalized against the field list in AC 2?
4. Should a Veteran's reply stop the follow-up automatically (when the Agent records the contact), or does the Agent close it?

---

## LGYSAH-19122: [NWO G1] Intake exit check (Intake)

_NWO G1. Replaces cancelled feature LGYSAH-19047; the child tickets are unchanged._

### Summary

[NWO G1] Intake exit check (Intake)

### Description

As a SAH Agent, I want the case to move to Conditional Approval only when intake is truly complete (the interview is done, the rating and entitlement are established, and every intake task is closed), so that no case enters Conditional Approval with intake work still open.

**Business Context:**
- There is no "move to Conditional Approval" button. Completing the initial interview is the trigger, and it is allowed only when the exit check passes.
- The exit check requires the rating and entitlement to be established and every other intake task to be complete.
- It uses the same readiness check as G2: what is met, must-fix items that block the move, and non-blocking reminders.
- The interview also sets up Conditional Approval: plan type, TRA, institutional setting, and whether the property suitability assessment was done during the interview.
- Grant policy limits (maximum grant amounts, maximum usages, the Section 202 annual cap and the CO approval threshold for death case reimbursements) are kept as admin settings so validations and letters use current values.
- The check covers exceptions X1, X7, X12 and X13.

**Referenced, not restated:**
- "Schedule Interview" task: LGYSAH-3537
- Recording Veteran contact: A5 (LGYSAH-19090), LGYSAH-3250
- Interview checklists (SAH, SHA, IL) as S-Docs templates (VA SharePoint)
- Approved change: DSO-353494 (institutional setting for PH only)
- Enterprise settings configuration: LGYM-21929

**Consolidates:** LGYSAH-3197, LGYSAH-3401

### Acceptance Criteria

**AC 1: The exit check blocks the move until intake is complete**

**GIVEN** the Agent is on the "Complete Interview" task

**THEN** the Agent sees which exit items are met, which must-fix items block the move, and any non-blocking reminders

**AND** "Submit" is enabled only when every required field on the task is complete, every other intake task is complete, and the rating and entitlement are established

**AC 2: The Agent is assigned the "Complete Interview" task**

**GIVEN** the Agent completes the "Schedule Interview" task (LGYSAH-3537)

**THEN** the Agent on the case is assigned the "Complete Interview" task

**AC 3: The Agent confirms the interview date and format**

**GIVEN** the Agent opens the task

**THEN** the task displays "Edit the interview date and/or format if they differ from what is shown below.", the Initial Interview Date from scheduling (editable; past dates allowed) and the Interview Format (In-person, Phone or Virtual; editable)

**AND** the date is saved to the case as Initial Interview Date and recorded as a Veteran contact

**AC 4: The Agent completes the interview checklist for the grant type**

**GIVEN** the Agent is working the task

**THEN** the checklist for the grant type is available: SAH checklist (PH), SHA checklist (AH) or IL checklist (IL)

**AND** the Agent can complete it online, print it, or upload it ("Upload checklist", Category Application Data, Type Initial Interview Checklist)

**AND** the Veteran's digital acknowledgment is recorded as an event tied to the document (user, date and time)

**AND** the checklist is due by end of day 20 business days after the interview date

**AC 5: The Agent records the property suitability assessment (PH and IL)**

**GIVEN** Grant Type = PH or IL

**THEN** the task requires "Was a property suitability assessment completed during the interview?"

**WHEN** the answer is No

**THEN** the task requires "Provide a reason why the assessment was not conducted during the interview"

**AC 6: The Agent records plan type, TRA and institutional setting**

**GIVEN** Grant Type = AH or PH

**THEN** the Agent must select a plan type (AH: Plan 1 to 5; PH: Plan 1 to 4) and answer "Is the Veteran utilizing a TRA grant?"; both are saved to the grant case

**GIVEN** Grant Type = PH

**THEN** the Agent must answer "Does the Veteran live in an institutional setting?"; the answer is saved to the grant case

**AC 7: Submitting moves the case to Conditional Approval**

**GIVEN** the exit check passes (AC 1) and the Agent clicks "Submit" ("Submitting will resolve this task and move the workbasket into Conditional Approval.")

**THEN** intake is complete, the case Status = Conditional Approval, and "Date of Last Veteran Contact" = the Initial Interview Date

**AND** the Conditional Approval tasks for the Grant Type, Plan Type and TRA answer are created

**AND** for Grant Type = PH: if the assessment was done during the interview, the system saves "Property Suitability Assessment Date" = the Initial Interview Date and creates the "Property Suitability" task; if not, it creates the "Schedule Property Suitability Assessment" task

**AC 8: SAH Admins maintain the grant policy limits**

**GIVEN** a user with the SAH Admin permission set opens LGY Enterprise Settings

**THEN** they can edit one record per limit in the SAH Admin Settings category:

| Setting | Type |
|---|---|
| Maximum AH Grant Amount | Currency |
| Maximum Temporary Grant AH Amount | Currency |
| Maximum IL Grant Amount | Currency |
| Maximum PH Grant Amount | Currency |
| Maximum Temporary Grant PH Amount | Currency |
| Maximum Number of Usages Allowed | Number |
| Section 202 Annual Cap | Number |
| Amount for Death cases requiring CO approval | Currency |

**AND** validations and letters use the current values

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3197 | Story | Grant Case Processing: Intake: Complete Initial Interview | AC 1 to AC 7 |
| LGYSAH-3401 | Story | Create and maintain grant usage limits and approval amounts for workflows and validation rules | AC 8 |

### Open questions for PO review

1. Known gap: in the Dec 10 sample review with the VA POs, LGYSAH-3197 was in Ready for Review, but its code did not enable "Submit" only when the other intake tasks were complete. AC 1 restates that requirement. Confirm it is built and tested in this epic.
2. In the same review, the property suitability question was PH only in the acceptance criteria while the code (PH and IL) was correct. AC 5 follows the code. Should the ticket be updated to PH and IL?
3. The readiness check items for intake (AC 1) are not listed in any ticket. What are the must-fix items besides open intake tasks and established rating and entitlement?
4. The checklists are S-Docs templates (confirmed April 2025). Are all three built?
5. The grant limit values in LGYSAH-3401 were test values to update before go-live. Who confirms the current amounts?

---

## LGYSAH-19121: [NWO R3] Case assigned and the Veteran contacted (Intake)

_NWO R3. Replaces cancelled feature LGYSAH-19048; the child tickets are unchanged._

### Summary

[NWO R3] Case assigned and the Veteran contacted (Intake)

### Description

As a SAH Coordinator, I want each new case placed in the right region and RLC and matched to the best available Agent near the Veteran, with me confirming the choice, so that the Veteran is contacted quickly by an Agent who has capacity and is close by.

**Business Context:**
- When a case is created, the system assigns the region and RLC from the Veteran's mailing state, pre-selects the best available Agent by working zip code and capacity, and assigns the Coordinator on that Agent's case team.
- Once the Coordinator's claim review (or IL referral review) is done, the Coordinator confirms the pre-selected Agent or picks another.
- Agent availability and capacity are maintained by SAH Admins in Workbasket Assignments.
- The Veteran's profile is refreshed from SPR whenever a Veteran is linked to a case.
- Cases that cannot be placed (for example OCONUS addresses) go to the Central Office queue.

**Definitions:**
- **Best available Agent:** active; not out for an extended period; below maximum capacity; for a subsequent use at the same address, the Agent from the prior use; otherwise the shortest zip-to-zip distance between the Veteran's mailing address and the Agent's working zip code; ties go to the Agent with more remaining capacity.

**Referenced, not restated:**
- Claim Review task: LGYSAH-3239; IL Referral Review: LGYSAH-3278
- Region groups and jurisdictions: LGYSAH-3535
- Event log for region and RLC changes: LGYSAH-3464, epic LGYSAH-3044
- Reassignment after intake: A6 (LGYSAH-19104)

**Consolidates:** LGYSAH-3415, LGYSAH-3291, LGYSAH-3424, LGYSAH-3247, LGYSAH-3446. Three tasks are analysis only (see the traceability table).

### Acceptance Criteria

**AC 1: The system assigns the region and RLC from the Veteran's mailing state**

**GIVEN** a case is created AND the Veteran's mailing address is known

**WHEN** Region is blank

**THEN** the system sets the Region whose state jurisdiction (LGYSAH-3535) matches the mailing state; otherwise the case goes to the Central Office queue

**WHEN** RLC is blank

**THEN** the system sets the RLC whose jurisdiction matches the mailing state; otherwise the case goes to the CO queue for determination

**AND** a Coordinator, AAO, AO, AD or CO user can set or change the Region (when blank) and the RLC on a case

**AC 2: The system pre-selects the best available Agent**

**GIVEN** the Region has been assigned

**THEN** the system pre-selects the best available Agent (see Definitions), calculating zip-to-zip distance with a permitted geocoding service

**AND** when no Agent can be pre-selected, the Coordinator selects the Agent manually

**AC 3: The system assigns the Coordinator**

**GIVEN** an Agent is pre-selected

**THEN** the case is assigned to the Coordinator on that Agent's case team

**WHEN** no Coordinator can be assigned automatically

**THEN** the case goes to the Coordinator queue, the queue members are notified, and any Coordinator can assign the case to a Coordinator

**AC 4: The Coordinator confirms or overrides the Agent**

**GIVEN** the "Claim Review" task is resolved with "Is the claim sufficient and adequate for SAHSHA entitlement?" = Yes (LGYSAH-3239), OR the "IL Referral Review" task is resolved with at least one box checked (LGYSAH-3278)

**THEN** the Coordinator's "Confirm Case Assignment" task displays "Please select an agent to assign to the grant case. The Agents listed have been determined to be the best available based on assignment logic." and a read-only table of the five best available Agents (Agent Name, Distance, State, Active Cases, Last Assigned Date), best first

**AND** requires one Agent in the "Assigned Agent" dropdown

**WHEN** the Coordinator selects an Agent other than the pre-selected one

**THEN** an alert asks the Coordinator to confirm the change ("Cancel" or "Yes, Change Assignment")

**WHEN** the Coordinator submits ("Submitting will resolve this task")

**THEN** the Agent is assigned, the case team is set from the Agent's workbasket assignment, the Agent's remaining capacity is updated, and the Agent's first intake tasks are created

**AC 5: SAH Admins maintain Agent availability and capacity**

**GIVEN** a SAH Admin opens Workbasket Assignments

**THEN** they can mark a user out of office (which sets Available), set the number of days that counts as an extended period, set each user's maximum active workbaskets, and set each user's Region

**AND** the system never assigns a workbasket to a user who is unavailable or at maximum capacity

**AC 6: The Veteran's profile is refreshed when linked to a case**

**GIVEN** a Veteran profile is linked to a grant case

**THEN** the system calls the SPR "Fetch Person Data" service with Record Type = Veteran, the requesting system, first and last name, SSN, date of birth and ICN (if available), and updates the profile

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3415 | Story | Assignment Automation: Assign Regions and Coordinators to newly created cases | AC 1, AC 2, AC 3 |
| LGYSAH-3291 | Story | Grant Case Processing: Intake: Assign RLCs to newly created cases | AC 1 |
| LGYSAH-3424 | Story | Grant Case Processing: Intake: Confirm or Override Agent Case Assignment | AC 4 |
| LGYSAH-3247 | Story | Create and maintain work bucket assignment rules for SAH users | AC 5 |
| LGYSAH-3446 | Story | Get Veteran Data: SPR "Fetch Person Data" Service call on Veteran lookup | AC 6 |
| LGYSAH-4059 | Task | SF Dev: Intake Stage - list of tasks | None (analysis) |
| LGYSAH-4004 | Task | Working on Foundational UI Stories | None |
| LGYSAH-4276 | Task | Working on Builder Process Stories | None |

### Open questions for PO review

1. "Veteran contacted": the epic title includes contacting the Veteran, but no child ticket here covers the first contact. Is it the "Schedule Interview" task (LGYSAH-3537, proposed by the Dec 18 sweep), and should it be linked?
2. Address for distance: comments say the application address supersedes SPR, and the property address is preferred over the mailing address, but the ACs use the mailing address. Which address drives region, RLC and distance?
3. The "Assigned Agent" dropdown: only the five listed Agents, or every Agent (searchable)? An open comment asks.
4. The Dec 18 sweep proposes adding the workbasket and region settings stories (LGYSAH-3201, 3341, 3178, 3535, 3339). Link them here?
5. Three tasks (LGYSAH-4059, 4004, 4276) have no R3 functionality. Unlink them?

---

## LGYSAH-19120: [NWO R9] Payment terms agreed (Final Approval)

_NWO R9. Replaces cancelled feature LGYSAH-19049; the child tickets are unchanged._

### Summary

[NWO R9] Payment terms agreed (Final Approval)

### Description

As a SAH Agent, I want the disbursement schedule built, checked and signed by the builder, and a Compliance Inspector (CI) assigned with travel funds pre-approved, so that everyone agrees on when and how money is paid before construction starts.

**Business Context:**
- The disbursement schedule must add up to the project total, list at least 3 inspection milestones for ground-up builds, and keep the 20% holdback. These checks run when the schedule is entered.
- Loan funds pay stage costs first, then Veteran funds, then grant funds.
- A CI is assigned (best available, nearest first) and travel funds are pre-obligated through SSD when the CI travels more than 40 miles round trip. The Agent may inspect instead (as Progress Inspector) with AO permission.
- Scope change DSO-353500: the Agent's task closes when the schedule goes to the builder; it reopens if the builder does not agree or does not respond.
- Exceptions X39, X40, X41 and X42 apply. Size carried from the earlier workbook.

**Referenced, not restated:**
- Perform Grant Plan Calculation: R8 (LGYSAH-19126), LGYSAH-3453
- Coordinator Final Approval recommendation and AO Final Approval Review: R10 (LGYSAH-19113), LGYSAH-3287, LGYSAH-3192
- Change orders that change the schedule or the CI: BP-2 (LGYSAH-19085), LGYSAH-3507
- Enterprise settings: LGYSAH-13105, LGYSAH-3005

**Consolidates:** LGYSAH-3606, LGYSAH-3593, LGYSAH-3219, LGYSAH-3586, LGYSAH-3532, LGYSAH-3437, LGYSAH-3241, LGYSAH-3188, LGYSAH-3444, LGYSAH-3161, LGYSAH-3619, LGYSAH-3363, LGYSAH-3431, LGYSAH-3267, LGYSAH-3343. Scope change tasks: LGYSAH-10503, LGYSAH-10505, LGYSAH-10506, LGYSAH-10507, LGYSAH-10508.

### Acceptance Criteria

**AC 1: The system builds the disbursement schedule by the rules**

**GIVEN** a disbursement schedule is created

**THEN** the system calculates most of its values and enforces:
- construction rows come first, in stage order
- loan funds pay stage costs first, then Veteran funds, then grant funds
- 20% of grant funds needed is held back on each construction row (only when grant funds are needed); draw amounts are rounded down to the dollar
- a holdback row follows the last construction row; a Veteran reimbursement row is next to last (only when project costs are below the total grant); the principal balance reduction row is last

**AND** the schedule can be generated as a document, filled from Veteran, loan and grant funds, and saved to the case

**AC 2: The Agent reviews the schedule and sends it to the builder**

**GIVEN** the grant plan calculation is complete

**THEN** the Agent gets the "Review Disbursement Schedule" task (in-app notification; due in 5 business days), can view and upload documents, adjust the schedule, and see what the builder entered in the portal

**AND** answers "Does the disbursement schedule require revision?"

**WHEN** Yes, with a required "Decision justification" ("Submitting will send a note to the builder and require them to update the disbursement schedule.")

**THEN** the builder is notified by email and in the portal with the justification

**WHEN** No

**THEN** the builder gets the "Sign Disbursement Schedule" task (in-app; due in 10 business days) to download, sign and upload it

**AC 3: Revised schedules go back to the builder**

**GIVEN** the schedule must change (for example after a change order)

**THEN** the Agent gets the "Disbursement Schedule Change" task to update the schedule and send it to the builder

**AND** the builder gets the "Review Revised Disbursement Schedule" task to update or sign the revised schedule

**AND** the Agent's task closes when the schedule is sent, and reopens if the builder does not agree or does not respond

**AC 4: The Agent decides whether a CI is needed**

**GIVEN** the disbursement schedule needs no revision AND the grant is PH (not Plan 4), AH (not Plan 5) or IL

**THEN** the Agent gets the "Review Compliance Inspector Necessity" task with "Is a CI necessary for this case?"

**WHEN** Yes ("Submitting will resolve this task. The selected CI will be saved to the case.")

**THEN** the system shows the best available CI and the CI budget flag, and the CI is invited

**WHEN** No, with a required reason ("Submitting will create a review for concurrence task for the AO.")

**THEN** the AO gets the "Review No Compliance Inspector Needed" task (AC 6)

**AC 5: The system picks the best available CI, and the CI responds**

**GIVEN** a CI is needed

**THEN** the system leaves out inactive CIs, ranks by distance from the grant property to the CI's office, and when more than one CI is within 20 miles, picks the one with the oldest assignment date

**AND** the CI gets the "Respond to Case Assignment" task, showing the grant number, case number, property address and Agent contact, with "Confirm availability below": "Available - Accepted", or "Unavailable" with a required reason (the next CI is then invited)

**AC 6: The AO decides whether the Agent can inspect instead of a CI**

**GIVEN** the Agent says no CI is needed

**THEN** the AO's task shows "The Agent assigned to this case has indicated that a Compliance Inspector is not needed. Review the case and respond with your decision." and asks "Can the case proceed with a Progress Inspector in lieu of a CI?"

**AND** Yes ("Submitting will approve the Agent to act as the Progress Inspector for this case.") also asks the inspection format; No sends the Agent back to assign a CI

**AC 7: CI travel funds are pre-approved through SSD**

**GIVEN** the Coordinator recommends approval (LGYSAH-3287) AND the CI has accepted

**THEN** the Agent gets the "Send CI Pre-Approval to SSD" task (due in 5 business days; reminder after), with a link to SAHSHA Funds Disbursement and the CI pre-approval memo, and records whether SSD approved or rejected it

**WHEN** SSD rejects for lack of funds AND the region's "No Compliance Inspector Budget" = false

**THEN** the AO gets the "AO Review of Insufficient CI Funds" task (in-app; due in 5 business days) and is prompted to update the enterprise setting

**AC 8: CI changes and denials update the SSD funds**

**GIVEN** a change order changes the CI or the schedule

**THEN** the Agent can replace the CI ("CI Replacement": unassign the current CI, confirm a CI is needed, invite the best available) and submit updated CI pre-approval memos to SSD ("Changes to CI Pre-Approval Memo"), uploading SSD's signed memo or recording a refusal

**GIVEN** CI funds were obligated AND the AO denies final approval

**THEN** the Agent gets the SSD outreach task to confirm the CI funds were de-obligated, with documents uploaded

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3606 | Story | Calculation Scenarios: Disbursement Schedule | AC 1 |
| LGYSAH-3593 | Story | Cashflow Analysis: Generate Disbursement Schedule | AC 1 |
| LGYSAH-3219 | Story | Cashflow Analysis: Review Disbursement Schedule | AC 2 |
| LGYSAH-3586 | Story | Builder Portal - Final Approval: Review Disbursement Schedule | AC 2 |
| LGYSAH-3532 | Story | CI Schedule Change: Disbursement Schedule Changes | AC 3 |
| LGYSAH-3437 | Story | Builder Portal: Review Revised Disbursement Schedule | AC 3 |
| LGYSAH-3241 | Story | Compliance Inspector Assignment: Agent Indication of CI Necessity | AC 4 |
| LGYSAH-3188 | Story | Calculation Scenario: CI Assignment Logic | AC 5 |
| LGYSAH-3444 | Story | SAH: Final Approval: Respond to Case Assignment | AC 5 |
| LGYSAH-3161 | Story | Compliance Inspector Assignment: AO Review of No CI Needed | AC 6 |
| LGYSAH-3619 | Story | Compliance Inspector Assignment: Send CI Pre-Approval | AC 7 |
| LGYSAH-3363 | Story | Compliance Inspector Assignment: AO Review of Insufficient CI Funds | AC 7 |
| LGYSAH-3267 | Story | CI Schedule Change: CI Replacement | AC 8 |
| LGYSAH-3431 | Story | CI Schedule Change: Changes to CI Pre-Approval Memo | AC 8 |
| LGYSAH-3343 | Story | Grant Approval Concurrence: Agent SSD Outreach to De-Obligate CI Pre-Approval funds | AC 8 |
| LGYSAH-10503 | Task | Scope change DSO-353500 for LGYSAH-3219 | AC 3 |
| LGYSAH-10505 | Task | Scope change DSO-353500 for LGYSAH-3496 | AC 3 |
| LGYSAH-10506 | Task | Scope change DSO-353500 for LGYSAH-3532 | AC 3 |
| LGYSAH-10507 | Task | Scope change DSO-353500 for LGYSAH-3437 | AC 3 |
| LGYSAH-10508 | Task | Scope change DSO-353500 for LGYSAH-3431 | AC 3 |
| LGYSAH-13105 | Epic | Path to UAT - Enterprise Settings | None (Epic linked under an epic) |
| LGYSAH-3005 | Task | POC Flexcards + Omnistudio version of Enterprise-Level Settings | None (proof of concept) |

### Open questions for PO review

1. Entry checks in the epic scope (schedule adds up to the project total; at least 3 inspection milestones for ground-up builds) are not in 3606. Story needed?
2. The 40-mile round trip rule for CI pre-approval is in the user story but not in the ACs. Confirm the task is created only when the CI travels more than 40 miles.
3. LGYSAH-13105 is an Epic linked under this epic. Unlink it?
4. Scope change 10505 refers to LGYSAH-3496, which is not linked here. Which epic owns 3496?
5. Should the CI pre-approval wait for the Coordinator's recommendation (3619), or start as soon as the CI accepts?

---

## LGYSAH-19119: [NWO R12] Progress inspected; payment released (Project Management)

_NWO R12. Replaces cancelled feature LGYSAH-19050; the child tickets are unchanged._

### Summary

[NWO R12] Progress inspected; payment released (Project Management)

### Description

As a SAH Agent, I want each construction stage inspected (by the CI, or by me as Progress Inspector), reviewed, and then paid in order from the right source of funds, so that the builder is paid only for inspected work and every payment is approved and recorded.

**Business Context:**
- Re-sized from 3 points (Dec 9).
- Before construction payments start, the AO generates the funding voucher and the Agent asks SSD to fund the internal escrow account.
- Each stage: the builder (or the Agent for the builder) requests an inspection; the CI or the Agent inspects (in person, or virtually with management approval); the Agent and AAO review; the AAO approves the disbursement; payment follows.
- Hard stops: the CI form, invoice and photos; disbursements one at a time and in order, each needing the prior lien release or proof of payment; the builder confirms Veteran-paid portions.
- Timing: reviews within 5 business days; the CI is paid within 30 calendar days; the AAO second review signs the disbursement memo. Cancelling or rescheduling an inspection needs more than 24 hours' notice.
- Payouts cannot exceed 20% of remaining entitlement (as stated in the workshop).
- Payment source per stage: loan and Veteran funds are requested from the Veteran, grant funds from SSD, or both (multi-part).
- Scope change DSO-353514 updated how the Agent, CI and builder interact when an inspection is requested.
- Exceptions X48, X49, X50 and X51 apply.

**Referenced, not restated:**
- Disbursement schedule and CI assignment: R9 (LGYSAH-19120)
- Funding voucher letter: L-R10 (LGYSAH-19109), LGYSAH-3433
- Deficient inspections, deficiency letters and PBR exceptions: V-PM (LGYSAH-19087), LGYSAH-3577, LGYSAH-3269, LGYSAH-3471, LGYSAH-3220
- Builder photo uploads: EN-2 (LGYSAH-19093), LGYSAH-3289
- Final disbursement, FFR and holdback: R13 (LGYSAH-19108), LGYSAH-3458
- Refunds: R14 (LGYSAH-19112), LGYSAH-3158
- Construction start date: LGYSAH-3156

**Consolidates:** LGYSAH-3281, LGYSAH-3307, LGYSAH-3576, LGYSAH-3353, LGYSAH-3374, LGYSAH-3254, LGYSAH-3290, LGYSAH-3186, LGYSAH-3170, LGYSAH-3270, LGYSAH-3592, LGYSAH-3179, LGYSAH-3410, LGYSAH-3492, LGYSAH-3387, LGYSAH-3460, LGYSAH-3491, LGYSAH-3191, LGYSAH-3330, LGYSAH-3504, LGYSAH-3276, LGYSAH-3238, LGYSAH-3463, LGYSAH-3468, LGYSAH-3623, LGYSAH-3478, LGYSAH-3609, LGYSAH-3163, LGYSAH-3181, LGYSAH-3215.

### Acceptance Criteria

**AC 1: The escrow account is funded**

**GIVEN** the AO generates the funding voucher after grant approval (L-R10)

**THEN** the Agent gets a task to submit the request to SSD to fund the internal escrow account and records when it was submitted and funded

**AC 2: An inspection is requested**

**GIVEN** construction has started (LGYSAH-3156)

**THEN** the builder can use "Request Inspection" in the portal, or the Agent can log the request for the builder

**AND** the assigned CI (or the Agent as Progress Inspector) and the Agent are notified of the request, and the Agent is notified whenever an inspection date is set or changed

**AND** the builder sees the case's inspections and can cancel or reschedule; within 24 hours of the inspection the portal shows "You are unable to cancel the inspection within 24 hours of the scheduled time. If you would like to continue with canceling the scheduled inspection, please call the inspector. Last minute cancelations are subject to the approval of the inspector within 24 hours of scheduled inspection."

**AC 3: The CI inspects and the inspection is reviewed**

**GIVEN** a CI is assigned

**THEN** the CI schedules the inspection in the CI portal ("Respond to Inspection Request") and submits the inspection details, report, invoice and photos ("Complete Inspection")

**AND** the Agent reviews the documents (V-PM handles deficiencies) and the AAO gives a second review ("AAO Review of Inspection Documents"), answering "Are the inspection documents accurate and complete?" and "Is there a disbursement?"

**AND** a failed inspection generates the Failed Compliance Inspection letter

**AC 4: The CI is paid**

**GIVEN** the AAO completes the review of the CI's inspection documents

**THEN** the Agent gets a task to request the CI's payment from SSD, so the CI is paid within 30 calendar days

**AND** the CI can confirm payment in the CI portal

**AC 5: The Agent inspects as Progress Inspector**

**GIVEN** the Agent is the Progress Inspector AND the builder requests an inspection (or the Agent logs one)

**THEN** the Agent gets the "Select Inspection Format" task (in-app; due in 5 business days) and picks in person or virtual; a virtual inspection that is not pre-approved needs AO approval

**AND** the Agent completes the in-person inspection (schedule, report) or the virtual inspection (builder photos and documents), and the AAO approves the progress inspection report or returns it for revision ("Revise Progress Inspection")

**AC 6: The AAO approves the disbursement**

**GIVEN** the AAO answers "Is there a disbursement?" = Yes on the CI or progress inspection review

**THEN** the AAO of the case owner gets the "Disbursement Approval" task (in-app; due in 3 business days) and answers "Is Documentation Sufficient to Proceed with Disbursement?"

**AND** the same approval is used after the Final Field Review for the final disbursement (LGYSAH-3330)

**AC 7: The system picks the payment path for the stage**

**GIVEN** the AAO approves a construction stage disbursement

**THEN** the system checks the stage's funds:
- Veteran or loan funds and a grant draw: "Multi-part Payment"
- Veteran or loan funds only: "Request to Veteran to Issue Payment"
- grant funds only: "Request payment from SSD"

**AND** for the final disbursement it routes PH Plan 4 and AH Plan 5 and the holdback to the final payment (R13)

**AC 8: Payments are requested and confirmed**

**GIVEN** a payment task is created

**THEN** the Agent can generate the Grant Payment Authorization Memo (EFT or Check) with the merge fields filled, submit the request to SSD, and record the request and issue dates

**AND** the Veteran is asked to pay the builder for Veteran and loan funds

**AND** the builder confirms payment in the portal and uploads the lien release for the stage

**AC 9: Reimbursement and PBR payments are made at the end**

**GIVEN** the last stage is paid

**THEN** the system creates the "Reimbursement and PBR Payments", "Reimbursement Payment" or "PBR Payment" task as applicable, and the Agent submits each to SSD

**AND** when CO approves going on without proof of PBR, the Agent completes the disbursement and moves to Final Accounting

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3281 | Story | Fund Internal Escrow Account: Submit request to SSD | AC 1 |
| LGYSAH-3307 | Story | Builder Portal – Project Management: Request Inspection | AC 2 |
| LGYSAH-3576 | Story | CI Inspection: Agent to send Inspection request on behalf of builder | AC 2 |
| LGYSAH-3353 | Story | CI Inspection: Notify Agent of CI/PI Request | AC 2 |
| LGYSAH-3254 | Story | CI Inspection: Notify Agent when inspection scheduled or rescheduled | AC 2 |
| LGYSAH-3290 | Story | Builder Portal – Inspections Tab | AC 2 |
| LGYSAH-3374 | Story | SAH: Project Management: Respond to Inspection Request (CI) | AC 3 |
| LGYSAH-3186 | Story | SAH: Project Management: Complete Inspection (CI) | AC 3 |
| LGYSAH-3170 | Story | CI Inspection: AAO to Review Inspection Documents from Agent Review | AC 3 |
| LGYSAH-3491 | Story | Failed Compliance Inspection Letter | AC 3 |
| LGYSAH-3270 | Story | CI Inspection: Request CI payment from SSD | AC 4 |
| LGYSAH-3592 | Story | SAH: Project Management: Confirm Payment (CI) | AC 4 |
| LGYSAH-3179 | Story | PI Inspection: Trigger PI Inspection | AC 5 |
| LGYSAH-3410 | Story | PI Inspection: Schedule and Complete In-Person Inspection | AC 5 |
| LGYSAH-3492 | Story | PI Inspection: Complete Virtual Inspection | AC 5 |
| LGYSAH-3387 | Story | PI Inspection: Revise Progress Inspection | AC 5 |
| LGYSAH-3460 | Story | PI Inspection: AAO Progress Inspection Approval | AC 5 |
| LGYSAH-3191 | Story | CI Inspection: AAO to Approve Disbursement | AC 6 |
| LGYSAH-3330 | Story | Final Field Review: AAO to approve disbursement (FFR) | AC 6 |
| LGYSAH-3504 | Story | Grant Payment Process: Disbursement Validation | AC 7 |
| LGYSAH-3276 | Story | Grant Payment Process: Submit Payment Request to SSD | AC 8 |
| LGYSAH-3238 | Story | Grant Payment Process: Request to Veteran to Issue Payment | AC 8 |
| LGYSAH-3463 | Story | Grant Payment Process: Multi-part Payment | AC 8 |
| LGYSAH-3623 | Story | Grant Payment Process: Generate Grant Payment Authorization Memo (EFT) | AC 8 |
| LGYSAH-3478 | Story | Grant Payment Process: Generate Grant Payment Authorization Memo (Check) | AC 8 |
| LGYSAH-3468 | Story | Builder Portal – Project Management: Confirm Payment | AC 8 |
| LGYSAH-3609 | Story | Grant Payment Process: Reimbursement and PBR Payments | AC 9 |
| LGYSAH-3163 | Story | Grant Payment Process: Reimbursement Only Payment | AC 9 |
| LGYSAH-3181 | Story | Grant Payment Process: PBR Only Payment | AC 9 |
| LGYSAH-3215 | Story | Grant Payment Process: Proceed with Final Accounting for PBR | AC 9 |
| LGYSAH-3433 | Story | Fund Internal Escrow Account: Generate Funding Voucher | See L-R10 |
| LGYSAH-3577 | Story | CI Inspection: Generate and Send Deficiency Letter to CI | See V-PM |
| LGYSAH-3269 | Story | CI Inspection: Agent to Review updated Inspection Documents | See V-PM |
| LGYSAH-3471 | Story | Grant Payment Process: Attempt to Collect Proof of PBR | See V-PM |
| LGYSAH-3220 | Story | Grant Payment Process: CO Approval for Proceeding with no Proof of PBR | See V-PM |
| LGYSAH-3289 | Story | Builder Portal: Submit Photos/Documents for Virtual Progress Inspection | See EN-2 |
| LGYSAH-10496 | Task | Scope change DSO-353514 for LGYSAH-3307 | AC 2 |
| LGYSAH-10497 | Task | Scope change DSO-353514 for LGYSAH-3576 | AC 2 |
| LGYSAH-10498 | Task | Scope change DSO-353514 for LGYSAH-3179 | AC 5 |
| LGYSAH-10499 | Task | Scope change DSO-353514 for LGYSAH-3289 | See EN-2 |
| LGYSAH-10500 | Task | Implementation task for LGYSAH-3410 (DSO-353514) | AC 5 |
| LGYSAH-10501 | Task | Implementation task for LGYSAH-3290 (DSO-353514) | AC 2 |
| LGYSAH-13153 | Task | Defect: 3576 - wrong task type after "Request Inspection" | AC 2 (fix) |
| LGYSAH-13007 | Task | Defect: 3179 - AO Virtual Inspection Approval generated instead of Virtual Inspection | AC 5 (fix) |
| LGYSAH-12572 | Task | Defect: 3307/3179 - Agent does not get Select Inspection Format task | AC 5 (fix) |
| LGYSAH-12584 | Task | Defect: Builder unable to upload in "Submit Photographs for Inspection" | See EN-2 (fix) |
| LGYSAH-12576 | Task | Defect: 3289 - Document Category and Type editable instead of pre-set | See EN-2 (fix) |
| LGYSAH-12593 | Task | Defect: 3433 - AO unable to generate voucher (Insufficient Privileges) | See L-R10 (fix) |
| LGYSAH-12568 | Task | Defect: 3433 - Escrow voucher document only tied to escrow voucher object | See L-R10 (fix) |
| LGYSAH-12595 | Task | Defect: 3330 - Final Disbursement not created for PH Plan 4 | See R13 (fix) |
| LGYSAH-12557 | Task | Product Test: CI + PI Inspection Approval + Payment | AC 3 to AC 6 (test) |
| LGYSAH-12558 | Task | Product Test: Grant Payment | AC 7 to AC 9 (test) |
| LGYSAH-12578 | Task | Product Test: Builder Portal doc upload components | None (portal-wide) |
| LGYSAH-12581 | Task | Product Test: CI Portal doc upload components | None (portal-wide) |
| LGYSAH-6792 | Task | SF Dev: Project Management - Action Plan Templates | AC 2 to AC 9 (build) |
| LGYSAH-7215 | Task | Final Accounting SF Dev: Additional Task Types & Action Plan Templates | None (belongs with G4) |
| LGYSAH-7179 | Task | Add case to generate SAHFinAppPlan45FFR Task | None (belongs with R13) |
| LGYSAH-12535 | Epic | Path to UAT - Project Management | None (Epic linked under an epic) |
| LGYSAH-12577 | Epic | Path to UAT - Portal Foundations | None (Epic linked under an epic) |
| LGYSAH-8559 | Task | Approve SAHSHA Change Management Plan | None (planning task) |
| LGYSAH-3714 | Task | Review Builder Field Inventory | None (analysis task) |

### Open questions for PO review

1. "Payouts cannot exceed 20% of remaining entitlement (as stated)" conflicts with the 20% holdback rule in R9. Confirm what the workshop meant before writing a story.
2. The hard stops (each disbursement needs the prior lien release or proof of payment; one at a time, in order) are not enforced in any story. Today the lien release only prompts a reminder (R13). Story needed?
3. "Builder confirms Veteran-paid portions" (epic scope): confirm 3468 covers this for Veteran and loan fund payments.
4. The 5-business-day review and 30-day CI payment targets: should the system enforce them (due dates, reminders) beyond the task due dates?
5. 61 tickets are linked, including two Epics (12535, 12577) and several tasks that belong elsewhere (7215, 7179, 8559, 3714). Unlink or move them?

---

## LGYSAH-19118: [NWO R4] Interview held; grant type and plan set (Conditional Approval)

_NWO R4. Replaces cancelled feature LGYSAH-19051; the child tickets are unchanged._

### Summary

[NWO R4] Interview held; grant type and plan set (Conditional Approval)

### Description

As a SAH Agent, I want to hold the initial interview within 30 business days, capture the checklist as data, and set the plan, so that conditional approval starts with the right tasks for this Veteran and the Veteran's 26-4555 is on file in VBMS.

**Business Context:**
- The initial interview confirms the Veteran wants to proceed and collects what conditional approval needs.
- The interview is a performance measure: it is due within 30 business days (UN.3). Late reasons do not stop the clock.
- The interview checklist is a web form, so its answers are data that drive later tasks (for example, the medical feasibility task).
- The Agent sets the plan type and TRA, and for PH the institutional setting. These decide which Conditional Approval tasks are created.
- The 26-4555 must be in the Veteran's eFolder in VBMS. The system uploads it, or asks the Agent to upload it when the automatic upload fails.
- The "Complete Interview" task is also the intake exit check (G1). Its detailed ACs are in G1; this epic covers what the interview sets.
- Covers exceptions X19 and X20.

**Referenced, not restated:**
- "Complete Interview" task and exit check: G1 (LGYSAH-19122), LGYSAH-3197
- Timeliness clock and late reasons: UN.3 (LGYSAH-19099)
- Claims Evidence API (VBMS)
- Document checklist items per Conditional Approval task: Confluence, Conditional Approval page

**Consolidates:** LGYSAH-3197 (shared with G1), LGYSAH-3352. The other ten tickets are setup tasks (see the traceability table).

### Acceptance Criteria

**AC 1: The interview is held within 30 business days**

**GIVEN** a case is ready for the initial interview

**THEN** the interview is due 30 business days from the start of the interview clock (UN.3)

**AND** when it is completed late, the Agent records a reason; the reason does not stop the clock

**AC 2: The interview checklist is captured as data**

**GIVEN** the Agent completes the interview checklist for the grant type (SAH for PH, SHA for AH, IL for IL)

**THEN** the answers are saved as data on the case, and a PDF of the completed checklist is generated and saved (Category Application Data, Type Initial Interview Checklist)

**AND** answers that drive later tasks (for example, medical feasibility) are used to create those tasks

**AC 3: The interview sets the plan and the Conditional Approval tasks**

**GIVEN** the Agent submits the "Complete Interview" task (G1 AC 6 and AC 7)

**THEN** Plan Type, TRA and (PH) institutional setting are saved to the grant case

**AND** the Conditional Approval tasks for the Grant Type, Plan Type and TRA answer are created, each with its document checklist items:

| Task | Documents (Category / Type) |
|---|---|
| Medical Feasibility | Physician Letter (Feasibility Data / Medical Feasibility Data) |
| Financial Feasibility | 26-4555c (Feasibility Data / 26-4555c); Mortgage Statement (Financial Data); Financial liability documents (Financial Data / Delinquency Documentation) |
| Property Suitability | Property Photos; Floor plan and/or sketch; 1858 Form (Feasibility Data) |
| Intent to Reside | Intent to Reside (Feasibility Data) |

**AND** each review task (AAO, VR&E, Coordinator, CO) shows the documents from the tasks it reviews

**AC 4: The system uploads the 26-4555 to the Veteran's eFolder**

**GIVEN** a case is being worked AND no 26-4555 is in the Veteran's eFolder in VBMS

**WHEN** the system has generated a 26-4555, or a 26-4555 has been uploaded to the case and marked Accepted

**THEN** the system uploads a copy to the Veteran's eFolder in VBMS, using the file number from the grant application

**AND** once the upload is confirmed, the case continues

**AC 5: The Agent uploads the 26-4555 manually when the automatic upload fails**

**GIVEN** the system tried to upload the 26-4555 to the eFolder

**WHEN** the external system returns an error and the upload cannot be retried

**THEN** the Agent on the case is assigned the "Upload 26-4555 to Veteran eFolder" task, due within 3 business days, showing "The VHB-SAHSHA system was unable to automatically upload the 26-4555 to the veteran's eFolder. Navigate to VBMS and upload the 26-4555 manually." and the error in plain language

**WHEN** the Agent clicks "Submit"

**THEN** the task is resolved (no validation of the manual upload)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3197 | Story | Grant Case Processing: Intake: Complete Initial Interview | AC 2, AC 3 (detail in G1) |
| LGYSAH-3352 | Story | Integration - Upload 26-4555 SAH Grant Application form to veteran eFolder | AC 4, AC 5 |
| LGYSAH-3792 | Task | SF Dev: Create Document Checklist Items | AC 3 |
| LGYSAH-3931 | Task | SF Dev: Create Category and Type records | AC 3 |
| LGYSAH-4079 | Task | SF Dev: Add alert messages to Conditional Approval scripts | AC 3 |
| LGYSAH-12554 | Task | OmniScript updates: Schedule Interview & Complete Initial Interview | AC 2 (fix) |
| LGYSAH-12542 | Task | Complete Interview: Flow error, checklist doesn't generate | AC 2 (fix) |
| LGYSAH-2370 | Task | SAHSHA - Data Dictionary for Conditional Approval | None (documentation) |
| LGYSAH-3818 | Task | Document Category x Legacy Document comparison | None (analysis) |
| LGYSAH-3844 | Task | Portals Document Category | None (analysis) |
| LGYSAH-4283 | Task | Updating "Field Inventory" & "Document Category" spreadsheet for Builder Process flows | None (analysis) |
| LGYSAH-4224 | Task | User Provisioning Document | None (documentation) |

### Open questions for PO review

1. AC 1 and AC 2 come from the epic scope. Today the checklist is a PDF the Agent uploads; capturing it as a web form is new work. A story is needed, including which answers drive which tasks.
2. Where does the 30-business-day interview clock start: application received, eligibility established, or case assignment? (Also asked in UN.3.)
3. AC 5 was not implemented as of April 2025 and testing was blocked by LGYSAH-10026 (no way to catch the error). A November 2025 note says all tests pass. Confirm AC 5 works end to end.
4. Five of the twelve tickets are analysis or documentation tasks with no R4 functionality. Unlink them?

---

## LGYSAH-19117: [NWO R11] Construction starts (Project Management)

_NWO R11. Replaces cancelled feature LGYSAH-19052; the child tickets are unchanged._

### Summary

[NWO R11] Construction starts (Project Management)

### Description

As a builder working a funded grant, I want to be told when to enter the construction start date and to enter it once, so that SAH staff know construction has begun and the project contacts can start on time.

**Business Context:**
- Construction can start once the escrow is funded. The funding request is a follow-up task: the escrow is usually funded 3 to 5 days after the request, with a follow-up at 5 days (A1 pattern).
- When the "Submit request to SSD to fund internal escrow account" task is resolved, the builder is assigned the "Enter Construction Start Date" task.
- The construction start date starts the 20-day project contacts in R12.

**Referenced, not restated:**
- Escrow funding request and its validations: LGYSAH-3281 (AC 3)
- Builder access to the task outside the case action menu: LGYSAH-14627
- Project contacts after construction starts: epic R12 (LGYSAH-19119)

**Out of scope:**
- Changing the construction start date after it is submitted
- Exception X46 (escrow not funded on time), handled by the A1 follow-up pattern

**Consolidates:** LGYSAH-3156. LGYSAH-12571 was a defect (the task did not generate) and adds no new functionality.

### Acceptance Criteria

**AC 1: The builder is assigned the "Enter Construction Start Date" task**

**GIVEN** a builder is associated with a grant case

**WHEN** the "Submit request to SSD to fund internal escrow account" task is resolved with all validations = FALSE (LGYSAH-3281 AC 3)

**THEN** the system creates the "Enter Construction Start Date" workbucket task and assigns it to the builder

**AND** sends the builder an in-app notification of the assignment

**AND** sets the Due Date to 5 business days from task creation

**AND** the builder can open and complete the task from their task list in the Builder Portal, not only from the case action menu

**AC 2: The builder enters the construction start date once**

**GIVEN** the builder is working the "Enter Construction Start Date" task

**THEN** the task displays:
- "Enter the construction start date below. Note that the date cannot be changed after submitting."
- a required date field labeled "Construction Start Date"
- a "Submit" button, enabled once a date is entered, with the message "Submitting will resolve this task."

**WHEN** the builder clicks "Submit"

**THEN** the system saves the date to the grant case and resolves the task

**AC 3: The construction start date starts the project contacts**

**GIVEN** the Construction Start Date has been saved to the grant case

**THEN** the date is available to start the 20-day project contacts in R12 (LGYSAH-19119)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3156 | Story | Builder Portal - Project Management: Enter Construction Start Date | AC 1, AC 2 |
| LGYSAH-12571 | Task | Defect: Enter Construction Start Date task did not generate for builder | AC 1 |

### Open questions for PO review

1. Who else can enter the date? The epic scope says the builder or the agent enters it. LGYSAH-3156 covers the builder only, and the defect notes say staff could set it through a button on the case. Should the agent have a documented path to enter it (for example, when the builder does not respond by the due date)?
2. AC 3 (start of the 20-day contacts) comes from the epic scope, not from a child ticket. Confirm it belongs here or in R12.

---

## LGYSAH-19116: [NWO L-R2] Eligibility and subsequent-use letters (Intake)

_NWO L-R2. Replaces cancelled feature LGYSAH-19053; the child tickets are unchanged._

### Summary

[NWO L-R2] Eligibility and subsequent-use letters (Intake)

### Description

As a SAH user, I want the system to tell the Veteran in writing whether they are eligible (AH, PH or a subsequent use, with the amount they can still receive) or that no claim exists, by email when possible and by mail otherwise, so that the Veteran knows where they stand and every letter is on file.

**Business Context:**
- Eligibility letters are generated automatically once the 26-4555 review (or an approved exception) confirms the application:
  1. AH eligibility (FL 26-39b) with the maximum AH grant amount.
  1. PH eligibility (FL 26-39) with the maximum PH grant amount.
  1. Subsequent use eligibility (FL 26-39) when the Veteran already has a grant closed as complete. The template states the remaining entitlement (exception X10).
- The "No Claim Exists" letter tells the Veteran they must file a benefits claim. It is sent when no claim exists, and when the Veteran cannot be found in upstream databases (former change request LGYDSO-4597, approved as an MVP must-have).
- Every letter goes by secure email from a no-reply sender when the Veteran has a validated email; otherwise a "Mail Letter" task is created.
- Letters are built once the S-Docs fix is closed (about Jan 29).

**Referenced, not restated:**
- "26-4555 Review" (Case Review) task: LGYM-24538; exception: LGYM-24539
- Maximum grant amounts: LGYSAH-3401
- No-claim validation: LGYM-24917 (AC 1.1), LGYSAH-3372
- "Mail Letter" task: LGYM-30289
- Grant case not created when the Veteran is not found: LGYSAH-18539

**Consolidates:** LGYSAH-3222, LGYSAH-3432, LGYSAH-18541

### Acceptance Criteria

**AC 1: Every letter is emailed when possible, otherwise mailed, and saved to the case**

**GIVEN** a letter in this epic is generated

**WHEN** the Veteran has a validated email on record

**THEN** the system sends it by secure email from a no-reply sender

**WHEN** the Veteran has no email or an unvalidated email

**THEN** the system creates a "Mail Letter" task (LGYM-30289) for the role named for that letter, with an in-app notification

**AND** the letter is saved to the grant case with the Document Name, Category and Type named for that letter

**AC 2: The system sends the eligibility letter for the grant type**

**GIVEN** the Case Review task is resolved with "Has sufficient information been provided on the 26-4555 application?" = Yes (LGYM-24538), OR an exception has been granted (LGYM-24539)

**WHEN** Grant Type = AH AND no AH eligibility letter exists

**THEN** the system generates the approved AH Grant Eligibility Initial 26-39 (FL 26-39b) letter and email, with the Maximum AH Grant Amount (LGYSAH-3401)

**WHEN** Grant Type = PH AND no PH eligibility letter exists

**THEN** the system generates the approved PH Grant Eligibility Initial 26-39 (FL 26-39) letter and email, with the Maximum PH Grant Amount

**WHEN** the Veteran has another grant case with Status = Closed - Complete AND no subsequent use eligibility letter exists

**THEN** the system generates the approved Subsequent Use Eligibility 26-39 letter and email, with the maximum PH and AH grant amounts and the Veteran's remaining entitlement

**AND** every eligibility letter uses: State, Grant Number, Current Date, Veteran Full Name, Veteran Mailing Address Block, SAH Agent Phone Number, extension, SAH Agent Email and SAH Agent Name

**AND** is sent per AC 1 (Mail Letter task to the Agent on the case) and saved as Document Name {Veteran Full Name} Eligibility Letter.pdf, Category Application Data, Type Eligibility Letter

**AC 3: The system sends the "No Claim Exists" letter when no claim exists**

**GIVEN** the system has determined that no benefits claim exists for the Veteran (LGYM-24917 AC 1.1)

**THEN** the system generates the approved "No Claim Exists" letter and email with: Date, Veteran Full Name, State Abbreviation, Grant Number, Veteran Mailing Address Block, Agent Phone Number, Agent Email and SAH Agent Name

**AND** sends it per AC 1 (Mail Letter task to the Coordinator queue) and saves it as Document Name {Veteran Full Name} No Claim Letter.pdf, Category Application Data, Type No Claim Letter

**AC 4: The user is guided to send the letter when the Veteran is not found upstream**

**GIVEN** a SAH user submits a grant application from the home tab

**WHEN** the system cannot find the Veteran in partner databases (such as MPI or Corp DB)

**THEN** the user receives the notification "A grant case could not be created for {veteran name}. Confirm the veteran does not exists in VA databases and send the "No Claim Exists" letter. Click here to go to the Grant Application." and can click it to open the grant application

**WHEN** the grant application has a valid email

**THEN** the system has sent the "No Claim Exists" letter

**WHEN** it has no valid email

**THEN** the user is assigned a "Mail Letter" task and can open the generated letter PDF

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3222 | Story | Grant Case Processing: Intake: Send Eligibility Letter | AC 1, AC 2 |
| LGYSAH-3432 | Story | Grant Case Processing: Intake: Generate letter if no claim exists | AC 1, AC 3 |
| LGYSAH-18541 | Feature | Send "No Claim Exists" Letter when no veteran exists in upstream databases (former CR LGYDSO-4597) | AC 4 |

### Open questions for PO review

1. No-claim letter conflict: A3 (LGYSAH-3213) closes the case with no letter because the VSC handles it, but LGYSAH-3432 (Feb 2025: "this letter is needed") and LGYSAH-18541 send it. Which is right? The two stories should agree.
2. Remaining entitlement: the epic scope says the subsequent-use template states the remaining entitlement, but LGYSAH-3222 merges only the maximum grant amounts. Add a remaining entitlement field?
3. LGYSAH-18541 is a Feature (former CR). Close it now that its ACs are in this epic, and keep a story for the work?
4. Signature: newer templates dropped the agent signature field (noted on other letter stories). Should it come off the eligibility letters too?

---

## LGYSAH-19115: [NWO L-R1] Intake letters (acknowledgment within 7 days, application pending, pre-interview) (Intake)

_NWO L-R1. Replaces cancelled feature LGYSAH-19054; the child tickets are unchanged._

### Summary

[NWO L-R1] Intake letters (acknowledgment within 7 days, application pending, pre-interview) (Intake)

### Description

As a SAH user, I want to generate intake letters from approved templates, send them by email or mail, and keep them on the case, so that the Veteran hears from us quickly and every letter is on file.

**Business Context:**
- Intake letters include the acknowledgment (within 7 days of receipt), the application pending letter, the pre-interview letter, and the request for a 26-4555 when none is on file.
- This epic also delivers the shared letter tools every later letter epic uses:
  1. A "Send Letter" case action to generate any active template, edit it, and email, print (mail) or save it. Up to three letters can be sent together as one package.
  1. A generic free text letter for one-off communications.
  1. Admin settings to maintain the letter templates, with change history.
- Letter headers use the static Janesville address.
- Letters are built once the S-Docs fix is closed (about Jan 29).
- Covers exceptions X4 and X12.

**Referenced, not restated:**
- "Create Grant Application Record" task: LGYSAH-3256
- "Mail Letter" task: LGYM-30289
- SAH Admin public group: LGYSAH-3543
- Consolidated document category list: LGYSAH-17473
- Approved change: DSO-353499 (Request 26-4555 letter)
- Approved templates: SharePoint, Future State Artifacts - SAHSHA, Document Templates

**Out of scope:**
- Creating new templates in the app (Phase 2)

**Consolidates:** LGYSAH-7974, LGYSAH-3157, LGYSAH-3584, LGYSAH-3400

### Acceptance Criteria

**AC 1: Every letter is generated from an approved template and saved to the case**

**GIVEN** a letter is generated, automatically or by a user

**THEN** the system populates the approved template with the merge fields from the case

**AND** saves the PDF to the case with the Document Name, Category and Type defined for that letter

**AC 2: The intake letters are sent on time**

**GIVEN** a grant application or referral is received

**THEN** the acknowledgment letter is sent within 7 days of receipt

**AND** the application pending and pre-interview letters are sent at the intake steps that trigger them

**AC 3: The Agent can generate the "Request 26-4555 from Veteran" letter**

**GIVEN** the Agent clicks the button to generate the letter on the "Create Grant Application Record" task (LGYSAH-3256)

**THEN** the system generates the approved "Request 26-4555 from Veteran" letter with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, SAH Agent Phone Number, Ext Number, SAH Agent Email and SAH Agent Name

**AND** saves it as Name {Veteran Full Name} Request Form 26-4555.pdf, Category Application Data, Type Request Form 26-4555

**AC 4: SAH users can send any letter from the case**

**GIVEN** a SAH user is working on a grant case

**THEN** a "Send Letter" case action is available

**WHEN** the user selects it

**THEN** a pop-up lets them choose one to three active letter templates (required), shows each template's contents with merge fields filled in, lets them edit the content, and requires "How do you want to send the letter(s)?" (Email, Print or Save Only)

**AND** when more than one letter is chosen, the letters are bundled and sent as one package

**WHEN** the user chooses Email and submits ("Submitting will save your selections and insert the selected letter template in an email.")

**THEN** the letter is inserted into an email for the user to send and the edited letter is saved to the case

**WHEN** the user chooses Print

**THEN** the user must pick the Recipient: Veteran; Point of Contact (with a lookup of the case's points of contact); or Other (with address line 1, line 2, city, state and zip)

**AND** on submit ("Submitting will save your selections and create a Mail Letter task.") the system creates a "Mail Letter" task (LGYM-30289) for the Agent on the case, with an in-app notification, and saves the edited letter to the case

**WHEN** the user chooses Save Only

**THEN** the letter is saved to the case and can be downloaded

**AC 5: SAH users can send a generic free text letter**

**GIVEN** a user selects the Generic Free Text Letter

**THEN** the system generates the approved letter (mail) or email with: State, Grant Number, Current Date, Recipient Full Name, Recipient Mailing Address Block, the free text the user enters, Agent Signature and Agent Name

**AND** saves it as Name {Grant Number} Generic Free Text Letter.pdf, Category Letter, Type Generic Free Text Letter

**AC 6: SAH Admins maintain the letter templates**

**GIVEN** a SAH Admin opens the settings for the SAHSHA module

**THEN** they can open the letter templates and see, for each: Letter Name, Document Category, Document Type, last changed date, last changed by and description of the last change

**AND** can see each template's change history (date, changed by, description)

**AND** can modify a template (insert merge fields, rich text formatting, discard or save changes); saving requires a description of the change

**AND** only the SAH Admin public group (LGYSAH-3543) can do this

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-7974 | Story | Grant Case Processing: Intake: Generate Request 26-4555 from Veteran letter | AC 1, AC 3 |
| LGYSAH-3157 | Story | Letters and forms can be created, use field references and be sent to the Veteran and POCs | AC 4 |
| LGYSAH-3584 | Story | Generic Free Text Letter | AC 1, AC 5 |
| LGYSAH-3400 | Story | Maintain Letter templates to be sent during the Grant Process | AC 6 |

### Open questions for PO review

1. The acknowledgment (within 7 days), application pending and pre-interview letters named in the epic have no child tickets here. AC 2 comes from the epic scope. Which stories build them? (The Dec 18 sweep proposes LGYSAH-3412, pre-interview agenda.)
2. Template change history: an October 2025 comment says S-Docs is a managed package, so the template name, last modified date and last modified by cannot be changed and "description of change" has no standard field. Is AC 6 achievable as written, or should it be reduced?
3. Packages: a May 2025 comment notes a pending change request on the multi-letter package. Is it approved?
4. A May 2025 UAT note lists templates that could not be found in the "Send Letter" list (for example "Feasibility to adapt" and an SHA HLR conditional approval denial letter). Are the template lists reconciled?
5. Is the Send Letter tool cross-stage (A5 Record the Contact) rather than intake-specific?

---

## LGYSAH-19114: [NWO L-R6] Conditional approval and denial letters (Conditional Approval)

_NWO L-R6. Replaces cancelled feature LGYSAH-19055; the child tickets are unchanged._

### Summary

[NWO L-R6] Conditional approval and denial letters (Conditional Approval)

### Description

As a SAH Agent, I want the system to generate the Conditional Approval letters (suitability to adapt, conditional approval and denial) from approved templates and send them by the Veteran's preferred contact method, so that the Veteran knows where the grant stands and copies are kept on the case.

**Business Context:**
- Conditional Approval sends three kinds of letters:
  1. Suitability to Adapt: when the property passes the suitability study.
  1. Conditional Approval: when the Coordinator (or CO for a first-time Section 202 case) approves; one letter per grant type.
  1. Conditional Approval Denial: when a denial is confirmed; one letter per grant type, with appeal rights.
- Letters are generated with S-Docs. Build starts once the S-Docs fix closes (about Jan 29).
- The Veteran's preferred contact method decides between a paper letter (the Agent mails it, A5) and an email whose body is the letter text.
- Exception X27 applies.

**Definitions:**
- Grant types: PH = SAH, AH = SHA, IL.
- Section 202: CO review is needed only when Section 202 = true AND it is the Veteran's first grant use.

**Referenced, not restated:**
- "Mail Letter" task: A5 (LGYSAH-19090), LGYSAH-3529
- Preferred contact method: LGYSAH-3537
- Property Suitability: LGYSAH-3566; Initial Interview: LGYSAH-3197
- Coordinator Conditional Approval Review: LGYSAH-3617; CO Conditional Approval Review: LGYSAH-3540
- Denial triggers (AAO Denial Review, VR&E review, Prior Use Review): V-CA (LGYSAH-19095), LGYSAH-3528, LGYSAH-3632, LGYSAH-3403

**Consolidates:** LGYSAH-3580, LGYSAH-3368, LGYSAH-3419, LGYSAH-3325, LGYSAH-3347, LGYSAH-3506.

### Acceptance Criteria

**AC 1: Every letter follows one pattern**

**GIVEN** the system generates a letter in this epic

**THEN** it fills the approved template with the case fields listed for that letter

**AND** sends it by the Veteran's preferred contact method (paper mail through the "Mail Letter" task, or an email whose body is the letter text)

**AND** saves a copy to the case: a letter in the Files tab with the file name, Category and Type below, an email in the Correspondence tab

**AC 2: Suitability to Adapt letter**

**GIVEN** the "Property Suitability" task is resolved with "Is the property suitable for adaptation?" = Yes (LGYSAH-3566)

**THEN** the Suitability to Adapt letter is generated with: State Abbreviation, Grant Number, Date, Veteran Full Name, Veteran Mailing Address Block, Property Suitability Assessment Date (the suitability completed date, or the interview date when done at the interview), Property Observations, and the Agent's name, phone, extension and email

**AND** saved as {Veteran First Name} {Veteran Last Name} Suitability to Adapt Letter.pdf, Category Feasibility Data, Type Suitability to Adapt

**AC 3: Conditional Approval letter for the grant type**

**GIVEN** the Coordinator Conditional Approval Review is resolved with "Is there sufficient information to grant conditional approval?" = Yes AND (Section 202 = false, OR, for PH and AH, Section 202 = true and not first-time use), OR the CO Conditional Approval Review is resolved with Yes

**THEN** the PH, AH or IL Conditional Approval letter (or email) is generated with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, and the Agent's name, phone, extension and email

**AND** saved as {Veteran First Name} {Veteran Last Name} <Grant Type> Conditional Approval Letter.pdf, Category Grant Approval Data, Type Conditional Approval

**AC 4: Conditional Approval Denial letter for the grant type, with appeal rights**

**GIVEN** a Conditional Approval denial is confirmed (V-CA AC 5) or the Prior Use Review ends with "No. Maximum amount reached." or "No. Maximum usages reached."

**THEN** the SAH (PH), SHA (AH) or IL Initial Conditional Approval Denial letter is generated with: State Abbreviation, Grant Number, Date, Veteran Full Name, Veteran Mailing Address Block, What We Decided, the denial rationale, What Is Needed to Reverse Our Decision, User Name, User Title and the Authorized Representative for Appeals

**AND** What We Decided and What Is Needed are set from the reason for denial:

| Reason | Grant types | Source tasks |
|---|---|---|
| Medical feasibility | PH | LGYSAH-3516, LGYSAH-3617, LGYSAH-3540 |
| Financial feasibility | PH | LGYSAH-3542, LGYSAH-3617, LGYSAH-3540 |
| Property suitability | PH, IL | LGYSAH-3566, LGYSAH-3617 |
| Intent to reside | AH | LGYSAH-3280, LGYSAH-3617, LGYSAH-3540 |
| Prior use (usage or dollar limits, §§ 36.4402 and 36.4403) | PH, AH, IL | LGYSAH-3403 |

**AND** the rationale is the AAO's (or for IL, the VR&E Counselor's) "Provide rationale for decision" text, or the standard prior use text

**AND** VA Form 20-0998 (appeal rights) is sent with it

**AND** saved as {Veteran First Name} {Veteran Last Name} <SAH|SHA|IL> Initial Conditional Approval Denial Letter.pdf, Category Grant Approval Data, Type <SAH|SHA|IL> Conditional Approval Denial

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3580 | Story | Grant Case Processing: Conditional Approval: Generate Suitability to Adapt Letter | AC 1, AC 2 |
| LGYSAH-3368 | Story | Grant Case Processing: Conditional Approval: Generate Conditional Approval Letter - AH/PH | AC 1, AC 3 |
| LGYSAH-3419 | Story | Grant Case Processing: Conditional Approval: Generate Conditional Approval Letter - IL | AC 1, AC 3 |
| LGYSAH-3325 | Story | Generate Conditional Approval Denial Letter - SAH | AC 1, AC 4 |
| LGYSAH-3347 | Story | Generate Conditional Approval Denial Letter - SHA | AC 1, AC 4 |
| LGYSAH-3506 | Story | Generate Conditional Approval Denial Letter - IL | AC 1, AC 4 |

### Open questions for PO review

1. The three denial letters are also linked to V-CA. Keep them here as the owner of the letter content and leave V-CA with the trigger only?
2. The IL letter (3419) uses only the Coordinator Section 202 = false path, while AH and PH also allow Section 202 = true when not first-time use. Is that difference intended?
3. PH (3368 AC 2.1) does not mention the preferred contact method check that AH and IL have. Confirm PH follows the same paper or email rule.
4. The SAH denial email template is marked PENDING. Is it approved?
5. Build depends on the S-Docs fix (about Jan 29). Is that date still holding?

---

## LGYSAH-19113: [NWO R10] Final approval decided; money committed (Final Approval)

_NWO R10. Replaces cancelled feature LGYSAH-19056; the child tickets are unchanged._

### Summary

[NWO R10] Final approval decided; money committed (Final Approval)

### Description

As a SAH user, when the Adaptation Officer approves a grant, I want the approval to commit the funds, update the case, notify VMLI and start the escrow funding request, so that the builder can start as soon as the money is in place.

**Business Context:**
- R10 is the decision itself and what follows it. The review chain that reaches the decision (Agent, Coordinator, AAO, AO) is the final approval gate, G3 (LGYSAH-19101). The same four stories are traced to both epics.
- Approval commits the grant funds. The VMLI decision is checked before approval, and the insurance center is told when the grant is approved.
- After approval, the Agent asks SSD to fund the internal escrow account through a named generic follow-up task (A1); the escrow is usually funded 3 to 5 days later.
- For IL grants, the VR&E Officer makes the final decision after the AO's recommendation.
- Covers exception X29.

**Referenced, not restated:**
- Review chain and readiness check: G3 (LGYSAH-19101), LGYSAH-3616, LGYSAH-3287, LGYSAH-3263, LGYSAH-3192
- VMLI decision collection: LGYSAH-3216; VMLI data send: LGYSAH-3366
- Grant number usage suffix: LGYSAH-3187
- Approval letter, funding voucher and "Ok to Start" letter: L-R10 (LGYSAH-19109), LGYSAH-3455, LGYSAH-3433, LGYSAH-3172
- Escrow funding request: LGYSAH-3281
- IL final approval: LGYSAH-3234

**Out of scope:**
- Construction start: R11 (LGYSAH-19117)

**Consolidates:** LGYSAH-3192 (decision outcomes), LGYSAH-3172. Also traced: LGYSAH-3616, LGYSAH-3287, LGYSAH-3263 (G3).

### Acceptance Criteria

**AC 1: The VMLI decision is in place before approval**

**GIVEN** a case reaches final approval

**THEN** the VMLI Decision Collection task (LGYSAH-3216) is complete before the "Agent Final Approval Review" task is created (G3 AC 2)

**AC 2: Approval commits the funds and updates the case**

**GIVEN** the AO answers "Is there sufficient information to grant final approval?" = Yes AND Grant Type != IL (LGYSAH-3192)

**THEN** the system:
- saves the submission date and time as Grant Approved Date
- moves the case Status to Project Management
- logs the Grant Approved event to the event log (UN.2)
- appends the usage number to the grant number (LGYSAH-3187)
- sends the approval data to VMLI when applicable (LGYSAH-3366)
- generates and sends the final approval letter to the Veteran (LGYSAH-3455)
- notifies every internal user on the case and the builder

**AC 3: For IL grants, the VR&E Officer makes the final decision**

**GIVEN** the AO answers Yes AND Grant Type = IL

**THEN** the VR&E Counselor and VR&E Officer are notified by email and in-app, and the "VR&E Final Approval Review" task is created (LGYSAH-3234)

**WHEN** the VR&E Officer approves

**THEN** AC 2 applies

**AC 4: Approval starts the escrow funding request**

**GIVEN** the grant is approved

**THEN** the AO generates the funding voucher (L-R10 AC 2 and AC 3)

**AND** the Agent is assigned the "Submit request to SSD to fund internal escrow account" follow-up task (LGYSAH-3281), using the A1 pattern with a follow-up at 5 days

**AC 5: The builder is told to start when the escrow is funded**

**GIVEN** the "Submit request to SSD to fund internal escrow account" task is resolved with all validations = FALSE (LGYSAH-3281 AC 3)

**THEN** the system emails the builder the "Ok to Start" letter and saves it to the case (L-R10 AC 4)

**AND** the builder is assigned the "Enter Construction Start Date" task (R11)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3192 | Story | Grant Approval Concurrence: AO Final Approval Review | AC 2, AC 3 (review chain in G3) |
| LGYSAH-3616 | Story | Grant Approval Concurrence: Agent Final Approval Review | AC 1 (detail in G3) |
| LGYSAH-3287 | Story | Grant Approval Concurrence: Coordinator Final Approval Review | G3 |
| LGYSAH-3263 | Story | Grant Approval Concurrence: AAO Final Approval Review | G3 |
| LGYSAH-3172 | Story | Establish Internal Escrow: Generate Grant Approval Package | AC 5 (detail in L-R10) |
| LGYSAH-12536 | Task | Coordinator user can't see VR&E WBA (public group fix) | None (environment setup) |
| LGYSAH-7087 | Task | Id.me Integration Agreement | None (portal sign-on prerequisite; see EN-1) |
| LGYSAH-3934 | Task | Recreate connected app and integration user | None (environment setup) |

### Open questions for PO review

1. Duplicate linking: the four review stories are linked to both R10 and G3. Keep them under G3 only and leave R10 with the approval outcomes?
2. Three tasks (LGYSAH-12536, LGYSAH-7087, LGYSAH-3934) are environment or integration setup with no R10 functionality. Unlink them? LGYSAH-7087 (ID.me for the portals) fits EN-1.
3. "Insurance center told on approval": is that the VMLI data send (LGYSAH-3366), or a separate notice?
4. The escrow funding request is named as a generic A1 task in the epic scope; today it is a specific task (LGYSAH-3281). Convert it to the generic follow-up task?

---

## LGYSAH-19112: [NWO R14] Account settled; case closed (Final Accounting)

_NWO R14. Replaces cancelled feature LGYSAH-19057; the child tickets are unchanged._

### Summary

[NWO R14] Account settled; case closed (Final Accounting)

### Description

As a SAH Agent, I want to settle the grant account (refund any unused funds, confirm the contract was met, send VMLI the grant data and thank the builder) and close the case, so that the money is accounted for and the Veteran's record shows the entitlement used.

**Business Context:**
- Re-sized from 2 points (Dec 9). Covers final accounting, refunds, the close-out letter, updating the SPR with entitlement used, and an annual contact task from the close date. Contact clocks stop at closing.
- Refunds are full only and revert unused TRA. The refund is the last payment action; no funds can be disbursed after it.
- When the Veteran's satisfaction letter is missing or unclear, the AAO and AO confirm the contract was met before payment.
- VMLI (mortgage life insurance): the Veteran's decision is collected before Final Approval, and the grant data is sent to VMLI once the grant is approved.
- Exception X57 applies.

**Referenced, not restated:**
- Final Accounting reviews and closing (Agent, Coordinator, AAO): G4 (LGYSAH-19089), LGYSAH-3283, LGYSAH-3151, LGYSAH-3624
- Extenuating circumstances and issue returns: V-FAc (LGYSAH-19106), LGYSAH-3252, LGYSAH-3313
- Contractual obligation findings with the builder: V-PM (LGYSAH-19087), LGYSAH-3461
- Satisfaction letter: L-R13 (LGYSAH-19110), LGYSAH-3361, LGYSAH-3405
- Overcharge, undercharge and free text letters: L-R14 (LGYSAH-19100), LGYSAH-3335, LGYSAH-3395, LGYSAH-3379
- VR&E closing documents (IL): UX.7 (LGYSAH-19097), LGYSAH-3144
- Refund triggers: LGYSAH-3458, LGYSAH-3609, LGYSAH-3163, LGYSAH-3181, LGYSAH-3471, LGYSAH-3215; Cancel Grant Usage: LGYSAH-3376; death cases: LGYSAH-3427, LGYSAH-3171, LGYSAH-3358, LGYSAH-3598, LGYSAH-3142
- Grant Payment Authorization Memo: LGYSAH-3623; Send Letter: LGYSAH-3157

**Consolidates:** LGYSAH-3158, LGYSAH-3196, LGYSAH-3607, LGYSAH-3216, LGYSAH-3366, LGYSAH-3435.

### Acceptance Criteria

**AC 1: The Agent requests a refund of unused funds**

**GIVEN** a payment task ends with "Is a refund required?" = Yes, OR a project is terminated (LGYSAH-3376), OR a death case needs a refund

**THEN** the case owner gets the "Request Refund" task (in-app notification; due in 5 business days), with "Refund Amount" set to Total Grant Amount minus the sum of draw amounts

**AND** if the Agent changes the amount, "Reason for Refund Amount Change" is required; "Refund Explanation" is always required

**WHEN** the Agent submits ("Submitting will create a review for concurrence task for AAO.")

**THEN** the AAO of the case owner gets the "Refund Approval" task (due in 5 business days)

**AC 2: The AAO approves or rejects the refund**

**GIVEN** the AAO opens the "Refund Approval" task

**THEN** it shows "Review refund request and confirm whether it meets requirements", the Refund Amount, any reason for changing it and the explanation, and where to find documents, finances and the disbursement schedule

**AND** the AAO answers "Approve refund request?"; a rejection goes to the Agent's "Refund Rejection Review" task to decide whether to proceed

**AC 3: The Agent submits the approved refund to SSD**

**GIVEN** the AAO approves the refund

**THEN** the case owner gets the "Submit Refund to SSD" task (due in 3 business days), showing a link to SAHSHA Funds Disbursement, "The refund request must be the final action before Final Accounting. Once the refund is submitted, no further funds may be disbursed. Once ready, please submit refund request to SSD.", the Refund Amount and "Generate Memo" (LGYSAH-3623)

**AND** the Agent records the dates the refund was submitted and processed

**AC 4: The AAO and AO confirm the contract was met when the Veteran's letter does not**

**GIVEN** the In-Person or Virtual FFR is resolved with "Have contractual obligations been met?" answered, OR the Agent resubmits revisions

**THEN** the AAO gets the "AAO Contractual Obligation Review" task (due in 3 days), showing "Review documentation to determine if contractual obligations have been met", and answers "Is the FFR report accurate and complete?" and "Have contractual obligations been met?":
- Yes: the AO gets the "AO Contractual Obligation Review" for concurrence
- No, with required findings: the Agent gets the "Contractual Obligations Findings" task to resolve them with the builder (LGYSAH-3461)
- FFR not accurate: the Agent gets the "Agent Contractual Obligation Review FFR Revisions" task

**AC 5: The Agent collects the Veteran's VMLI decision**

**GIVEN** the interview is complete AND Grant Type is not IL AND OCONUS = false AND the Veteran is under 70 on the interview date

**THEN** the Agent gets the "VMLI Decision Collection" task (due in 90 business days), which must be resolved before Final Approval

**AND** the Agent can upload the VMLI Statement Form 29-8636 (Category Grant Approval Data, Type VMLI 29-8636), and answers "Has Veteran confirmed that VMLI is still in place?"

**AND** when the Veteran already has VMLI, the task asks whether the property address and (when there was a mortgage) the lender changed since the last funded grant

**AC 6: The system sends the grant data to VMLI**

**GIVEN** the Veteran accepts VMLI AND (new forms were collected, OR the address or lender changed) AND the Grant Approval Date is entered

**THEN** the system sends an XML file for the case to the VMLI SFTP folder, as a Grant Approval Notice (new acceptance or lender change) or an Address Update (address change)

**AND** logs each export in the enterprise logger

**AC 7: The Agent sends the builder a Certificate of Appreciation**

**GIVEN** the Agent chooses to generate the certificate

**THEN** it is filled with Builder Name, Builder Company Name, Grant Property Address, Date and Agent Name, sent by the chosen method (LGYSAH-3157) and saved as {Grant Number} Certificate of Appreciation.pdf, Category Construction Data, Type Certificate of Appreciation

**AC 8: Closing updates the record and stops the clocks**

**GIVEN** the AAO closes the grant (G4)

**THEN** the close-out letter is sent, the SPR is updated with the entitlement used, unused TRA is reverted, the Veteran and builder contact clocks stop, and an annual contact task is scheduled from the close date

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3158 | Story | Grant Amount Refunds: AAO Approval for Refund | AC 1, AC 2 |
| LGYSAH-3196 | Story | Grant Amount Refunds: Submit Refund to SSD | AC 3 |
| LGYSAH-3607 | Story | Final Field Review: Contractual Obligation Review Line of Concurrence | AC 4 |
| LGYSAH-3216 | Story | VMLI Form Request: VMLI Collection | AC 5 |
| LGYSAH-3366 | Story | VMLI Form Request: Integration: Send SAH Data for VMLI program | AC 6 |
| LGYSAH-3435 | Story | Generate Certificate of Appreciation | AC 7 |
| LGYSAH-3624 | Story | Final Accounting: AAO Review for Final Accounting Approval | See G4 |
| LGYSAH-3283 | Story | Final Accounting: Agent to Review Grant Case for Final Accounting Approval | See G4 |
| LGYSAH-3151 | Story | Final Accounting: Coordinator Review for Final Accounting Approval | See G4 |
| LGYSAH-3252 | Story | Final Accounting: Coordinator Review of Extenuating Circumstances | See V-FAc |
| LGYSAH-3313 | Story | Final Accounting: Agent to Resolve Final Accounting Issue from Higher Level Review | See V-FAc |
| LGYSAH-3461 | Story | Final Field Review: Contractual Obligation Findings | See V-PM |
| LGYSAH-3361 | Story | Final Field Review: Collect Veteran Satisfaction Letter | See L-R13 |
| LGYSAH-3405 | Story | Final Field Review: Generate Veteran Satisfaction Letter template | See L-R13 |
| LGYSAH-3335 | Story | Cashflow Analysis: Generate Overcharge letter | See L-R14 |
| LGYSAH-3395 | Story | Cashflow Analysis: Generate Undercharge letter | See L-R14 |
| LGYSAH-3379 | Story | Grant Approval Concurrence: Veteran Free Text Letter | See L-R14 |
| LGYSAH-3144 | Story | Final Accounting: VR&E Counselor to provide final documentation | See UX.7 |
| LGYSAH-7002 | Feature | SAHSHA Feature Demo Sets | None (demo planning item) |

### Open questions for PO review

1. AC 8 (close-out letter, SPR update with entitlement used, TRA reversal, clocks stop, annual contact task) has no child story. Stories needed.
2. Refunds are "full only" in the epic scope, but the Agent can edit the Refund Amount. Should the amount be locked?
3. DN-12 (does the case advance on its own after a refund?) is still open; it decides what follows the "Submit Refund to SSD" task.
4. VMLI decision and export are Final Approval steps. Move LGYSAH-3216 and LGYSAH-3366 to R10, or keep them here?
5. 11 of the 19 tickets are described in other epics. Keep them linked here or link each to one epic only?
6. LGYSAH-7002 (Feature Demo Sets) is a Feature-type ticket under an epic. Unlink it?

---

## LGYSAH-19111: [NWO R6] Conditional approval decided (Conditional Approval)

_NWO R6. Replaces cancelled feature LGYSAH-19058; the child tickets are unchanged._

### Summary

[NWO R6] Conditional approval decided (Conditional Approval)

### Description

As a SAH Agent, I want to finish the Conditional Approval checks that apply to the grant (financial feasibility, intent to reside) and recommend approval to my Coordinator, so that the Coordinator can decide conditional approval with everything in front of them.

**Business Context:**
- Agents recommend; Coordinators decide.
- Which checks apply depends on the grant:

| Check | When |
|---|---|
| Medical Feasibility | Veteran lives in an institutional setting (V-CA) |
| Financial Feasibility | PH, not a TRA grant |
| Property Suitability | PH and IL (R5) |
| Intent to Reside | AH, or PH with a TRA grant |

- Any "No" goes to the AAO Denial Review (V-CA). When all the checks that apply are done, the Agent recommends conditional approval and the Coordinator decides (G2).

**Referenced, not restated:**
- Coordinator Conditional Approval Review and the readiness gate: G2 (LGYSAH-19102), LGYSAH-3617
- Property Suitability: R5 (LGYSAH-19107), LGYSAH-3566
- Medical Feasibility and AAO Denial Review: V-CA (LGYSAH-19095), LGYSAH-3516, LGYSAH-3528
- Conditional Approval and suitability letters: L-R6 (LGYSAH-19114), LGYSAH-3580, LGYSAH-3368, LGYSAH-3419
- VMLI collection and export: R14 (LGYSAH-19112), LGYSAH-3216, LGYSAH-3366
- Interview: LGYSAH-3197; Additional Funds Needed: LGYSAH-3436; Select Builder Documents: LGYSAH-3497; Agent Final Approval Review: LGYSAH-3616

**Consolidates:** LGYSAH-3542, LGYSAH-3280, LGYSAH-3249. Also traced: LGYSAH-3402, LGYSAH-3171, LGYSAH-3544 (see open questions).

### Acceptance Criteria

**AC 1: The Agent checks financial feasibility (PH, not TRA)**

**GIVEN** the interview is complete AND Grant Type = PH AND "Is the Veteran utilizing a TRA grant?" = No

**THEN** the Agent is assigned the "Financial Feasibility" task (in-app notification; due 30 business days from the interview), which can be worked alongside Medical Feasibility and Property Suitability

**AND** the Agent must upload the 26-4555c (Category Feasibility Data, Type 26-4555c), check "Acknowledge 26-4555c", and records its data: VA compensation, Social Security, up to five other incomes, mortgage information and estimated property maintenance costs

**AND** when there is a new or existing mortgage, a mortgage statement upload is required (Category Financial Data, Type Mortgage Document); when the property has a significant delinquency, a delinquency document upload is shown

**AC 2: The Agent checks intent to reside (AH, or PH with TRA)**

**GIVEN** the case moves from Intake to Conditional Approval AND (Grant Type = AH, OR Grant Type = PH with a TRA grant)

**THEN** the Agent is assigned the "Intent to Reside" task (in-app notification; due 30 business days from the interview)

**AND** must enter the Grant Property Address ("Enter grant property address") and upload an Intent to Reside document (Category Feasibility Data, Type Intent to Reside)

**AC 3: A "No" goes to the AAO; a "Yes" resolves the check**

**GIVEN** the Agent answers "Is it financially feasible to adapt this property?" or "Is the Intent to Reside document sufficient?" (saved to the grant case)

**WHEN** the answer is Yes ("Submitting will resolve this task.")

**THEN** the task resolves and the Agent moves to the next task

**WHEN** the answer is No, with a required note ("Include a note and Send to AAO to review.")

**THEN** on submit ("Submitting will create a review for concurrence task for the AAO.") the AAO Denial Review is created (V-CA) and the Agent cannot continue the task until it is resolved

**AND** when the AAO asks for more information, the Agent is notified and the task reopens with "More information requested by AAO" and the AAO's note

**AC 4: The Agent recommends conditional approval to the Coordinator**

**GIVEN** all the Conditional Approval checks that apply to the case are complete

**THEN** the Agent is assigned the "Agent Conditional Approval Review" task (in-app notification; due in 3 business days), showing "Confirm whether the Veteran meets requirements for conditional approval" and where to find documents, finances and Task Outcomes

**WHEN** the Agent submits ("Submitting will create a review for concurrence task for the Coordinator.")

**THEN** the "Coordinator Conditional Approval Review" task is created (G2) and this task is resolved

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3542 | Story | Conditional Approval: Review Financial Feasibility Documents (SAH) | AC 1, AC 3 |
| LGYSAH-3280 | Story | Conditional Approval: Intent to Reside | AC 2, AC 3 |
| LGYSAH-3249 | Story | Conditional Approval: Agent submits to Coordinator for review | AC 4 |
| LGYSAH-3617 | Story | Conditional Approval: Coordinator Conditional Approval Review task | See G2 |
| LGYSAH-3566 | Story | Conditional Approval: Property Suitability | See R5 |
| LGYSAH-3580 | Story | Conditional Approval: Generate Suitability to Adapt Letter | See L-R6 |
| LGYSAH-3368 | Story | Conditional Approval: Generate Conditional Approval Letter - AH/PH | See L-R6 |
| LGYSAH-3419 | Story | Conditional Approval: Generate Conditional Approval Letter - IL | See L-R6 |
| LGYSAH-3216 | Story | VMLI Form Request: VMLI Collection | See R14 |
| LGYSAH-3366 | Story | VMLI Form Request: Integration: Send SAH Data for VMLI program | See R14 |
| LGYSAH-3402 | Story | Cashflow Analysis: HISA Review | None (Final Approval funding; see open questions) |
| LGYSAH-3171 | Story | Pre-Construction Cost Reimbursement: Request Additional Information (death case) | None (see open questions) |
| LGYSAH-3544 | Story | Builder-Only Reimbursement: Request Additional Information (death case) | None (see open questions) |
| LGYSAH-3845 | Task | Breaking Down Epics and bigger stories into more granular Stories | None (planning task) |

### Open questions for PO review

1. HISA Review (3402) runs during Final Approval funding (it blocks the Agent Final Approval Review). Move it to R9 or R10?
2. The two death case reimbursement stories (3171, 3544) are Final Accounting or exception work, not Conditional Approval. Which epic should own them?
3. Intent to Reside starts when the case moves to Conditional Approval, while Financial Feasibility starts when the interview is complete. Should both use the same trigger?
4. "Acknowledge 26-4555c" is marked pending LGYM-26462. Is that decided?
5. Unlink LGYSAH-3845 (planning task)?

---

## LGYSAH-19110: [NWO L-R13] Satisfaction letter (Project Management)

_NWO L-R13. Replaces cancelled feature LGYSAH-19059; the child tickets are unchanged._

### Summary

[NWO L-R13] Satisfaction letter (Project Management)

### Description

As a SAH Agent, I want to request the Veteran's satisfaction letter when the final inspection is approved and record what came back, so that the Final Field Review can go ahead knowing whether the builder met its contractual obligations.

**Business Context:**
- The Veteran writes the satisfaction letter. SAHSHA sends the request (letter and email template) and records the result.
- The request starts when the final inspection in the inspection schedule is approved, and its outcome leads to a virtual or in-person Final Field Review.
- The request letter is built once the S-Docs fix is closed (about Jan 29).

**Referenced, not restated:**
- Virtual Final Field Review validation: LGYSAH-3316 (AC 1)
- "In-Person FFR" task: LGYSAH-3382

**Out of scope:**
- The Final Field Review itself (R13)

**Consolidates:** LGYSAH-3361, LGYSAH-3405

### Acceptance Criteria

**AC 1: The Agent is assigned the "Collect Veteran Satisfaction Letter" task when the final inspection is approved**

**GIVEN** a grant case with an inspection schedule

**WHEN** the Inspection Status of the final inspection is Approved

**THEN** the system creates the "Collect Veteran Satisfaction Letter" task for the Agent on the case, with an in-app notification and a due date 5 business days from creation

**AC 2: The system generates the satisfaction letter request**

**GIVEN** the "Collect Veteran Satisfaction Letter" task is created, or the Agent clicks the generate button on the task

**THEN** the system generates the approved "Veteran Satisfaction Letter" letter and email templates with: Date, Veteran Full Name, Veteran Mailing Address Block, State Abbreviation, Grant Number, Agent Email Address, Agent Phone Number and SAH Agent Name

**AND** saves the document to the case as Name = {Veteran First Name} {Veteran Last Name} Request Veteran Satisfaction Letter.pdf, Category = Final Accounting Data, Type = Request Veteran Satisfaction Letter

**AC 3: The request is emailed, with a reminder after 3 business days**

**GIVEN** the task is created AND the Veteran has an email address

**THEN** the system emails the request to the Veteran

**WHEN** no satisfaction letter is received after 3 business days

**THEN** the system emails the Veteran a reminder AND notifies the Agent in-app: "No Veteran Satisfaction Letter received for <Grant Number> after 3 business days. Please call Veteran to request the document. <link to task>"

**AC 4: The Agent records the letter or why there is none**

**GIVEN** the Agent opens the task

**THEN** the task displays the Veteran Satisfaction Letter if one is on the case (Category = Final Accounting Data, Type = Veteran Satisfaction Letter)

**WHEN** no letter is on the case

**THEN** the task displays "Contact Veteran to request the Veteran Satisfaction Letter" with a button to generate the request (AC 2), and "Upload Veteran Satisfaction Letter" with a file upload for that category and type

**WHEN** a letter is on the case or uploaded

**THEN** the task requires "Is Veteran Satisfaction Letter sufficiently clear that all contractual obligations have been met?" (Yes or No); No requires an "Explanation of Insufficiency"

**WHEN** no letter is on the case or uploaded

**THEN** the task requires "Reason for no Veteran Satisfaction Letter": Veteran Non-response, Veteran Refused to Provide, or Veteran Refused to Provide, Agent Recommends FFR Approval Anyway

**AC 5: The Agent chooses a virtual or in-person Final Field Review**

**GIVEN** the Agent has answered AC 4

**THEN** the task requires "Do you wish to perform a virtual Final Field Review?" and enables "Submit" once all required fields are complete, with the message "Submitting will resolve this task."

**WHEN** the Agent selects Yes and submits

**THEN** the system runs the virtual FFR validation (LGYSAH-3316 AC 1) and resolves the task

**WHEN** the Agent selects No and submits

**THEN** the system creates the "In-Person FFR" task (LGYSAH-3382) and resolves the task

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3361 | Story | Final Field Review: Collect Veteran Satisfaction Letter | AC 1, AC 3, AC 4, AC 5 |
| LGYSAH-3405 | Story | Final Field Review: Generate Veteran Satisfaction Letter template | AC 2 |

### Open questions for PO review

1. No email on file: LGYSAH-3405 generates the letter only when a Veteran email exists. How is the request sent when there is no email (a "Mail Letter" task, as in other letters)?
2. Reminder timing: the 3-business-day check appears twice in LGYSAH-3361 (AC 2 and AC 3). Is it one reminder or repeated?
3. Document category: an October 2025 comment confirms "Final Accounting Data" is the right category, and the document types across stories were never reconciled. Confirm both types ("Request Veteran Satisfaction Letter" and "Veteran Satisfaction Letter").
4. LGYSAH-3361 is In QA Testing with an open defect on the task (an IPService error page that users can click through). Is it resolved?

---

## LGYSAH-19109: [NWO L-R10] Final approval letters, package and voucher (Final Approval)

_NWO L-R10. Replaces cancelled feature LGYSAH-19060; the child tickets are unchanged._

### Summary

[NWO L-R10] Final approval letters, package and voucher (Final Approval)

### Description

As a SAH user, when a grant is approved, I want the system to generate the approval letter for the Veteran, the funding voucher for the escrow, and the "Ok to Start" letter for the builder, so that everyone is told and the money can move without retyping.

**Business Context:**
- Final approval triggers three documents, in order:
  1. The grant approval letter to the Veteran (non-OCONUS cases), sent by the Veteran's preferred contact method.
  1. The funding voucher (Standard Form 1034), generated by the Adaptation Officer to fund the internal escrow account. The same voucher is also used after a disbursement schedule change and for death case and termination reimbursements on unfunded grants.
  1. The "Ok to Start" letter to the builder, emailed once the escrow funding request is complete.
- Letters are built once the S-Docs fix is closed (about Jan 29).
- Letter headers use the static Janesville address, not the RLC address. Builders have no contact preference, so builder letters go by email.

**Referenced, not restated:**
- "AO Final Approval Review" task: LGYSAH-3192; "VR&E Final Approval Review" task (IL): LGYSAH-3234
- OCONUS flag: LGYSAH-6638
- "Disbursement Schedule Change" task: LGYSAH-3532
- Death case and termination reimbursements: LGYSAH-3166, LGYSAH-3534, LGYSAH-3613, LGYSAH-3467, LGYSAH-3583
- "Submit request to SSD to fund internal escrow account" task: LGYSAH-3281
- Approved change: DSO-353495

**Out of scope:**
- The approval decision itself: R10 (LGYSAH-19113)

**Consolidates:** LGYSAH-3455, LGYSAH-3433, LGYSAH-3172

### Acceptance Criteria

**AC 1: The system sends the grant approval letter to the Veteran (non-OCONUS)**

**GIVEN** the AO resolves the "AO Final Approval Review" task with "Is there sufficient information to grant final approval?" = Yes and Grant Type != IL (LGYSAH-3192), OR the VR&E Officer resolves the "VR&E Final Approval Review" task with "Is there sufficient information to grant final approval?" = Yes (LGYSAH-3234 AC 3.1)

**WHEN** the case is not OCONUS (OCONUS flag != TRUE, LGYSAH-6638)

**THEN** the system generates the approved "Approval Notification VA As Escrow" letter and email with: Current Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, Grant Amount, SAH Agent Phone Number, Ext Number, SAH Agent Email and SAH Agent Name

**AND** sends it by the Veteran's preferred contact method

**AND** saves it to the case as Document Name <Veteran first name> <Veteran last name> Approval Notification VA As Escrow Letter.pdf, Category Grant Approval Data, Type Grant Approval Letter

**AC 2: The AO is assigned the "Generate Voucher" task**

**GIVEN** any of these happens:
- the AO approves the grant (LGYSAH-3192)
- the Agent resolves the "Disbursement Schedule Change" task with "Does this change require a voucher to fund the escrow account?" = Yes (LGYSAH-3532)
- a death case reimbursement is triggered for an unfunded grant (LGYSAH-3166, LGYSAH-3534, LGYSAH-3613, LGYSAH-3467)
- a termination reimbursement is triggered for an unfunded grant (LGYSAH-3583)

**THEN** the system creates the "Generate Voucher" task for the AO of the case owner, with an in-app notification and a due date 3 business days from creation

**AC 3: The AO generates, edits and saves Standard Form 1034**

**GIVEN** the AO opens the task

**THEN** the task displays "Generate and review the voucher to fund the internal escrow account." and a "Generate Voucher" button

**WHEN** the AO clicks it

**THEN** the system generates Standard Form 1034 with:
- Date Voucher Prepared = today
- Department and location = the mailing address of the case's RLC
- Payee = VETERAN, Veteran Name, c/o Agent Cashier, RLC Mailing Address
- Articles or Services = Specially Adapted Housing Grant, Veteran Name, Property Address, Grant Number, Claim File Number, and "The amount is due and payable in accordance with the provisions of Title 38, Chapter 21, U.S. Code."
- Voucher Amount = Original Grant Amount when triggered from final approval; Reimbursement Amount when triggered from a reimbursement
- By = the AO's name; Title = Adaptation Officer, Special Adapted Housing
- Accounting Classification = 36X0137, 3551-4110-3551, Specially Adapted Housing, with Authority M26-12 Chapter 5.3 (Grant Type != IL) or Authority Chapter 21 funding per PL 115-177 - Circular 26-18-21 (Grant Type = IL)
- Payment = Complete (final approval or disbursement schedule change) or Reimbursement (reimbursement triggers)

**AND** the AO can edit and save the voucher, which is saved to the case as Name {grant number} Form 1034 Voucher, Category Escrow Data, Type Funding Voucher

**WHEN** the voucher is saved and the AO submits ("Submitting will save the voucher.")

**THEN** the system creates the "Submit request to SSD to fund internal escrow account" task (LGYSAH-3281) and resolves the "Generate Voucher" task

**AC 4: The system emails the "Ok to Start" letter to the builder**

**GIVEN** the "Submit request to SSD to fund internal escrow account" task is resolved with all validations = FALSE (LGYSAH-3281 AC 3)

**THEN** the system generates the approved "Grant Funds Available - Okay to Start Construction" letter and email with: State Abbreviation, Grant Number, Date, Builder Name, Builder Mailing Address Block, grant property address, Number of Inspections, Agent Phone Number, Ext Number, SAH Agent Email, SAH Agent Name and Enclosure/CC

**AND** emails it to the builder

**AND** saves it to the case as Document Name {Builder Name} Ok to Start Letter.pdf, Category Construction Data, Type Ok to Start Letter

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3455 | Story | Grant Approval Concurrence: Generate Grant Approval Letter (non-OCONUS) | AC 1 |
| LGYSAH-3433 | Story | Fund Internal Escrow Account: Generate Funding Voucher | AC 2, AC 3 |
| LGYSAH-3172 | Story | Establish Internal Escrow: Generate Grant Approval Package | AC 4 |

### Open questions for PO review

1. OCONUS approval letter: AC 1 covers non-OCONUS cases only. Is there an OCONUS approval letter, and where is it?
2. An April 2025 comment on LGYSAH-3455 says the "High Priority Code" check was replaced by the OCONUS flag. AC 1 uses the OCONUS flag. Confirm the ticket text matches.
3. The voucher's RLC address (department and payee) conflicts with the December 2024 PO note that letters use the static Janesville address. Does the voucher keep the RLC address?
4. The voucher's death case and termination triggers belong to deferred scope (DN-01 to DN-03). Keep them in MVP?
5. The "Ok to Start" letter was pending edits under an open RAID item (Nov 2024). Is the template final?
6. Fit: the cost estimate difference and AO denial letters in L-R14 are also Final Approval letters. Move them here?

---

## LGYSAH-19108: [NWO R13] Completion confirmed; final payment released (Project Management)

_NWO R13. Replaces cancelled feature LGYSAH-19061; the child tickets are unchanged._

### Summary

[NWO R13] Completion confirmed; final payment released (Project Management)

### Description

As a SAH Agent, I want to confirm the work is complete with a Final Field Review (in person or virtual), have the AAO approve it, and then release the final payment, so that the builder is paid only for finished work and the case moves to Final Accounting.

**Business Context:**
- Completion is confirmed when the work matches the plans, the Veteran's satisfaction letter (L-R13) is in, and the Final Field Review (FFR) is approved.
- The FFR is in person or virtual. A virtual FFR is pre-approved in some cases or approved by the AO (handled in V-PM). The builder uploads photos for a virtual FFR (EN-2).
- For Plan 4 and 5 grants (no construction), a simpler FFR runs before final approval.
- After the FFR is approved, the final disbursement (holdback) is released once the property is clear of claims (lien releases), then any reimbursement or PBR payment, then Final Accounting.
- Veteran contact continues every 20 business days during construction (A5); builder contact stops after the final payment.

**Referenced, not restated:**
- Satisfaction letter and the virtual or in-person choice: L-R13 (LGYSAH-19110), LGYSAH-3361
- Virtual FFR validation and AO approval: V-PM (LGYSAH-19087), LGYSAH-3316
- Builder FFR photos: EN-2 (LGYSAH-19093), LGYSAH-3322
- Contractual obligation reviews: LGYSAH-3607; findings: LGYSAH-3461 (V-PM)
- "Disbursement Approval" task: LGYSAH-3330; disbursement stage check: LGYSAH-3504
- Grant Payment Authorization Memo (EFT): LGYSAH-3623
- Reimbursement and PBR payments: LGYSAH-3609, LGYSAH-3163, LGYSAH-3181; "Request Refund": LGYSAH-3158
- Coordinator Final Approval Review (Plan 4 and 5): LGYSAH-3287 (G3)

**Consolidates:** LGYSAH-3382, LGYSAH-3229, LGYSAH-3272, LGYSAH-3458. Also traced: LGYSAH-3316, LGYSAH-3322. Fixes and tests: LGYSAH-12591, LGYSAH-12595, LGYSAH-12560.

### Acceptance Criteria

**AC 1: The Agent completes an in-person Final Field Review**

**GIVEN** the Agent chooses an in-person FFR (LGYSAH-3361), or the AO requires one (V-PM)

**THEN** the Agent gets the "In-Person FFR" task (in-app notification; due 10 business days from the final inspection approval)

**AND** the task shows "Schedule Final Field Review" with a button to create the event; if the event starts after the due date, a "Reason for FFR Delay" is required

**AND** "Upload Final Field Review documentation" with a link to the VA Form 26-1858d template and an upload

**AC 2: The Agent completes a virtual Final Field Review**

**GIVEN** a virtual FFR is pre-approved or approved by the AO (V-PM)

**THEN** the Agent gets the "Virtual FFR" task (in-app notification; due 10 business days from the final inspection approval) with "Is there sufficient documentation to complete the final field review?"

**WHEN** the Agent answers Yes

**THEN** the task shows "Complete Final Field Review and upload Final Field Review documentation" with the 26-1858d link and an upload

**WHEN** the Agent answers No with a required "Reason for Insufficiency"

**THEN** a "Request from Builder" button notifies the builder in the portal and by email ("Insufficient documentation was received to conduct a final field review for <case #>. Please provide additional documentation requested by the Agent: <Reason for Insufficiency>")

**AND** the Agent is notified when the builder responds, after 3 days with no response, and the Coordinator is notified of a delay after 10 days with no response or upload

**AND** once the Agent checks "Sufficient Information Provided to Complete FFR", the FFR upload is shown

**AC 3: The FFR goes to the AAO or to a contractual obligation review**

**GIVEN** at least one Final Field Review document and one Final Field Review Photos document are uploaded (in person or virtual)

**WHEN** the satisfaction letter confirms the obligations were met, OR the reason for no letter is "Veteran Refused to Provide, Agent Recommends FFR Approval Anyway"

**THEN** on submit ("Submitting will create an FFR review task for the AAO.") the "AAO FFR Approval" task is created

**WHEN** neither is true

**THEN** the task shows "Review documentation to determine if contractual obligations have been met." and requires "Have contractual obligations been met?" (No requires "Contractual Obligation Review Findings", shown in Task Outcomes); on submit the "AAO Contractual Obligation Review" (LGYSAH-3607) is created

**AC 4: The AAO approves the FFR or asks for revisions**

**GIVEN** the "AAO FFR Approval" task is created for the AAO of the Agent (in-app notification; due in 3 business days)

**THEN** the task shows "Confirm whether the FFR meets requirements", where to find documents and Task Outcomes, any clarification from the Agent, and requires "Is the FFR report complete and accurate?"

**WHEN** the AAO answers Yes ("Submitting will serve as FFR approval and will initiate a disbursement approval task.")

**THEN** the "Disbursement Approval" task (LGYSAH-3330) is created

**WHEN** the AAO answers No with required "Requested Revisions" ("Submitting will create an FFR revision task for the Agent.")

**THEN** the Agent gets the "Agent FFR Revisions" task (due in 5 business days), showing the uploaded FFR and photos and the requested revisions, to revise the FFR or provide clarification and resubmit to the AAO

**AC 5: Plan 4 and 5 grants use a simpler FFR before final approval**

**GIVEN** (Grant Type = PH and Plan Type = 4) OR (Grant Type = AH and Plan Type = 5) AND the prerequisites are done (VMLI, proof of ownership, cost analysis, disbursement schedule, grant plan calculation, additional funds if triggered, MPR waiver for PH)

**THEN** the Agent gets the "Plan 4/5 FFR" task (due in 10 business days), showing the property photos, floor plans, 1858 and mortgage documents, and "Have there been any significant changes since site suitability has been completed?"

**WHEN** the answer is No

**THEN** the system copies the site visit document as the Final Field Review (Category Final Accounting Data) and, on submit, creates the "Coordinator Final Approval Review" task (LGYSAH-3287) and saves "Approved by Agent Date"

**WHEN** the answer is Yes

**THEN** the Agent must upload a Final Field Review document (gathering more documentation first if needed) before submitting to the Coordinator

**AC 6: The Agent releases the final payment**

**GIVEN** the disbursement is the final one, not a project stage (LGYSAH-3504)

**THEN** the Agent gets the "Final Disbursement" task (due in 3 business days), showing a link to SAHSHA Funds Disbursement, "Review disbursement schedule and payment details and submit the payment request to SSD.", and the stage (number, description, amount, Veteran and loan funds if any, grant funds needed, draw amount, payee)

**AND** a "Generate Memo" button creates the editable Grant Payment Authorization Memo (EFT) (LGYSAH-3623), saved to the case

**AND** requires "Date Payment Request Submitted", and "Date Payment Issued by SSD" when not OCONUS

**WHEN** the builder is the payee and the payment is issued (not OCONUS)

**THEN** the builder is notified in the portal and by email: "Payment for case <case number> stage <schedule #> has been confirmed. Please submit the associated lien release."; the Agent can upload the lien release (Category Escrow Data, Type Lien Releases), and is reminded after 5 business days without one

**AC 7: Reimbursement, PBR or Final Accounting follows the final payment**

**GIVEN** the payment is issued and a lien release is uploaded (or, for OCONUS, the payment request is submitted)

**THEN** the system creates the next task: "Reimbursement and PBR Payments" (both exist), "Reimbursement Payment" (reimbursement only) or "PBR Payment" (PBR only)

**WHEN** neither exists AND the total draw amount = the total grant amount

**THEN** on submit ("Submitting will initiate the Final Accounting process.") the Disbursement Date is set (payment issued date; payment request date for OCONUS), the "Initial Final Accounting Review" task is created (G4) and this task is resolved

**WHEN** neither exists AND the total draw amount < the total grant amount

**THEN** "Is a refund required?": Yes creates the "Request Refund" task (LGYSAH-3158); No requires an "Explanation of Discrepancy" and then starts Final Accounting

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3382 | Story | Final Field Review: Schedule and Complete Final Field Review | AC 1, AC 2, AC 3 |
| LGYSAH-3229 | Story | Final Field Review: AAO FFR Review | AC 4 |
| LGYSAH-3272 | Story | Plan 4 / 5 Final Field Review: Schedule and Complete Final Field Review | AC 5 |
| LGYSAH-3458 | Story | Grant Payment Process: Final Disbursement | AC 6, AC 7 |
| LGYSAH-3316 | Story | Final Field Review: Virtual FFR validation and approval | See V-PM |
| LGYSAH-3322 | Story | Builder Portal - Project Management: Submit Documents for Virtual Final Field Review | See EN-2 |
| LGYSAH-12595 | Task | Defect: Final Disbursement task not created after AAO Disbursement Approval FFR (PH Plan 4) | AC 6 |
| LGYSAH-12591 | Task | Defect: Initial Final Accounting task did not generate after Final Disbursement | AC 7 |
| LGYSAH-12560 | Task | Product Test: Final Field Review | AC 1 to AC 4 (test) |
| LGYSAH-3988 | Task | Project Management Reports | None (no detail in ticket) |

### Open questions for PO review

1. The Grant Payment Authorization Memo includes the Veteran's SSN and the builder's bank details. Confirm who can generate and view it, and that it is stored with restricted access.
2. Holdback: the epic scope says the holdback is released "when the property is clear of claims". Today the lien release is optional on the task and only prompts a reminder. Should the final payment wait for the lien release?
3. "Builder contact stops after the final payment" (epic scope) has no ticket. Add it to A5's builder clock?
4. Testing showed several defects on LGYSAH-3382 (notifications and document types missing from the dropdown). Confirm they are closed.
5. LGYSAH-3988 (Project Management Reports) has no description. Unlink it or define it?

---

## LGYSAH-19107: [NWO R5] Home examined; ownership established (Conditional Approval)

_NWO R5. Replaces cancelled feature LGYSAH-19062; the child tickets are unchanged._

### Summary

[NWO R5] Home examined; ownership established (Conditional Approval)

### Description

As a SAH Agent, I want to record whether the Veteran's property is suitable for adaptation and collect proof of who owns it, with legal review when needed, so that the case has a suitable home and confirmed ownership before final approval.

**Business Context:**
- Two pieces of work in this step run in parallel with medical and financial feasibility:
  1. Property suitability (PH and IL): the Agent records the property address, photos, floor plan and the 1858 site visit form, and decides whether the property is suitable. It is due within 30 business days of the interview.
  1. Proof of ownership (all grant and plan types): requested early, enforced at the final approval gate (G3). Documents that are not fee simple (for example a life estate or trust) go to NPG for legal review; the AAO then confirms ownership.
- A virtual property suitability assessment is covered by exception X23.

**Referenced, not restated:**
- "Complete Interview" task: LGYSAH-3197 (G1)
- "Schedule Property Suitability Assessment" task: LGYSAH-18135
- "AAO Denial Review" task: LGYM-24542 / LGYSAH-3528
- Suitability to adapt letter: LGYM-27244 / LGYSAH-3580
- NPG policy: M26-12, Chapter 5, Section 1
- Approved changes: DSO-353503 (single due date), DSO-353507 and DSO-353488 (county and country on addresses)

**Out of scope:**
- Completing the 1858 virtually (Phase 2)

**Consolidates:** LGYSAH-3566, LGYSAH-3210, LGYSAH-3564, LGYSAH-3168

### Acceptance Criteria

**AC 1: The Agent is assigned the "Property Suitability" task (PH and IL)**

**GIVEN** Grant Type = PH or IL

**WHEN** the "Complete Interview" task is resolved with "Was a property suitability assessment completed during the interview?" = Yes, OR the "Schedule Property Suitability Assessment" task is resolved

**THEN** the system creates the "Property Suitability" task for the Agent, with an in-app notification and a due date 30 business days from the interview date, workable in parallel with the medical and financial feasibility tasks

**AC 2: The Agent records the property and uploads the required documents**

**GIVEN** the Agent opens the task

**THEN** the Agent must enter the "Grant Property Address" (including county and country) and can adjust the Plan Type (saved to the grant case)

**AND** must upload at least one file for each of:
- "Upload property photos": Category Feasibility Data, Type Property Photographs
- "Upload a floor plan and/or sketch": Category Feasibility Data, Type Existing Floor Plans
- the 1858 form for the plan: 1858a (PH Plan 3, PH with TRA, or IL), 1858c (PH Plan 1 or 2) or 1858d (PH Plan 4): Category Feasibility Data, Type Site Visit for Feasibility Data, with a required "Acknowledge 1858 Form" checkbox

**AND** must enter "Property Suitability Completed Date" (prefilled from the interview when done then; not in the future; not before the Eligibility Established Date) and "Property Suitability Assessment Format" (Virtual or In-person)

**AC 3: The Agent decides whether the property is suitable**

**GIVEN** the Agent has completed AC 2

**THEN** the task requires "Is the property suitable for adaptation?" (saved to the grant case)

**WHEN** the Agent answers Yes, with optional "Property Observations" ("Submitting will resolve this task.")

**THEN** the task is resolved, the suitability to adapt letter is generated (LGYSAH-3580), and for IL the VR&E Counselor on the case is notified that property suitability is complete

**WHEN** the Agent answers No, with a required note ("Submitting will create a review for concurrence task for the AAO.")

**THEN** the AAO on the Agent's case team gets a review task (LGYSAH-3528), and the Agent cannot continue the task until the AAO resolves it

**WHEN** the AAO returns the task asking for more information

**THEN** the Agent is notified, and the task shows "More information requested by AAO" with the AAO's note

**AC 4: The Agent collects proof of ownership**

**GIVEN** the "Complete Interview" task is resolved (all grant and plan types)

**THEN** the system creates the "Proof of Ownership" task for the Agent, with an in-app notification and a due date 90 business days from creation

**WHEN** TRA = true, OR Grant Type = AH with Plan Type 2 or 4

**THEN** the task displays "Note: Veteran may not have ownership rights in the grant property. Ensure ownership documents align with the anticipated property owner." and "Does Veteran Own the Property?"; No requires the family member who owns (or will own) the house and their relationship

**AND** the task has two upload sections (Category Ownership Data), each requiring the Agent to pick the document type:
- Ownership Documents Requiring Legal Review: Fee-Simple Ownership, Life Estate, Valid Trust, Land Installment Contract, Other Functional Equivalent to Life Estate, Owner of Stock in a Co-Op Corp, Membership in Co-Op Corp, Beneficial Property Interest, OCONUS Property Ownership (with a link to the NPG policy)
- Ownership Documents NOT Requiring Legal Review: Deed, Tax Record, Long-Term Lease, Lease

**AND** for Grant Type = PH with Plan Type 1 or 2, a required "Preliminary Title" upload and "Preliminary Title Expiration Date"; the preliminary title goes to NPG review

**AC 5: Documents needing legal review go to NPG**

**GIVEN** at least one document requiring legal review is uploaded

**THEN** the task displays "Submit documents requiring legal review from general counsel and enter the date submitted." and a required "Date submitted to NPG"; on submit the task is resolved and the Agent is assigned "Agent submit Proof of Ownership to NPG"

**AND** that task reminds the Agent in-app to follow up with NPG when it is still open 10 business days after assignment

**AND** requires an upload of the NPG decision (Category Legal Review Data, Type Proof of Ownership Decision), the "Date of NPG Decision" and "Did NPG determine that there is sufficient proof of ownership?":
- Yes ("Submitting will create a review for concurrence task for the AAO."): the AAO review is created (AC 6)
- No, more information required ("Submitting will resolve this task."): the Agent returns to the "Proof of Ownership" task

**GIVEN** only documents not requiring legal review are uploaded

**THEN** the task displays "No documents have been uploaded requiring review. Resolve the task for the AAO to review proof of ownership documents."; on submit the AAO review is created (AC 6)

**AC 6: The AAO confirms ownership**

**GIVEN** AC 5 sends the case to the AAO

**THEN** the AAO on the case team gets the "AAO Proof of Ownership Review" task, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "Confirm whether the proof of ownership documents meet requirements." and requires "Has sufficient proof of ownership been provided?" and a "Decision rationale" (shown in Task Outcomes)

**WHEN** the AAO answers Yes ("Submitting will resolve this task.")

**THEN** the task is resolved and the Agent is notified

**WHEN** the AAO answers No ("Submitting will send the case back to the Agent for revision.")

**THEN** the task is resolved, the Agent is notified and returns to the "Proof of Ownership" task

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3566 | Story | Grant Case Processing: Conditional Approval: Property Suitability | AC 1 to AC 3 |
| LGYSAH-3210 | Story | Proof of Ownership: Proof of Ownership agent task | AC 4, AC 5 |
| LGYSAH-3564 | Story | Proof of Ownership: Agent submit Proof of Ownership to NPG | AC 5 |
| LGYSAH-3168 | Story | Proof of Ownership: AAO Proof of Ownership Review | AC 6 |

### Open questions for PO review

1. Completed date: an April 2025 comment says there is no distinct property suitability completed date, only the interview entry, while AC 3.2 of LGYSAH-3566 asks for one. The Dec 18 sweep found scope-change tasks adding a completion date (LGYSAH-10138 and related). Confirm the field and that UN.3's suitability clock uses it.
2. AH: property suitability applies to PH and IL only. Is there no suitability step for AH grants?
3. Fee-simple ownership is listed as requiring legal review. Should fee simple go to NPG, given the NPG task says review is needed "if the property ownership is not fee simple"?
4. Proof of ownership is due in 90 business days but enforced at G3. Should the G3 readiness check show it as must-fix (blocking) or as a reminder until then?

---

## LGYSAH-19106: [NWO V-FAc] Final Accounting exception wiring (R14) (Final Accounting)

_NWO V-FAc. Replaces cancelled feature LGYSAH-19063; the child tickets are unchanged._

### Summary

[NWO V-FAc] Final Accounting exception wiring (R14) (Final Accounting)

### Description

As a SAH user closing a grant, I want Final Accounting exceptions (deficiencies, extenuating circumstances and returned reviews) wired into the reusable patterns, so that a case with a problem at close-out is reviewed, fixed or closed with the reason on record.

**Business Context:**
- Exception wiring connects each R14 exception to one of the reusable patterns (A1 to A9), at about 0.5 point each. The exceptions were walked through on Dec 9 (Day 3, Part 4); the full list is on the Exceptions sheet (Epic = V-FAc).
- The child tickets cover two loops in Final Accounting:
  1. Extenuating circumstances: when deficiencies cannot be fixed with more documents, the Coordinator decides whether the case can still close and sends it to the AAO, or returns it to the Agent.
  1. Returned reviews: when the Coordinator or AAO returns the case, the Agent gets one task showing every reviewer's rationale, fixes the issues and resubmits.

**Referenced, not restated:**
- "Initial Final Accounting Review" task: LGYSAH-3283
- "Coordinator Review for Final Accounting Approval" task: LGYSAH-3151
- "AAO Review for Final Accounting Approval" task: LGYSAH-3624
- Request an Exception pattern: A7 (LGYSAH-19091)

**Out of scope:**
- The main Final Accounting path: R14 (LGYSAH-19112)
- The close-out gate: G4 (LGYSAH-19089)

**Consolidates:** LGYSAH-3252, LGYSAH-3313

### Acceptance Criteria

**AC 1: Each R14 exception is handled by a named pattern**

**GIVEN** an exception listed for V-FAc on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception, using that pattern's tasks, approvals and notifications

**AC 2: The Coordinator reviews extenuating circumstances**

**GIVEN** the Agent resolves the "Initial Final Accounting Review" task (LGYSAH-3283) with "Do the deficiencies need to be escalated for extenuating circumstances?" = "Yes, Coordinator to review extenuating circumstances" OR "Will additional documentation address deficiencies?" = "No, Coordinator to review extenuating circumstances"

**THEN** the system creates the "Coordinator Review of Extenuating Circumstances for Final Accounting" task for the Coordinator, with a notification and a due date 5 business days from creation

**AND** the task displays "Confirm whether the grant case meets requirements for closure." and where to find documents (Documents component or Files tab), financial information (Processing tab), the disbursement schedule (Finances/Inspections tab) and related comments (Task Outcomes component)

**AND** requires "Is the grant case ready for closure based on extenuating circumstances?":
- Yes, send to AAO: "Submitting will create a review for concurrence task for the AAO."; on submit the AAO is assigned the "AAO Review for Final Accounting Approval" task (LGYSAH-3624) and this task is resolved
- No, request revisions: requires "Decision rationale" (shown in Task Outcomes) and displays "Submitting will return the case to the Agent for revision."; on submit the Agent is assigned the task in AC 3 and this task is resolved

**AC 3: The Agent resolves issues returned by any reviewer**

**GIVEN** the Coordinator returns the case from the "Coordinator Review for Final Accounting Approval" task (LGYSAH-3151) or the extenuating circumstances review (AC 2), OR the AAO returns it from the "AAO Review for Final Accounting Approval" task (LGYSAH-3624), each with "No, request revisions"

**THEN** the system creates the "Agent to Resolve Final Accounting Issue" task for the Agent, with a notification and a due date 5 business days from creation

**AND** the task shows:
- every paragraph response entered by the Coordinator and the AAO, with its label
- the "Grant Information" and "Documents Required for Final Accounting" sections
- documents the Agent uploaded on the "Initial Final Accounting Review" task
- for Grant Type = IL, the note or document provided by the VR&E Counselor

**AND** lets the Agent upload more documents, choosing the Document Category and Type

**AND** requires the checkbox "Yes. Issues resolved." for "Is the grant case ready to be reviewed for closure?", with the message "Submitting will create a review for concurrence task for the Coordinator."

**WHEN** the Agent clicks "Submit" (enabled only when the box is checked)

**THEN** the Coordinator is assigned the "Coordinator Review for Final Accounting Approval" task (LGYSAH-3151) and the Agent's task is resolved

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3252 | Story | Final Accounting: Coordinator Review of Extenuating Circumstances | AC 2 |
| LGYSAH-3313 | Story | Final Accounting: Agent to Resolve Final Accounting Issue from Higher Level Review | AC 3 |

### Open questions for PO review

1. Only two loops have child tickets. Which other R14 exceptions from the Exceptions sheet need stories here?
2. A May 2025 comment on LGYSAH-3313 asks that the AAO be required to enter an explanation when returning the case to the Agent. Is that in LGYSAH-3624, or should AC 3 require it?
3. Should an approval based on extenuating circumstances be recorded as a formal exception (A7: justification, approver, status), so it never shows as a normal completion?

---

## LGYSAH-19105: [NWO EN-1] Builder and Compliance Inspector registration (Final Approval)

_NWO EN-1. Replaces cancelled feature LGYSAH-19064; the child tickets are unchanged._

### Summary

[NWO EN-1] Builder and Compliance Inspector registration (Final Approval)

### Description

As a SAH user, I want to register builder companies and Compliance Inspectors (CIs), give their people portal access, and keep their records, licenses and access current, so that only approved, active builders and CIs work on grant cases.

**Business Context:**
- The Agent or Coordinator registers the builder (uploads documents, completes the form), which opens the Builder Portal. A builder company can have many users.
- CI applications are approved by the AD outside the system; the Coordinator then creates the CI record and the CI gets portal access.
- Portal users sign in with ID.me and tie their login to the contact record they were given.
- Access is reviewed: primary contacts confirm their users' company association, and logins that are not confirmed in time are turned off. Inactive users are deactivated (90 days in the epic scope).
- Self-registration is Phase 2. Exception X32 applies.
- One contact can hold several roles (Veteran, builder, CI) and log in to both portals.

**Referenced, not restated:**
- Builder lookup, account confirmation and bids: R7 (LGYSAH-19124), LGYSAH-3450, LGYSAH-8425
- CI assignment and pre-approval: R9 (LGYSAH-19120)

**Consolidates:** LGYSAH-5505, LGYSAH-5241, LGYSAH-5612, LGYSAH-5243, LGYSAH-5313, LGYSAH-5524, LGYSAH-5767, LGYSAH-5444, LGYSAH-5320, LGYSAH-5242, LGYSAH-5321, LGYSAH-5322, LGYSAH-5324, LGYSAH-5724, LGYSAH-5725, LGYSAH-5668, LGYSAH-5325, LGYSAH-3103, LGYSAH-3107, LGYSAH-5397, LGYSAH-3073, LGYSAH-3071, LGYSAH-5610, LGYSAH-3090, LGYSAH-5762, LGYSAH-3093, LGYSAH-3096, LGYSAH-5765, LGYSAH-6144, LGYSAH-6445, LGYSAH-6141, LGYSAH-18573, LGYSAH-18574, LGYSAH-18575, LGYSAH-18576, LGYSAH-18577, LGYSAH-18546, LGYSAH-3309, LGYSAH-3406.

### Acceptance Criteria

**AC 1: Authorized staff register a builder company**

**GIVEN** a user has the permission to add builder accounts

**THEN** the user can start "Add New Builder Company" from the SAHSHA home page and enter the company details (name, tax ID, approved date, status Active by default), required documents, payment account and contacts (at least one principal or owner)

**AND** the system generates a unique 6-digit Builder ID, and the user can send the Builder Acceptance Letter email; new builder contacts are emailed to set up portal access

**AND** staff can add a contact to an existing builder account later

**AC 2: Authorized staff register a CI**

**GIVEN** the AD has approved a CI application

**THEN** a Coordinator with the CI permission can create the CI record ("Add New Compliance Inspector") with the CI's personal, business and license details

**AND** the system generates a unique 7-digit CI ID and sends the Acceptance Letter email with it

**AC 3: Contacts are not duplicated across roles**

**GIVEN** staff create or edit a builder or CI contact

**THEN** the system searches existing Veteran, builder and CI contacts for a match and, when found, links the new role to the existing contact instead of creating a duplicate

**AND** a contact with several roles shows them all, updates reach every role, and the contact can log in to both portals with one login

**AC 4: Staff can search, view and edit builder and CI records**

**GIVEN** a user has the needed permission

**THEN** the user can search builders and CIs, view and edit builder accounts, builder contacts and CI records, and send an ad hoc letter from a builder or CI record (choose an approved template, preview, send)

**AC 5: Builders and CIs reach the portal through ID.me**

**GIVEN** a builder or CI user signs in with ID.me

**WHEN** the login is not yet tied to a contact record

**THEN** the user is asked for their Builder ID (or CI details) and business email to tie the login to the contact record they were given

**WHEN** it is tied

**THEN** the user goes to the right page, can see each company they belong to, and can update their own profile

**AC 6: Licenses are watched**

**GIVEN** a builder or CI license expires within 30 calendar days

**THEN** the builder's primary contact gets a portal notification, the Agent is notified of expiring builder licenses, and a daily job notifies the CI by email (saved to correspondence) and the Coordinator in the system

**AC 7: Portal access is reviewed and removed when needed**

**GIVEN** a portal user's "Next Validation Date" is 30 days away

**THEN** the company's primary contact gets a "Company Association Validation for {user full name}" task by email and in-app for each user

**WHEN** a user is not validated by the Next Validation Date AND Active Login = true

**THEN** the system sets Active Login = false, notes "Access Expired by system." on the contact, and emails the user that their portal account is deactivated

**AND** authorized staff can deactivate a builder contact's login or a CI by hand, and an AO can mark a CI as LDP (with a confirmation and a required note), which stops new projects

**AC 8: Builder payment accounts are kept**

**GIVEN** a builder company is registered

**THEN** staff and the builder can view, add, edit and deactivate the company's payment accounts, with account numbers masked

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-5505 | Story | Add New Builder Company process: Start Add New Builder Company Process | AC 1 |
| LGYSAH-5241 | Story | Add New Builder Company process: Create a new builder account | AC 1 |
| LGYSAH-5612 | Story | Add New Builder Company process: Add Builder Contacts to new builder account | AC 1 |
| LGYSAH-5243 | Story | Add New Builder Company process: Builder ID Generation | AC 1 |
| LGYSAH-5313 | Story | Add New Builder Company process: Send Builder Acceptance Letter email | AC 1 |
| LGYSAH-5524 | Story | Add New Builder Company process: Send email to newly provisioned builder contacts | AC 1 |
| LGYSAH-5767 | Story | subprocess: Ad-hoc add new builder contact to existing builder account | AC 1 |
| LGYSAH-5444 | Story | Builder Portal - Define a permission to add a builder account | AC 1, AC 4 |
| LGYSAH-3103 | Story | SAH: New Profile Creation (CI) | AC 2 |
| LGYSAH-3107 | Story | SAH: CI ID and Acceptance Letter Generation | AC 2 |
| LGYSAH-5397 | Story | SAH: Define a permission to add a CI account | AC 2, AC 4 |
| LGYSAH-18573 | Story | Creation of a Builder Contact from "Create New Builder Account" | AC 3 |
| LGYSAH-18574 | Story | Creation of a Builder Contact from "Create Contact" on the Account page | AC 3 |
| LGYSAH-18575 | Story | Creation of a CI Contact from "Create New Compliance Inspector" | AC 3 |
| LGYSAH-18576 | Story | Edit CI Contact from "Edit Contact" | AC 3 |
| LGYSAH-18577 | Story | Single Contact can log in to both CI and Builder portals | AC 3 |
| LGYSAH-5320 | Story | Builder Portal - Search Builders | AC 4 |
| LGYSAH-5242 | Story | Builder Portal - View and Edit Builder Accounts | AC 4 |
| LGYSAH-5321 | Story | Builder Portal - View and Edit builder contact records | AC 4 |
| LGYSAH-3073 | Story | SAH: Search Records (CI) | AC 4 |
| LGYSAH-3071 | Story | SAH: View/Edit CI Record | AC 4 |
| LGYSAH-18546 | Feature | Ad-hoc letters able to be sent from Builder and CI records | AC 4 |
| LGYSAH-5724 | Story | Portal Setup Experience: Builder user is prompted to validate builder contact | AC 5 |
| LGYSAH-5725 | Story | Portal Setup Experience: Builder user is redirected after id.me authentication | AC 5 |
| LGYSAH-5324 | Story | Portal Setup Experience: Builder Company Profile within portal | AC 5 |
| LGYSAH-3090 | Story | SAH: CI user is redirected after id.me authentication | AC 5 |
| LGYSAH-5762 | Story | SAH: CI user is prompted to validate CI contact | AC 5 |
| LGYSAH-5610 | Story | SAH: CI Profile within Portal | AC 5 |
| LGYSAH-5668 | Story | Notify builder of License Expiring | AC 6 |
| LGYSAH-5325 | Story | Builder Portal - Notify agents of License expiring | AC 6 |
| LGYSAH-3093 | Story | SAH: License Expiration Notification (CI) | AC 6 |
| LGYSAH-6144 | Story | SAH: Notify Primary Contacts ahead of company-association validation due date | AC 7 |
| LGYSAH-6445 | Story | SAH: Notify CI Primary Contact ahead of company-association validation due date | AC 7 |
| LGYSAH-6141 | Story | Automated Contact Record deactivation due to company association validation | AC 7 |
| LGYSAH-5322 | Story | Builder Portal - Manual deactivation of builder contact portal login | AC 7 |
| LGYSAH-3096 | Story | SAH: Manual Deactivation (CI) | AC 7 |
| LGYSAH-5765 | Story | SAH: LDP Deactivation | AC 7 |
| LGYSAH-3309 | Feature | Builder Registration: Payment Account - Add/Edit/Delete | AC 8 |
| LGYSAH-3406 | Feature | Builder Registration: Payment Account - View | AC 8 |

### Open questions for PO review

1. Deactivation timing: the epic scope says 90 days of inactivity, while 6141 and its description use 180 days and tie it to the company association check. Which rule applies, and is inactivity a separate rule?
2. The payment account stories (18578 to 18580) are linked to R7. Move them here with 3309 and 3406, which they implement?
3. Three Feature-type tickets (18546, 3309, 3406) are linked under this epic. Convert them to stories or keep them?
4. The CI and builder records hold SSN or tax ID, and the contact search matches on full SSN. Confirm who can see and search these fields.
5. CI record creation (3103) collects sex and race. Confirm these fields are required by the business; a change request to relabel "Gender" to "Sex" is open.

---

## LGYSAH-19104: [NWO A6] Hand Off the Case (reusable pattern) (Cross-stage)

_NWO A6. Replaces cancelled feature LGYSAH-19065; the child tickets are unchanged._

### Summary

[NWO A6] Hand Off the Case (reusable pattern) (Cross-stage)

### Description

As a SAH manager, I want one consistent way to hand a case to a new Agent, region or Compliance Inspector, so that the work moves with the case, the right team is attached, and the Veteran hears from the new owner.

**Business Context:**
- "Hand Off the Case" covers every change of who is working the case:
  1. A manager reassigns the Agent (case owner), with the option to move active tasks, the case team and the region.
  1. A permitted user transfers the case to another region; the new owner introduces themselves to the Veteran.
  1. The system prompts the Agent to replace the Compliance Inspector when the CI is no longer available.
- OCONUS cases are routed to the Central Office policy queue (X18).
- Completed tasks are never reopened by a hand-off; only active tasks move.
- The pattern covers exceptions X16 and X18.

**Referenced, not restated:**
- CI statuses: LGYSAH-3071; "CI Replacement" task: LGYSAH-3267
- Approved changes: DSO-353502 (LDP status), DSO-355042 (introduction task)
- Case actions and permissions: case actions story

**Out of scope:**
- Initial assignment at intake: R3 (LGYSAH-19121)

**Consolidates:** LGYSAH-3530, LGYSAH-3487, LGYSAH-5257

### Acceptance Criteria

**AC 1: A hand-off never reopens completed work**

**GIVEN** a case is handed off by any path in this epic

**THEN** only active tasks can move to the new owner; completed tasks stay as they are

**AND** the hand-off is recorded on the case with who made it and when

**AC 2: Managers can reassign the Agent**

**GIVEN** a Coordinator, AAO, AO, AD or CO user opens a grant case

**THEN** a "Reassign Agent" case action is available

**WHEN** they select it

**THEN** a pop-up shows: the current case owner (display only); "Assign to" (required; lookup of Agent, Coordinator and CO users only); "Reassign active tasks" (required, Yes or No); "Update case team" (required, Yes or No); "Update region" (required, Yes or No); "Cancel"; and "Reassign" (enabled when all required fields are entered)

**WHEN** they click "Reassign"

**THEN** the system:
- makes the "Assign to" user the case owner and notifies them
- if "Reassign active tasks" = Yes, moves every active task assigned to the previous owner on this case to the new owner
- if "Update case team" = Yes and the case's Coordinator differs from the new owner's case team, updates the case team to the new owner's Coordinator, AAO and AO
- if "Update region" = Yes and the case's region differs from the new owner's region, sets the case region to the new owner's region

**WHEN** they click "Cancel"

**THEN** nothing is saved and the pop-up closes

**AC 3: Permitted users can transfer a case to another region**

**GIVEN** a Coordinator, AAO, AO, AD or CO user opens a case

**THEN** a "Change Region" case action is available, showing editable Region and Case Owner fields

**WHEN** the region and owner are saved

**THEN** the case team is updated to match the new case owner

**AC 4: The new owner introduces themselves to the Veteran**

**GIVEN** the Case Owner changes

**THEN** the system creates the "Introduction to Veteran" task for the new Agent, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "This grant case was transferred to you. Please review the case and contact the Veteran to introduce yourself and discuss next steps." and a required "Introduction Call Notes" box

**WHEN** the Agent enters the notes and clicks "Submit" ("Submitting will resolve this task.")

**THEN** the note is created, "Last Veteran Contact" is set to the note's creation date, and the task is resolved

**AC 5: The Agent is prompted to replace an unavailable Compliance Inspector**

**GIVEN** a CI is assigned to a case

**WHEN** the CI's status changes to Terminated, Voluntarily Resigned, Deceased, Resigned Under Investigation, LDP, or Unavailable with "Need Reassignment" = True

**THEN** the system creates the "CI Replacement" task (LGYSAH-3267) for the Agent

**AC 6: OCONUS cases go to the Central Office policy queue**

**GIVEN** a case is OCONUS (X18)

**WHEN** it is assigned or handed off

**THEN** it is routed to the Central Office policy queue

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3530 | Story | Case Owner manual reassignment | AC 1, AC 2 |
| LGYSAH-3487 | Story | Region transfer function | AC 3, AC 4 |
| LGYSAH-5257 | Story | SAH: Manual Case Reassignment (CI replacement trigger) | AC 5 |

### Open questions for PO review

1. LGYSAH-3530 says the Coordinator can reassign the Agent (AC 1 and AC 2), but its title and user story name only CO, AAO, AO and AD. Should Coordinators have the action?
2. Region of the "Assign to" user: a March 2025 comment asks how a user's region is determined when they belong to two regions. The answer was to use a Role field on the user. Is the region rule settled?
3. Should the "Introduction to Veteran" task (AC 4) also be created when the Agent is reassigned through "Reassign Agent" (AC 2), not only through "Change Region"? A September 2024 comment asked for it.
4. AC 6 (OCONUS routing) comes from the epic scope. No child ticket covers it here; V-IN-2 may hold it (LGYSAH-6638, OCONUS defaults). Which epic owns it?
5. Is "Unavailable" with "Need Reassignment" a separate field on the CI record?

---

## LGYSAH-19103: [NWO V-IN-1] Intake exception wiring, part 1 (R1 and R2) (Intake)

_NWO V-IN-1. Replaces cancelled feature LGYSAH-19066; the child tickets are unchanged._

### Summary

[NWO V-IN-1] Intake exception wiring, part 1 (R1 and R2) (Intake)

### Description

As a SAH Agent, I want the intake exceptions for application received (R1) and eligibility (R2) wired into the reusable patterns, so that an unusual case can move forward with the right approval instead of stalling.

**Business Context:**
- Exception wiring connects each intake exception to one of the reusable patterns (A1 to A9). Each exception is sized at about 0.5 point because the pattern does the heavy lifting.
- The one exception in the child tickets today is the 26-4555 exception (X3): when a Veteran cannot provide a 26-4555 and the situation is urgent, the Agent asks the Assistant Adaptation Officer (AAO) to let the case proceed to the interview without it. This uses the Request an Exception pattern (A7).
- The other R1 and R2 exceptions are listed on the Exceptions sheet of the epic sequence workbook (Epic = V-IN-1).

**Referenced, not restated:**
- "26-4555 Review" task: LGYSAH-3495
- Grant Application Record and 26-4555 document check: LGYSAH-3439
- "Schedule Interview" task: LGYSAH-3537
- Request an Exception pattern: A7 (LGYSAH-19091)

**Out of scope:**
- R3 exceptions: V-IN-2 (LGYSAH-19098)

**Consolidates:** LGYSAH-3462

### Acceptance Criteria

**AC 1: Each R1 and R2 exception is handled by a named pattern**

**GIVEN** an exception listed for V-IN-1 on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception, using the pattern's tasks, approvals and notifications

**AC 2: The Agent is assigned the "Request 26-4555 Exception" task when no 26-4555 exists**

**GIVEN** a case with Grant Type != IL

**WHEN** the "26-4555 Review" task has not been completed AND no Grant Application Record exists AND no 26-4555 document is found (LGYSAH-3439)

**THEN** the system creates the "Request 26-4555 Exception" workbucket task and notifies the Agent through an in-app notification

**AC 3: The Agent submits the exception rationale**

**GIVEN** the Agent opens the "Request 26-4555 Exception" task

**THEN** the task displays:
- "There is no 26-4555 associated with this case. If the Veteran is unable to provide a 26-4555 and qualifies for an exception, provide exception rationale in the text box below to send for AAO review."
- where to find documents (Documents component or Files tab), case information (Details tab) and the Veteran's profile (Contact Name in the highlights panel)
- a required text box "Exception rationale"
- a "Submit" button with the message "Submitting will create a review for concurrence task for the AAO."

**WHEN** the Agent clicks "Submit"

**THEN** the task is resolved and the system creates the "26-4555 Exception Review" task for the AAO on the Agent's case team, with an in-app notification and a due date 5 business days from creation

**AC 4: The AAO approves or denies the exception**

**GIVEN** the AAO opens the "26-4555 Exception Review" task

**THEN** the task displays the request, where to find the case information, the Task Outcomes component, the required question "Do you approve the 26-4555 exception?" (Yes or No) and a required "Provide rationale for exception decision" text box

**WHEN** the AAO selects Yes and submits ("Submitting will approve the exception and allow the Agent to proceed to the Schedule Interview task.")

**THEN** the task is resolved, the Agent is notified of the approval and assigned the "Schedule Interview" task (LGYSAH-3537)

**WHEN** the AAO selects No and submits ("Submitting will resolve this task.")

**THEN** the task is resolved and the Agent is notified of the denial

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3462 | Story | Grant Case Processing: Intake: Request 26-4555 Exception | AC 2, AC 3, AC 4 |

### Open questions for PO review

1. Only X3 has a child ticket. Which other R1 and R2 exceptions from the Exceptions sheet need stories in this epic?
2. After a denial, what happens next? A July 2024 comment asked whether the timeliness requirement changes after the AAO denies the request; it was not answered in the ticket.
3. Should the AAO's decision and rationale be written to the event log (UN.2)?

---

## LGYSAH-19102: [NWO G2] Conditional approval gate ('Grant conditional approval') (Conditional Approval)

_NWO G2. Replaces cancelled feature LGYSAH-19067; the child tickets are unchanged._

### Summary

[NWO G2] Conditional approval gate ('Grant conditional approval') (Conditional Approval)

### Description

As a SAH Coordinator, I want one review at the end of conditional approval that shows what is met and what still blocks the case, so that I can grant conditional approval, send back only the areas that need work, or start a denial, with the reason recorded.

**Business Context:**
- G2 is the gate between Conditional Approval and Final Approval. The Coordinator does a full review; only the deficient checklist areas go back to the Agent, each with a reason.
- The gate checks the 26-4555, the Section 202 slot, medical feasibility and the property items.
- Validation lives in code and is unit-tested. It replaces the inherited routing table of about 22 outcome-code combinations with separate, explicit rules.
- The readiness check shown in the Dec 10 demo applies: it lists what is met, the must-fix items that block the move, and non-blocking reminders.
- The gate covers exceptions X3, X11, X21, X26 and X27.

**Definitions:**
- **Section 202 first-time case:** Veteran Case Flags include Section 202 AND this is the Veteran's first use of the grant. These cases need Central Office review before conditional approval.

**Referenced, not restated:**
- "Agent Conditional Approval Review" task: LGYSAH-3249
- CO review of Section 202 cases: LGYSAH-3540
- Feasibility and suitability tasks: Medical LGYSAH-3516, Financial LGYSAH-3542, Property Suitability LGYSAH-3566, Intent to Reside LGYSAH-3280
- "AAO Denial Review" task: LGYSAH-3528
- Conditional approval letters: AH and PH LGYSAH-3368, IL LGYSAH-3419
- Approved change: DSO-353504

**Consolidates:** LGYSAH-3617

### Acceptance Criteria

**AC 1: The readiness check shows what is met and what blocks the gate**

**GIVEN** a case reaches the conditional approval gate

**THEN** the system shows the reviewer:
- the checklist items that are met
- the must-fix items, which block conditional approval until they are resolved
- non-blocking reminders, which do not block it

**AND** each rule is a separate, explicit, unit-tested check in code (26-4555, Section 202 slot, medical feasibility, property items)

**AC 2: The Coordinator is assigned the "Coordinator Conditional Approval Review" task**

**GIVEN** the Agent completes the "Agent Conditional Approval Review" task (LGYSAH-3249)

**THEN** the system creates the "Coordinator Conditional Approval Review" task for the Coordinator on the Agent's case team, with an in-app notification and a due date 3 business days from assignment

**AC 3: The Coordinator records a decision**

**GIVEN** the Coordinator opens the task

**THEN** the task displays "Confirm whether the Veteran meets requirements for conditional approval", where to find documents (Documents component or Files tab), financial information (Processing tab) and related concurrence notes (Task Outcomes component)

**AND** requires "Is there sufficient information to grant conditional approval?" with the options Yes, No, revision required, and No, deny grant; the answer is saved to the grant case

**AC 4: "Yes" grants conditional approval, or sends Section 202 first-time cases to CO**

**GIVEN** the Coordinator answers Yes

**WHEN** the case is a Section 202 first-time case

**THEN** the task displays "Section 202 applies to this case. Submitting will create a review task for CO."; on submit the system creates the CO review task (LGYSAH-3540) and resolves this task

**WHEN** the case is not a Section 202 first-time case

**THEN** the task displays "Submitting will resolve this task."; on submit the system:
- sends the conditional approval letter by the Veteran's preferred contact method (AH or PH: LGYSAH-3368; IL: LGYSAH-3419)
- notifies every user on the case in-app
- sets Conditional Approval Date = the date the letter is sent
- moves the case Status to Final Approval
- resolves the task and takes the user to the next available task

**AC 5: "No, revision required" sends back only the deficient areas**

**GIVEN** the Coordinator answers "No, revision required"

**THEN** the task requires "What area(s) need revision?" (multi-select: Medical Feasibility, Financial Feasibility, Property Suitability, Intent to Reside) and "Provide rationale for decision."

**AND** displays "Submitting will send the case back to the Agent for revision and open new feasibility/suitability tasks for the Agent."

**WHEN** the Coordinator submits

**THEN** the system resolves the task, creates a new task for the Agent for each area selected (Medical Feasibility LGYSAH-3516, Financial Feasibility LGYSAH-3542, Property Suitability LGYSAH-3566, Intent to Reside LGYSAH-3280), shows the rationale as concurrence notes on those tasks and notifies the Agent in-app

**AC 6: "No, deny grant" starts a denial with the reason recorded**

**GIVEN** the Coordinator answers "No, deny grant"

**THEN** the task requires "What is the reason for denial?" (multi-select, same four areas) and "Provide rationale for decision.", and displays "Submitting will create a review for concurrence task for the AAO."

**WHEN** the Coordinator submits

**THEN** the system resolves the task, records the decision in Task Outcomes as Deny - Medical Feasibility, Deny - Financial Feasibility, Deny - Property Suitability, Deny - Intent to Reside, or Deny - Multiple Areas, and creates the "AAO Denial Review" task (LGYSAH-3528) with the rationale as concurrence notes

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3617 | Story | Grant Case Processing: Conditional Approval: Coordinator Conditional Approval Review task | AC 2 to AC 6 |

### Open questions for PO review

1. AC 1 (readiness check with explicit, unit-tested rules) comes from the epic scope and the Dec 10 demo. No child ticket builds it yet. A story is needed, including the list of must-fix and reminder items.
2. The scope says the gate checks the 26-4555, but LGYSAH-3617 does not mention it. What exactly should the 26-4555 check be at this gate?
3. A March 2025 defect (LGYSAH-7792) found the decision field was not saved to the grant case. Confirm it is fixed.
4. An August 2024 comment asked whether the VR&E Counselor should send the IL conditional approval letter. Is that settled in LGYSAH-3419?

---

## LGYSAH-19101: [NWO G3] Final approval gate ('Submit for grant approval') (Final Approval)

_NWO G3. Replaces cancelled feature LGYSAH-19068; the child tickets are unchanged._

### Summary

[NWO G3] Final approval gate ('Submit for grant approval') (Final Approval)

### Description

As a SAH Agent, I want to submit a grant for approval only when every final approval item is complete, and have the Coordinator, AAO and AO each record their decision, so that the grant is approved, returned for refinement or denied with the reason on record.

**Business Context:**
- G3 is the gate between Final Approval and Project Management. It checks every side-quest bookend before the grant can be approved: title (proof of ownership), POA, legal reviews, special equipment, waivers, VMLI, evidence of the Veteran's own funds, a balanced disbursement schedule, the cost analysis response, and accepted (not preliminary) versions of required documents.
- It uses the same readiness check as G2: what is met, must-fix items that block submission, and non-blocking reminders.
- The review chain is Agent, then Coordinator, then AAO, then AO. Any reviewer can send the case back to the Agent. The AO approves or denies; for IL grants the VR&E Officer or Counselor makes the final call.
- The gate covers exceptions X17, X24, X25, X28, X29, X31, X33, X34, X35, X36, X37, X38, X39 and X43.

**Referenced, not restated:**
- Prerequisite tasks: VMLI Decision Collection LGYSAH-3216, AAO Proof of Ownership, Review No Compliance Inspector Needed LGYSAH-3161, CI pre-approval LGYSAH-3619 and LGYSAH-3444
- "Plan 4/5 FFR" task: LGYSAH-3272
- Approval letter: LGYSAH-3455; denial letter: LGYSAH-3379 (L-R10, L-R14)
- Grant number usage suffix: LGYSAH-3187; VMLI data: LGYSAH-3366
- IL reviews: VR&E Final Approval Review LGYSAH-3234, VR&E Final Approval Denial Review LGYSAH-3620
- De-obligate CI pre-approval funds: LGYSAH-3343
- Approved changes: DSO-354690 (Approved by Agent Date), DSO-361232 (AO trigger)

**Consolidates:** LGYSAH-3616, LGYSAH-3287, LGYSAH-3263, LGYSAH-3192

### Acceptance Criteria

**AC 1: The readiness check blocks submission until every bookend is met**

**GIVEN** a case is in Final Approval

**THEN** the Agent sees which items are met, which must-fix items block submission, and any non-blocking reminders, for: title, POA, legal reviews, special equipment, waivers, VMLI, Veteran funds evidence, a balanced disbursement schedule, the cost analysis response, and accepted versions of required documents

**AND** the case cannot be submitted for approval while a must-fix item is open

**AC 2: The Agent is assigned the "Agent Final Approval Review" task when the prerequisites are done**

**GIVEN** the last of the parallel prerequisite groups is complete: VMLI Decision Collection; AAO Proof of Ownership; and the builder documents, cost analysis, disbursement schedule and CI assignment (or "Review No Compliance Inspector Needed"); plus the Grant Plan Calculation (Grant Type != IL), additional funds (if triggered) and the MPR waiver (Grant Type = PH), as applicable

**THEN** the system creates the "Agent Final Approval Review" task for the Agent, with an in-app notification and a due date 5 business days from creation

**AND** the task shows "Confirm whether the Veteran meets requirements for final approval" and where to find documents, financial information, the disbursement schedule and Task Outcomes

**WHEN** the Agent clicks "Submit" ("Submitting will create a review for concurrence task for the Coordinator.")

**THEN** the system saves "Approved by Agent Date" = now, creates the Coordinator task (AC 3) and resolves the task

**AC 3: The Coordinator recommends or returns**

**GIVEN** the Agent submits (AC 2) OR the "Plan 4/5 FFR" task is resolved (LGYSAH-3272)

**THEN** the system creates the "Coordinator Final Approval Review" task for the Coordinator on the Agent's case team, with an in-app notification and a due date 5 business days from assignment

**AND** the task requires "Is there sufficient information to recommend final approval?" (saved to the grant case) and a "Decision Rationale" (shown in Task Outcomes)

**WHEN** the Coordinator answers Yes ("Submitting will create a review for concurrence task for the AAO.")

**THEN** the system creates the "Send CI Pre-Approval" task when applicable (LGYSAH-3619), creates the AAO task (AC 4) and resolves the task

**WHEN** the Coordinator answers No ("Submitting will send the case back to the Agent for revision.")

**THEN** the Agent gets a new "Agent Final Approval Review" task with an in-app notification, and the task is resolved

**AC 4: The AAO recommends or returns**

**GIVEN** the Coordinator answers Yes

**THEN** the system creates the "AAO Final Approval Review" task for the AAO on the Agent's case team, with an in-app notification and a due date 5 business days from assignment, with the same question and required "Decision Rationale"

**WHEN** the AAO answers Yes ("Submitting will create a review for concurrence task for the AO.")

**THEN** the AO task is created when its conditions are met (AC 5) and the task is resolved

**WHEN** the AAO answers No ("Submitting will send the case back to the Agent for revision.")

**THEN** the Agent gets a new "Agent Final Approval Review" task, the Agent and Coordinator are notified, and the task is resolved

**AC 5: The AO is assigned the final decision**

**GIVEN** the AAO answers Yes

**WHEN** the "Send CI Pre-Approval to SSD" task is resolved with "Did SSD approve the CI Pre-Approval?" = Yes (LGYSAH-3619), OR the "Review No Compliance Inspector Needed" task is resolved with "Can the case proceed with a Progress Inspector in lieu of a CI?" = Yes (LGYSAH-3161), OR (Grant Type = PH AND Plan Type = 4), OR (Grant Type = AH AND Plan Type = 5)

**THEN** the system creates the "AO Final Approval Review" task for the AO of the case's region, with an in-app notification and a due date 5 business days from assignment

**AND** the task requires "Is there sufficient information to grant final approval?" (saved to the grant case) and a "Decision Rationale" (shown in Task Outcomes)

**AC 6: The AO approves the grant**

**GIVEN** the AO answers Yes

**WHEN** Grant Type != IL ("Submitting serves as final approval for this grant.")

**THEN** on submit the system:
- generates and sends the final approval letter (LGYSAH-3455)
- notifies every internal user on the case and the builder
- moves the case Status to Project Management
- logs the Grant Approved event (UN.2) and saves the submission date and time as Grant Approved Date
- appends the usage number to the grant number (LGYSAH-3187)
- sends data to VMLI when applicable (LGYSAH-3366)
- resolves the task

**WHEN** Grant Type = IL ("Submitting will create a review for concurrence task for the VR&E Officer.")

**THEN** the system emails and notifies the VR&E Counselor and VR&E Officer and creates the "VR&E Final Approval Review" task (LGYSAH-3234)

**AC 7: The AO returns the case for refinement**

**GIVEN** the AO answers "No, refinement needed" ("Submitting will send the case back to the Agent for revision.")

**THEN** the Agent gets a new "Agent Final Approval Review" task with an in-app notification, the Coordinator and AAO are notified that the case was returned, and the task is resolved

**AC 8: The AO denies the grant**

**GIVEN** the AO answers "No, deny grant" with a required "Denial reason to be used for Veteran letter"

**WHEN** Grant Type != IL ("Submitting will result in case denial for final approval.")

**THEN** on submit the system:
- generates the Veteran Free Text Letter with the denial reason (LGYSAH-3379)
- notifies the Agent, Coordinator, AAO, AO and builder of the denial
- creates the "De-Obligate CI Pre-Approval Funds" task for the Agent (LGYSAH-3343)
- sets Grant Status = Closed and Status = Closed - Denied by LGY, records both in the audit history, and cancels all open work on the case
- resolves the task

**WHEN** Grant Type = IL ("Submitting will create a review for concurrence task for the VR&E Counselor.")

**THEN** the system creates the "VR&E Final Approval Denial Review" task for the VR&E Counselor (LGYSAH-3620), notifies everyone on the case, and creates the "De-Obligate CI Pre-Approval Funds" task for the Agent

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3616 | Story | Grant Approval Concurrence: Agent Final Approval Review | AC 2 |
| LGYSAH-3287 | Story | Grant Approval Concurrence: Coordinator Final Approval Review | AC 3 |
| LGYSAH-3263 | Story | Grant Approval Concurrence: AAO Final Approval Review | AC 4 |
| LGYSAH-3192 | Story | Grant Approval Concurrence: AO Final Approval Review | AC 5 to AC 8 |

### Open questions for PO review

1. AC 1 (readiness check across every bookend) comes from the epic scope. No child ticket builds it; the current trigger only checks that prerequisite tasks are closed. A story is needed with the must-fix and reminder lists.
2. De-obligating CI funds: a June 2025 comment says the "De-Obligate CI Pre-Approval Funds" task should only be created when CI pre-approval funds were allocated, not when the case uses a Progress Inspector. Should AC 8 add that condition?
3. IL denial letter: a June 2025 comment notes the "Denial reason to be used for Veteran letter" box shows for IL even though IL grants do not send the Veteran letter. Hide it for IL?
4. Should the Agent see each reviewer's rationale on the returned "Agent Final Approval Review" task (as in Final Accounting)?

---

## LGYSAH-19100: [NWO L-R14] Close-out letters (Final Accounting)

_NWO L-R14. Replaces cancelled feature LGYSAH-19069; the child tickets are unchanged._

### Summary

[NWO L-R14] Close-out letters (Final Accounting)

### Description

As a SAH user, I want the system to generate the standard letters a grant needs at close-out from approved templates and save them to the case, so that the Veteran and builder get consistent letters and every letter sent is on file.

**Business Context:**
- Every letter in this epic follows the same steps: populate an approved template (letter, and email where one exists) with merge fields from the case, generate a PDF, and save it to the case with a set name, category and type.
- The three child tickets today are:
  1. The cost estimate difference letter, used both when the builder's total project cost is over and when it is under VA's cost (one approved template, two document types).
  1. The Veteran free text letter, generated when the Adaptation Officer denies the grant at final approval.
- Letters are built once the S-Docs fix is closed (about Jan 29).

**Referenced, not restated:**
- "AO Final Approval Review" task: LGYSAH-3192
- Denial reason for the Veteran letter: LGYM-27620
- Approved templates: SharePoint, Future State Artifacts - SAHSHA, Document Templates

**Out of scope:**
- Sending (email or mail task): the Record the Contact pattern (A5)
- Letters for other stages: L-R1, L-R2, L-R6, L-R10, L-R13

**Consolidates:** LGYSAH-3395, LGYSAH-3335, LGYSAH-3379

### Acceptance Criteria

**AC 1: Every letter is generated from its approved template and saved to the case**

**GIVEN** a letter in this epic is generated

**THEN** the system populates the approved template with the merge fields listed for that letter

**AND** saves the PDF to the grant case with the Document Name, Document Category and Document Type listed for that letter

**AC 2: The system generates the cost estimate difference letter for overcharges and undercharges**

**GIVEN** a need to tell the Veteran that the builder's cost differs from VA's cost

**THEN** the system generates the approved "Cost Estimate Difference" letter and email with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, Builder Name, Builder Total Project Cost, VA Total Project Cost, Overcharge/Undercharge, Overcharge/Undercharge Percentage, Agent Phone Number, Agent Email and Agent Full Name

**AND** saves it per AC 1 as:

| Case | Document Name | Document Category | Document Type |
|---|---|---|---|
| Overcharge | {Grant Number} Cost Analysis Overcharge Letter.pdf | Grant Approval Data | Cost Analysis Overcharge |
| Undercharge | {Grant Number} Cost Analysis Undercharge Letter.pdf | Grant Approval Data | Cost Analysis Undercharge |

**AC 3: The system generates the Veteran free text letter when the grant is denied at final approval**

**GIVEN** the Adaptation Officer denies the grant during the "AO Final Approval Review" task (LGYSAH-3192)

**THEN** the system generates the approved "Veteran Free Text Letter" with: State Abbreviation, Grant Number, Current Date, Veteran Full Name, Veteran Mailing Address Block, the free text "Denial reason to be used for Veteran Letter" (LGYM-27620), Agent Signature and Agent Full Name

**AND** saves it per AC 1 as Document Name {Grant Number} Free Text Letter.pdf, Document Category Grant Approval Data, Document Type Final Approval Denial

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3395 | Story | Cashflow Analysis: Generate Undercharge letter | AC 1, AC 2 |
| LGYSAH-3335 | Story | Cashflow Analysis: Generate Overcharge letter | AC 1, AC 2 |
| LGYSAH-3379 | Story | Grant Approval Concurrence: Veteran Free Text Letter | AC 1, AC 3 |

### Open questions for PO review

1. Stage fit: all three letters are used at Final Approval (cost analysis and the AO denial), and they are saved as "Grant Approval Data". None is a Final Accounting close-out letter. Should they move to L-R10 (Final approval letters), with close-out letters (for example, final accounting complete or refund letters) added here?
2. One template or two? The business gave one template for both overcharge and undercharge. Should LGYSAH-3395 and LGYSAH-3335 be merged into one story with two document types?
3. The overcharge and undercharge stories do not say what triggers the letter. Is it generated on demand by the user or automatically from the cost analysis?

---

## LGYSAH-19099: [NWO UN.3] Timeliness clocks and reasons (interview and suitability) (Cross-cutting)

_NWO UN.3. Replaces cancelled feature LGYSAH-19070. No tickets were linked to the old feature; the tickets below come from the Dec 18 workbook mapping and need to be linked in Jira._

### Summary

[NWO UN.3] Timeliness clocks and reasons (interview and suitability) (Cross-cutting)

### Description

As a SAH manager, I want the interview and property suitability clocks tracked on every case, with a reason recorded when a date is missed, so that timeliness shows on the director's dashboard and outliers can be reviewed each month.

**Business Context:**
- Moved from stretch to MVP: interview timeliness is a director's dashboard item and an executive standard. MVP, PI 1 / Sprint 4. 2 points (placeholder).
- Clocks: the initial interview within 30 business days; the property suitability assessment scheduled and completed within policy; Veteran contact due dates.
- When a clock is missed, the user picks a reason from a dropdown, and the data feeds the monthly outlier review.
- Scope change DSO-357222 added a Property Suitability Assessment completion date, since one scheduled date did not account for rescheduling. Scope change DSO-353503 consolidated Conditional Approval task due dates.
- Exceptions X19 and X23 apply.
- Reports are part of the ad hoc reporting decision; see open questions.

**Referenced, not restated:**
- Complete Interview task: R4 (LGYSAH-19118), LGYSAH-3197
- Property Suitability task: R5 (LGYSAH-19107), LGYSAH-3566
- Veteran contact clock: A5 (LGYSAH-19090)

**Consolidates (from the workbook mapping):** LGYSAH-18135, LGYSAH-3416, LGYSAH-3243, LGYSAH-3517, LGYSAH-6346, LGYSAH-6108, LGYSAH-6115, LGYSAH-7317. Build and scope change tasks: LGYSAH-7148, LGYSAH-10138, LGYSAH-10140, LGYSAH-10142, LGYSAH-10143, LGYSAH-9050.

### Acceptance Criteria

**AC 1: The suitability assessment is scheduled when not done at the interview**

**GIVEN** the "Complete Interview" task is resolved AND Grant Type is PH or IL AND "Was a property suitability assessment completed during the interview?" = No

**THEN** the Agent is assigned the "Schedule Property Suitability Assessment" task (in-app notification) to schedule it within the timeliness policy

**AND** the assessment's scheduled date and its completion date are both recorded

**AC 2: The case shows its clock dates**

**GIVEN** a SAH user views the Grant Checklist Dates section of a grant case

**THEN** it shows the milestone dates, including Last Veteran Contact and Veteran Contact Due Date (Last Veteran Contact + 30 days before grant approval, with the later cadence after approval)

**AC 3: Key milestones are logged**

**GIVEN** the interview date is entered, OR the Property Suitability task is resolved with "Is the property suitable for adaptation?" = Yes

**THEN** an event log record is created ("Interview Completed" or "Property Suitability Established") with the case, the user, and the date and time

**AC 4: A missed clock needs a reason**

**GIVEN** the interview is not held within 30 business days, OR the suitability assessment misses its policy date

**THEN** the user must choose a reason from a dropdown before continuing, and the reason is saved for reporting

**AC 5: Timeliness reports are available to managers**

**GIVEN** a Coordinator, AO, AAO, AD, CO or oversight user opens the reports tab

**THEN** they can view the Timeliness in Conducting Initial Interview report, the Timeliness Report by Application Received Date, and the SAH (PH) and SHA (AH) Conditional Approval Timeliness dashboards, each listing the case number, grant usage, type and status and the dates that drive the clock

**AND** the data supports the monthly outlier review, including the missed-clock reasons

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-18135 | Story | Conditional Approval: Schedule Property Suitability Assessment | AC 1 |
| LGYSAH-10138 | Task | Scope change DSO-357222: Add Property Suitability Assessment Completion Date field | AC 1 |
| LGYSAH-10140 | Task | Scope change DSO-357222: Add Property Suitability Assessment Completion Date field | AC 1 |
| LGYSAH-10142 | Task | Scope change DSO-357222: Add Property Suitability Assessment Completion Date field | AC 1 |
| LGYSAH-10143 | Task | Scope change DSO-357222: Add Property Suitability Assessment Completion Date field | AC 1 |
| LGYSAH-3416 | Story | Details Tab: Grant Checklist Dates Section | AC 2 |
| LGYSAH-9050 | Task | Scope change DSO-353503: Consolidate Conditional Approval task due dates | AC 2 |
| LGYSAH-3243 | Story | Event Log: Interview Completed | AC 3 |
| LGYSAH-3517 | Story | Event Log: Property Suitability Established | AC 3 |
| LGYSAH-6346 | Story | Timeliness Report - Conducting Initial Interview | AC 5 |
| LGYSAH-7148 | Task | Salesforce - LGYSAH-6346 - Timeliness Report - Conducting Initial Interview | AC 5 (build) |
| LGYSAH-6108 | Story | Timeliness Report - By Application Received Date | AC 5 |
| LGYSAH-6115 | Story | Timeliness Dashboard - SHA Conditional Approval Timeliness Dashboard for AH Cases | AC 5 |
| LGYSAH-7317 | Story | Timeliness Dashboard - SAH Conditional Approval Timeliness Dashboard for PH Cases | AC 5 |

### Open questions for PO review

1. These tickets are not yet linked to this epic in Jira. Link them? 3243, 3517 and 18135 also support other epics.
2. AC 4 (reason dropdowns for missed clocks) has no story. What are the reason values, and is a story needed?
3. Reports: should the timeliness reports stay here, or move with the ad hoc reporting decision?
4. The monthly outlier review: is it a report, a dashboard filter, or a manual process using these reports?
5. What is the policy date for the property suitability assessment (days from interview)?

---

## LGYSAH-19098: [NWO V-IN-2] Intake exception wiring, part 2 (R3) (Intake)

_NWO V-IN-2. Replaces cancelled feature LGYSAH-19071; the child tickets are unchanged._

### Summary

[NWO V-IN-2] Intake exception wiring, part 2 (R3) (Intake)

### Description

As a SAH Coordinator or Agent, I want the exceptions that come up while a case is being assigned and the Veteran contacted (overseas cases, lost entitlement, a representative not in the system, a POA, a hand-off) wired into the reusable patterns, so that each unusual case reaches the right person with the right defaults.

**Business Context:**
- Exception wiring connects each R3 exception to a reusable pattern (A1 to A9), at about 0.5 point each. The full list is on the Exceptions sheet (Epic = V-IN-2).
- Exceptions in the child tickets that are specific to this epic:
  1. OCONUS cases (X18): Central Office works the case end to end, with virtual inspections and no CI.
  1. Entitlement severed: the case is suspended and the Coordinator reviews it.
  1. Empty entitlement: the system was told of a decision but the profile shows none; the Coordinator reviews it offline.
  1. Representative not in the VA system: a letter with VA Forms 21-22 and 21-22a.
- Exceptions handled by patterns described in their own epics: POA (A4), hand-off and region transfer (A6), and mailing letters (A5).

**Referenced, not restated:**
- Region assignment and CO queue: R3 (LGYSAH-19121), LGYSAH-3415
- Entitlement scenario processing: R1 (LGYSAH-19131), LGYSAH-3315
- Hand-off: A6 (LGYSAH-19104): LGYSAH-3530, LGYSAH-3487, LGYSAH-5257
- POA: A4 (LGYSAH-19125): LGYSAH-3242
- "Mail Letter" task: A5 (LGYSAH-19090): LGYSAH-3529
- Send Letter: LGYSAH-3157; appeals representative: LGYSAH-3226

**Consolidates:** LGYSAH-6638, LGYSAH-3258, LGYSAH-3141, LGYSAH-3396. Also traced: LGYSAH-3530, LGYSAH-3487, LGYSAH-5257, LGYSAH-3242, LGYSAH-3529.

### Acceptance Criteria

**AC 1: Each R3 exception is handled by a named pattern**

**GIVEN** an exception listed for V-IN-2 on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception

**AC 2: OCONUS cases go to Central Office with OCONUS defaults**

**GIVEN** a case is assigned to the CO queue because its address is outside a region (LGYSAH-3415 AC 1.1)

**THEN** OCONUS Flag = TRUE and every CO queue member gets an in-app notification

**AND** a CO queue member can assign the case owner and region (LGYSAH-3530)

**WHEN** a user is assigned to an OCONUS case

**THEN** the user's role on the case is "CO Agent", and every workflow task on the case is assigned to the CO Agent, except the tasks that do not apply to OCONUS: builder and CI portal tasks (for example, submit or sign the disbursement schedule, schedule or request an inspection, submit photographs, enter construction start date, submit or confirm payment, submit complaint), VR&E and IL tasks, VMLI Decision Collection, the CO and Chief monetary waiver reviews, CI pre-approval and CI payment tasks, CI inspection review and deficiency tasks, and the change order tasks (full list in LGYSAH-6638 AC 2.2)

**AND** the system sets Progress Inspector = the CO Agent, No CI Flag = TRUE and "What format is approved for the inspections?" = Virtual

**AC 3: The case is suspended when entitlement is severed**

**GIVEN** the Veteran's entitlement state is Not Entitled AND one or more workable cases exist

**THEN** on the most recently created workable case, Grant Status = Suspended and the case team is notified: "{veteran full name} has had their entitlement severed. The coordinator shall review the grant case and veteran information to determine next steps."

**AND** the Coordinator is assigned the "Coordinator Review of Entitlement Severance" task, showing "The system has received information that SAHSHA entitlement has been severed for the veteran on this grant case. Please confirm the entitlement severance and determine next steps." and a required checkbox "I have reviewed the scenarios and confirm this task may be completed"

**WHEN** the Coordinator checks it and submits ("Submitting will resolve this task.")

**THEN** the task is resolved

**AC 4: The Coordinator reviews an empty entitlement scenario**

**GIVEN** the Veteran's entitlement state is Unexpected (no SAH or SHA decision code on the refreshed profile)

**THEN** the "Coordinator Review of Empty Entitlement Scenario" task goes to the Coordinator queue, showing "The system had received a notification from the BEP Webservice that the below veteran received a SASHA entitlement decision. However, the veteran's profile has been updated and there is no indication of a SAHSHA entitlement decision. Please review this veteran's information manually outside of the system and contact technical support if necessary.", the Veteran's profile, and a required checkbox "I have reviewed the scenarios and confirm this task may be resolved"

**WHEN** the Coordinator checks it and submits

**THEN** the task is resolved

**AC 5: Managers can send the "Representative Not In System" letter**

**GIVEN** an AAO, AO, AD or CO user needs to tell the Veteran that their representative is not in the VA system

**WHEN** they generate the letter (Send Letter, LGYSAH-3157)

**THEN** the system fills the SAH Representative Form letter with: Date, State Abbreviation, Grant Number, Veteran Full Name, Veteran Mailing Address Block, User Name, User Title and the authorized representative's name (if applicable, LGYSAH-3226), and includes VA Forms 21-22 and 21-22a

**AND** sends it by the method chosen and saves it as {Veteran First Name} {Veteran Last Name} SAH Representative Form Letter.pdf, Category Grant Appeal Data, Type SAH Representative Form

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-6638 | Story | Grant Case Processing: Intake: OCONUS Defaults | AC 2 |
| LGYSAH-3258 | Story | SAHSHA Entitlement: Severance of SAHSHA Entitlement for a veteran | AC 3 |
| LGYSAH-3141 | Story | SAHSHA Entitlement: Coordinator review empty entitlement scenario | AC 4 |
| LGYSAH-3396 | Story | Representative Not In System Letter | AC 5 |
| LGYSAH-3530 | Story | Case Owner manual reassignment | AC 1 (detail in A6) |
| LGYSAH-3487 | Story | Region transfer function | AC 1 (detail in A6) |
| LGYSAH-5257 | Story | SAH: Manual Case Reassignment (CI replacement) | AC 1 (detail in A6) |
| LGYSAH-3242 | Story | POA Gathering and Review | AC 1 (detail in A4) |
| LGYSAH-3529 | Story | Create a task for the case owner to physically mail a letter | AC 1 (detail in A5) |

### Open questions for PO review

1. Severed entitlement: what happens after the Coordinator confirms? The task only resolves, and the case stays suspended. A comment asks whether a new task, a status change or a letter follows. Should the case close (A3) or stay suspended?
2. OCONUS testing: two defects (LGYSAH-10089, LGYSAH-10093) show OCONUS cases not appearing in the CO queue. Confirm they are fixed.
3. The Representative letter templates are marked "PENDING and FEEDBACK" and "UPDATE NEEDED". Are they approved? The letter is filed as appeal data; is this intake or appeals scope?
4. Five of the nine stories are fully described in A4, A5 and A6. Keep them linked here as well, or link each to one epic only?

---

## LGYSAH-19097: [NWO UX.7] Independent Living variant: VR&E referral, scope changes and concurrence (Cross-stage)

_NWO UX.7. Replaces cancelled feature LGYSAH-19072; the child tickets are unchanged._

### Summary

[NWO UX.7] Independent Living variant: VR&E referral, scope changes and concurrence (Cross-stage)

### Description

As a VR&E Counselor or Officer working an Independent Living (IL) grant with SAH, I want the IL steps (referral review, scope revision, concurrence on approvals and denials, change orders, supplemental funds, monetary waivers and closing documents) to reach me at the right points, so that VR&E and SAH agree on the project scope at every decision.

**Business Context:**
- IL grants start from a VR&E referral and run through every stage of the map, with VR&E concurring at each decision point.
- IL was not covered in depth in the workshops (Day 2, Part 3). It stays in MVP because the IL path touches every map card. Size to be confirmed.
- An IL case with no Veteran contact is closed rather than suspended.
- Exceptions X6, X28 and X30 apply. Patterns: Request and Follow Up (A1) and Side Quest With a Bookend (A4).
- Across the IL tasks, VR&E has three answers: concur, propose a scope revision (with documents, back to SAH), or deny or agree with a denial.

**Definitions:**
- CILA: the VR&E home assessment sent with the referral memo.
- VR-58: the VR&E denial decision letter kept in the Veteran's eFolder in VBMS.

**Referenced, not restated:**
- Case assignment rules: LGYSAH-3247, LGYSAH-3415 (R3)
- AAO Denial Review: LGYSAH-3528 (V-CA); AO Final Approval Review: LGYSAH-3192 (R10)
- Monetary waiver reviews by CO and SAH Chief: V-FA (LGYSAH-19092), LGYSAH-3365, LGYSAH-3539
- Additional Funds Needed: LGYSAH-3436; supplemental funding request: LGYSAH-3507
- Change orders: BP-2 (LGYSAH-19085), IL AAO review LGYSAH-3438; reinspection: LGYSAH-3492, LGYSAH-3410
- Final Approval letters and IL triggers: L-R10 (LGYSAH-19109)

**Consolidates:** LGYSAH-3278, LGYSAH-3501, LGYSAH-3632, LGYSAH-3234, LGYSAH-3620, LGYSAH-3310, LGYSAH-3476, LGYSAH-3143, LGYSAH-3300, LGYSAH-3377, LGYSAH-3561, LGYSAH-3344, LGYSAH-3493, LGYSAH-3144. Build and test tasks: LGYSAH-12541, LGYSAH-13136, LGYSAH-13142.

### Acceptance Criteria

**AC 1: The Coordinator reviews the IL referral**

**GIVEN** a grant case is created with Grant Type = IL and assigned to a Coordinator

**THEN** the Coordinator gets the "IL Referral Review" task (notification; due end of day, 7 business days), showing "Confirm whether the project meets requirements." and four checkboxes: "A technical drawing", "A permit for local/state laws or building codes", "Use of a licensed contractor", "Compliance inspection required"

**WHEN** the Coordinator checks one or more boxes and submits ("Submitting will resolve this task.")

**THEN** the Confirm Case Assignment task is created and Eligibility Established is set to now

**WHEN** the Coordinator checks none, enters a required rejection note and submits ("Submitting will create a task for concurrence for VR&E.")

**THEN** the VR&E Counselor gets the "IL Referral Rejection Review" task; the note shows in Task Outcomes, the rejection is logged, and a referral number unique to the case is generated

**AC 2: The VR&E Counselor revises the scope or agrees with the rejection**

**GIVEN** the VR&E Counselor gets the "IL Referral Rejection Review" task (email; read access to the case; due in 5 business days), showing "This project has been recommended for rejection. Review the case and respond with your decision."

**WHEN** the Counselor answers "Will this project proceed with a revised scope?" = Yes, uploads files (Category Independent Living Documents, Type CILA/Referral Memo) and enters Scope Revision Notes

**THEN** the IL Referral Review reopens for the Coordinator (notified; due in 5 business days)

**WHEN** the Counselor answers No ("Submitting will resolve this task and close this case for SAH.")

**THEN** Status = Closed - Rejected Referral, Grant Status = Closed, the Coordinator is notified and the closure is logged

**AC 3: VR&E reviews a Conditional Approval denial**

**GIVEN** the AAO confirms a denial on an IL case (LGYSAH-3528)

**THEN** the VR&E Counselor gets the "VR&E Conditional Approval Denial Review" task (in-app notification; due in 5 business days), showing "This grant has been recommended for denial. Review the case and respond with your decision." and "Do you concur with LGY's decision to deny this grant?"

**AND** Yes ("Submitting will result in case denial for conditional approval.") denies the case and sends the IL denial letter (L-R6); a scope revision returns the case to SAH

**AC 4: VR&E concurs on Final Approval**

**GIVEN** the AO recommends final approval on an IL case (LGYSAH-3192)

**THEN** the VR&E Officer gets the "VR&E Final Approval Review" task (email; due in 5 business days) with "Is there sufficient information to grant final approval?" and a required "Decision Rationale":
- Yes ("Submitting serves as final approval for this grant.")
- No, propose scope revision: at least one upload (Category Independent Living Documents, Type Scope Revision); the case goes back to the Agent to review it
- No, deny grant ("Submitting will result in case denial for final approval.")

**AND** the VR&E Counselor gets the "IL Plans Upload" task (email; due in 5 business days) to upload the Independent Living / Rehabilitation Plan (Type IL or Rehab Executed Plan)

**AC 5: VR&E reviews a Final Approval or monetary waiver denial**

**GIVEN** the AO denies an IL grant at Final Approval, OR a monetary waiver is denied by the VR&E Counselor, CO or SAH Chief

**THEN** the VR&E Counselor gets the "VR&E Final Approval Denial Review" task (email; due in 5 business days), with the reason shown, and answers "Does VR&E concur with the denial?":
- Yes, concur with denial ("Submitting will result in case denial for final approval.")
- No, propose scope revision: with supporting documents, back to the Agent

**AC 6: The VR&E denial letter is saved to the case**

**GIVEN** VR&E denies the grant (AC 4 or AC 5)

**THEN** the system checks the Veteran's eFolder every 5 days for up to 30 business days for the VR-58 Decision Letter (Document ID 1297) and saves it to the case when found

**WHEN** it is not found after 30 days

**THEN** the VR&E Counselor gets an upload task (email and in-app; due in 5 business days; reminder; auto-resolves when not done), and then the VR&E Officer gets the same upload task

**AC 7: VR&E reviews an IL monetary waiver**

**GIVEN** Grant Type = IL AND "Monetary Waiver" is the funding source AND no other funds (HISA, personal, SAH/SHA) are available AND the "Additional Funds Needed" task is resolved with proof

**THEN** the VR&E Counselor gets the "VR&E Counselor IL Monetary Waiver Review" task (email and in-app; due in 30 business days) and, while it is open, makes the Veteran contact every 20 business days instead of the Agent

**AND** answers "Does VR&E Service Team concur with waiver request?"; Yes sends it to CO and the SAH Chief (V-FA AC 7)

**AC 8: IL change orders and supplemental funds include VR&E**

**GIVEN** a Change Order form is uploaded to an IL case, or the builder will submit a change order to fix noncompliance

**THEN** the Agent gets the "IL Change Order" task (due in 5 business days) to check the change order against the listed requirements and answer "Does the change order increase construction costs?" and "Does the change order change the approved IL scope of work?"

**AND** after the AAO recommends approval, the VR&E Counselor gets the "IL VRE Counselor Change Order Approval" task (due in 5 business days) to approve, reject or request revisions with a reason

**GIVEN** supplemental funding is requested on an IL case

**THEN** the Agent gets the "IL Supplemental Grant Funds" task (due in 5 business days); the builder is asked for supporting documents in the portal and by email, and the Agent works the supplemental calculation

**AC 9: VR&E confirms rehabilitation items at Final Accounting**

**GIVEN** an IL case moves to Final Accounting

**THEN** the VR&E Counselor gets the "VR&E Counselor to upload Acceptance Letter" task (email and in-app; due in 5 business days; reminder; auto-resolves 5 business days after the due date) to confirm that all rehabilitation items are addressed, with a written statement or an upload

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3278 | Story | Grant Case Processing: Intake: IL Referral Review | AC 1 |
| LGYSAH-3501 | Story | Grant Case Processing: Intake: VR&E Counselor IL Referral Rejection Review | AC 2 |
| LGYSAH-3632 | Story | Conditional Approval: VR&E Counselor - Conditional Approval Denial Reviews | AC 3 |
| LGYSAH-3234 | Story | Grant Approval Concurrence: VR&E Final Approval Review | AC 4 |
| LGYSAH-3310 | Story | Grant Approval Concurrence: VR&E Uploads Independent Living Plan | AC 4 |
| LGYSAH-3620 | Story | IL Grant Denial Concurrence: VR&E Final Approval Denial Review | AC 5 |
| LGYSAH-3476 | Story | IL Grant Denial Concurrence: Check eFolder for VR&E denial letter | AC 6 |
| LGYSAH-3143 | Story | IL Grant Denial Concurrence: VR&E Counselor Denial Letter Upload | AC 6 |
| LGYSAH-3300 | Story | IL Grant Denial Concurrence: VR&E Officer Denial Letter Upload | AC 6 |
| LGYSAH-3377 | Story | Cashflow Analysis: VR&E Counselor IL Monetary Waiver Review | AC 7 |
| LGYSAH-3561 | Story | IL Change Orders: Agent to review change order request | AC 8 |
| LGYSAH-3344 | Story | IL Change Orders: VRE Counselor decision on change order request | AC 8 |
| LGYSAH-3493 | Story | IL Supplemental Grant: Agent to request and upload supporting documentation | AC 8 |
| LGYSAH-3144 | Story | Final Accounting: VR&E Counselor to provide final documentation | AC 9 |
| LGYSAH-12541 | Task | OmniScript updates: IL Referral Review & IL Referral Rejection Review | AC 1, AC 2 (build) |
| LGYSAH-13136 | Task | Product Test: INT-019 IL Referral Review | AC 1, AC 2 (test) |
| LGYSAH-13142 | Task | Product Test: INT-025 IL initial interview | None (test of R4 path) |

### Open questions for PO review

1. "IL no-contact closes the case rather than suspending it" (epic scope) has no story here. Story needed, or does it belong in A3?
2. LGYSAH-3234: the user story says VR&E Counselor but the ACs assign the VR&E Officer. Which role reviews Final Approval?
3. Should the IL Referral Rejection Review notify the Counselor in-app as well as by email, like the other VR&E tasks?
4. eFolder check: the document lookup depends on the Claims Evidence API. Is access confirmed for this release?
5. The scope revision path in AC 3 (3632) is cut off in the story text. Confirm it matches AC 4 and AC 5 (upload, back to the Agent).
6. IL change orders and supplemental funds are also in BP-2. Keep them here as the IL variant, or move them to BP-2?

---

## LGYSAH-19096: [NWO A9] Update a Document, Tied to a Step (reusable pattern) (Cross-stage)

_NWO A9. Replaces cancelled feature LGYSAH-19073; the child tickets are unchanged._

### Summary

[NWO A9] Update a Document, Tied to a Step (reusable pattern) (Cross-stage)

### Description

As a SAH user, I want every document tied to the step that needed it and carried through a clear review status, so that reviewers and gates only rely on accepted versions and nothing is lost or deleted.

**Business Context:**
- Every document has a status: Preliminary, Review Requested, Accepted, Returned or Archived. Documents are never deleted; a replaced version is archived.
- Each document is linked to the step (task) that needed it. Reviewers see the accepted version, and the gates (G1 to G4) check document status before the case can move.
- Any SAH user can ask the next role up to review a document they upload. The reviewer accepts or returns it with a reason.
- The statuses already show in the UI but may not be enforced. Investigate the current behavior before building.
- The pattern covers exceptions X33 and X47.

**Definitions:**
- **Review routing:** Agent to the Coordinator on their workbasket team; Coordinator to the AAO; AAO to the AO; AO to the AD.

**Referenced, not restated:**
- File upload component and metadata: EN-2 (LGYSAH-19093), LGYSAH-3274
- Defect changing how review is requested: LGYSAH-15524 (approved on the Aug 19, 2025 defect triage call)
- Former change request: LGYDSO-4568 (now LGYSAH-18562, MVP must-have)

**Consolidates:** LGYSAH-3233, LGYSAH-18562, LGYSAH-18807

### Acceptance Criteria

**AC 1: Every document has a status and is never deleted**

**GIVEN** a document is uploaded to a case

**THEN** it has a Status (Preliminary, Review Requested, Accepted, Returned, Archived); portal uploads default to Preliminary

**AND** documents cannot be deleted; when a document is replaced, the earlier version is set to Archived and stays on the case

**AC 2: Every document is tied to the step that needed it**

**GIVEN** a document is uploaded from a task

**THEN** the document is linked to that task

**AND** reviewers and gates see the Accepted version for that step

**AC 3: Agents, Coordinators, AAOs and AOs can request additional review**

**GIVEN** an Agent, Coordinator, AAO or AO is working on a grant case

**WHEN** they upload a file

**THEN** the upload shows a "Request Additional Review" checkbox

**WHEN** the checkbox is checked and the file is uploaded

**THEN** the document Status = Review Requested AND the system creates a "Document Review" task for the next role up (Agent to Coordinator, Coordinator to AAO, AAO to AO, AO to AD, from the uploader's workbasket team), with an in-app notification and a due date 5 business days from creation

**AC 4: The reviewer accepts or returns the document**

**GIVEN** the reviewer opens the "Document Review" task

**THEN** the task displays "<Requester Name> is requesting an additional review of a document." and "Documents related to the case can be viewed in the Documents component or the Files tab. Documents requiring review will have Status = Review Requested."

**AND** requires "Status":
- Returned: requires "Reason for Return"; "Submitting will change the document status to Returned"; on submit the requester is notified "The document for <Grant Number> was reviewed and returned. <link to document>" and the task is resolved
- Accepted: "Submitting will change the document status to Accepted"; on submit the requester is notified "The document for <Grant Number> was reviewed and accepted. <link to document>" and the task is resolved

**AC 5: Gates check document status**

**GIVEN** a case reaches a gate (G1 to G4)

**THEN** the gate treats a required document as met only when its Status = Accepted

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3233 | Story | Request additional review for documents (Agent to Coordinator) | AC 3, AC 4 |
| LGYSAH-18562 | Feature | Allow Management to Provide Additional Document Review (former CR LGYDSO-4568) | AC 3 |
| LGYSAH-18807 | Story | Allow Management to Provide Additional Document Review | AC 3 |

### Open questions for PO review

1. AC 1, AC 2 and AC 5 (no delete, archive on replace, link to the step, gates check status) come from the epic scope. No child ticket builds them. Investigate current behavior, then add a story.
2. LGYSAH-18562 is a Feature (former CR) and LGYSAH-18807 is its story. Should the Feature be closed now that the work sits in this epic?
3. LGYSAH-15524 changed how review is requested (approved Aug 19, 2025). Does AC 3 still match the implemented mechanism?
4. AD reviews: when an AO requests review, the task goes to the AD. Is there one AD, or an AD per region?

---

## LGYSAH-19095: [NWO V-CA] Conditional Approval exception wiring (R4 to R6) (Conditional Approval)

_NWO V-CA. Replaces cancelled feature LGYSAH-19074; the child tickets are unchanged._

### Summary

[NWO V-CA] Conditional Approval exception wiring (R4 to R6) (Conditional Approval)

### Description

As a SAH Agent or AAO, I want the Conditional Approval exceptions (a Veteran in an institutional setting, and any recommended denial) wired into the reusable patterns, so that a second reviewer checks every denial and the Veteran gets the right letter and appeal rights.

**Business Context:**
- Exception wiring connects each R4 to R6 exception to a reusable pattern (A1 to A9), at about 0.5 point each. The full list is on the Exceptions sheet (Epic = V-CA).
- Exceptions in the child tickets:
  1. Veteran lives in an institutional setting: a physician letter is needed to show medical feasibility.
  1. Any "No" on medical feasibility, financial feasibility, property suitability, intent to reside or the Coordinator review: the AAO reviews the recommended denial.
  1. Denial confirmed: the system closes the case and sends the denial letter for the grant type with appeal rights (VA Form 20-0998). IL denials first go to the VR&E Counselor.
- The same three denial letters are also used by L-R6 for the letters themselves.

**Definitions:**
- Grant types in the letters: PH = SAH letter, AH = SHA letter, IL = IL letter.

**Referenced, not restated:**
- Stop and Tell pattern (case closure): A3 (LGYSAH-19128)
- Feasibility and suitability tasks: R4 (LGYSAH-19118): LGYSAH-3542, LGYSAH-3566, LGYSAH-3280
- Coordinator Conditional Approval Review: LGYSAH-3617; CO review; Prior Use Review: LGYSAH-3403
- VR&E Conditional Approval Denial Review: LGYSAH-3632
- Institutional setting answer: LGYSAH-3197 (Initial Interview)
- Letter content and templates: L-R6 (LGYSAH-19114)

**Consolidates:** LGYSAH-3516, LGYSAH-3528, LGYSAH-3325, LGYSAH-3347, LGYSAH-3506.

### Acceptance Criteria

**AC 1: Each R4 to R6 exception is handled by a named pattern**

**GIVEN** an exception listed for V-CA on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception

**AC 2: The Agent confirms medical feasibility for a Veteran in an institutional setting**

**GIVEN** a case moves from Intake to Conditional Approval AND "Does the Veteran live in an institutional setting?" = Yes (LGYSAH-3197)

**THEN** the Agent is assigned the "Medical Feasibility" task (in-app notification; due 30 business days from the interview), which can be worked alongside Financial Feasibility and Property Suitability

**AND** the Agent must upload a Physician Letter ("Upload Physician Letter"; Category Feasibility Data, Type Medical Feasibility Data) and answer "Is it medically feasible for the Veteran to reside in an adapted property?" (saved to the grant case)

**WHEN** the answer is Yes ("Submitting will resolve this task.")

**THEN** the task is resolved

**WHEN** the answer is No, with a required note ("Include a note and Send to AAO to review.")

**THEN** on submit ("Submitting will create a review for concurrence task for the AAO.") the AAO Denial Review is created (AC 3) and the Agent cannot continue the task until it is resolved

**AC 3: The AAO reviews every recommended Conditional Approval denial**

**GIVEN** medical feasibility, financial feasibility, property suitability or intent to reside is answered No, OR the Coordinator Conditional Approval Review is resolved with "No, deny grant"

**THEN** the AAO on the Agent's case team gets the "AAO Denial Review" task (in-app notification; due in 5 business days)

**AND** the task shows "This grant has been recommended for denial. Review the case and respond with your decision.", where to find documents, financial information and Task Outcomes, and the Agent's denial note

**AND** requires "Provide rationale for decision." (shown in Task Outcomes) and "Can conditional approval be granted if additional information is provided?"

**AC 4: The AAO returns the case for more information**

**GIVEN** the AAO answers Yes ("Submitting will send the case back to the Agent for revision.")

**THEN** the AAO Denial Review is resolved and the Agent is notified and can reopen the task where they recommended denial, which shows "More information requested by AAO" and the AAO's note at the top

**AC 5: The AAO confirms the denial**

**GIVEN** the AAO answers No

**WHEN** Grant Type = IL ("Submitting will create a denial review task for the VR&E Counselor")

**THEN** the VR&E Counselor gets the denial review (LGYSAH-3632)

**WHEN** Grant Type is PH or AH ("Submitting will result in case denial for conditional approval.")

**THEN** everyone on the case is notified, Grant Status = Denied and Status = Closed - Denied by LGY (recorded in the audit history), all other open tasks are cancelled, and the denial letter and appeal information are sent (AC 6)

**AC 6: The Veteran gets the denial letter for their grant type, with appeal rights**

**GIVEN** a Conditional Approval denial is confirmed by the AAO, CO, VR&E Counselor (IL) or the Prior Use Review ("No. Maximum amount reached." or "No. Maximum usages reached.")

**THEN** the system generates the Initial Conditional Approval Denial letter for the grant type (SAH for PH, SHA for AH, IL for IL), filling what was decided, the rationale and what is needed to reverse the decision from the reason for denial

**AND** sends it with VA Form 20-0998 (appeal rights) by the Veteran's preferred contact method

**AND** saves it to the case as {Veteran First Name} {Veteran Last Name} <SAH|SHA|IL> Initial Conditional Approval Denial Letter.pdf, Category Grant Approval Data, Type <SAH|SHA|IL> Conditional Approval Denial

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3516 | Story | Grant Case Processing: Conditional Approval: Medical Feasibility | AC 2 |
| LGYSAH-3528 | Story | Grant Case Processing: Conditional Approval: AAO Denial Review for Feasibility/Suitability | AC 3, AC 4, AC 5 |
| LGYSAH-3325 | Story | Generate Conditional Approval Denial Letter - SAH | AC 6 |
| LGYSAH-3347 | Story | Generate Conditional Approval Denial Letter - SHA | AC 6 |
| LGYSAH-3506 | Story | Generate Conditional Approval Denial Letter - IL | AC 6 |

### Open questions for PO review

1. The three denial letters are linked to both V-CA and L-R6. Which epic owns them? V-CA could keep only the trigger (AC 5) and point to L-R6 for the letters.
2. Medical Feasibility: a comment asks whether the trigger should also require Grant Type = PH. Medical feasibility denial text appears only in the SAH letter. Confirm.
3. The SAH denial email template is still marked PENDING. Is it approved?
4. File names: a comment notes a single template with conditional formatting cannot set the SAH/SHA name, since no field maps PH to SAH. How should the file name be set?
5. Does sending letters and printing for mail depend on Shared Services components (raised in LGYSAH-3528 comments)?

---

## LGYSAH-19094: [NWO BP-1] Plan or property change (B path) (Conditional Approval)

_NWO BP-1. Replaces cancelled feature LGYSAH-19075; the child tickets are unchanged._

### Summary

[NWO BP-1] Plan or property change (B path) (Conditional Approval)

### Description

As a SAH Agent, when the Veteran changes the plan or the property (or the grant type changes) after conditional approval work has started, I want the case to restart conditional approval while keeping the work that is still valid, so that we collect only what changed instead of starting over.

**Business Context:**
- The B path was re-rated from "Nasty 4" to a coded path. When the plan or the property changes, conditional approval restarts: valid work is carried forward and only the difference (the "delta") is collected.
- Before building, check how tasks reopen, how the timeliness clocks behave (UN.3) and how reporting counts the restart.
- Covers exceptions X22 (plan or property change) and X16 (move).
- The one child ticket today is the closest existing restart logic: when a Veteran's entitlement changes from SAH to SHA (or back) before the grant is approved, the case goes back to the Coordinator "Claim Review" task and the plan and cost values are cleared, while the grant property address is kept.

**Definitions:**
- **Workable case:** the Veteran has a related case where Grant Type = AH or PH AND (Grant Status = Active, Inactive or Suspended OR Status = Closed-Inactive or Closed-Withdrawn).
- **Change in entitlement:** a workable case exists with Grant Type PH (or blank) and the new code is ESHA, or with Grant Type AH (or blank) and the new code is ESAH.

**Referenced, not restated:**
- Coordinator "Claim Review" task: LGYSAH-3239
- Full entitlement scenario processing: R1 (LGYSAH-19131, AC 6 and AC 7), LGYSAH-3315
- Timeliness clocks: UN.3 (LGYSAH-19099)

**Out of scope:**
- Change orders and supplemental funds after final approval: BP-2 (LGYSAH-19085)

**Consolidates:** LGYSAH-3315 (restart logic only; the ticket's full scope is traced to R1)

### Acceptance Criteria

**AC 1: A plan or property change restarts conditional approval**

**GIVEN** a case is in Conditional Approval or later and has no Grant Approved Date

**WHEN** the Agent records a change of plan or property (X22) or a move (X16)

**THEN** the case returns to the start of conditional approval

**AND** the change, who recorded it and when are written to the event log (UN.2)

**AC 2: Valid work is carried forward and only the delta is collected**

**GIVEN** conditional approval restarts

**THEN** completed checklist items that the change does not affect stay complete, with their documents

**AND** only the items affected by the change are reopened as new tasks (completed tasks are not reopened)

**AND** the timeliness clocks follow the rule agreed for restarts (UN.3)

**AC 3: A change in entitlement before approval resets the case to Claim Review**

**GIVEN** the Veteran's entitlement changes (see Definitions) AND a workable case is found

**THEN** the system sets Grant Status = Active on the most recent grant case and sets Grant Type from the new code (PH when ESAH, AH when ESHA)

**WHEN** Grant Approved Date is blank

**THEN** the system resets the case to the Coordinator "Claim Review" task (LGYSAH-3239) and clears Plan Type, TRA, the Cost Analysis values on the Processing tab and the Grant Plan Calculation; the Grant Property Address is kept

**WHEN** Grant Approved Date is set

**THEN** the project proceeds as is

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3315 | Story | SAHSHA Entitlement: Evaluate SAHSHA entitlement state for a veteran | AC 3 (restart logic); full ticket traced to R1 |

### Open questions for PO review

1. Fit: LGYSAH-3315 is an intake entitlement story and is fully covered in R1. It only shows the restart mechanic. Should it stay linked here, or be unlinked and replaced with stories for the plan or property change itself?
2. AC 1 and AC 2 come from the epic scope; no child ticket builds them. What does the Agent do to record a change, and which checklist items are "affected" by a plan change versus a property change?
3. Clocks on restart: does the 30-business-day interview clock or the conditional approval clock restart, pause or keep running?
4. After final approval, is a plan or property change handled as a change order (BP-2) instead?

---

## LGYSAH-19093: [NWO EN-2] Reusable upload component (LWC): multi-file drag and drop, captions, grouped by inspection (Cross-stage)

_NWO EN-2. Replaces cancelled feature LGYSAH-19076; the child tickets are unchanged._

### Summary

[NWO EN-2] Reusable upload component (LWC): multi-file drag and drop, captions, grouped by inspection (Cross-stage)

### Description

As an Agent, builder or Compliance Inspector, I want one upload component that takes several files at once, keeps every file, and tags each with the right category and type, so that documents and inspection photos land on the case correctly the first time.

**Business Context:**
- The current upload is unreliable: files appear to overwrite each other. This epic replaces it with one Lightning Web Component (LWC) used by agents, builders and CIs, as part of the OmniScript to LWC refactor.
- Permissions are checked per role. A backup route stays open for Veterans who cannot upload.
- The component is used wherever a step needs files. The child tickets today cover:
  1. Staff uploading files to a case with metadata (Files tab).
  1. A builder uploading photos for a virtual progress inspection.
  1. A builder uploading photos for a virtual Final Field Review.
- It supports the Update a Document, Tied to a Step pattern (A9) and exceptions X47 and X51.

**Definitions:**
- **Document Status:** Preliminary, Returned, Review Requested, Accepted, Archived. Files uploaded through a portal default to Preliminary; staff set the status otherwise.

**Referenced, not restated:**
- Most recent inspection request fields: LGYSAH-3307
- Virtual progress inspection approval: LGYSAH-3179 (AC 2.2); approved change DSO-353514
- Virtual Final Field Review validation and approval: LGYSAH-3316 (AC 1, AC 2.2)
- Builder access to tasks from the portal: LGYSAH-14627
- Master list of document categories and types (VA SharePoint)

**Out of scope:**
- File size limit handling: decision DN-13
- An upload panel on the side of the case page (not being built; the Files tab is the upload point)

**Consolidates:** LGYSAH-3274, LGYSAH-3289, LGYSAH-3322

### Acceptance Criteria

**AC 1: One component uploads several files at once without overwriting**

**GIVEN** a user with upload permission is on a step or tab that uses the upload component

**WHEN** they drag and drop or select one or more files

**THEN** every file is saved to the case as its own document, and no upload replaces an existing file

**AND** the user can add a caption to each file

**AND** files for an inspection are grouped under that inspection

**AND** only the roles permitted for that step can upload (checked for Agents, builders, CIs and the other SAH roles)

**AC 2: Staff upload files to a case with metadata from the Files tab**

**GIVEN** an Agent, Coordinator, AAO, AO, AD, VR&E or CO user opens a case

**WHEN** they upload a file from the Files tab

**THEN** they can set: Document Name (text), Category (picklist), Type (picklist dependent on Category), Status (Preliminary, Returned, Review Requested, Accepted, Archived), Expiration Date, Notes and Request Additional Review (checkbox)

**AND** only categories and types on the approved master list can be uploaded

**AC 3: The builder uploads photos for a virtual progress inspection**

**GIVEN** the "AO Virtual Inspection Approval" task is resolved with "Do you approve performing a virtual inspection?" = Yes (LGYSAH-3179 AC 2.2), OR the Agent selects a virtual inspection in the "Select Inspection Format" task and virtual inspections are pre-approved

**THEN** the system creates the "Submit Photographs for Inspection" task for the builder, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "The requested inspection will be completed virtually by the assigned SAH Agent. Photographs must be submitted to demonstrate construction has been completed in accordance with the stage description(s) below.", the Stage Number and Description of Stage from the most recent inspection request, Inspection Type = Progress Inspection and Inspector = the SAH Agent's name

**AND** uploaded files are set to Category = Compliance Inspection Documents, Type = Inspection Photos

**WHEN** at least one file is uploaded

**THEN** "Submit" is enabled ("Submitting will send uploaded photos to the assigned Agent for review."); on click the task is resolved

**AC 4: The builder uploads photos for a virtual Final Field Review**

**GIVEN** the system validation returns "Virtual FFR" (LGYSAH-3316 AC 1), OR an AO approves a virtual FFR (LGYSAH-3316 AC 2.2)

**THEN** the system creates the "Submit Photographs for FFR" task for the builder, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "The final field review will be completed virtually by the assigned SAH Agent. Photographs must be submitted to demonstrate construction has been completed in accordance with the contract.", Stage = Final Field Review, the stage description, Inspection Type = Final Field Review and Inspector = the SAH Agent's name

**AND** uploaded files are set to Category = Final Accounting Data, Type = Final Field Review Photos

**WHEN** at least one file is uploaded

**THEN** "Submit" is enabled ("Submitting will send uploaded photos to the assigned Agent for review."); on click the task is resolved

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3274 | Story | File Upload | AC 1, AC 2 |
| LGYSAH-3289 | Story | Builder Portal - Project Management: Submit Photos/Documents for Virtual Progress Inspection | AC 1, AC 3 |
| LGYSAH-3322 | Story | Builder Portal - Project Management: Submit Documents for Virtual Final Field Review | AC 1, AC 4 |

### Open questions for PO review

1. AC 1 (multi-file without overwriting, captions, grouping by inspection, per-role permissions) comes from the epic scope. The child tickets describe the current OmniScript uploads, not the new component. A story for the LWC itself is needed.
2. FFR fields: a June 2025 comment says the Final Field Review is not tied to an inspection or disbursement record, so there is no inspection data to show on the FFR task. Should AC 4 drop those fields?
3. The Veteran backup route (for Veterans who cannot upload) has no story. What is it: mail, email to the Agent, or something else?
4. Size limits: DN-13 is still open. What happens when a file is too large?

---

## LGYSAH-19092: [NWO V-FA] Final Approval exception wiring (R7 to R10) (Final Approval)

_NWO V-FA. Replaces cancelled feature LGYSAH-19077; the child tickets are unchanged._

### Summary

[NWO V-FA] Final Approval exception wiring (R7 to R10) (Final Approval)

### Description

As a SAH user, I want the Final Approval exceptions (special equipment, MPR waivers and IL monetary waivers) to follow one request-and-review flow, so that each exception is started by the Agent, reviewed by the right level, and approved, returned or rejected with the reason on record.

**Business Context:**
- Exception wiring connects each R7 to R10 exception to a reusable pattern (A1 to A9), at about 0.5 point each. The exceptions were walked through in Day 2, Part 6; the full list is on the Exceptions sheet (Epic = V-FA).
- The child tickets cover three exception flows. All of them use the same steps: a case action starts the request, the Agent uploads and submits it, and each reviewer approves, returns it for more information, or rejects it, with a required rationale shown in Task Outcomes.

| Exception | When available | Review chain |
|---|---|---|
| Special equipment request | Final Approval; PH not Plan 4, AH not Plan 5 | Agent, then AAO, then CO when the AAO says CO review is needed |
| MPR waiver | Final Approval; PH | Agent, then AAO |
| IL monetary waiver (X37) | IL scope over the cap with no other funds | VR&E Counselor, then CO, then SAH Chief (with the SAH Executive Director offline) |

- Change order reviews now show the Agent's answers on cost (more than 5%) and MPR impact to the AAO.

**Referenced, not restated:**
- Request an Exception pattern: A7 (LGYSAH-19091)
- VR&E Counselor monetary waiver task: LGYSAH-3377; VR&E denial review: LGYSAH-3620
- "Select Builder Documents" task: LGYSAH-3497
- Change order tasks: LGYSAH-3286, LGYSAH-3384, LGYSAH-3499 (BP-2)
- SAH Chief permission set: LGYM-28095

**Consolidates:** LGYSAH-3302, LGYSAH-3311, LGYSAH-3597, LGYSAH-3459, LGYSAH-3320, LGYSAH-3365, LGYSAH-3539. Fixes: LGYSAH-8721, LGYSAH-12610, LGYSAH-12611.

### Acceptance Criteria

**AC 1: Each R7 to R10 exception is handled by a named pattern**

**GIVEN** an exception listed for V-FA on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception

**AC 2: Every review in this epic works the same way**

**GIVEN** a reviewer opens a review task in this epic

**THEN** the task shows what was requested, where to find documents (Documents component or Files tab), financial information (Processing tab) and related comments (Task Outcomes component)

**AND** requires a decision and a "Decision Rationale" (shown in Task Outcomes); the decision is saved to the grant case

**AND** "Submit" is enabled once all required fields are complete

**AC 3: The Agent starts and submits a special equipment request**

**GIVEN** an Agent, Coordinator, AAO, AO or CO user is on a case with Status = Final Approval AND (Grant Type = PH and Plan Type != 4, OR Grant Type = AH and Plan Type != 5)

**THEN** an "Initiate Special Equipment Request" case action is available

**WHEN** it is used

**THEN** the Agent is assigned the "Special Equipment Request" task (in-app notification; due in 5 business days), uploads one or more files ("Upload Special Equipment Request"; Category Construction Data, Type Special Equipment Request) and answers "Is the special equipment request sufficient for higher level review?":
- Yes ("Submitting will create a review for concurrence task for the AAO."): the AAO on the case team gets the review (AC 4)
- No, cancel request ("Submitting will resolve this task."): the task is resolved

**AC 4: The AAO and, when needed, CO decide on special equipment**

**GIVEN** the Agent submits the request

**THEN** the AAO gets the "AAO Special Equipment Request Review" task (in-app notification; due in 5 business days) with "Is the special equipment request sufficient?":
- Yes, approve request: then "Does this special equipment request require CO review?"; Yes creates the CO review; No approves the request
- No, more information required: the Agent is notified and gets the request task back
- No, reject request: the request is rejected

**GIVEN** the AAO says CO review is required

**THEN** the "CO Special Equipment Request Review" task goes to the CO queue (CO group notified; any CO user can assign it; due in 5 business days) with "Is the special equipment request sufficient?":
- Yes, approve request: the Agent is notified in-app, the Veteran by email, and the builder by email and in-app
- No, more information required: the Agent is notified and gets the "Special Equipment Request" task (LGYSAH-3302)
- No, reject request: the Agent and AAO are notified in-app and the Veteran by email; if a builder is selected, the builder is notified, the Agent gets the "Select Builder Documents" task (LGYSAH-3497), and builder documents marked Approved return to Returned

**AC 5: The Agent starts and submits an MPR waiver (PH)**

**GIVEN** an Agent, Coordinator, AAO, AO or CO user is on a case with Status = Final Approval AND Grant Type = PH

**THEN** a "Start MPR Waiver" case action is available

**WHEN** it is used

**THEN** the Agent is assigned the "MPR Waiver" task (in-app notification; due in 5 business days), uploads one or more files ("Upload MPR waiver"; Category Waivers Data, Type MPR Waiver) and answers "Is the MPR waiver sufficient for higher level review?":
- Yes: the AAO on the case team gets the "AAO MPR Waiver Review" task (due in 5 business days)
- No, cancel waiver: the task is resolved

**AND** when the AAO returns the waiver for more information, the Agent is notified and sees the AAO's rationale in Task Outcomes

**AC 6: The AAO decides on the MPR waiver**

**GIVEN** the AAO opens the "AAO MPR Waiver Review" task

**THEN** the AAO answers "Is the MPR waiver sufficient?":
- Yes, approve waiver ("Submitting will approve the MPR waiver."): the Agent is notified in-app and the Veteran by email
- No, more information required: the Agent is notified and gets the "MPR Waiver" task back
- No, reject waiver ("Submitting will reject the waiver."): the Agent is notified in-app, the Veteran by email, and the builder (if selected) by email and in-app

**AC 7: CO and the SAH Chief decide on an IL monetary waiver**

**GIVEN** the VR&E Counselor resolves the monetary waiver task with "Does VR&E Service Team concur with waiver request?" = Yes (LGYSAH-3377)

**THEN** the "CO Monetary Waiver Review" task goes to the CO queue (all CO users notified; due in 5 business days), showing "It has been indicated that a monetary waiver is needed to proceed with this case. Please review the grant case and respond with your decision." and asking "Is the package sufficient for executive decision?":
- Yes ("Submitting will create a review for concurrence task for the Chief."): the SAH Chief review is created
- No, return for correction (rationale required): everyone on the case is notified and the VR&E Counselor gets a new task (LGYSAH-3377)
- No, deny waiver (rationale required): everyone on the case is notified and the VR&E Counselor gets the denial review (LGYSAH-3620)

**GIVEN** CO answers Yes AND Grant Type = IL

**THEN** the SAH Chief gets the "Chief Monetary Waiver Review" task (email and in-app; due in 10 business days), must upload the SAH Executive Director's decision (Category Waivers Data, Type ED Monetary Waiver Decision) and answers "Has the SAH Executive Director approved?":
- Yes ("Submitting will approve the monetary waiver."): everyone on the case is notified in-app, and the VR&E Counselor and Officer by email
- No, return for correction: everyone is notified and the VR&E Counselor gets a new task (LGYSAH-3377)
- No, deny waiver: everyone is notified and the VR&E Counselor gets the denial review (LGYSAH-3620)

**AC 8: Change order reviews show the cost and MPR answers**

**GIVEN** the AAO opens the "Change Order AAO Approval" or "AAO Change Order Rejection Review" task

**THEN** Task Outcomes shows the Agent's answers to "Does the Change Order change the cost of the project by more than 5%?" and "Does the Change Order eliminate an MPR or require an MPR waiver?"

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3302 | Story | Establish Builder and Collect Builder Docs: Special Equipment Request | AC 3 |
| LGYSAH-3311 | Story | Establish Builder and Collect Builder Docs: AAO Special Equipment Request Review | AC 4 |
| LGYSAH-3597 | Story | Establish Builder and Collect Builder Docs: CO Special Equipment Request Review | AC 4 |
| LGYSAH-8721 | Task | CO Special Equipment Request Task Assigned to Coordinator Queue | AC 4 (fix) |
| LGYSAH-3459 | Story | Establish Builder and Collect Builder Docs: MPR Waiver | AC 5 |
| LGYSAH-3320 | Story | Establish Builder and Collect Builder Docs: AAO MPR Waiver Review | AC 6 |
| LGYSAH-3365 | Story | Cashflow Analysis: CO Monetary Waiver Review | AC 7 |
| LGYSAH-3539 | Story | Cashflow Analysis: Chief Monetary Waiver Review | AC 7 |
| LGYSAH-12610 | Task | Defect: LGYSAH-3384 answers not shown on AAO Change Order Rejection Review | AC 8 |
| LGYSAH-12611 | Task | Defect: LGYSAH-3286 answers not shown on Change Order AAO Approval | AC 8 |

### Open questions for PO review

1. LGYSAH-8721 says the CO special equipment task was assigned to the Coordinator queue. AC 4 uses the CO queue. Confirm which queue is correct.
2. CO special equipment rejection: a comment notes that a CO rejection returns the Agent to a different task than an AAO rejection. Should both paths match?
3. "No, more information required" messages say "send the waiver back" on the special equipment review. Fix the wording to "request"?
4. MPR waiver emails: the business asked for an email to the Veteran explaining what an MPR waiver needs, with free text from the Agent. Is that in scope?
5. Which other V-FA exceptions need stories? The change order defects (AC 8) may belong with BP-2.

---

## LGYSAH-19091: [NWO A7] Request an Exception, Path C (reusable pattern) (Cross-stage)

_NWO A7. Replaces cancelled feature LGYSAH-19078; the child tickets are unchanged._

### Summary

[NWO A7] Request an Exception, Path C (reusable pattern) (Cross-stage)

### Description

As a SAH user, when a case cannot meet a requirement, I want to request a formal exception with a justification and get an approver's decision on record, so that the case can move on and anyone can later see that it moved on by exception, why, and who approved it.

**Business Context:**
- "Path C" is the exception path: the case does not meet a requirement, but an approver allows it to continue.
- Every exception creates a formal exception record: justification, requester, approver, decision, status and rationale. An exception can be withdrawn.
- A step completed by exception never shows as a normal "complete" in task outcomes or reports.
- Policy staff have elevated rights to approve or override exceptions.
- The pattern covers exceptions X3 (no 26-4555), X23 (virtual), X61 and X63.
- Two uses exist in the child tickets:
  1. No 26-4555: the Agent asks the AAO to let the case go to the interview without it (X3).
  1. Extenuating circumstances at Final Accounting: the Coordinator decides whether a case with unresolved deficiencies can still close.

**Definitions:**
- **Exception status:** Requested, Approved, Denied, Withdrawn.

**Referenced, not restated:**
- Intake exception wiring: V-IN-1 (LGYSAH-19103)
- Final Accounting exception wiring: V-FAc (LGYSAH-19106)
- "Schedule Interview" task: LGYSAH-3537
- Final Accounting review tasks: LGYSAH-3283, LGYSAH-3313, LGYSAH-3624

**Consolidates:** LGYSAH-3462, LGYSAH-3252 (both also traced to their stage wiring epics)

### Acceptance Criteria

**AC 1: Every exception request creates a formal exception record**

**GIVEN** a SAH user requests an exception through this pattern

**THEN** the system creates an exception record on the case with: the exception type, justification, requester, date requested, approver role, status = Requested

**AND** creates a review task for the approver role, with an in-app notification and a due date

**AC 2: The approver decides, and the decision is recorded**

**GIVEN** the approver opens the exception review task

**THEN** the task shows the request, the justification, where to find documents (Documents component or Files tab), case details (Details tab), the Veteran's profile and related comments (Task Outcomes component)

**AND** requires an approve or deny decision and a rationale

**WHEN** the approver submits

**THEN** the exception record is updated with the decision, approver, date and rationale, the requester is notified in-app, and the case moves to the next step for that decision

**AC 3: A step completed by exception never shows as a normal completion**

**GIVEN** a step was completed through an approved exception

**THEN** task outcomes and reports show it as completed by exception, with a link to the exception record

**AC 4: The requester can withdraw a pending exception**

**GIVEN** an exception has status = Requested

**WHEN** the requester withdraws it

**THEN** status = Withdrawn, the approver's review task is cancelled and the withdrawal is recorded

**AC 5: Policy staff have elevated rights**

**GIVEN** a user with the Policy role opens any exception record

**THEN** they can approve, deny or override the decision, and the override is recorded with their name, the date and a rationale

**AC 6: Use 1, no 26-4555 (X3)**

**GIVEN** a case with Grant Type != IL, the "26-4555 Review" task not completed, no Grant Application Record and no 26-4555 document

**THEN** the Agent is assigned the "Request 26-4555 Exception" task, enters a required "Exception rationale" and submits ("Submitting will create a review for concurrence task for the AAO.")

**AND** the AAO on the Agent's case team is assigned the "26-4555 Exception Review" task, due in 5 business days, with the required question "Do you approve the 26-4555 exception?" and a required "Provide rationale for exception decision"

**WHEN** the AAO approves

**THEN** the Agent is notified and assigned the "Schedule Interview" task (LGYSAH-3537)

**WHEN** the AAO denies

**THEN** the Agent is notified of the denial

**AC 7: Use 2, extenuating circumstances at Final Accounting**

**GIVEN** the Agent escalates unresolved deficiencies from the "Initial Final Accounting Review" task (LGYSAH-3283)

**THEN** the Coordinator is assigned the "Coordinator Review of Extenuating Circumstances for Final Accounting" task, due in 5 business days, with the required question "Is the grant case ready for closure based on extenuating circumstances?"

**WHEN** the Coordinator answers "Yes, send to AAO"

**THEN** the AAO is assigned the "AAO Review for Final Accounting Approval" task (LGYSAH-3624)

**WHEN** the Coordinator answers "No, request revisions" with a required "Decision rationale"

**THEN** the Agent is assigned the "Agent to Resolve Final Accounting Issue" task (LGYSAH-3313)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3462 | Story | Grant Case Processing: Intake: Request 26-4555 Exception | AC 6 (also V-IN-1) |
| LGYSAH-3252 | Story | Final Accounting: Coordinator Review of Extenuating Circumstances | AC 7 (also V-FAc) |

### Open questions for PO review

1. AC 1 to AC 5 (formal exception record, withdraw, never shown as complete, Policy rights) come from the epic scope. Neither child ticket builds them; both are single-purpose tasks. A story is needed for the shared exception record before more exceptions are wired.
2. Who is the Policy role in SAHSHA (which permission set), and which exceptions can they override?
3. X23 (virtual inspections and reviews), X61 and X63 have no stories in this epic. Are they built here or in the stage wiring epics?
4. After a 26-4555 exception is denied, what happens to the case? (Also raised in V-IN-1.)

---

## LGYSAH-19090: [NWO A5] Record the Contact (reusable pattern) (Cross-stage)

_NWO A5. Replaces cancelled feature LGYSAH-19079; the child tickets are unchanged._

### Summary

[NWO A5] Record the Contact (reusable pattern) (Cross-stage)

### Description

As a SAH Agent, I want to log every contact with the Veteran and the builder in one place, and be reminded before a required contact is due, so that the timeliness requirements are met and the case shows exactly when we last reached each party.

**Business Context:**
- Record the Contact is one pattern for every interaction and every letter. It absorbs the old contacts row (UX.3).
- Agents create notes from the Notes tab and mark whether the note is a contact with the Veteran or the builder. The system keeps the date of the last contact.
- Contact clocks drive reminders (business days):

| Who | When | Reminder |
|---|---|---|
| Veteran, before grant approval | documentation due, no response | 10 days: one follow-up reminder |
| Veteran, before grant approval | no documentation due | 25 days: "30-day contact due"; 30 and 60 days: letter to Veteran; 90 days: Grant Status = Inactive |
| Veteran, Project Management | documentation due, no response | every 10 days: follow-up task |
| Veteran, Project Management | no documentation due | 15 days: "20-day contact due"; 20 days: overdue |
| Builder, Project Management | any | 5 days before the builder contact due date: reminder; 20 days: overdue, and the builder is asked to contact the Agent |

- When a letter must go by paper (no email, or the Veteran prefers paper mail), the Agent gets a "Mail Letter" task. Printing and mailing saves the letter and records a "letter mailed" date.
- The pattern covers exceptions X12, X15 and X19.

**Definitions:**
- **Documentation due:** any open task waiting on a Veteran response (list: "Veteran Contact and Response" spreadsheet, VA SharePoint).
- **Contact attempt vs. confirmed response:** the Agent records whether the Veteran actually responded; the two are tracked separately.

**Referenced, not restated:**
- "Request for Veteran to Contact SAH Agent" letter: LGYSAH-3521 (A1)
- Inactive Case Letter: LGYSAH-3218
- Contact method for letters: LGYSAH-3537 (AC 4)
- Notification texts: SAHSHA Emails and Notifications spreadsheet
- Architecture review: LGYDSO-4816

**Out of scope:**
- Report of letters waiting to be mailed (deferred D-07)

**Consolidates:** LGYSAH-18390, LGYSAH-3250, LGYSAH-3633, LGYSAH-3474, LGYSAH-3529

### Acceptance Criteria

**AC 1: Agents create notes, including contacts, from the Notes tab**

**GIVEN** a user is on a case's Notes tab

**WHEN** they create a note

**THEN** all note fields are available in the Notes tab, including whether the note records a Veteran contact or a builder contact, and whether the Veteran responded

**AND** the Notes tab shows a "Contact Recorded" column

**AND** the old "Add Note" button at the bottom of the case page, and any code or links for it, are removed

**AC 2: The system keeps the date of the last contact**

**GIVEN** a user records a note marked as a Veteran contact

**THEN** the system sets Last Veteran Contact to the date and time of that note (and the last confirmed response date when the Veteran responded)

**GIVEN** a user records a note marked as a builder contact while Status = Project Management

**THEN** the system sets Date of Last Builder Contact to the date and time of that note

**AC 3: Veteran contact reminders before grant approval**

**GIVEN** a case before grant approval with Grant Status != Inactive

**WHEN** documentation is due from the Veteran and there has been no response for 10 business days

**THEN** the case owner gets one reminder: "Follow up with [Veteran Name] on [Grant Number] for outstanding documentation. [Link to case]"

**WHEN** no documentation is due and no Veteran contact has been recorded for 25 business days

**THEN** the case owner is notified: "30-day Veteran contact due in 5 business days. Follow up with [Veteran Name] on [Grant Number]. [link to case]"

**WHEN** no Veteran response is recorded for 30 business days, and again at 60

**THEN** the system sends the "Request for Veteran to Contact SAH Agent" letter (LGYSAH-3521) by the Veteran's preferred method

**WHEN** no Veteran response is recorded for 90 business days

**THEN** the system sets Grant Status = Inactive, sends the Inactive Case Letter (LGYSAH-3218) by the Veteran's preferred method, and notifies the case owner: "Grant Status for [Grant Number] was changed to Inactive due to Veteran non-response. [link to case]"

**AC 4: Veteran contact reminders during Project Management**

**GIVEN** Grant Status = Project Management

**WHEN** documentation is due and the Veteran has not responded for 10 business days

**THEN** the system creates a follow-up task for the case owner and notifies them: "Follow up with [Veteran Name] on [Grant Number] for outstanding documentation. [Link to case]"; this repeats every 10 business days without a response

**WHEN** no documentation is due and no Veteran contact has been recorded for 15 business days

**THEN** the case owner is notified: "20-day Veteran contact due in 5 business days. Call the [Veteran Name] on [Grant Number]. [link to case]"

**WHEN** no Veteran response is received within 20 business days

**THEN** the case owner is notified: "20-day Veteran contact overdue. Send a letter or email to the [Veteran Name] on [Grant Number]. [link to case]"

**AC 5: Builder contact reminders during Project Management**

**GIVEN** Status = Project Management

**WHEN** the Builder Contact Due Date is within 5 business days

**THEN** the case owner gets an in-app reminder

**WHEN** no builder contact has been recorded for more than 20 business days

**THEN** the case owner is notified to email or write to the builder, AND the builder gets a Builder Portal notification and the approved "Contact Lapse Builder" email asking them to contact the Agent

**AC 6: A letter that must go by paper becomes a "Mail Letter" task**

**GIVEN** the system generates a letter for the Veteran

**WHEN** the Veteran has no email address OR "Contact method for Letters and Correspondence" = Paper Mail

**THEN** the Agent on the case receives a "Mail Letter" task

**AND** the task shows "Print and mail the following document(s) which were generated automatically.", the letter and any documents that would have been emailed (downloadable and printable), and a required "Letter Mailed Date" (not in the future, not before the task was created)

**WHEN** the Agent enters the date and clicks "Submit"

**THEN** the date is saved on the task, a "letter mailed" event is recorded, and the task is resolved

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-18390 | Story | Add "Contact Recorded" Column to "Notes" tab and "Notes" on Case Object | AC 1 |
| LGYSAH-3250 | Story | Recording Veteran contact and inactivity: Pre Grant Approval | AC 2, AC 3 |
| LGYSAH-3633 | Story | Recording Veteran contact: Post Grant Approval | AC 2, AC 4 |
| LGYSAH-3474 | Story | Recording Builder contact: Post Grant Approval | AC 2, AC 5 |
| LGYSAH-3529 | Story | Create a task for the case owner to physically mail a letter | AC 6 |

### Open questions for PO review

1. Attempt vs. response: an April 2025 comment asks for two dates (last contact attempt and last confirmed response). AC 2 assumes the Agent marks a response on the note. Confirm, and which date drives each clock?
2. Overlap with A1: the 30- and 60-day letters are in both LGYSAH-3250 and LGYSAH-3521. Keep the letters in A1 and the clock in A5?
3. Builder contact frequency: a September 2024 comment says builder contact is every 10 business days while construction is ongoing; LGYSAH-3474 uses 20. Which is right?
4. "Mail Letter" due date: a February 2025 comment suggests a shorter turnaround than 5 days. What should it be?
5. LGYSAH-18390 is in UAT, with a re-deployment on hold for the permission set issue (Nov 9). Confirm status before linking work to it.

---

## LGYSAH-19089: [NWO G4] Close-out gate (final accounting hard stop) (Final Accounting)

_NWO G4. Replaces cancelled feature LGYSAH-19080; the child tickets are unchanged._

### Summary

[NWO G4] Close-out gate (final accounting hard stop) (Final Accounting)

### Description

As a SAH user, I want Final Accounting to be a hard stop that the Agent, Coordinator and AAO each sign off before a grant closes, so that no grant is closed until every required document is in, the funds are accounted for, and the closing status is correct.

**Business Context:**
- A grant cannot close without Final Accounting. It is due within 75 business days of the Final Field Review (or of release, for a PBR). M26-12, Chapter 11.
- The gate has three reviews in sequence: the Agent's initial review, the Coordinator's review, and the AAO's approval, which closes the grant. Any reviewer can return the case to the Agent with a rationale (handled in V-FAc).
- A refund, if one is needed, is the last payment action before close-out. Whether the case advances on its own after a refund is decision DN-12.
- The gate uses the same readiness check as G2: what is met, must-fix items that block closing, and non-blocking reminders.
- The gate covers exceptions X57, X58, X62 and X64.

**Definitions:**
- **Documents required for Final Accounting:** verification that all expenditures are paid, inspection reports, all approved change orders, all lien releases, the Veteran letter of satisfaction, proof of ownership (Grant Type PH or AH with Plan Type 1), and the VMLI statement form if applicable.

**Referenced, not restated:**
- Returned reviews and extenuating circumstances: V-FAc (LGYSAH-19106), LGYSAH-3313, LGYSAH-3252
- VR&E Counselor acceptance letter (IL): LGYSAH-3144
- "Cancel Grant Usage" task: LGYSAH-3376
- Readiness check pattern: G2 (LGYSAH-19102)

**Consolidates:** LGYSAH-3283, LGYSAH-3151, LGYSAH-3624

### Acceptance Criteria

**AC 1: The readiness check shows what blocks closing**

**GIVEN** a case is in Final Accounting

**THEN** each reviewer sees which required items are met, which must-fix items block closing, and any non-blocking reminders

**AND** the grant cannot be closed while a must-fix item is open

**AC 2: The Agent starts Final Accounting within the 75-day deadline**

**GIVEN** the case Status moves to Final Accounting

**THEN** the system creates the "Initial Final Accounting Review" task for the Agent, with an in-app notification, a due date 75 business days from creation and an in-app reminder after 35 business days

**AND** the task shows:
- "Grant Information": Date Escrow Account Closed (required, editable), Total Grant Amount, Total Project Cost, Veteran's VMLI Decision, Loan Funds, Veteran Personal Funds, Total Funds Used (the sum of the grant, loan and personal funds) and a Dates of Disbursement table (amount, date, recipient)
- "Documents Required for Final Accounting" (see Definitions)
- for Grant Type = IL, the note or document from the VR&E Counselor (LGYSAH-3144)
- "Review the documents on the case from the Correspondence tab and/or Files quick links."

**AC 3: The Agent confirms the case is ready or escalates deficiencies**

**GIVEN** the Agent is working the task

**THEN** the task requires "Are all required documents received and funds properly disbursed?":
- Yes, grant case is ready for Coordinator review
- No: then "Do the deficiencies need to be escalated for extenuating circumstances?"
  - No, I am able to resolve deficiencies: "Work with the appropriate stakeholders to collect sufficient documentation.", an upload (choose category and type), and "Will additional documentation address deficiencies?" (Yes, ready for Coordinator review; or No, Coordinator to review extenuating circumstances, with a required "Rationale for extenuating circumstances.")
  - Yes, Coordinator to review extenuating circumstances, with a required "Rationale for extenuating circumstances."

**AND** rationale text is shown in Task Outcomes

**WHEN** the Agent submits ("Submitting will create a review for concurrence task for the Coordinator.")

**THEN** the Coordinator is assigned the "Coordinator Review for Final Accounting Approval" task (AC 4) when the case is ready, or the extenuating circumstances review (V-FAc, LGYSAH-3252) when it is escalated

**AC 4: The Coordinator reviews the case for closure**

**GIVEN** the Agent sends the case as ready (AC 3) or resubmits it after fixing issues (LGYSAH-3313)

**THEN** the system creates the "Coordinator Review for Final Accounting Approval" task for the Coordinator, with a notification and a due date 5 business days from creation

**AND** the task shows "Confirm whether the grant case meets requirements for closure.", where to find documents, financial information, the disbursement schedule and Task Outcomes, and the Agent's paragraph responses

**AND** requires "Is the grant case ready for closure?":
- Yes, send to AAO ("Submitting will create a review for concurrence task for the AAO."): the AAO is assigned the task in AC 5
- No, request revisions: requires "Decision rationale." (shown in Task Outcomes); "Submitting will return the case to the Agent for revision."; the Agent is assigned the "Agent to Resolve Final Accounting Issue" task (LGYSAH-3313)

**AC 5: The AAO approves and closes the grant**

**GIVEN** the Coordinator sends the case to the AAO from AC 4 or from the extenuating circumstances review (LGYSAH-3252)

**THEN** the system creates the "AAO Review for Final Accounting Approval" task for the AAO, with an in-app notification and a due date 5 business days from creation

**AND** the task shows the same review information and requires "Is the grant case ready for closure?"

**WHEN** the AAO answers Yes ("Submitting will close the Grant Case.") and submits

**THEN** the system sets Status = Closed and:
- Grant Status = Closed - Inactive, and removes the usage number from the Grant Number, when a "Cancel Grant Usage" task exists with "Do you approve terminating the project?" = Yes (LGYSAH-3376)
- Grant Status = Closed - Complete otherwise

**AND** sets "Final Accounting Complete" to the current date and time and resolves the task

**WHEN** the AAO answers "No, request revisions" with a required "Decision rationale." and submits

**THEN** the Agent is assigned the "Agent to Resolve Final Accounting Issue" task (LGYSAH-3313), the Coordinator is notified for awareness, and the task is resolved

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3283 | Story | Final Accounting: Agent to Review Grant Case for Final Accounting Approval | AC 2, AC 3 |
| LGYSAH-3151 | Story | Final Accounting: Coordinator Review for Final Accounting Approval | AC 4 |
| LGYSAH-3624 | Story | Final Accounting: AAO Review for Final Accounting Approval | AC 5 |

### Open questions for PO review

1. AC 1 (readiness check with must-fix items) comes from the epic scope and G2. No child ticket builds it. A story is needed, with the must-fix and reminder lists for close-out.
2. 75 days from when? LGYSAH-3283 sets the due date 75 business days from task creation; the timeliness requirement (M26-12, Chapter 11) counts from the Final Field Review completion date, and the epic scope adds "or of release, for a PBR". Which date should the due date use?
3. DN-12: does the case advance on its own after a refund? Decide before building the refund hand-off.
4. Should the AAO be required to enter a rationale when returning the case (raised on LGYSAH-3313 in May 2025)? AC 5 requires it.

---

## LGYSAH-19088: [NWO UN.2] Task outcomes and event log as the audit trail (Cross-cutting)

_NWO UN.2. Replaces cancelled feature LGYSAH-19081; the child tickets are unchanged._

### Summary

[NWO UN.2] Task outcomes and event log as the audit trail (Cross-cutting)

### Description

As a SAH user, I want every key business event on a grant case written to one event log, with the user and time, so that anyone reviewing the case can see what happened, who did it and when, without reading every task.

**Business Context:**
- The event log and task outcomes are the audit trail for every stage. Each event is one record on the case.
- Events are triggered either by a task being resolved (for example, the "26-4555 Review" task) or by a field changing value (for example, Grant Status changing to Suspended). Triggering on the field change catches both manual and automated changes.
- The two child tickets today are the pattern's first events. The epic-to-process-step sweep (Dec 18) proposes about 70 more "Event Log | …" stories for this epic, listed on the workbook's Sweep Dec 18 sheet, for confirmation.

**Definitions:**
- **Event log record:** Case (lookup), Name (auto-number SAH-Log-00000), Event Description, Event User (lookup), Event Date/Time.

**Referenced, not restated:**
- Suspension paths: LGYSAH-3258, LGYSAH-3150, LGYSAH-3293, LGYSAH-3217
- "26-4555 Review" task: LGYM-24538 / LGYSAH-3495
- 26-4555 exception: LGYM-24539 / LGYSAH-3462
- "IL Referral Review" task: LGYM-24537
- Change to drop the 26-4555 upload condition: DSO-353516

**Out of scope:**
- Reports built on the event log (deferred analytics, for example D-06 and D-20)

**Consolidates:** LGYSAH-3306, LGYSAH-3148

### Acceptance Criteria

**AC 1: Every event creates one event log record with a standard set of values**

**GIVEN** an event defined in this epic occurs on a grant case

**THEN** the system creates an event log record with:
- Case = lookup to the case that triggered the event
- Name = auto-number, format SAH-Log-00000
- Event Description = the event name
- Event User = lookup to the user who resolved the task or changed the field
- Event Date/Time = the date and time the task was resolved or the field changed

**AND** permitted users can see the record in the event log list on the case

**AC 2: "Eligibility Determined by LGY" is logged when eligibility is established**

**GIVEN** the need to document when eligibility is established

**WHEN** any of these happens:
- the "26-4555 Review" task is resolved by clicking "Submit"
- an exception to the 26-4555 is granted
- the "IL Referral Review" task is resolved with at least one checkbox selected

**THEN** the system creates an event log record per AC 1 with Event Description = Eligibility Determined by LGY

**AC 3: "Grant Application Suspension Begin" is logged when a grant is suspended**

**GIVEN** the need to document when a grant is suspended, whether manually or by the system

**WHEN** Grant Status changes to Suspended

**THEN** the system creates an event log record per AC 1 with Event Description = Grant Application Suspension Begin and Event User = the user who triggered the change

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3306 | Story | Event Log: Eligibility Determined by LGY | AC 1, AC 2 |
| LGYSAH-3148 | Story | Event Log: Grant Application Suspension Begin | AC 1, AC 3 |

### Open questions for PO review

1. Task outcomes: the epic title includes task outcomes, but neither child ticket covers them. The Dec 18 sweep proposes LGYSAH-6583 (Task Outcomes component). Link it here?
2. The Dec 18 sweep proposes about 70 more Event Log stories for this epic. Link them all here, or keep each event with its stage epic and use this epic for the shared pattern only?
3. Event User for system changes: when the system changes Grant Status (automatic suspension), who is the Event User? A system user?
4. LGYSAH-3306 still lists "AND a 26-4555 has been uploaded"; a September 2025 comment says it no longer applies (DSO-353516). AC 2 drops it. Should the ticket be updated?

---

## LGYSAH-19087: [NWO V-PM] Project Management exception wiring (R11 to R13) (Project Management)

_NWO V-PM. Replaces cancelled feature LGYSAH-19082; the child tickets are unchanged._

### Summary

[NWO V-PM] Project Management exception wiring (R11 to R13) (Project Management)

### Description

As a SAH Agent, I want the things that go wrong during construction (deficient inspection reports, unmet contractual obligations, a virtual Final Field Review that is not pre-approved, missing proof of PBR) wired into the reusable patterns, so that each problem is routed, fixed or escalated, and the project can still close.

**Business Context:**
- Exception wiring connects each Project Management exception (R11 to R13) to a reusable pattern (A1 to A9), at about 0.5 point each. The exceptions were walked through on Dec 9 (Day 3, Parts 1 to 4); the full list is on the Exceptions sheet (Epic = V-PM).
- The child tickets cover four exception loops:
  1. Deficient inspection documents: the Agent returns the CI's report and sends a deficiency letter; the CI uploads a revision.
  1. Unmet contractual obligations found at the Final Field Review: the Agent works with the builder, or starts a complaint.
  1. A virtual Final Field Review that is not pre-approved: the AO approves, overrides or requires an in-person review.
  1. Missing proof of PBR: escalated to Central Office on the A8 cycle.

**Referenced, not restated:**
- CI upload and ready-for-review in the CI Portal: LGYSAH-3186
- AAO concurrence on inspection documents: LGYSAH-3170
- Generic free text letter: LGYSAH-3584 (L-R1)
- Contractual obligation reviews: LGYSAH-3607; FFR tasks: LGYSAH-3382; FFR approval: LGYSAH-3229
- Collect Veteran Satisfaction Letter: LGYSAH-3361 (L-R13); builder FFR photos: LGYSAH-3322 (EN-2)
- Inspection format approval: LGYSAH-3161
- Proof of PBR escalation: A8 (LGYSAH-19086), LGYSAH-3220, LGYSAH-3471

**Consolidates:** LGYSAH-3269, LGYSAH-3577, LGYSAH-3461, LGYSAH-3316, LGYSAH-3471, LGYSAH-3220

### Acceptance Criteria

**AC 1: Each R11 to R13 exception is handled by a named pattern**

**GIVEN** an exception listed for V-PM on the Exceptions sheet occurs on a case

**THEN** the system routes it through the reusable pattern named for that exception

**AC 2: The Agent reviews the CI's inspection documents the next business day**

**GIVEN** the CI uploads the inspection documents and marks them ready for review in the CI Portal (LGYSAH-3186), or uploads a revision

**THEN** the system creates the "Agent Review of Inspection Documents" task for the Agent, with an in-app notification, priority High and a due date of the next business day

**AND** the task shows every document and any clarification the CI provided; the Agent sets the Document Status of each document

**AND** requires "Are the Inspection Documents accurate and complete?" and "Is a reinspection required?" (the reinspection answer is passed to the AAO)

**WHEN** the Agent answers Yes and every document is Accepted ("Submitting will create a review for concurrence task for the AAO.")

**THEN** the task is resolved and Inspection Status = Pending Approval

**WHEN** the Agent answers No ("Submitting will inform the Compliance Inspector that revisions are required.") with a required "Justification for Revisions"

**THEN** the CI gets an email and in-app notification ("Additional information for the Inspection Documents is required. Please check the compliance portal for more information: <link to CI portal>"), Inspection Status = Revision Required, the "Send Deficiency Letter to CI" task is created (AC 3) and the review task is resolved

**AC 3: The Agent sends the CI a deficiency letter**

**GIVEN** the Agent (LGYSAH-3269) or the AAO review (LGYSAH-3170) finds the inspection documents inaccurate and not sent back for revision

**THEN** the system creates the "Send Deficiency Letter to CI" task for the Agent, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "Deficiencies were found in the Compliance Inspection Report. Review the information below and generate the Deficiency Letter to send to the Compliance Inspector.", the "Justification for Revisions" and "Noted Noncompliance" (when present), and a "Generate Deficiency Letter" button

**WHEN** the Agent generates the letter

**THEN** the system fills the free text letter (LGYSAH-3584) with the noted noncompliance and justification, and the Agent can edit the body

**WHEN** the Agent submits ("Submitting will send this letter to the Compliance Inspector.")

**THEN** the letter is saved as Name {Case Number}- Stage {Stage Number} -Deficiency Letter, Category Compliance Inspector Documents, Type Deficiency Letter; emailed to the assigned CI; visible in the CI Portal; and the task is resolved

**AC 4: The Agent resolves unmet contractual obligations with the builder**

**GIVEN** the AAO or AO "Contractual Obligation Review" (LGYSAH-3607) answers "Have contractual obligations been met?" = No

**THEN** the system creates the "Contractual Obligations Findings" task for the Agent, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "Call builder to discuss contractual findings from Contractual Obligation Review." and shows the findings from the FFR and the AAO and AO reviews in Task Outcomes

**AND** requires "Is the builder willing to address identified contractual deficiencies?":
- Yes: "Upload evidence of contractual obligations being met." with an upload
- No: an "Initiate Complaint" button creates a Complaint record and puts the task On Hold

**WHEN** evidence is uploaded AND no Veteran Satisfaction Letter exists ("Submitting will create a contractual obligation review task for the AAO.")

**THEN** on submit the "AAO Contractual Obligation Review" task (LGYSAH-3607) is created and this task is resolved

**WHEN** evidence is uploaded AND a Veteran Satisfaction Letter exists ("Submitting will create an FFR review task for the AAO.")

**THEN** on submit the "AAO FFR Approval" task (LGYSAH-3229) is created and this task is resolved

**AC 5: The system decides whether a virtual Final Field Review needs AO approval**

**GIVEN** the Agent answers "Do you wish to perform a virtual Final Field Review?" = Yes (LGYSAH-3361)

**WHEN** a Progress Inspector is on the case AND the approved inspection format is Virtual (LGYSAH-3161) AND the Veteran Satisfaction Letter confirms the obligations were met

**THEN** the virtual FFR is pre-approved: the system creates the "Virtual FFR" task (LGYSAH-3382) and the builder's "Submit Photographs for FFR" task (LGYSAH-3322)

**WHEN** any of those conditions is not met (no Progress Inspector, format In-Person, letter says No, or no letter)

**THEN** the system creates the "AO Virtual FFR Approval" task for the AO of the Agent, with an in-app notification and a due date 3 business days from creation

**AC 6: The AO approves, overrides or requires an in-person Final Field Review**

**GIVEN** the AO opens the "AO Virtual FFR Approval" task

**THEN** the task displays "Confirm whether the FFR can be completed virtually", where to find documents and Task Outcomes, and "Complaints can be viewed in the Complaints tab" when a builder complaint exists

**WHEN** an In-Person FFR Waiver (Category Waivers Data) is on the case

**THEN** the task displays "An in-person waiver has been submitted. Review the document before submitting." and on submit ("Submitting will allow the Agent to proceed with a virtual FFR.") creates the "Virtual FFR" and "Submit Photographs for FFR" tasks

**WHEN** no waiver is on the case

**THEN** the task requires "Was there a flag for safety concerns?":
- Yes: on submit the virtual FFR proceeds as above
- No: requires "Do you want to manually override to approve a virtual FFR?"; Yes requires a "Justification for Override" and lets the virtual FFR proceed; No ("Submitting will require the Agent to complete an in-person FFR.") creates the "In-Person FFR" task (LGYSAH-3382)

**AC 7: Missing proof of PBR follows the Central Office escalation**

**GIVEN** a PBR payment is complete and no proof of PBR is on the case

**THEN** the case follows the A8 escalation (LGYSAH-19086, AC 2 to AC 5)

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3269 | Story | CI Inspection of Construction Stage: Agent to Review updated Inspection Documents | AC 2 |
| LGYSAH-3577 | Story | CI Inspection of Construction Stage: Generate and Send Deficiency Letter to CI | AC 3 |
| LGYSAH-3461 | Story | Final Field Review: Contractual Obligation Findings | AC 4 |
| LGYSAH-3316 | Story | Final Field Review: Virtual FFR validation and approval | AC 5, AC 6 |
| LGYSAH-3471 | Story | Grant Payment Process: Attempt to Collect Proof of PBR | AC 7 (detail in A8) |
| LGYSAH-3220 | Story | Grant Payment Process: CO Approval for Proceeding with no Proof of PBR | AC 7 (detail in A8) |

### Open questions for PO review

1. Revision loop: a November 2024 comment says the CI is not assigned a revision task; the Agent marks documents Returned and the CI re-uploads from the Files tab. Does the "revision ready" trigger in AC 2 still exist?
2. LGYSAH-3269 says not to enable "Submit" until "an email is uploaded for sending the Deficiency Letter to the CI", but the letter is sent from a separate task (AC 3). Remove that condition?
3. "On Hold" task status: a January 2025 comment says SAHSHA does not track task status. How is the findings task paused while a complaint is open?
4. "Was there a flag for safety concerns?" = Yes allows a virtual FFR. Confirm that is the intended direction (safety concern means do not send someone in person).
5. Which other V-PM exceptions from the Exceptions sheet need stories?

---

## LGYSAH-19086: [NWO A8] Escalate to Central Office on a 60-Day Cycle (reusable pattern) (Cross-stage)

_NWO A8. Replaces cancelled feature LGYSAH-19083; the child tickets are unchanged._

### Summary

[NWO A8] Escalate to Central Office on a 60-Day Cycle (reusable pattern) (Cross-stage)

### Description

As a SAH Agent, when I cannot get a required item after 60 days of trying, I want to ask Central Office (CO) whether to proceed without it, keep asking, or close, so that the case does not stall and the decision is on record.

**Business Context:**
- This pattern builds on Request and Follow Up (A1). After 60 days without the item, the system creates a task in the CO queue, due in 5 days. CO records one of three decisions: proceed, keep asking, or close. "Keep asking" starts another cycle.
- Day 3 of the onsite confirmed it is "literally exactly the same sequence of events" wherever it is used.
- The first use in the child tickets is proof of principal balance reduction (PBR) before Final Accounting (exceptions X58 and X59).
- CO tasks go to a Central Office region and its queue.

**Definitions:**
- **Proof of PBR:** the document showing the grant reduced the principal balance of the Veteran's mortgage.

**Referenced, not restated:**
- Request and Follow Up pattern: A1 (LGYSAH-19123)
- "PBR Payment" task: LGYSAH-3181; "Reimbursement and PBR Payments" task: LGYSAH-3609
- "Proceed with Final Accounting for PBR" task: LGYSAH-3215
- "Request Refund" task: LGYSAH-3158

**Consolidates:** LGYSAH-3220, LGYSAH-3471, LGYSAH-6639

### Acceptance Criteria

**AC 1: A Central Office region exists for CO tasks**

**GIVEN** an LGY SAH Admin configures Regions

**THEN** a Central Office region is available by default with Name = Central Office, Jurisdiction States = Other, Mailing Address = Loan Guaranty Service, PO Box 5220, Janesville WI 53547-5220, Active = true

**AC 2: After 60 days without the item, the system asks CO to decide**

**GIVEN** the "PBR Payment" task (LGYSAH-3181) or the "Reimbursement and PBR Payments" task (LGYSAH-3609) is resolved

**WHEN** no "Proof of PBR" document exists on the case

**THEN** the system creates the "CO No PBR Proof Approval" task in the CO queue, notifies the CO queue in-app and sets the due date 5 days from creation

**AC 3: CO decides whether the Agent may proceed**

**GIVEN** a CO user opens the "CO No PBR Proof Approval" task

**THEN** the task displays:
- "Collecting the proof of principal balance reduction was attempted for 60 days. Agent is requesting approval to proceed with final accounting."
- where to find documents (Documents component or Files tab), financial information (Processing tab), the disbursement schedule (Finances/Inspections tab) and related task comments (Task Outcomes component)
- the required question "May the Agent proceed with Final Accounting without the proof of principal balance reduction?" (Yes or No) and a "Submit" button

**WHEN** CO selects Yes and submits ("Submitting will serve as approval for the Agent to proceed to Final Accounting without proof of PBR documentation.")

**THEN** the task is resolved and the system creates the "Proceed with Final Accounting for PBR" task (LGYSAH-3215)

**WHEN** CO selects No and submits ("Submitting will require the Agent to obtain proof of PBR documentation.")

**THEN** the task is resolved and the system creates the "Attempt to Collect Proof of PBR" task per AC 4

**AC 4: The Agent keeps asking for the item**

**GIVEN** CO answered No

**THEN** the system creates the "Attempt to Collect Proof of PBR" task for the Agent on the case, with an in-app notification and a due date 5 business days from creation

**AND** the task displays "CO has denied your request to proceed with Final Accounting without proof of principal balance reduction. Please contact the Veteran to request proof of principal balance reduction." and an upload for Document Category = Construction Data, Document Type = Proof of PBR

**AC 5: The next step depends on whether the item arrives**

**GIVEN** the Agent is working the "Attempt to Collect Proof of PBR" task

**WHEN** 30 days pass after the task was created AND no Proof of PBR has been uploaded since then

**THEN** "Submit" is enabled with the message "No proof of PBR received. Submitting will create a review for concurrence task for CO."; on submit the system creates a new "CO No PBR Proof Approval" task (AC 2) and resolves this task

**WHEN** Proof of PBR has been uploaded since the task was created AND the total Draw Amount on the disbursement schedule = the total grant amount

**THEN** "Submit" is enabled with the message "Submitting will initiate the Final Accounting process."; on submit the system starts the Final Accounting workflow, sets Status = Final Accounting and resolves the task

**WHEN** Proof of PBR has been uploaded AND the total Draw Amount < the total grant amount

**THEN** the task asks "Is a refund required?":
- Yes: "Submitting will initiate the refund process."; on submit the system creates the "Request Refund" task (LGYSAH-3158) and resolves this task
- No: the task displays "Please address the funds discrepancy. When discrepancy is addressed, proceed to final accounting." and a required "Explanation of Discrepancy" field; on submit the system starts Final Accounting, sets Status = Final Accounting and resolves the task

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-6639 | Story | Create and maintain Central Office region | AC 1 |
| LGYSAH-3220 | Story | Grant Payment Process: CO Approval for Proceeding with no Proof of PBR | AC 2, AC 3 |
| LGYSAH-3471 | Story | Grant Payment Process: Attempt to Collect Proof of PBR | AC 4, AC 5 |

### Open questions for PO review

1. 60 days or 30? The CO task text says collection was attempted for 60 days, but LGYSAH-3220 creates the CO task as soon as the payment task is resolved with no proof on file, and LGYSAH-3471 re-escalates after 30 days. Which timer applies, and where does the first 60 days happen?
2. Close: the pattern's third decision (close) is not offered on the CO task. Should CO be able to close the request?
3. The pattern is reusable, but only the PBR use has stories. Which other items use A8, and should their CO decision tasks be built from one generic task?
4. A September 2024 comment asks whether the "No refund" path should update the case status. Not answered in the ticket.

---

## LGYSAH-19085: [NWO BP-2] Change orders and supplemental funds (B3: X54, X55, X56) (Project Management)

_NWO BP-2. Replaces cancelled feature LGYSAH-19084; the child tickets are unchanged._

### Summary

[NWO BP-2] Change orders and supplemental funds (B3: X54, X55, X56) (Project Management)

### Description

As a SAH Agent, I want change orders and supplemental funds to follow one path (builder form, review, approval by threshold, voucher, updated disbursement schedule), so that changes to scope and cost are approved at the right level and funded before the work goes on.

**Business Context:**
- Build B3, covering exceptions X54, X55 and X56.
- One path for change orders and supplemental funds: the form, the Veteran's agreement, approval by threshold, the voucher, and an updated disbursement schedule.
- Approval thresholds: like-for-like changes are approved by the Agent. Removing an MPR, any cost increase, and reductions over 5% go to management (Coordinator, then AAO). IL adds the VR&E Counselor (UX.7).
- Supplemental funds are approved by the Coordinator, AAO and AO; the AO generates the voucher (SF 1034) and the Agent submits it to SSD.
- When the change order costs more than the supplemental grant can cover, the Veteran must show other funds.
- The builder on each change order is recorded for later reporting (D-20).

**Referenced, not restated:**
- IL change orders and IL supplemental funds: UX.7 (LGYSAH-19097), LGYSAH-3561, LGYSAH-3344, LGYSAH-3493
- Grant Funds Available and grant calculation: R8 (LGYSAH-19126), LGYSAH-3575, LGYSAH-3421
- Change order answers shown to the AAO (defects): V-FA (LGYSAH-19092)
- Reinspection for compliance: LGYSAH-3492, LGYSAH-3410; Builder Bid selection: LGYSAH-8425

**Consolidates:** LGYSAH-3248, LGYSAH-3499, LGYSAH-3159, LGYSAH-3286, LGYSAH-3384, LGYSAH-3180, LGYSAH-3507, LGYSAH-3436, LGYSAH-3167, LGYSAH-3503, LGYSAH-3562, LGYSAH-3533, LGYSAH-3568, LGYSAH-3298, LGYSAH-3438, LGYSAH-3292. Build, defect and test tasks: LGYSAH-8417, LGYSAH-12561, LGYSAH-12565, LGYSAH-12644, LGYSAH-12968, LGYSAH-12969.

### Acceptance Criteria

**AC 1: The builder submits a change order in the portal**

**GIVEN** construction has begun on a case

**THEN** the builder can start a "Change Order" action, which assigns the builder the "Submit Change Order" task (in-app notification; due in 5 business days)

**AND** the task lists the required elements of a change order, lets the builder download and print VA Form 26-1844 (wet signatures), upload it and other files, and enter the change order details

**WHEN** the builder submits

**THEN** the Agent's Change Order task is created

**AC 2: The Agent reviews the change order and sets the approval path**

**GIVEN** a Change Order form is uploaded to a case (Category Construction Data, Type Change Order), or the builder will submit one to fix noncompliance

**THEN** the Agent is assigned the Change Order task (in-app; due in 5 business days), updates the form's document status, and answers "Does the provided Change Order contain sufficient information for approval?"

**WHEN** the answer is No

**THEN** the Agent requests more information from the builder; a revised change order creates a new Change Order task

**WHEN** the answer is Yes AND the form is Accepted

**THEN** the Agent sees the Remaining Grant Funds and enters the Change Order Amount (negative for a reduction) and the requested additional grant funds, and answers "Does the Change Order change the cost of the project by more than 5%?" and "Does the Change Order eliminate an MPR or require an MPR waiver?"

**AND** No to both lets the Agent approve the change order; Yes to either ("Submitting will create a review for concurrence task for the Coordinator.") starts concurrence

**AC 3: The Coordinator and AAO decide on change orders that need management approval**

**GIVEN** the Agent starts concurrence

**THEN** the Coordinator gets the "Change Order Coordinator Concurrence" task with "Do you concur with the Agent's recommendation to approve the change order?":
- Yes, recommend approval: the AAO gets the "Change Order AAO Approval" task
- No, request revisions (reason required): the Agent gets the change order back
- No, reject change order (reason required): the AAO gets the "AAO Change Order Rejection Review" task

**AND** the AAO approves, requests revisions or rejects, with a required reason when not following the Coordinator; the cost and MPR answers are shown to the AAO

**AC 4: The Veteran is contacted when a change order is rejected**

**GIVEN** the AAO rejects a change order

**THEN** the Agent gets the "Change Order Rejection Veteran Contact" task, showing "AAO rejected the change order. Please contact the Veteran to discuss next steps."

**AND** must create "Change Order Rejection Call Notes", which sets Last Veteran Contact, before submitting

**AC 5: An approved change order updates the inspection schedule and funding**

**GIVEN** a change order is approved

**THEN** the Agent gets the "CI Schedule and Supplemental Confirmation" task, showing any revisions noted during concurrence, Grant Funds Available and the Change Order Amount

**AND** answers "Are changes to the compliance inspection schedule required?" (and "Is a new Compliance Inspector required?") and "Is supplemental funding requested?" (with the amount, less than Grant Funds Available and no more than the Change Order Amount)

**WHEN** the Agent submits

**THEN** the builder is notified of the approved change order in-app and by email, and the system creates the tasks that apply: Disbursement Schedule Changes, replacing the CI, Supplemental Grant Funds, and Additional Funds Needed

**AC 6: The Veteran shows other funds when the grant does not cover the cost**

**GIVEN** the selected bid is above the preliminary grant, OR the saved grant is below the total project cost before grant approval, OR the requested supplemental funds are less than the Change Order Amount

**THEN** the Agent gets the "Additional Funds Needed" task (due in 30 business days) to see the shortfall and upload proof of the other funds

**AC 7: The Agent prepares the supplemental grant**

**GIVEN** supplemental funding is requested (PH or AH)

**THEN** the Agent gets the "Supplemental Grant Funds" task; the builder is asked for supporting documents in the portal and by email; the Agent works a supplemental grant plan calculation and updates reimbursement and PBR lines in the disbursement schedule

**AND** the Veteran can request any amount up to what the plan allows once the Change Order Amount is included (LGYSAH-3421), and each approved supplemental grant is stored with its amount, approval date and approver

**AC 8: Supplemental funds are approved, vouchered and funded**

**GIVEN** the supplemental grant task is resolved

**THEN** the Coordinator, AAO and AO approve in turn ("Supplemental Funds Coordinator Concurrence", "Supplemental Funds AAO Concurrence", "Supplemental Funds AO Approval")

**AND** the AO gets the "Create Supplemental Funds Voucher" task ("Review supplemental grant amount and generate voucher."), enters the Supplemental Grant Amount and generates the SF 1034 voucher

**AND** the Agent gets the "Submit Supplemental Funds request to SSD" task, enters the data in SAHSHA Funds Disbursement and records "Date Voucher Submitted" and "Date Funded"; the Agent is notified if Date Funded is still blank 5 days after submission

### Traceability: child tickets to epic ACs

| Ticket | Type | Summary | Epic AC |
|---|---|---|---|
| LGYSAH-3248 | Story | Builder Portal - Project Management: Submit Change Order | AC 1 |
| LGYSAH-3499 | Story | Change Orders: Agent to review change order request | AC 2 |
| LGYSAH-3159 | Story | Change Orders: Coordinator concurrence for change orders that meet criteria | AC 3 |
| LGYSAH-3286 | Story | Change Orders: AAO approval for change orders that meet criteria | AC 3 |
| LGYSAH-3384 | Story | Change Orders: AAO decision on rejection of Change Order Request | AC 3 |
| LGYSAH-3180 | Story | Contact Task: Contact Veteran to Inform Change Order Rejection | AC 4 |
| LGYSAH-3507 | Story | Change Orders: Agent to confirm CI schedule and grant amount | AC 5 |
| LGYSAH-3436 | Story | Cashflow Analysis: Additional Funds | AC 6 |
| LGYSAH-3167 | Story | Supplemental Grant: Agent to request and upload supporting documentation | AC 7 |
| LGYSAH-3503 | Story | Calculation Scenario: Supplemental Funds Amount | AC 7 |
| LGYSAH-3562 | Story | Supplemental Grant: Chain of concurrence | AC 8 |
| LGYSAH-3533 | Story | Supplemental Grant: AO Confirms and Generates Voucher | AC 8 |
| LGYSAH-3568 | Story | Supplemental Grant: Agent submits voucher | AC 8 |
| LGYSAH-8417 | Task | SDocs - Supplemental Grant: Agent submits voucher | AC 8 (build) |
| LGYSAH-3298 | Story | IL Change Orders: Coordinator concurrence | AC 3 (IL variant; see UX.7) |
| LGYSAH-3438 | Story | IL Change Orders: AAO review of Coordinator change order recommendation | AC 3 (IL variant; see UX.7) |
| LGYSAH-3292 | Story | IL Change Orders: Agent to review change order revision request | AC 2 (IL variant; see UX.7) |
| LGYSAH-3561 | Story | IL Change Orders: Agent to review change order request | See UX.7 |
| LGYSAH-3344 | Story | IL Change Orders: VRE Counselor decision on change order request | See UX.7 |
| LGYSAH-3493 | Story | IL Supplemental Grant: Agent to request and upload supporting documentation | See UX.7 |
| LGYSAH-12969 | Task | Defect: 3248 - Agent Change Order task not generated after builder change order | AC 1 (fix) |
| LGYSAH-12968 | Task | Defect: 3248 - expired page on "Download and print 26-1844" | AC 1 (fix) |
| LGYSAH-12644 | Task | Defect: 3248 - unnecessary pages in builder change order process | AC 1 (fix) |
| LGYSAH-12561 | Task | Product Test: Change Order - AH/PH (Builder Submits) | AC 1 to AC 3 (test) |
| LGYSAH-12565 | Task | Product Test: Supplemental Grant Funds | AC 7, AC 8 (test) |

### Open questions for PO review

1. Thresholds: the epic scope sends any cost increase to management, but 3499 sends only changes over 5% (or MPR changes). Which rule is correct?
2. The Veteran's agreement to the change order is in the epic scope but not in any story. Story needed?
3. "Records builder for later reporting (D-20)" has no story. Story needed?
4. 3499 notes the 5% answer might be calculated by the system. Should it be?
5. Supplemental amount: 3507 says less than Grant Funds Available, while 3503 allows up to what the plan allows. Confirm one rule.
6. IL change order stories (3298, 3438, 3292) are linked here and described in UX.7. Keep both links?
