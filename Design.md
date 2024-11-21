# Design

## Design Patterns used:
1. Iterator Pattern was used for file handling as it allows the system to handle multiple zip file submissions by iterating through a collection of submissions.

2. Observer pattern was used to allow the PDF reporter module to be notified when evaluations are completed so that the report is updated with feedback after each evaluation. This allows the system to be event-driven. 

3. Strategy Pattern was used to allow different strategies for evaluation like checking naming conventions, syntax checks, inheritance checks, etc. Each evaluation method is encapsulated in its own class that implements the interface.

## Conformance to SOLID:
Single Responsibility - Each class and interface has a clear, distinct responsibility . i.e File Handler, PDF Reporter.

Open/Close - New evaluation strategies can be added without changing the existing code by creating a new class that extends the interface.

Liskov Substitution - Strategies can be substituted without breaking the system.

Interface Segregation - Multiple focused interfaces for each use case that allows for flexible implementations.

Dependency Inversion - Modules depend on interfaces rather than concrete classes.

## Class Diagram:
![projectClassDiagram](https://github.com/user-attachments/assets/d02e9577-2dbe-481e-9adc-337525c21d1c)


