# Analog & RFIC Design | Full-Custom CMOS Physical Layout Portfolio
**Himanshu Bhaskar Chapke**  
B.Tech. Electronics Engineering | Veermata Jijabai Technological Institute (VJTI), Mumbai (Graduating 2028)  
[LinkedIn](https://www.linkedin.com/in/himanshu-chapke) | [Credly Verified Badges](https://www.credly.com/users/himanshu-chapke.edac5081)

---

## Featured Documents
* **[Project Portfolio & Layout Visuals (PDF)](./Himanshu_project_portfolio.pdf)**
* **[Cadence Virtuoso Layout Pro T1–T5 Verified Credentials (PDF)](./Himanshu%20chapke%20%E2%80%93%20Badges%20-%20Credly.pdf)**
* **[IEEE VJTI Analog & Digital IC Design Workshop Certificate (PDF)](./Himanshu_volunteer_certificate.pdf)**

---

## 1. 7 GHz Inductively Degenerated Cascode LNA (GPDK 45 nm)
* **EDA Tools:** Cadence Virtuoso Schematic Editor, ADE L, Spectre RF
* **Operating Conditions:** 1 V Supply | $P_{dc} = 1.66\text{ mW}$ | Finite Spiral Inductor $Q = 8\text{–}12$
* **Simulated RF Performance:**
  * **Forward Power Gain ($S_{21}$):** $23.1\text{ dB}$ at $7.18\text{ GHz}$
  * **Minimum Noise Figure ($NF_{min}$):** $0.67\text{ dB}$ across the $6.7\text{–}7.2\text{ GHz}$ band
  * **Input / Output Impedance Match:** $S_{11} = -40\text{ dB}$, $S_{22} = -11.2\text{ dB}$
  * **Reverse Isolation ($S_{12}$):** $-35.7\text{ dB}$
* **Publication Status:** Co-authored technical manuscript currently under peer review (*full text confidential; high-level simulation plots available in the Project Portfolio PDF above and walk-through available during technical interviews*).

---

## 2. Full-Custom CMOS Physical Layout & PEX Verification (GPDK 180 nm)
* **EDA Tools:** Cadence Virtuoso Layout XL, Physical Verification (DRC, LVS, Parasitic Extraction / PEX)
* **Blocks Implemented:**
  * **2-Bit Magnitude Comparator:** Hierarchical gate placement, shared diffusion regions, and multi-layer Metal1/Metal2 routing.
  * **1-Bit Full Adder (28T Complementary CMOS Mirror):** Symmetric PMOS/NMOS pull-up/pull-down networks with orthogonal routing to minimize interconnect capacitance.
  * **SR Flip-Flop (Cross-Coupled Bistable Latch):** Dedicated `vdd!` and `gnd!` power rails with matched complementary feedback paths ($Q$ and $Q_n$).
* **Signoff Status:** **0 DRC Errors** | **LVS Netlist Match** | Post-Layout PEX Timing Verified

---

## 3. Verified EDA Credentials
* **Cadence Certified: Virtuoso Layout Pro Series (T1–T5, vIC25.1)** — *Cadence Design Systems* (Oct – Nov 2026)
  * *T1 Environment & Basic Commands* | *T2 Create & Edit Commands* | *T3 Design Placement & Binding* | *T4 Cloning, Connectivity & ECO Methods* | *T5 Interactive Routing*
