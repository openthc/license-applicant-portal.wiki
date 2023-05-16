Scenario: 
As an Applicant
I want to Appeal by License Application
So that I can have a license to do business

- Actor: "License Applicant" as Applicant
- Actor: LAP
- Actor: Staff
- Appeal Request
1. Applicant commits License Applicant
2. Staff denies application
3. Applicant begins License Appeal workflow
4. Applicant attaches relevant documentation
5. Applicant submits License Appeal
2. LAP links Appeal to License application record
1. Staff is notified an Appeal Request has been received
3. Staff documents scheduling of hearing
4. Staff adds relevant Notes
5. Staff attaches relevant documentation
6. Staff generates response Correspondence in LAP from a template
7. Staff closes the Appeal request
8. Applicant recieves Staff response from template
9. Applicant recieves notice of Appeal closure

```plantuml
@startuml

title "License Applicant Appeal Workflow"

actor "License Applicant" as Applicant
actor LAP
actor Staff

autonumber

Applicant -> LAP: Commit License Application
Staff -> LAP: Deny application

Applicant -> LAP: Begin License Appeal workflow
LAP -> LAP: Link Appeal to License application record

Applicant -> LAP: Attach relevant documentation

Applicant -> LAP: Submit License Appeal
LAP -> LAP: Process Appeal Submission
LAP --> Applicant: Notification: Appeal Submitted
LAP --> Staff: Notification: New Appeal Submitted

Staff -> LAP: Document scheduling of hearing

Staff -> LAP: Add relevant Notes

Staff -> LAP: Attach relevant documentation

Staff -> LAP: Generate response Correspondence from template

Staff -> LAP: Close Appeal request: Approve/Deny

LAP --> Applicant: Staff response from template
LAP --> Applicant: Notice of Appeal closure

deactivate LAP
deactivate Staff

@enduml
```