# ISO2-2026-GrupoA05-Testing-P1: Parking Fee Calculator (ET.02.02)

Welcome to the official documentation wiki for **Problem 1 (`ET.02.02`: Parking Fee Calculator)** of Software Engineering II (Academic Year 2026/27, UCLM ESI).

This repository forms part of **Delivery 2 (Theoretical Exercise 2 & Testing Practicum)**, executed by Group **A.05** under the **Independent Verification Rule** (*"Developers responsible for writing the code should not perform the testing"*).

---

## Responsibility & Rotational Matrix

| Stage | Scope & Deliverable | Assigned Pair | Members | Branch | Status |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **Step 1** | **Program Implementation**<br>Domain entities, validation exceptions, decoupled CLI | **Pair 1** | Hatim Ben Ayad (`@hatimbenayad`)<br>Felipe Dionisio (`@Felipe-Dionisio`) | `develop` | Completed |
| **Step 2** | **Test Case Design (TW.02.01)**<br>Theory report `ISO2-2026-GrupoA05-Testing-P1.pdf` (Q1–Q10 + mutation analysis) | **Pair 2** | Mina Özdoğan (`@minaOZ`)<br>Ayça Görgülü (`@aycagorgulu0`) | PDF Report | Completed |
| **Step 3** | **JUnit 5 & JaCoCo Implementation**<br>Automated test suite achieving $\ge 80\%$ line coverage | **Pair 3** | Berke Taha Özdemir (`@berquepica`)<br>Beyza Nur Balota (`@beyzabalota1`) | `hotfix` | **Completed (100% Coverage)** |

---

## Problem Specification (`ET.02.02`)

1. **Constructor Validations (`ParkingTicket`):**
   - `entryTime` and `exitTime` must be non-null; otherwise `NullArgumentException` is thrown (if both are null, `entryTime` is checked first).
   - `exitTime` must not be earlier than `entryTime`; otherwise `InvalidParkingStayException` is thrown (`exitTime.isBefore(entryTime)`).
2. **Pricing Rules (`ParkingCalculator`):**
   - Duration is counted in whole minutes (`Duration.toMinutes()`, seconds truncated).
   - **First 30 minutes:** Free (`€0.00`).
   - **Thereafter:** `€0.05` per minute (`BigDecimal`, `RoundingMode.HALF_UP`).
   - **Daily Limit:** Capped at **`€20.00` per 24-hour block** (`1440` min; cap reached at `430` min). Remaining minutes after each full 24h block restart with the 30-minute free tier and `€20.00` cap.
3. **Decoupled UI (`cli.ParkingCLI`):**
   - Console I/O (`ParkingCLI.run(Scanner, PrintStream)`) is isolated from domain logic.

---

## Package Layout (`es.uclm.esi.iso2.parking`)

* **Production (`develop`):**
  * `InvalidParkingStayException.java`
  * `NullArgumentException.java`
  * `ParkingTicket.java`
  * `ParkingCalculator.java`
  * `cli/ParkingCLI.java`
* **Tests (`hotfix`):**
  * `ParkingCalculatorTest.java` (54 tests — BVA, Each Choice/Pairwise, Decision Coverage, MC/DC, Error Guessing, overloads)
  * `ParkingTicketTest.java` (16 tests — constructor validations, duration truncation, `equals`/`hashCode`/`toString`)
  * `cli/ParkingCLITest.java` (14 tests — valid sessions, invalid input handling, `main` entry point)

---

## Step 2 Deliverable — Theory PDF

* **Report File:** [`docs/ISO2-2026-GrupoA05-Testing-P1.pdf`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1/blob/hotfix/docs/ISO2-2026-GrupoA05-Testing-P1.pdf) *(upload `ISO2-2026-GrupoA05-Testing-P1.pdf` to `docs/` on `hotfix` or update this link)*
* **Authors:** Pair 2 — Mina Özdoğan & Ayça Görgülü (verified against `develop` commit `177e552`, 18 mutants generated, 16/16 killable mutants killed by Pairwise AETG and BVA+EG).

---

## Step 3 Verification Results (`hotfix` — Surefire & JaCoCo)

Executed via `mvn clean verify` on branch `hotfix` (commit `4c5591f`, JUnit Jupiter `5.10.2`, JaCoCo `0.8.12`, minimum line coverage gate `80%`):

* **Tests Run:** **84 tests** (`0` failures, `0` errors, `0` skipped)
* **Build Status:** **BUILD SUCCESS** (`All coverage checks have been met.`)

| Class | Instructions Covered | Branches Covered | Lines Covered | Methods Covered |
| :--- | :---: | :---: | :---: | :---: |
| `ParkingCalculator` | 73 / 73 (**100%**) | 4 / 4 (**100%**) | 16 / 16 (**100%**) | 5 / 5 (**100%**) |
| `ParkingTicket` | 91 / 91 (**100%**) | 14 / 14 (**100%**) | 18 / 18 (**100%**) | 5 / 5 (**100%**) |
| `ParkingCLI` | 223 / 223 (**100%**) | 6 / 6 (**100%**) | 42 / 42 (**100%**) | 5 / 5 (**100%**) |
| `NullArgumentException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| `InvalidParkingStayException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| **Total Bundle** | **395 / 395 (100%)** | **24 / 24 (100%)** | **80 / 80 (100%)** | **17 / 17 (100%)** |

---

## Project Cross-Links

* **Main Group Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)
* **Main Wiki (`Testing Part`):** [Group A.05 Testing Part](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Home#testing-part) · [Test Reports](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Test-Reports)
* **Sibling Repositories:** [Testing-P2 (Scholarships)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) · [Testing-P3 (Greenhouse)](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3)
