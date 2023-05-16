# Public Product Registry Search

- License Search
1. Enter landing page
1. Type search parameters
  - Advanced Search
    - name
    - license type,
    - related license 
    - any related discipline
1. Click submit
- sample of a product catalog/listing of registered products available for sale in VT

```plantuml
@startuml

title "Workflow: Public Product Registry Search"

actor "Public User" as Public
database "LAP Product Registry" as LAP

Public -> LAP: Begin Search workflow
Public -> LAP: Enter search parmeters
Public --> LAP: Enable Advanced search
Public -> LAP: Submit search
LAP -> Public: Print and return search results

@enduml
```
