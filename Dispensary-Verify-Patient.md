# Verify Patient Workflow

- Dispensary: Verify Patient
- Dispensary: Access Patient Records and Verify ID Card
- Actor: Patient
- Actor: LAP
- Actor: "Healthcare Professional" as Pro
1. Visit LAP Patient Directory
1. Read Patient ID from card reader
1. LAP looks up Patient and prints relevant Contact information, address for delivery


```plantuml
@startuml

title "Dispensary Workflow: Verify Patient and Sale Limits

actor Patient
actor LAP
actor "Point of Sale" as POS
actor "Healthcare Professional" as Pro

autonumber

Pro -> POS: Begin Point-of-Sale workflow

Pro -> POS: Read Patient ID from card reader
POS -> LAP: Lookup Patient by ID
LAP -> POS: Return Patient context

POS -> Pro: Print relevant Contact information
POS -> Pro: Print address for delivery

POS -> LAP: Prepare sale for processing
LAP -> POS: Status of sale weight limitations
Pro -> POS: Commit B2C Sale
POS -> LAP: Report B2C Sale

Pro -> Patient: Transfer of material
@enduml
```