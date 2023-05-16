# Lab Portal Sample Workflow 

Scenario:
As a Licensee
I want to submit material for required testing

Scenario:
As a Laboratory
I want to be able to submit testing results and COAs
So that I can report required laboratory findings

```plantuml
@startuml

title Laboratory Testing Process Sequence Diagram

actor Licensee
actor LAP
actor "Lab Portal"
actor Laboratory

autonumber

Licensee -> Laboratory: Transfer Cannabis Material
Laboratory -> "Lab Portal": Perform Required Testing
Laboratory -> "Lab Portal": Submit Results
' "Lab Portal" -> Licensee: Results Submitted
Laboratory -> "Lab Portal": Attach COA to Results
Laboratory -> "Lab Portal": Commit Report
"Lab Portal" -> LAP: Report Committed

@enduml
```

# Lab Results

- Provide an example of reporting that will allow Staff to track/monitor the progress of laboratory findings for Licensee specific sample.

- Actor: Licensee
- Actor: Lab Portal
- Actor: Laboratory
1. Licensee transfers Cannabis material to Laboratory
1. Laboratory performs required testing
1. Laboratory submits results
1. Laboratory attaches Certificate of Analysis (COA) to results
1. Laboratory commits report

```plantuml
@startuml

title "Workflow: Reporting Lab Results"

actor Licensee
actor LAP
actor Laboratory as Lab

Licensee -> Lab: Transfer cannabis material to testing facility
Lab -> Lab: Perform required testing
Lab -> LAP: Submit testing results
Lab -> LAP: Attach Certificate of Analysis (COA) to result
Lab -> LAP: Commit Report

LAP --> Licensee: Notification of new Lab Report

@enduml
```
