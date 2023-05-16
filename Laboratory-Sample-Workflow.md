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