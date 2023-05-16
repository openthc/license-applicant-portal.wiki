# Medical Diagnosis

- Medical Diagnosis
- Actor: Patient
- Actor: LAP
- Actor: "Healthcare Professional" as Pro
1. Healthcare Professional documents diagnosis, chronic conditions & qualifying medical conditions
1. Links documentation to a patient record/Medical Program

```plantuml
@startuml

title "Healthcare Workflow: Medical Diagnosis"

actor Patient
actor LAP
actor "Healthcare Professional" as Pro

autonumber

Pro -> Patient: Perform consultation
Pro -> Pro: Documents diagnosis, chronic conditions,\nand qualifying medical conditions
Pro -> Patient: Deliver diagnosis
Pro -> LAP: Documents attached to medical program patient record
LAP -> Patient: Notification of new patient attachments

@enduml
```
