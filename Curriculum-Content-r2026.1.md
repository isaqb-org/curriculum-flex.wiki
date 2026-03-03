# IDEAS FOR FLEX RESTRUCTURING

**General idea: We split FLEX into 2 different 2-day trainings.**

## In Scope "FLEX-SOCIO" (socio-technical training)

- Business Expectation for PRODUCTION (uncover implicit assumptions)
  - requirement
  - Analyzability (for Data-Driven Decision Making, MTTR)
- stakeholder mapping
- team setup (DDD vs. unfix vs. team topologies, Conway's Law)
  - Platform Engineering (for cost-efficiency, compliance, speed)
- value streams
- Communication <-> tech architecture (FLEX training)
- organizational evolution (feedback design, learning & unlearning)


## In Scope FLEX (technical training) r2026.1
https://github.com/isaqb-org/curriculum-flex/milestone/2

- Motivating factors for Modularization 
  - Parnas
- Modularization Practices
- Modularization Technologies
  - Integration Concepts (e.g. UI, logic, data layer, module system)
  - Modul
- Implementation techniques 
  - Analyzability
- Delivery
  - Platform Engineering (for cost-efficiency, compliance, speed)
- Operations
  - observability for incident analysis


## Out of Scope

### expected to be in FOUNDATION
- Modularization basics
- Fallacies of Distributed Computing

### expected to be in DDD
- DDD relation-types (e.g. conformist, Customer-Supplier)
- explain impact of DDD relation-types
- tactical DDD

### expected to be in REQ4ARC
- Architectural Impact of Requirements
- feedback channel for stakeholders: address (implicit) consequences of architecture decisions (e.g. for organisation or processes)



## Next Steps
1. Propose general "split idea" to council -> Mike
2. Contact AlexK+KimD+MichaelM on the SOCIO idea, meet at forum -> Alex
3. Write abstract for "FLEX-SOCIO" (Arbeitstitel)
3. Contact flex-trainers: "Did you update your trainings for r2024.1, yet?" + Intention + "Come to forum" -> Alex
4. Start Github Discussion thread on the restructuring -> Alex

## Outline from Meeting Falk/Mike 2026-03-03

Just a list of topics - not a complete/concrete proposal for new structure.

### Intro

#### Context:

- production
- internet-facing applications
- fast release turnaround

#### Goal: Flexibility to Change The System Later

- modularization to hide decisions, Parnas
- domain-based vs. technical modularization
- bounded contexts

#### Distribution

- terminology: microservices, self-contained systems
- tradeoffs
- multiple teams
- horizontal scalability

### Modularization

- module systems (\"ML vs. Java\")
- interfaces
- opacity
- unit tests on the architecture
- dependency injection
- role of state for coupling
- distribution

### Integration

#### Communication

- RPC vs. messaging
- REST vs. SOAP vs. GraphQL vs. ...
- inter-process communication
- DB
- messaging -\> integration patterns
- event feeds
- message broker

#### Data Management

- CAP issues, transactional integrity, isolation levels, \"ACIDRain\"
- \"NoSQL\" databases and their tradeoffs
- ACID, BASE
- CRDTs
- role of immutability

### Frontend

- micro frontends
- communication mechanisms
- integration

### Deployment

- delivery artifacts / containerization
- reproducibility, infrastructure-as-code
- managing state between deployments

### Service Operation

#### Ops

- high availability
- backpressure / flow control
- platform approaches
- cloud infrastructure -\> CLOUDINFRA

#### Observability

- events, metrics, state
- distributed tracing
- structured events vs. log files
- business vs. technical events
- Service-Level Indicators

### Security?

- delegate to WEBSEC
