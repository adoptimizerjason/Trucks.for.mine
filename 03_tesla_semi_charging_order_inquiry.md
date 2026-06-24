# Step 3 — Tesla Semi Charging for Business — Order/Inquiry

## Where to go

**Primary order form:** [tesla.com/semi-charger-for-business/get](https://www.tesla.com/semi-charger-for-business/get)

Tesla's flow:
1. You submit the form (minimum order = **2 charging posts per site**)
2. Tesla assigns a **Design Engineer** who works with your chosen electrical installer
3. Tesla provides equipment specs, single-line diagram, footprint, and clearance requirements
4. You (or your contractor) handle utility coordination, permits, and construction
5. Tesla portal handles activation, monitoring, and (for revenue sites) the **$0.08/kWh** transaction fee

**Backup contact paths:**
- General fleet/business contact: [tesla.com/contactus](https://www.tesla.com/contactus) → select "Fleet" → "Charging"
- Commercial host program (Supercharger side, useful for context): [tesla.com/support/charging/commercial](https://www.tesla.com/support/charging/commercial)

---

## What the order form will ask for (prep these in advance)

| Field | Site A (NV) | Site B (CA) |
|---|---|---|
| Legal business name | [your entity] | [your entity] |
| Contact (name, phone, email) | | |
| Site address | 8380 NV-159, Las Vegas, NV 89135 *(verify)* | 32101 Whisler Rd, McFarland, CA 93250 |
| APN | (TBD — Clark County Assessor) | 060-251-25-00-1 |
| Site type | Public/route or private depot? | Public/route or private depot? |
| Number of posts | Megacharger: 2 min / Basecharger: 1 min | Megacharger: 2 min / Basecharger: 1 min |
| Product mix | Megacharger + Basecharger combo? | Megacharger + Basecharger combo? |
| Property ownership | Owned / leased / under contract | Owned / leased / under contract |
| Existing electrical service | 480V 3-phase, [amps], primary available? | 480V 3-phase, [amps], primary available? |
| Utility | NV Energy | PG&E |
| Target install date | | |
| Revenue-generating (public)? | Yes/No → triggers $0.08/kWh fee | Yes/No |

---

## Recommended initial order (per site)

### Site A — Las Vegas (defer Megacharger until utility upgrade confirmed)
- **2× Basechargers** (125 kW each) → start depot/overnight ops
- Total hardware: ~$80,000
- Reserve a Megacharger order pending NV Energy will-serve outcome

### Site B — McFarland (move on full stack if PG&E EV Fleet accepts you)
- **2× Megacharger posts** ($188,000 hardware) — qualify for utility make-ready
- **2× Basechargers** ($80,000 hardware) — overnight depot
- Total hardware: ~$268,000

---

## Draft cover email to Tesla (if no response from web form within 5 business days)

**Subject:** Semi Charging for Business — multi-site inquiry (NV + CA)

Hello Tesla Semi Charging team,

I submitted the order interest form on [date] and wanted to provide additional context for a multi-site rollout:

- **Site 1:** Las Vegas, NV (NV Energy territory) — beginning with **2× Basechargers**; Megacharger pending utility upgrade study
- **Site 2:** McFarland, CA (PG&E territory, Kern EV Blueprint shovel-ready site) — interested in a **Megacharger + Basecharger combo**, eligible for PG&E EV Fleet make-ready

I would like to be assigned a Tesla Design Engineer for both sites so we can produce single-line diagrams in parallel with utility will-serve requests.

Total initial Tesla equipment interest:
- Site 1: 2× Basechargers (~$80k hardware)
- Site 2: 2× Megacharger posts + 2× Basechargers (~$268k hardware)
- Expansion potential at both sites within 24 months

My anticipated Tesla Semi fleet size and operational plan can be shared under NDA.

[Your name] | [Phone] | [Email]
[Company]

---

## Two-track timeline (run in parallel)

```mermaid
graph LR
    A[Submit Tesla order form] --> B[Tesla assigns Design Engineer]
    B --> C[Tesla single-line diagram + site requirements]
    D[NV Energy + PG&E will-serve requests] --> E[Utility load study]
    E --> F[Make-ready scope + cost]
    C --> G[Permit applications<br/>Clark Co + McFarland]
    F --> G
    G --> H[Construction]
    H --> I[Tesla commissioning]
```

Both tracks (Tesla + utilities) should start the **same week** — utility studies are usually the long pole (8–16 weeks for a will-serve letter on MW-class loads).
