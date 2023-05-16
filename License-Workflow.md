# License Workflow

Scenario:
As a public user
I want to Create a Contact
So I can apply for a License

```plantuml
@startuml

title License Application Workflow

actor "License Applicant" as Applicant
actor "License Application Portal (LAP)" as LAP
actor "LAP Staff" as Staff
actor "Background check provider" as Provider
actor "NIC Payment gateway" as Gateway

autonumber

Applicant -> LAP: Create Contact
activate LAP
LAP -> LAP: Validate Contact
LAP --> Applicant: Contact Created

Applicant -> LAP: Initiate License Application workflow
LAP -> Staff: Notify LAP Staff
activate Staff
Staff --> LAP: Notification received

Applicant -> LAP: Upload document attachments
LAP -> LAP: Validate Attachments
LAP --> Applicant: Attachments Validated

Applicant -> LAP: Submit to Background check
LAP -> Provider: Request Background Check
Provider --> LAP: Background Check Status
LAP -> Staff: License Application updated
LAP -> Applicant: License Application updated
Applicant -> LAP: Pay Fees
LAP --> Gateway: Authorize Payment
Gateway -> LAP: Payment status
LAP -> Staff: License Application updated
LAP -> Applicant: License Application updated


@enduml
```