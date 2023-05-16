# Advertising: Submit and Process Workflow

Scenario:
As a Licensee,
I want to submit an Advertising request
So that I can advertise my product

Scenario:
As Staff
I want to approval or denial an advertising request
So that I can process all requests

- Actor: Licnesee
- Actor: License Application Portal
- Actor: Staff
1. Licensee start advertising application workflow
2. Licensee attaches necessary documentation
2. Submit application
3. Staff gets notification of new application from LAP
4. Licensee gets notification from LAP when Staff reviews application request
5. Licensee gets notification from LAP when Staff has approved or denied request

```plantuml
@startuml

title Advertising Submission & Processing Workflow

actor Licensee
actor LAP
actor Staff

autonumber

Licensee -> LAP: Start advertising application workflow
activate LAP
LAP -> LAP: Validate Application
LAP --> Licensee: Application Validated

Licensee -> LAP: Attach necessary documentation
LAP -> LAP: Validate Attachments
LAP --> Licensee: Attachments Validated

Licensee -> LAP: Submit application
LAP -> Staff: Notify Staff of new application
activate Staff

Staff -> LAP: Review application request
LAP --> Licensee: Notification of application review

Staff -> LAP: Approve or deny request
LAP --> Licensee: Notification of approval/denial

deactivate LAP
deactivate Staff

@enduml
```
