# Enforcement Case Workflow

- Enforcement Case:

- Actor: Licensee
- Actor: LAP
- Actor: Enforcement
1. Add a new case
2. Identify type of case (EX: Initial Inspection; Renewal Inspection, etc.)
3. Required steps by case type
4. Notes
5. Upload/attach associated documentation
6. Schedule and track inspection (by type)
- Payments
- Respond to Payment Plan Request
- Track Payment Plan
- Levy Penelty
7. Correspondence Generation
8. Case Closure

```plantuml
@startuml

title "Enforcement Case Workflow"

actor Licensee
actor LAP
actor Enforcement
actor "Payment Gateway" as Gateway

autonumber

Enforcement --> LAP: Action on Complaint

Enforcement -> LAP: Identify type of case


Enforcement -> LAP: Workflow for specific required steps defined by case type

Enforcement -> LAP: Commit new case
LAP --> Licensee: Notification of new Case against linked License

Enforcement -> LAP: Add notes
LAP --> Licensee: Notification of new Notes on Case

Enforcement -> LAP: Upload/attach associated documentation
LAP --> Licensee: Notification of new attachments on Case

Enforcement -> LAP: Schedule and track inspection
LAP --> Licensee: Notification of new Schedule on Case

Enforcement -> LAP: Levy Penalty on Case
LAP --> Licensee: Notification of new Penalty on Case

Licensee -> LAP: Request Payment Plan Schedule
LAP --> Enforcement: Notification of New Payment Plan Schedule Request

Enforcement -> LAP: Payment plan response
LAP --> Licensee: Notification of New Payment plan response on Case

Licensee -> LAP: Process payment for Penalty
LAP -> Gateway: Process payment
Gateway -> LAP: Payment status
LAP --> Licensee: Payment processed
LAP --> Licensee: Forward receipt to email
LAP -> LAP: Update payment plan status
LAP -> Enforcement: Notification of Penelty processed
Enforcement -> LAP: Track and Inspect Payment Plan

Enforcement -> LAP: Generate Correspondence
LAP --> Licensee: Recieve Case Correspondence

Enforcement -> LAP: Close case
LAP --> Licensee: Notification of case closure
LAP --> Enforcement: Notification of case closure

deactivate LAP
deactivate Enforcement

@enduml

```
