# Submit a Complaint


- Submit a complaint
- Actor: Public Actor as Public
- Actor: Enforcement
1. Public actor fills out complaint form
2. Submits form
3. LAP send complaint submission confirmation
4. LAP send New Complaint notification to Enforcement

```plantuml
@startuml

title "" 
actor "Public Actor" as Public
actor LAP
actor Enforcement

autonumber

Public -> LAP: Fill out Complaint form
Public -> LAP: Submit complaint form
activate LAP
LAP --> Public: Complaint submission confirmation
LAP --> Enforcement: Notify Enforcement of new complaint

deactivate LAP
deactivate Enforcement

@enduml
```
