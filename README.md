# EPA Section 608 & AIM Act Quick Reference (2027)

Open-source, plain-text quick reference tables for U.S. HVAC apprentices, students, and service technicians preparing for the **2027 EPA Section 608 certification exam** and field refrigerant compliance under **40 CFR Part 82, Subpart F** and **40 CFR Part 84** (AIM Act).

> **Free Online Practice & Printable Tools (No Sign-Up, No Download):**
> - **100 Free Section 608 Practice Questions (Core, Type I, II, III & Universal 100):** [epa608practicetest.app](https://epa608practicetest.app/)
> - **Free Printable 1-Page Cheat Sheet & PDF:** [epa608practicetest.app/epa-608-cheat-sheet/](https://epa608practicetest.app/epa-608-cheat-sheet/)
> - **Free 2027 A2L Refrigerant & AIM Act Quiz (18 Questions):** [epa608practicetest.app/a2l-refrigerant-quiz/](https://epa608practicetest.app/a2l-refrigerant-quiz/)
> - **Complete 2027 Study Guide & 7-Day Study Plan:** [epa608practicetest.app/epa-608-study-guide/](https://epa608practicetest.app/epa-608-study-guide/)

---

## What Changed for 2027

- **Updated Section 608 exam bank:** EPA launched its first major Section 608 exam bank update since 2018 on **August 28, 2026**, expanding coverage of low-GWP refrigerants, **A2L** lower-flammability refrigerants (`R-32`, `R-454B`, `R-1234yf`), and **A3** hydrocarbons (`R-290`). The 2018 exam bank is retired by **January 1, 2027**.
- **Exam format & existing cards unchanged:** Four sections (Core, Type I, Type II, Type III), **25 questions per section**, **70% (18 of 25)** passing score on closed-book proctored exams (mail-in Type I requires **84%** and cannot count toward Universal). Previously earned Section 608 certifications remain valid without recertification, and previously passed section scores carry over.
- **AIM Act (40 CFR Part 84) compliance dates:**
  - **January 1, 2026:** Leak repair rules (`40 CFR 84.106`) apply to covered appliances holding **15 lb or more** of HFC refrigerant or substitutes with GWP > 53 (residential and light-commercial AC/heat pumps excluded).
  - **January 1, 2027:** Automatic Leak Detection (ALD) systems (`40 CFR 84.108`) are required for commercial and industrial process refrigeration systems holding **1,500 lb or more** of HFCs (or GWP > 53 substitutes) installed between January 1, 2017 and December 31, 2025 (units installed on or after January 1, 2026 must install ALD within 30 days of installation).

---

## 1. Required Evacuation Levels (`40 CFR 82.156(a)` Table 1)

Recovery equipment manufacture cutoff date: **November 15, 1993**. Machine-readable CSV: [`data/evacuation-levels-40cfr82-156.csv`](data/evacuation-levels-40cfr82-156.csv).

| Appliance Type & Full Charge | Recovery Equipment Made Before Nov 15, 1993 | Recovery Equipment Made On/After Nov 15, 1993 |
|---|---|---|
| Very high-pressure appliance (`R-13`, `R-23`, `R-508B`) | `0 inches Hg vacuum` | `0 inches Hg vacuum` |
| High-pressure (`< 200 lb`: `R-22`, `R-410A`, `R-407C`) | `0 inches Hg vacuum` | `0 inches Hg vacuum` |
| High-pressure (`>= 200 lb`) | `4 inches Hg vacuum` | `10 inches Hg vacuum` |
| Medium-pressure (`< 200 lb`: `R-134a`, `R-12`) | `4 inches Hg vacuum` | `10 inches Hg vacuum` |
| Medium-pressure (`>= 200 lb`) | `4 inches Hg vacuum` | `15 inches Hg vacuum` |
| Low-pressure chiller (`R-123`, `R-11`, any charge) | `25 mm Hg absolute` | `25 mm Hg absolute` |

- **Non-major repairs (`40 CFR 82.156(a)(1)`):** Evacuate medium-, high-, and very high-pressure systems (or pressurize low-pressure systems) to no higher than **0 psig** before opening.
- **Oil changes (`40 CFR 82.156(a)(1)(iii)`):** Evacuate or pressurize to no higher than **5 psig**.
- **Major repair definition (`40 CFR 82.152`):** Removing a compressor, condenser, evaporator, or auxiliary heat exchange coil, or uncovering an opening larger than **4 sq in** of flow area for more than **15 minutes**.

---

## 2. Small Appliances — Type I (`40 CFR 82.156(b)`)

Factory-manufactured, charged, and hermetically sealed with **5 lb or less** of refrigerant.

| Equipment Date & Compressor Status | Required Recovery % | Alternative Vacuum |
|---|---|---|
| Recovery unit made before Nov 15, 1993 | **80%** | `4 inches Hg vacuum` |
| Recovery unit made on/after Nov 15, 1993 (compressor working) | **90%** | `4 inches Hg vacuum` |
| Recovery unit made on/after Nov 15, 1993 (compressor not working) | **80%** | `4 inches Hg vacuum` |

- **Passive (system-dependent) recovery cap (`40 CFR 82.156(e)`):** Maximum **15 lb** full charge unless permanently attached as a pump-out unit.
- **Exempt substitutes (`40 CFR 82.154(a)(1)`):** `R-290` (propane) and `R-600a` (isobutane) in household refrigerators and freezers.
- **Final processor disposal (`40 CFR 82.155(b)-(c)`):** Recover remaining refrigerant or keep signed recovery statements for **3 years**.

---

## 3. Annual Leak Repair Trigger Rates (`40 CFR 82.157` & `40 CFR 84.106`)

Machine-readable CSV: [`data/leak-repair-rates-2026-2027.csv`](data/leak-repair-rates-2026-2027.csv).

| Equipment Category | Annual Leak Rate Trigger | Repair Deadline | Charge Thresholds |
|---|---|---|---|
| Industrial process refrigeration | **30%** | 30 days (120 days w/ industrial shutdown) | `>= 50 lb` ODS (`40 CFR 82.157`) / `>= 15 lb` HFC or GWP > 53 since Jan 1, 2026 (`40 CFR 84.106`) |
| Commercial refrigeration | **20%** | 30 days | `>= 50 lb` ODS / `>= 15 lb` HFC or GWP > 53 since Jan 1, 2026 |
| Comfort cooling & other covered | **10%** | 30 days | `>= 50 lb` ODS / `>= 15 lb` HFC or GWP > 53 (residential & light-commercial AC/heat pumps excluded) |

- Every repaired leak requires both an **initial** and a **follow-up** verification test (`40 CFR 82.157(e)`).
- Commercial and industrial refrigeration systems with **>= 1,500 lb** HFC (or GWP > 53) require **Automatic Leak Detection (ALD)** (`40 CFR 84.108`): within 30 days for systems installed 2026+, and by **January 1, 2027** for systems installed 2017–2025.

---

## 4. ASHRAE 34 Safety Groups, A2L/A3 Handling & Cylinders

Detailed guide: [`data/ashrae34-a2l-quick-reference.md`](data/ashrae34-a2l-quick-reference.md).

- **ASHRAE 34 groups:** `A1` (`R-410A`, `R-134a`) · `A2L` (`R-32`, `R-454B`, `R-1234yf`) · `A3` (`R-290`, `R-600a`) · `B1` (`R-123`) · `B2L` (`R-717`).
- **A2L cylinder & service rules:** Red shoulder band, left-hand threaded valve fittings, spark-free ignition-proof A2L-rated tools, continuous ventilation below Lower Flammability Limit (LFL), dry nitrogen purge before brazing, upright transport with valve caps installed.
- **DOT cylinders:** Refillable recovery tank = gray with yellow shoulder, max **80% fill**, hydrostatic retest every **5 years** (`DOT-4BA/4BW`). Disposable `DOT-39` cylinders: never refill; recover to **0 psig** before disposal.

---

## Repository Structure

```text
epa-608-2027-quick-reference/
├── README.md
├── LICENSE
└── data/
    ├── evacuation-levels-40cfr82-156.csv
    ├── leak-repair-rates-2026-2027.csv
    └── ashrae34-a2l-quick-reference.md
```

---

## Independent Study Disclaimer

This repository is an independent educational reference maintained by [EPA 608 Practice Test](https://epa608practicetest.app/). It is **not affiliated with, endorsed by, or connected to** the U.S. Environmental Protection Agency (EPA) or any EPA-approved certifying program. To earn Section 608 certification, technicians must pass a proctored exam administered by an EPA-approved certifying program. Always verify current regulatory text in the official [eCFR Title 40 Part 82](https://www.ecfr.gov/current/title-40/chapter-I/subchapter-C/part-82/subpart-F) and [Part 84](https://www.ecfr.gov/current/title-40/chapter-I/subchapter-C/part-84).

## License

MIT License — see [`LICENSE`](LICENSE).
