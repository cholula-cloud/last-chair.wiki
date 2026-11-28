# Queues and Satisfaction

Your **Satisfaction (0–100)** score drives both **same-day ticket revenue** and **long-term Reputation**.

---

## Guest Personas

Four types of skiers visit your hill, in different mixes on weekdays, weekends, and holidays:

| Persona | Weekday / Weekend / Holiday Mix | Max Trail | Preferred | Runs Wanted | Ski Time | Sensitivity |
|---|---|---|---|---|---|---|
| **First-timer** | 48% / 30% / 25% | Green | Green | 4–8 | 14 min | Queue 1.2×, Snow 1.0×, Value 0.8× |
| **Regular** | 34% / 45% / 35% | Black | Blue | 9–13 | 8 min | Queue 1.5×, Snow 1.1×, Value 1.3× |
| **Family Pack** | 12% / 17% / 30% | Blue | Green | 5–8 | 13 min | Queue 1.4×, Snow 0.9×, Value 1.0× |
| **Race Kid** | 6% / 8% / 10% | Black | Black | 9–13 | 7 min | Queue 1.0×, Snow 1.4×, Value 0.9× |

---

## How Satisfaction Is Calculated

Every guest starts at a baseline of **70 points**, adjusted by 5 terms:

1. **Arrival Mood:** Warmth of the base (Warming hut, Café, Ticket booth, Decor, Weekend Live Music, Elena Vargas) minus warm-week penalties.
2. **Lift Queues:** Waiting up to **5 minutes per ride is free**. Beyond 5 minutes, satisfaction drops (capped at **-35 points**). Long lines can also make guests **balk** (duck into a café/warming hut or leave early).
3. **Snow Quality:** Guests expect **0.55** snow quality (+0.05 with Amira Chen). Better snow adds points; thin/icy snow deducts points (reduced 15% with *Trailside Patrol Aid*).
4. **Ticket Value (Hill Value vs. Fare):**
   - A baseline day at Dutch Hill is worth **$45** + snow quality bonus/penalty + **venues** (+$3 Café, etc.) + runs completed − excess wait time.
   - If `Hill Value > Fare`, guests feel like they got a deal (up to **+10 pts**); if `Fare > Hill Value`, they feel overcharged (down to **-20 pts**).
5. **Runs Completed:** Hitting 60% of their target runs is neutral; hitting their full target adds **+5 pts**, while getting 0 runs costs **-8 pts**.

---

## Reputation & Demand

- Hills start at **40 Reputation** (0–100).
- Each night, Reputation blends toward today's Satisfaction:
  $$\text{Next Reputation} = 0.85 \times \text{Reputation} + 0.15 \times \text{Satisfaction}$$
  *(Plus +0.5/night with Juniper Hale, +2 on Sundays with Route 100 Trail Sign, and +2 on Story Beat nights.)*
- Higher Reputation raises what skiers **expect a day on your hill to be worth** (`+$0.60` per point above 50), letting you charge **Balanced ($48)** or **Expensive ($62)** fares without losing arrivals!
