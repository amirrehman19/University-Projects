# ⚡ Five-Bus Power System: Contingency Analysis & Circuit Breaker Selection

> N-1 contingency study, fault analysis and 132 kV breaker selection for a five-bus network, simulated in **PowerWorld Simulator**.

![PowerWorld](https://img.shields.io/badge/Simulator-PowerWorld-blue)
![Voltage](https://img.shields.io/badge/System-132%20kV%2050%20Hz-orange)
![Study](https://img.shields.io/badge/Study-Load%20Flow%20%7C%20N--1%20%7C%20Fault-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

Course project for **EE461 Power System Analysis & Design** (CEP-3, S-VII EE, Fall 2026).

<!-- 📸 Add your solved base-case one-line diagram below -->
![Base case one-line diagram](images/01_base_case_oneline.png)

---

## 📌 Table of Contents
1. [Objectives](#-objectives)
2. [System Data](#-system-data)
3. [Base-Case Load Flow](#-base-case-load-flow)
4. [N-1 Contingency Analysis](#-n-1-contingency-analysis)
5. [Corrective Action](#-corrective-action-l24-outage)
6. [Short-Circuit Analysis](#-short-circuit-analysis)
7. [Circuit Breaker Selection](#-circuit-breaker-selection-at-bus-3)
8. [Conclusions](#-conclusions)
9. [How to Reproduce](#-how-to-reproduce)
10. [Repository Structure](#-repository-structure)

---

## 🎯 Objectives
- Build and verify the PowerWorld model of the given network.
- Run a Newton-Raphson base-case load flow.
- Study **6 line outages + 1 generator outage** and find the most critical case.
- Propose and test corrective action for the worst case.
- Find three-phase fault currents and check that a breaker at **Bus 3** can interrupt them.

## 🔧 System Data

**Base:** 100 MVA, 132 kV (I_base = 437.4 A, Z_base = 174.24 Ω). Voltage limits 0.95 to 1.05 pu.

| Line | From | To | R (pu) | X (pu) | B (pu) | Rating (MVA) |
|---|---|---|---|---|---|---|
| L12 | 1 | 2 | 0.010 | 0.080 | 0 | 150 |
| L13 | 1 | 3 | 0.015 | 0.100 | 0 | 120 |
| L23 | 2 | 3 | 0.012 | 0.090 | 0 | 120 |
| L24 | 2 | 4 | 0.020 | 0.120 | 0 | 100 |
| L35 | 3 | 5 | 0.018 | 0.110 | 0 | 100 |
| L45 | 4 | 5 | 0.010 | 0.070 | 0 | 100 |

| Bus | Type | V set (pu) | Generation | Q limits (Mvar) | Load (MW + j Mvar) |
|---|---|---|---|---|---|
| 1 | Slack (grid) | 1.04 | Grid equivalent, 2,500 MVA SC level, X = 0.040 pu, X/R = 10 | ±9900 | – |
| 2 | PV (G2) | 1.02 | 80 MW, X'' = 0.20 pu + 0.10 pu transformer, X/R = 15 | -40 to +50 | – |
| 3 | PQ | – | – | – | 60 + j25 |
| 4 | PQ | – | – | – | 70 + j30 |
| 5 | PQ | – | – | – | 50 + j20 |

**Assumptions:** line shunt B = 0, constant-power loads, Bus 1 slack, Bus 2 PV, zero-sequence data not needed for a 3-phase fault.

<!-- 📸 Add screenshot of your PowerWorld model with data entered (optional) -->
<!-- ![Model](images/02_model_setup.png) -->

---

## ✅ Base-Case Load Flow

| Bus | V (pu) | Angle (°) | Gen (MW / Mvar) | Load (MW / Mvar) |
|---|---|---|---|---|
| 1 | 1.0400 | 0.00 | 103.05 / 57.48 | – |
| 2 | 1.0200 | -1.43 | 80.00 / 37.09 | – |
| 3 | 0.9979 | -3.41 | – | 60 / 25 |
| 4 | 0.9646 | -6.17 | – | 70 / 30 |
| 5 | 0.9646 | -6.29 | – | 50 / 20 |

| Line | MW | Mvar | Loading (%) | Loss (MW) |
|---|---|---|---|---|
| L12 | 35.9 | 21.9 | 28.1 | 0.16 |
| L13 | 67.1 | 35.6 | 63.3 | 0.80 |
| L23 | 41.7 | 20.1 | 38.6 | 0.25 |
| L24 | 74.0 | 37.6 | 83.0 | 1.32 |
| L35 | 47.8 | 23.5 | 53.3 | 0.51 |
| L45 | 2.7 | -0.4 | 2.7 | 0.00 |

**Totals:** generation 183.05 MW, load 180 MW, losses **3.05 MW** (1.7 %). All voltages and loadings are within limits. Buses 4 and 5 are the weakest, and L24 (83 %) is the most loaded line.

<!-- 📸 Add base-case screenshots -->
| Buses table | Branches State table |
|---|---|
| ![Base buses](images/03_base_buses.png) | ![Base branches](images/04_base_branches.png) |

---

## 🔌 N-1 Contingency Analysis

Each element is opened, the load flow is solved, results are recorded, and the element is restored before the next case.

| Contingency | Lowest V (pu) | Max loading | Losses (MW) | Violations |
|---|---|---|---|---|
| **L24 out** 🔴 | 0.814 (Bus 4) | 150.4 % (L35) | 8.77 | V at Bus 4, 5; L35 and L13 overloaded |
| L35 out | 0.881 (Bus 5) | 147.0 % (L24) | 5.43 | V at Bus 4, 5; L24 overloaded; G2 at Q limit |
| L13 out | 0.907 (Bus 5) | 102.5 % (L24) | 5.25 | V at Bus 3, 4, 5; L24 slightly overloaded; G2 at Q limit |
| L12 out | 0.944 (Bus 4) | 95.4 % (L13) | 3.70 | V at Bus 4, 5 marginal; G2 at Q limit |
| L23 out | 0.951 (Bus 5) | 100.1 % (L24) | 3.96 | L24 at its rating |
| L45 out | 0.964 (Bus 5) | 80.5 % (L24) | 3.06 | None |
| G2 out | 0.940 (Bus 4) | No overload | 4.55 | V at Bus 4, 5 |

![Lowest bus voltage per case](images/05_lowest_voltage_chart.png)

### Screenshots per contingency
| Case | One-line diagram | Branches State | Buses |
|---|---|---|---|
| L24 out | ![](images/L24_oneline.png) | ![](images/L24_branches.png) | ![](images/L24_buses.png) |
| L35 out | ![](images/L35_oneline.png) | ![](images/L35_branches.png) | ![](images/L35_buses.png) |
| L13 out | ![](images/L13_oneline.png) | ![](images/L13_branches.png) | ![](images/L13_buses.png) |
| L12 out | ![](images/L12_oneline.png) | ![](images/L12_branches.png) | ![](images/L12_buses.png) |
| L23 out | ![](images/L23_oneline.png) | ![](images/L23_branches.png) | ![](images/L23_buses.png) |
| L45 out | ![](images/L45_oneline.png) | ![](images/L45_branches.png) | ![](images/L45_buses.png) |
| G2 out | ![](images/G2_oneline.png) | – | ![](images/G2_buses.png) |

**Key findings**
- **L24 outage is the worst case.** Bus 4 falls to 0.814 pu and L35 carries 150 % of its rating, because all power for Buses 4 and 5 must pass through L35.
- **G2 hits its +50 Mvar limit** in the L35, L13 and L12 outages and can no longer hold Bus 2 at 1.02 pu.
- **L45 is redundant.** Its loss changes nothing noticeable.
- Buses 4 and 5 are the weak end of the network in every serious case.

---

## 🛠️ Corrective Action (L24 Outage)

A fixed **40 Mvar shunt capacitor at each of Buses 4 and 5** was added and the L24 outage re-solved.

| Bus | V before (pu) | V after (pu) | Status |
|---|---|---|---|
| 3 | 0.9597 | 1.0071 | Within limits |
| 4 | 0.8144 | 1.0055 | ✅ Cleared |
| 5 | 0.8506 | 1.0064 | ✅ Cleared |

- Grid reactive output falls from 97 Mvar to 49 Mvar.
- L13 drops to 80.7 %. L35 improves from 150 % to 124 % but **stays overloaded**, since a capacitor cannot remove a real-power overload.
- Long-term fix: a parallel circuit for L35, or fast restoration of L24.

| Buses with capacitors | Branches State with capacitors |
|---|---|
| ![](images/06_caps_buses.png) | ![](images/07_caps_branches.png) |

---

## 💥 Short-Circuit Analysis

Bolted three-phase balanced fault, subtransient symmetrical current.

| Bus | I_f (A) | Fault MVA | X/R | I_peak (kA) |
|---|---|---|---|---|
| 3 | 5,378 | 1230 | 5.9 | 12.2 |
| 4 | 3,352 | 766 | 5.7 | 7.6 |
| 5 | 3,301 | 755 | 6.0 | 7.5 |

Bus 3 has the highest fault level because it is directly connected to both sources. A hand check using the Thevenin impedance (about 0.0105 + j0.0867 pu) gives about 5.0 kA, within 7 % of the simulator.

| Bus 3 fault | Bus 4 fault | Bus 5 fault |
|---|---|---|
| ![](images/08_fault_bus3.png) | ![](images/09_fault_bus4.png) | ![](images/10_fault_bus5.png) |

### Bus 3 fault current under contingencies

| Case | I_f at Bus 3 (A) | % of normal |
|---|---|---|
| **Normal (maximum)** | **5,378** | 100 % |
| L12 out | 4,658 | 86.6 % |
| L13 out | 3,012 | 56.0 % |
| L23 out | 4,134 | 76.9 % |
| L24 out | 5,241 | 97.5 % |
| L35 out | 5,108 | 95.0 % |
| L45 out | 5,134 | 95.5 % |
| G2 out | 4,689 | 87.2 % |

Every outage removes a path or a source, so the fault current can only fall. The normal case is the maximum.

---

## 🔒 Circuit Breaker Selection at Bus 3

| Requirement | Calculated | Selected breaker | Margin |
|---|---|---|---|
| Rated voltage | 132 kV | 145 kV class | Adequate |
| Breaking current | 5.38 kA | 31.5 kA | 17 % utilisation |
| Peak making current | 12.2 kA | 80 kA | 15 % utilisation |
| Short-circuit MVA | 1230 MVA | about 7,200 MVA | 17 % utilisation |

✅ **A standard 132 kV, 31.5 kA breaking / 80 kA making breaker is adequate under normal and all contingency conditions.**

---

## 📝 Conclusions
- The model converges and reproduces the given network (losses 3.05 MW).
- **Loss of L24 is the most critical contingency**, followed by L35 and L13.
- 40 Mvar capacitors at Buses 4 and 5 clear the voltage violations. A parallel L35 circuit is needed for the remaining overload.
- Maximum fault current at Bus 3 is **5.38 kA**, well below the 31.5 kA breaker rating.

---

## ▶️ How to Reproduce
1. Open `simulation/five_bus_model.pwb` in PowerWorld Simulator.
2. Run **Solve Power Flow** for the base case.
3. Open one line or generator, solve, record results, then close it again.
4. For faults: **Tools > Fault Analysis**, select the bus, choose a three-phase balanced fault, **Calculate**.

## 📁 Repository Structure
```
.
├── README.md
├── simulation/
│   └── five_bus_model.pwb
└── images/
    ├── 01_base_case_oneline.png
    ├── 03_base_buses.png
    ├── 04_base_branches.png
    ├── 05_lowest_voltage_chart.png
    ├── L24_oneline.png  L24_branches.png  L24_buses.png   (same for L35, L13, L12, L23, L45)
    ├── G2_oneline.png   G2_buses.png
    ├── 06_caps_buses.png  07_caps_branches.png
    └── 08_fault_bus3.png  09_fault_bus4.png  10_fault_bus5.png
```

## 👤 Author
**Amir Rehman**, S-VII EE
Course instructor: Dr Ashraf Yahya

*Prepared for academic coursework. Shared for reference and learning.*
