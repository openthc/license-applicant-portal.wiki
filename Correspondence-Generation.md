# Correspondence Generation Workflow


```plantuml
@startuml

title "Correspondence Generation Workflow"

actor Licensee
actor LAP
actor Staff

autonumber

Staff -> LAP: Generate Correspondence from template
Staff -> LAP: Send Correspondence
LAP --> Licensee: Recieve Case Correspondence
Licensee -> LAP: Respond to Correspondence
LAP -> LAP: Link response to Object (Case, Application, Complaint, etc.)
LAP -> Staff: Notification of new Correspondence Response

deactivate LAP
deactivate Staff

@enduml
```
