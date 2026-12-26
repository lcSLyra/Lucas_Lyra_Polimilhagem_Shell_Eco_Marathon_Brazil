# PoliMilhagem — Electric Traction Motor Drivers

Two motor-drive projects developed for **PoliMilhagem**, the energy-efficiency vehicle team of the Polytechnic School of the University of São Paulo (POLI-USP), for the Shell Eco-marathon Brazil.

The projects represent two generations of electric propulsion electronics: an analog brushed DC traction motor driver developed in 2024 and a microcontroller-based three-phase BLDC controller developed in 2025.

| | 2024 — Brushed DC | 2025 — BLDC |
| --- | --- | --- |
| Motor type | Brushed DC | Three-phase brushless DC |
| Control architecture | Analog PWM (NE555) | Digital control (ESP32) |
| Power conversion | Low-side MOSFET switching | Three-phase MOSFET inverter |
| Design tools represented in the archive | EasyEDA and KiCad | Altium Designer and KiCad |
| Validation | Operated the traction motor during competition | Circuit simulation and bench testing; original field implementation was unsuccessful |

## 2024 — Brushed DC traction motor driver

### Objective and architecture

The objective was to control the traction motor using the vehicle's 48 V battery through a simple, low-cost controller that did not require a microcontroller.

I independently designed the circuit and PCB layout. An NE555 timer generates pulse-width modulation (PWM), with a 10 kΩ potentiometer setting the duty cycle. An LM317 regulator provides a separate control supply, keeping the potentiometer out of the traction-current path.

Two parallel IRF540 MOSFETs form the low-side switching stage. Freewheel diodes provide a path for the inductive motor current when the MOSFETs are switched off.

**Control chain:** potentiometer → NE555 PWM generator → MOSFET power stage → brushed DC motor.

### Design files

| File | Description |
| --- | --- |
| [Brushed_lyra_v4.pdf](Brushed%20DC%20Electric%20Motor/Brushed_lyra_v4.pdf) | Original circuit documentation |
| [MOTOR BRUSHED DRIVER.epro](Brushed%20DC%20Electric%20Motor/MOTOR%20BRUSHED%20DRIVER.epro) | EasyEDA project |
| [Motor_Brushed_Driver.kicad_sch](Brushed%20DC%20Electric%20Motor/Motor_Brushed_Driver.kicad_sch) | Editable KiCad schematic |
| [Motor_Brushed_Driver.pdf](Brushed%20DC%20Electric%20Motor/Motor_Brushed_Driver.pdf) | Exported circuit schematic |

### Fabrication and results

The PCB was manufactured using copper-clad phenolic laminate and ferric-chloride etching. I soldered the components, assembled the driver and tested it.

**The driver successfully powered the vehicle's traction motor during the 2024 competition.**

## 2025 — Three-phase BLDC traction motor controller

### Objective and architecture

The next generation of the vehicle adopted a brushless motor, requiring electronic commutation through a three-phase power stage.

The design uses an ESP32 microcontroller to command three half-bridges. The schematic contains one IR2101 gate-driver IC per phase and six IRLZ44Z power MOSFETs in total. The circuit also includes voltage regulation and associated passive components.

**Control chain:** ESP32 → three IR2101 gate drivers → six MOSFETs arranged as three half-bridges → three-phase BLDC motor.

| Component | Function |
| --- | --- |
| ESP32-DEVKITC | Embedded controller |
| 3 × IR2101 | High-side and low-side MOSFET gate drivers |
| 6 × IRLZ44ZPBF | Power switches for the three-phase inverter |
| LM317HVT regulators | Voltage regulation |
| Resistors, capacitors and diodes | Supporting gate-drive and control circuitry |

My contribution focused on electronic hardware engineering, including circuit design, PCB development and circuit verification. The firmware was developed by other members of the team and is not included in this repository.

### KiCad design

The repository contains the complete set of KiCad project, schematic and PCB layout files for inspection and further development.

| File | Description |
| --- | --- |
| [SEMB_2025.kicad_pro](BLDC%20Electric%20Motor/KiCAD%20Version/SEMB_2025.kicad_pro) | KiCad project configuration; open this file in KiCad |
| [SEMB_2025.kicad_sch](BLDC%20Electric%20Motor/KiCAD%20Version/SEMB_2025.kicad_sch) | Three-phase controller and power-stage schematic |
| [SEMB_2025.kicad_pcb](BLDC%20Electric%20Motor/KiCAD%20Version/SEMB_2025.kicad_pcb) | Routed PCB layout |
| [SEMB_2025.kicad_prl](BLDC%20Electric%20Motor/KiCAD%20Version/SEMB_2025.kicad_prl) | Local KiCad project preferences |

The schematic references a project-specific symbol library. The original custom library files are not included in the current archive; additional library setup may be required for some editing operations.

### Altium Designer files

The Altium project is also retained, allowing the circuit and layout to be reviewed in either CAD environment.

| File | Description |
| --- | --- |
| [PCB_Project.PrjPcb](BLDC%20Electric%20Motor/PCB_Project.PrjPcb) | Altium PCB project |
| [esquematico.SchDoc](BLDC%20Electric%20Motor/esquematico.SchDoc) | Electrical schematic |
| [PCB.PcbDoc](BLDC%20Electric%20Motor/PCB.PcbDoc) | PCB layout |
| [PCB_Project.PrjPcbStructure](BLDC%20Electric%20Motor/PCB_Project.PrjPcbStructure) | Project structure metadata |
| [Job1.OutJob](BLDC%20Electric%20Motor/Job1.OutJob) | Altium output-job configuration |

### Testing and limitations

The circuits were evaluated through simulation and bench testing. During vehicle integration, however, repeated failures of the ESP32 prevented reliable operation of the original controller. The root cause was not conclusively identified during the project.

In subsequent team work, the design was adapted and motor control was achieved. The archived 2025 version therefore documents the original hardware development and prototyping effort, not a field-qualified BLDC controller.

## Repository structure

```text
.
├── Brushed DC Electric Motor/
│   ├── Brushed_lyra_v4.pdf
│   ├── MOTOR BRUSHED DRIVER.epro
│   ├── Motor_Brushed_Driver.kicad_sch
│   └── Motor_Brushed_Driver.pdf
└── BLDC Electric Motor/
    ├── PCB_Project.PrjPcb
    ├── PCB_Project.PrjPcbStructure
    ├── esquematico.SchDoc
    ├── PCB.PcbDoc
    ├── Job1.OutJob
    └── KiCAD Version/
        ├── SEMB_2025.kicad_pro
        ├── SEMB_2025.kicad_sch
        ├── SEMB_2025.kicad_pcb
        └── SEMB_2025.kicad_prl
```

## Engineering skills demonstrated

- Analog PWM generation and microcontroller-based propulsion control architecture;
- Power MOSFET switching, gate drivers and three-phase inverter design;
- Circuit analysis, simulation, schematic capture and PCB layout;
- PCB fabrication, soldering, assembly and laboratory testing;
- Vehicle integration and troubleshooting of electric propulsion electronics.

## Author and project context

**Lucas Soares de Lyra** — Electrical Engineering, POLI-USP; PoliMilhagem electric propulsion team (2024–2025).

The 2024 driver was my independent electronic design within the team. The 2025 BLDC controller was a collaborative project; this repository documents my hardware engineering contributions.

These are historical student-team prototypes provided for documentation and technical review, not production-qualified motor controllers.
