# Patient Application and Renewal

DMV Records Request (VG-116)
https://dmv.vermont.gov/forms?field_doc_category_target_id=130

- Patient Application and Renewal
- Applicant/Registry ID card holder application or renewal submission.

- Actor: Patient
- Actor: LAP
- Actor: Staff
- Actor: "Background check provider" as Provider
- Actor: "Payment Gateway" as Gateway
1. Patient begins application draft to LAP
2. Patient enters Demographic information to LAP
3. Patient submits to Background check to LAP
4. LAP requests background check from Provider
4. Provider returns Background Check results to LAP
5. Patient attaches Photo to LAP
6. Patient attaches required documentation to LAP
  - Proof of Guardianship;
  - POA; (Plan of Action?)
  - Psychotherapy Attestation [PTSD only)
  - Staff Application review:
4. Patient submits Payment to Gateway
1. Staff receives notification of a new submission from LAP
1. Staff performs DMV validation of VT residency
1. Staff records DMV validation to LAP
1. Staff Request additional information to LAP
1. Patient recieves notification of additional information from LAP
1. Patient responds to additional information request
1. LAP links response to Patient application
1. Staff marks application for Approval/Denial
1. LAP issues unique Patient ID
1. Patient recieves application status update from LAP


```plantuml
@startuml

title "Patient Application and Renewal Workflow"

actor Patient
actor LAP
actor Staff
actor "Background check provider" as Provider
actor "Payment Gateway" as Gateway
actor "VT DMV" as DMV

autonumber

Patient -> LAP: Begin application draft

Patient -> LAP: Enter Demographic information

Patient -> LAP: Submit to Background check
LAP -> Provider: Request Background check
activate Provider
Provider --> LAP: Background check results

Patient -> LAP: Attach Photo

Patient -> LAP: Attach required documentation

Patient -> LAP: Submit Payment
LAP -> Gateway: Process Payment
Gateway -> LAP: Payment status
LAP -> Patient: Payment result

Patient -> LAP: Submit Patient Application

LAP -> Staff: Notification of new Patient Application

LAP -> Staff: Request DMV validation of VT residency
LAP -> DMV: Begin DMV Record Request (VG-116)
DMV -> Staff: Respond to DMV Record Request (VG-116)
Staff -> LAP: Record DMV validation

Staff -> LAP: Request additional information

LAP --> Patient: Notification of additional information request

Patient -> LAP: Respond to additional information request
LAP -> LAP: Link response to Patient application

Staff -> LAP: Mark application for Approval/Denial

LAP -> LAP: Issue unique Patient ID

LAP --> Patient: Application status update

deactivate LAP
deactivate Staff
deactivate Provider
deactivate Gateway

@enduml
````