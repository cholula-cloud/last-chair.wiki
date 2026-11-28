# The Economy

Running a small ski hill is a tightrope between **ticket volume**, **guest satisfaction**, **base venue spending**, and **fixed daily overhead**.

---

## Starting Cash

| Mountain | Act | Starting Cash |
|---|---|---|
| **Dutch Hill** (VT) | Act I | $12,000 |
| **Mount Tom** (MA) | Act II | $25,000 |
| **Maple Valley** (VT) | Act II | $35,000 |

*Tip: Carrying a strong Winter Score (60+ or 80+) into Act II earns a **+10% or +20% Town Match** bonus on your next hill's starting cash.*

---

## Revenue: Tickets & Venues

### 1. Lift Tickets
You choose one of three fare presets each night for the next day:

| Preset | Ticket Price | Demand & Value Notes |
|---|---|---|
| **Cheap** | $35 | Draws more budget skiers; easy to beat expectations |
| **Balanced** | $48 | Default baseline; matches a typical hill at starting reputation (40) |
| **Expensive** | $62 | Higher upside per skier, but hurts arrivals and value score unless hill value is high |

**How ticket cash settles:**
- **At arrival (intraday):** 50% of the ticket price posts to your cash immediately as each public skier arrives.
- **At 4:00 PM close:** The remaining satisfaction-linked portion settles based on the day's **Satisfaction (0–100)**:
  $$\text{Total Ticket Revenue} = \text{Arrivals} \times \text{Fare} \times \left(0.5 + 0.7 \times \frac{\text{Satisfaction}}{100}\right)$$
  At 100% satisfaction, you earn **1.2×** the ticket price per skier; at 0% satisfaction, you earn **0.5×**.
- **Special groups:** School bus pupils pay a flat **$25**; Ski Club bus guests receive a **$10** discount.

### 2. Base Venues, Services & Activities
Buildings generate revenue when guests visit them during the day (plus mood and Hill Value bonuses). Attaching an eligible building to a **Lodge annex pad** grants a **+5% revenue bonus**. (Marco Russo also boosts all venue revenue by **+10%**.)

| Asset | Unlocks | Build Cost | Daily Upkeep | Revenue / Use | Effects |
|---|---|---|---|---|---|
| **Warming Hut** | Tier 1 | $350 (1 free at start) | $0 | $2 | 12 seats, +0.05 arrival mood |
| **Café** | Tier 1 | $1,200 | $40 | $9 | 12 seats, +0.04 mood, +$3 hill value, +1 arrival |
| **Ski Shop** | Tier 1 | $900 | $25 | $5 | Base retail |
| **Ticket Booth** | Tier 1 | $400 | $8 | — | +0.015 arrival mood |
| **Rental Shop** | Tier 2 | $1,000 | $20 | $12 | 6 seats, +$1 hill value |
| **Ski School Desk** | Tier 2 | $1,400 | $25 | $18 | 8 seats, +$2 hill value |
| **Patrol Hut** | Tier 2 | $1,600 | $20 | — | +0.02 mood, +$2 hill value |
| **Maintenance Garage** | Tier 2 | $2,200 | $35 | — | Required for full groom at Tier 2+, +$1 hill value |
| **Snow Gun** | Tier 2 | $250 | $60 | — | Overnight snowmaking on slope |
| **Tubing Hill** | Tier 2 | $2,800 | $35 | $12 | ~22% of guests ride; +0.03 mood, +$4 hill value |
| **Waffle Haus** | Tier 3 | $3,200 | $45 | $11 | 16 seats, +0.045 mood, +$4 hill value |
| **Ice Rink** | Tier 3 | $4,500 | $80 | $9 | ~18% of guests skate; +0.04 mood, +$5 hill value |
| **Après Bar** | Tier 3 | $6,200 | $55 | $14 | 24 seats, +0.05 mood, +$6 hill value |
| **Decor** (Fire pit, Lights, Benches, etc.) | Tier 2 | $120–$450 | $1–$5 | — | +0.008 to +0.02 arrival mood |

* **Winter Carnival Bonus:** If you have both a **Tubing Hill** and an **Ice Rink** on a **Saturday**, you earn an extra `$120 + 1.5 × arrivals` split between them.

---

## Daily Costs

All construction (lifts, trails, buildings, lodge upgrades) is paid **100% upfront**. Daily operating costs settle at close:

| Cost Line | Amount | Modifiers |
|---|---|---|
| **Fixed Daily Cost** | **$1,095 / day** | +**$550** during Holiday Weeks; -$50 with *Volunteer Ski Patrol*; +$80 with Marco Russo |
| **Lift Operations** | **$180 / day** (Surface)<br>**$185 / day** (Double Chair) | Per open lift; -$40 per surface lift with *Surface Lift Tune*; -15% total with Riley Otis |
| **Upkeep** | **$60** base + asset/gun upkeeps | Sum of all placed buildings, decor, and snow guns |
| **Overnight Snow** | **$0** (Minimal) / **$150** (Mid) / **$350** (High) | *Groomer Overhaul* reduces Mid to **$120** and High to **$300** (with garage) |
| **Loan Interest** | **8% / day** of principal | **7% / day** with Tom Keene |

---

## Winter Bank Loan & Bankruptcy

- **Emergency Loan:** If your projected morning cash after overnight snow costs drops below **$0**, the bank offers a **$10,000** loan (once per winter) at **8% daily interest** (7% with Tom Keene).
- **Repayment:** At night, once your morning cash covers the loan payoff plus a **$2,000 reserve**, you can repay the loan.
- **Bankruptcy:** Starting **3 consecutive mornings** in debt ends the winter in bankruptcy.
- **Winning:** Finish the final operating day with **Liquid Net Worth ≥ $0** (`cash − unpaid loan − payables`).
