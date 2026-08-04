# 🏭 Refinery Distillation Unit - Automation Project

Industrial automation project for **Crude Oil Distillation Unit (CDU)** using **Siemens S7-1500 PLC** and **TP900 Comfort HMI** with **10 PID Control Loops**.

---

## 📋 Project Overview 

Complete automation system for a crude oil distillation unit including:
- Feed tank level control
- Feed pump flow control
- Heater temperature control (critical PID)
- Distillation column with 4 product streams
- Product coolers with VFD speed control
- Full multi-loop PID control system

**Industry Application:** Oil & Gas Refineries (SAMIR, TotalEnergies, Vivo Energy, etc.)

---

## 🔧 Hardware

| Component | Model |
|-----------|-------|
| PLC | Siemens S7-1500 CPU 1515-2 PN |
| HMI | Siemens TP900 Comfort (9") |
| Analog Input Modules | 2× AI 8xU/I/RTD/TC ST |
| Analog Output Modules | 2× AQ 8xU/I HS |
| Digital I/O | 1× DI 16x24VDC HF + 1× DQ 16x24VDC/0.5A HF |
| Software | TIA Portal V14 |
| Communication | PROFINET |

---

## 🎯 Key Features

### **10 PID Control Loops:**
| # | PID | Type | Setpoint |
|---|-----|------|----------|
| 1 | Feed Tank Level | Level | 75% |
| 2 | Main Feed Flow | Flow | 100 m³/h |
| 3 | Heater Temperature | Temperature | 350°C |
| 4 | Asphalt Flow | Flow | 30 m³/h |
| 5 | Diesel Flow | Flow | 60 m³/h |
| 6 | Kerosene Flow | Flow | 50 m³/h |
| 7 | Naphtha Flow | Flow | 40 m³/h |
| 8 | Diesel Cooler Temp | Temperature (Reverse) | 45°C |
| 9 | Kerosene Cooler Temp | Temperature (Reverse) | 45°C |
| 10 | Naphtha Cooler Temp | Temperature (Reverse) | 45°C |

### **12 Analog Inputs:**
- 1 Level sensor
- 5 Flow meters
- 6 Temperature sensors

### **10 Analog Outputs:**
- 7 Control valves
- 3 Cooler VFDs

### **HMI: 5 Professional Screens:**
1. **Overview P&ID** - Complete refinery visualization
2. **PID Control** - 10 PIDs dashboard (SP/PV/OUT per loop)
3. **Coolers** - 3 product coolers detail
4. **Alarms** - 8 alarm monitoring with acknowledgment
5. **Trends** - Real-time multi-curve trending

---

## 📊 Process Flow
Feed Tank (75%)
↓
Feed Pump (100 m³/h)
↓
Heater (350°C)  [PID Controlled]
↓
Distillation Column
├─→ Naphtha (110°C) → Cooler → Storage
├─→ Kerosene (200°C) → Cooler → Storage
├─→ Diesel (280°C) → Cooler → Storage
└─→ Asphalt (340°C) → Storage

---

## 💻 PLC Program Structure
📁 Program Blocks:
├── Main [OB1] - LADDER (23 networks)
│ ├── System Start/Stop
│ ├── Equipment Enables
│ ├── Function Calls (FC1, FC2, FC3)
│ ├── Alarm Generation
│ └── Lights & Buzzer
│
├── Analog_Scaling [FC1] - LADDER (12 networks)
│ └── NORM_X + SCALE_X for all 12 sensors
│
├── PID_Control [FC2] - LADDER (10 networks) ⭐
│ └── 10× PID_Compact instances
│
└── Output_Scaling [FC3] - LADDER (10 networks)
│ └── NORM_X + SCALE_X for PID outputs to raw

**Total:** ~55 networks, ~130 tags, 10 Instance DBs

---

## 🎓 Skills Demonstrated

- ✅ Multi-loop PID control (10 loops!)
- ✅ Analog signal processing (NORM_X + SCALE_X)
- ✅ Reverse-acting PIDs (for coolers)
- ✅ Ladder Logic programming
- ✅ Complex HMI/SCADA design
- ✅ P&ID visualization
- ✅ Real-time trending
- ✅ Alarm management
- ✅ Safety interlocks
- ✅ Process interlocks

---

## 🚀 How to Use

### Requirements:
- TIA Portal V14 or higher
- S7-PLCSIM V14 (for simulation)

### Installation:
1. Download the archive: `Refinery_Distillation_Unit.zap14`
2. Open TIA Portal
3. Project → Retrieve → Select the archive
4. Compile & Download to PLCSIM
5. Start HMI Runtime

### Simulation:
1. Start PLCSIM
2. Load PLC program
3. Force analog inputs via SIM Table
4. Start HMI Runtime
5. Monitor 10 PIDs in action!

---

## 👤 Author

**Mouhcine Elassar**
- Industrial Automation Technician
- Location: Marrakech, Morocco
- Specializations: PLC Programming, HMI Design, Process Control
- LinkedIn: [https://www.linkedin.com/in/mouhcine-elassar/]

---

## 📄 License

MIT License - Feel free to use for learning purposes.

---



