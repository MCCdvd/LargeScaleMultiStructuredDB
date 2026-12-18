# Fixes to do after feedback

> **Status:** The project idea is **approved**, with an explicit warning from the professor to address the architectural, modeling, and storytelling gaps below before the final delivery.

## 1. What was wrong before (professor)

- Missing **users** DONE
- Queries too simple (missing aggregations)
    - new query: 5 couples (Supplier-Measurement) that produced more defects during last month (+ avg & stdev) DONE
- UML Class Diagram issues
    - remove pallet -> sample DONE
    - measurement missing type DONE
    - 1..* materials DONE
    - explain batch-pallet TODO in documentation
- Redis
    - avoid slowing down MongoDB with majority policy
    - 3-2-1 policy has 1 of the 3 servers in another city and we must allow mongo to operate with that as one of the servers
    - statistics: last 24H
- Explaing and document data generation
- Weak storytelling

---

## 2. New mockups

| File | Meaning |
|------|---------|
| `docs/actors/actor_customer_login.png` | Customer login → my orders + create order |
| `docs/actors/actor_manager_login.png` | Manager login → aggregations (customer %, supplier QC, live status, trace) |

## What to do (and how does it)


### Data 
- 