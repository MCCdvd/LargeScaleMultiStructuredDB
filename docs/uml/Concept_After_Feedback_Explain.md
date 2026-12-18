# Concept after feedback (simple)

**Yes — the UML is fixed** in `Farhan.mmd` / `Farhan.png`.

This note + visuals explain the concept clearly.

---

## 1. What was wrong before (professor)

- Too many **create** actions (machines write)
- Missing real **login users**
- Queries too simple
- Quality not clearly a **time series**

---

## 2. Fixed concept (one sentence)

**Machines write live data. Customer and Manager log in to read, track, and analyze.**

---

## 3. Picture to remember

See: `concept_after_feedback_flow.png`

```text
Customer (login) ──┐
                   ├──> Application ──> Mongo (history) + Redis (live)
Manager (login)  ──┘         ^
                             │
              Production/QC machines write data
```

UML Farhan connects:
- Users → Orders / Pallets
- Product → Batch → Pallet
- Measurement (rules) → Sample (timestamp + value = time series)
- Machine records Sample

---

## 4. New mockups

| File | Meaning |
|------|---------|
| `docs/actors/actor_customer_login.png` | Customer login → my orders + my OK% analytics + create order |
| `docs/actors/actor_manager_login.png` | Manager login → aggregations (customer %, supplier QC, live status, trace) |

---

## 5. How this matches Farhan UML

| UML class | In the app |
|-----------|------------|
| User / Customer / Manager | Login screens |
| Order | Customer order list + status |
| Pallet | Manager analysis + trace |
| Measurement | Limits / samplePercentage |
| Sample | Many values over time (chart data) |
| Machine | Who recorded the sample |

---

## 6. Say this to the professor

“We fixed the model. UML Farhan has Customer and Manager as login users. Machines still generate high-speed data, but the application is used by people. Samples are a time series under measurement rules. Customer sees order status and personal quality analytics. Manager runs company aggregations. Redis keeps live KPIs; Mongo keeps history.”

---

## 7. Still TODO later (honest)

- Stronger query definitions (more aggregation detail)
- Redis justification slide rewritten in your own words
- Storytelling intro slides (process → data → app → UML)
