# UART Protocol – RTL to GDSII Implementation using OpenLane (SKY130A)

## Project Overview

This project implements a Universal Asynchronous Receiver Transmitter (UART) protocol from Register Transfer Level (RTL) to complete GDSII layout using the OpenLane ASIC design flow and the SKY130A Process Design Kit (PDK) in Linux Operating System.

The design was written in Verilog HDL, functionally verified using ModelSim, synthesized using Yosys, and physically implemented through OpenLane. The final output is a manufacturable GDSII layout along with physical verification reports.

---

## Project Objectives

- Design UART Transmitter and Receiver using Verilog HDL
- Verify functionality through RTL simulation
- Perform RTL-to-GDSII ASIC implementation
- Generate ASIC layout using OpenLane
- Verify layout using DRC and LVS

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Protocol | UART |
| Data Width | 8-bit |
| Communication | Full Duplex |
| Clock | System Clock |
| Technology | SKY130A |
| Design Flow | RTL → GDSII |

---

# Project Architecture

```
                 +----------------------+
                 |      UART TOP        |
                 +----------+-----------+
                            |
          +-----------------+-----------------+
          |                                   |
          |                                   |
+----------------------+          +----------------------+
| Baud Rate Generator  |          | UART Receiver (RX)  |
+----------+-----------+          +----------+-----------+
           |                                 |
      baud_tick                         rx_data[7:0]
           |                                 |
           |                           rx_done
           |
+----------v-----------+
| UART Transmitter(TX) |
+----------+-----------+
           |
           |
          tx
```

---

# Design Flow

```
RTL Design
     │
     ▼
Functional Simulation (ModelSim)
     │
     ▼
Logic Synthesis (Yosys)
     │
     ▼
Floorplanning
     │
     ▼
Placement
     │
     ▼
Clock Tree Synthesis
     │
     ▼
Routing
     │
     ▼
DRC Verification (Magic)
     │
     ▼
LVS Verification (Netgen)
     │
     ▼
Final GDSII Generation
```

---

# Directory Structure

```
UART-RTL-to-GDSII/
│
├── README.md
├── rtl/
│   ├── uart_top.v
│   ├── uart_tx.v
│   ├── uart_rx.v
│   └── baud_gen.v
│
│
├── simulation/
│   ├── uart_tb.v
│   ├── rtl_waveform.png
│   └── simulation_results.md
│
├── openlane/
│   └── runs/
│       |── config.json
│       ├── reports/
│       ├── results/
│       ├── logs/
│       └── tmp/
│
├── results/
│   ├── RTL_Waveform.png
│   ├── Floorplan.png
│   ├── Placement.png
│   ├── CTS.png
│   ├── Routing.png
│   ├── Final_GDSII_Layout.png
│   └── Chip_Layout_Zoom.png
│
└── Images/
    ├── Block_Diagram.png
```

---

# Tools Used

| Tool | Purpose |
|------|---------|
| Verilog HDL | RTL Design |
| ModelSim | Functional Simulation |
| Yosys | Logic Synthesis |
| OpenLane | RTL to GDSII Flow |
| Magic | DRC & Layout |
| Netgen | LVS |
| SKY130A PDK | ASIC Technology |

---

# Results

✔ RTL Simulation Completed

✔ Logic Synthesis Completed

✔ Floorplanning Completed

✔ Placement Completed

✔ Clock Tree Synthesis Completed

✔ Routing Completed

✔ DRC Verification Completed

✔ LVS Verification Completed

✔ Final GDSII Layout Generated

---

# Features

- 8-bit UART Communication
- Full Duplex Communication
- Parameterized Baud Rate Generator
- Synthesizable Verilog RTL
- OpenLane RTL-to-GDSII Flow
- SKY130A Standard Cell Library
- DRC Clean Layout
- Manufacturable GDSII Output

---

# Future Improvements

- FIFO Buffer Integration
- Configurable Baud Rate
- UART Interrupt Support
- APB/AHB Interface
- Parity Error Detection
- Stop Bit Configuration

---

