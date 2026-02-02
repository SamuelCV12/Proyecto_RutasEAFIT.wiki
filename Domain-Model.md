# Domain Model
made in draw.io

[ Link to see the model ](https://drive.google.com/file/d/1RccjBEc5HDmVm4A7ETXFCifSHFNlgPW6/view?usp=sharing)

PDF:
[rutasEafit.drawio.pdf](https://github.com/user-attachments/files/25025759/rutasEafit.drawio.pdf)

## Relationships between the classes: 

**1. User ──── Entire_Trip**

   Multiplicity: 1 User ──── 0..* Entire Trips

   Meaning: A user can carry out zero or many entire trips. Each entire trip belongs to exactly one user. This allows tracking which user performed each route search.

**2. Entire_Trip ◆──── Section**

  Multiplicity: 1 Entire Trip ◆──── * Sections

  Meaning: An entire trip is composed of one or more sections (segments). Sections CANNOT exist without the entire trip - if you delete the trip, the sections also disappear. This is a strong whole-part relationship.

**3. Section ──── Stop (origin)**

  Multiplicity: * Sections ──── 1 Stop

  Meaning: Each section has exactly one origin stop (where the student boards the bus or starts walking). A stop can be the origin of many different sections.

**4. Section ──── Stop (destination)**

  Multiplicity: * Sections ──── 1 Stop

  Meaning: Each section has exactly one destination stop (where the student gets off the bus or finishes walking). A stop can be the destination of many different sections.

**5. Section ──── Bus_Route**

  Multiplicity: * Sections ──── 0..1 Bus Route

 Meaning: A section can use zero or one bus route. It uses 0 when the section is of type "transfer" or "walk", and uses 1 when it's of type "bus". A bus route can be used by many different sections.

**6. Bus_Route ──── Bus_Fare**

  Multiplicity: 1 Bus Route ──── 1 Fare

  Meaning: Each bus route has one associated fare. A fare can be used by many bus routes. 

**7. Bus ──── Stop_Schedule**

  Multiplicity: 1 Bus ──── 0..* Stop Schedules

  Meaning: A physical bus can have multiple stop schedules (representing all the services that bus performs). Each stop schedule is associated with exactly one bus.

**8. Stop_Schedule ──── Stop**

  Multiplicity: 0..* Schedules ──── 1 Stop

  Meaning: Each stop schedule is associated with exactly one specific stop (indicates what time the bus passes through THAT stop). A stop can have multiple schedules (different buses passing at different times).

**9. Entire_Trip ──── University**

  Multiplicity: * Entire Trips ──── 1 University

  Meaning: Each entire trip has exactly one university as its final destination. The university can be the destination of many entire trips. 

