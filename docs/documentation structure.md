# Documentation structure

## Introduction
What we want to model

### Data generation
`TODO` @Davide explains reasons and formulas

## Design

### Actors
- Unregistered Customer: can only login or sign up
- Registered Customer: can make orders and abort(?) orders (if not started yet)
- Administrator: can approve Custemer sign up and palltes

### Mockups

#### Unregisterd Customer
- can only sign in or log in

#### Registered Customer
- make orders
- see their orders status
- see their orders statistics

#### Manager
- see statistics
- accept pallets
- accept customers

### Requirements

#### Functional requirements
- New clients can ask for sign up
- Client can order cans
- Trace materials used to product sold
- Real-time production data acquisition
- Quality control evaluation
`TODO` check with My-Adiba Documentation @Farhan

#### Non-fancitonal requirements
`TODO` @Farhan

### UML Class Diagram
- Green for the document DB saved data
- Red for the in-memory saved data

### Data Models

#### Document DB Collections
`TODO` "copy" @"Document design.md" @Farhan

#### In-memory DB Structure
`TODO` "copy" @"Document design.md" @Emilio

### Distributed DB Design

#### Replicas
`TODO` read/write/volumes @Davide

#### Sharding
`TODO` @davide

#### Inter DB Consistency
`TODO` @Emilio

## Implementation
`TODO` ALL OF IT @Emilio


## Most Relevant Queries

### Mongo DB Queries
`TODO` write and explain queries @Farhan

### Redis queries
none?

### Indexes
maybe inside queries