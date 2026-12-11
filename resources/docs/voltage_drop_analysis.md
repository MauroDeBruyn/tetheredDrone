# 🔌 Tether Cable Voltage Drop Analysis


This document shows the calculated and measured voltage drop of the tether cable used in the GeoDrone X4L tethered setup.


## 📦 Included Sections
- <a href="#setupDescription">**Setup Description**</a> – Cable, power source, and load details

- <a href="#calculation">**Theoratical Calculation**</a> – Voltage drop derived from cable parameters  
- <a href="#measurents">**Measurements**</a> – Measured resistance, voltage, and current  
- <a href="#comparison">**Comparison & Conclusion**</a> – Calculated vs. measured results  


## 🎯 Purpose
This document is used to:
- Validate that the tether cable can deliver sufficient power to the drone  
- Compare theoretical and real-world voltage drop  


## 🧰 Setup Description <a id="setupDescription"></a>

| Parameter | Value |
|---|---|
| Cable type | Hybrid |
| Manifacturer | Linden Photonics |
| Spec. | LINDEN-SPE-7345 |
| Conductor material | Copper |
| Conductor cross-section | 16AWG |
| Cable length (L) | 50m |
| Number of conductors (supply + return) | 2 |
| Source voltage (V_source) | ___ V |
| Expected load current (I) | 30 A |
| Expected load power (P) | ___ W |
| Ambient temperature | ___ °C |


## 🧮 Theoretical Calculation <a id="calculation"></a>

### 2.1 Formulas

Resistance of cable: 1000ft = 11.1 Ω

Loop length = 2 × L (supply + return)

    V_drop  = I × R_cable
    V_load  = V_source − V_drop
    Drop %  = (V_drop / V_source) × 100


### 2.2 Calculation

| Step | Formula | Result |
|---|---|---|
| Cable resistance (loop) | ρ × 2L / A | 1.82 Ω |
| Voltage drop | I × R | ___ V |
| Voltage at load | V_source − V_drop | ___ V |
| Voltage drop (%) | V_drop / V_source × 100 | ___ % |


## 📏 Measured Values <a id="measurents"></a>

### 3.1 Cable Resistance (power off)

| Measurement | Value | Instrument |
|---|---|---|
| R (supply Multimeter) | 0.1 Ω | Multimeter |
| R (supply conductor) | 0.8 Ω | Multimeter |
| R (return conductor) | 0.8 Ω | Multimeter |
| R (total loop) | 1.6 Ω | Multimeter |


### 3.2 Under Load

| Test | V_source (V) | V_load (V) | I (A) | Condition |
|---|---|---|---|---|
| 1 | ___ | ___ | ___ | Idle / on ground |
| 2 | ___ | ___ | ___ | Hover |
| 3 | ___ | ___ | ___ | Full load |

Measured voltage drop: `V_drop,meas = V_source − V_load`

Measured loop resistance: `R_meas = V_drop,meas / I`


## 📊 Comparison <a id="comparison"></a>

| Quantity | Calculated | Measured | Deviation (%) |
|---|---|---|---|
| Loop resistance (Ω) | 1.82 | 1.6 | 12,09 % |
| Voltage drop (V) | ___ | ___ | ___ |
| Voltage at load (V) | ___ | ___ | ___ |


## ✅ Conclusion
- Is the voltage drop within the acceptable limit (e.g. < ___ %)? ___  
- Does the load voltage stay within the drone's input range (___ V – ___ V)? ___  
- Causes of deviation (connectors, temperature, contact resistance): ___  
- Recommended changes (thicker cable, higher source voltage, etc.): ___  
