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

#### Non-fancitonal requirements
`TODO`

### UML Class Diagram
- Green for the document DB saved data
- Red for the in-memory saved data

### Data Models

#### Document DB Collections
`TODO` "copy" @"Document design.md"

#### In-memory DB Structure
`TODO` "copy" @"Document design.md"

### Distributed DB Design

#### Replicas
`TODO` read/write/volumes

#### Sharding
`TODO`

#### Inter DB Consistency
`TODO`

## Implementation

`TODO` ALL OF IT


## Most Relevant Queries

### Mongo DB Queries
`TODO` write and explain queries

### Redis queries
none?

### Indexes
maybe inside queries