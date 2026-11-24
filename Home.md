# ISO2-2026-GrupoA05-Testing-P1: Parking Fee Calculator

Welcome to the official repository and documentation wiki for **Problem 1 (ET.02.02: Parking Fee Calculator)** of the Software Engineering II course (Academic Year 2026/27, UCLM).

This repository forms part of **Delivery 2 (Theoretical Exercise 2 & Testing Practicum)**, executed collaboratively by Group **A.05** under the **Independent Verification Rule** (*"Developers responsible for writing the code should not perform the testing"*).

---

##  Responsibility & Rotational Matrix

In accordance with course guidelines (Table 1), the responsibilities across the three iterative stages of Problem 1 are distributed as follows:

| Stage | Scope & Deliverable | Assigned Pair | Members | Target Branch | Status |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **Step 1** | **Program Implementation**<br>Domain logic, validation exceptions, decoupled CLI | **Pair 1** | Hatim Ben Ayad (`@hatimbenayad`)<br>Felipe Dionisio (`@Felipe-Dionisio`) | `develop` | ✅ **Completed** |
| **Step 2** | **Test Case Design**<br>Formal PDF report (`ISO2-2026-GrupoA05-Testing-P1.pdf`) answering Q1–Q10 | **Pair 2** | Mina Alimohammadi (`@minaOZ`)<br>Ayça Beril Gümüş (`@aycagorgulu0`) | Docs / PDF | ⏳ *Pending* |
| **Step 3** | **JUnit 5 & JaCoCo Implementation**<br>Automated test suite achieving $\ge 80\%$ statement coverage | **Pair 3** | Berke Taha Özdemir (`@berquepica`)<br>Beyza Nur Topuz (`@beyzabalota1`) | `hotfix` | 📅 *Scheduled* |

---

##  Problem Specification (ET.02.02)

The system calculates the parking fee for a vehicle stay defined by an entry and exit date/time:

1. **Constructor-Level Validations:**
   - Both `entryTime` and `exitTime` must be non-null; otherwise, a `NullArgumentException` is thrown.
   - `exitTime` must not be chronologically before `entryTime`; otherwise, an `InvalidParkingStayException` is thrown.
2. **Pricing Rules:**
   - **First 30 minutes:** Completely free of charge (`0.00 EUR`).
   - **Minute 31 onward:** Billed at `0.05 EUR` per minute.
   - **Daily Cap:** Stays reaching 430 minutes ($30\text{ min free} + 400 \times 0.05 = 20.00\text{ EUR}$) are capped at `20.00 EUR` per 24-hour cycle.
   - **Multi-day Stays:** Each full 24-hour period (1440 min) is billed at the daily cap of `20.00 EUR`. Any remaining partial-day minutes are billed under the standard 30-minute free tier + minute rate (also capped at `20.00 EUR`).
3. **Decoupled User Interface:**
   - Command-line interface component completely isolated from domain logic.

---

##  Architecture & Package Layout

```text
src/main/java/
└── es/uclm/esi/iso2/parking/
    ├── InvalidParkingStayException.java   # Custom unchecked exception (exit < entry)
    ├── NullArgumentException.java         # Custom unchecked exception (null parameters)
    ├── ParkingTicket.java                 # Immutable domain entity encapsulating stay duration
    ├── ParkingCalculator.java             # Pricing engine (BigDecimal precision, daily cap logic)
    └── cli/
        └── ParkingCLI.java                # Decoupled console runner (Scanner/PrintStream injection)
```

- **Zero Coupling:** `es.uclm.esi.iso2.parking` has zero dependencies on `es.uclm.esi.iso2.parking.cli`.
- **Monetary Precision:** All currency arithmetic utilizes `java.math.BigDecimal` with `RoundingMode.HALF_UP` to prevent floating-point drift.

---

##  Building & Running

### 1. Compile the Project (Java 21 / Maven)
```bash
git checkout develop
mvn clean compile
```

### 2. Run the Interactive Console Application
```bash
mvn exec:java -Dexec.mainClass="es.uclm.esi.iso2.parking.cli.ParkingCLI"
```

Example session:
```text
=== Parking Fee Calculator ===
Entry date and time (yyyy-MM-dd HH:mm): 2026-11-24 10:00
Exit date and time (yyyy-MM-dd HH:mm): 2026-11-24 12:30

Duration: 150 min (0 d 02 h 30 min)
Full 24h blocks: 0 x 20.00 EUR = 0.00 EUR
Remaining time: 150 min (30 min free, 120 min at 0.05 EUR/min)
Remaining charge: 6.00 EUR
Total: 6.00 EUR
```

---

## 🔗 Project Links & Cross-References

- **Main Group Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)
- **Main Testing Wiki:** [Group A.05 Test Reports](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Test-Reports)
- **Second Delivery Kickoff Portal:** [Eraiso Engineering Portal](https://hatimbenayad.github.io/Eraiso/second-delivery-kickoff.html)
- **Partner Repositories:**
  - Problem 2 (Scholarships): [ISO2-2026-GrupoA05-Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2)
  - Problem 3 (Greenhouse): [ISO2-2026-GrupoA05-Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3)

---

## 📑 Delivery 2 Deliverables (Placeholders)

- **Step 2 PDF Report:** `ISO2-2026-GrupoA05-Testing-P1.pdf` *(To be uploaded by Pair 2)*
- **Step 3 JaCoCo Test Report:** *(To be documented by Pair 3 after implementing test suites on `hotfix`)*