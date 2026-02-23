**System Overview**

# Overview


<img width="489" height="322" alt="image" src="https://github.com/user-attachments/assets/17ddc6f5-df9f-481d-9014-3d675447aeaf" />


The Solar-Powered Autonomous Mower is engineered as a zero-emission, energy-independent robotic platform. The project replaces high-maintenance fossil fuel engines with a modular electrical architecture that integrates renewable energy harvesting, advanced chemical energy storage, and high-torque actuation.

The system is designed to operate within a closed-loop energy cycle, where environmental energy is captured, regulated, and converted into mechanical work for lawn maintenance.



# System Architecture

The robot is organized into four primary functional domains, each responsible for a critical aspect of the machine’s operation:

**1. Power & Energy Subsystem**
* **Solar Harvesting:** Utilizes a 50W photovoltaic module as the primary energy source.
* **Energy Regulation:** Employs an MPPT controller for DC-DC buck conversion.
* **Storage & Management:** Features a custom-integrated $LiFePO_4$ pack with a dedicated BMS for safety and longevity.

**2. Mechanical & Actuation Subsystem**
* **Propulsion:** A 4-motor drive configuration providing differential steering and high-traction mobility.
* **Cutting Mechanism:** Dual high-speed motors utilizing a trimmer-line (misina) assembly for efficient vegetation clearing.
* **Chassis:** A custom-fabricated frame designed to support the solar module while protecting internal electronics.

**3. Command & Control Subsystem**
* **Logic Core:** Manages motor driver signals, power distribution, and system-wide safety protocols.
* **Firmware:** Implements motor control algorithms and energy-monitoring logic.

**4. Navigation & Perception (Phase II)**
* **Obstacle Avoidance:** Integration of ultrasonic/proximity sensors for safety.
* **Efficiency Mapping:** (Planned) Coverage-based routing to minimize redundant energy expenditure.



# Operational Energy Flow

The system architecture prioritizes energy efficiency through a cascaded power delivery model:

**Energy Harvesting Layer:**
Solar Panel → MPPT Regulation

**Energy Storage Layer:**
MPPT Output → BMS Protection → $LiFePO_4$ Reservoir

**Work Delivery Layer:**
Battery Bus → Motor Controllers → Propulsion/Cutting Actuators

# Design Philosophy

The development of this platform is guided by three core engineering principles:

* **Total Energy Independence:** By matching the solar harvesting capacity with the daily operational duty cycle, the robot eliminates dependency on the electrical grid and fossil fuels.
* **Modular Scalability:** The subsystem-based design allows for independent upgrades (e.g., increasing battery capacity or adding higher-torque motors) without redesigning the entire architecture.
* **Safety-Centric Engineering:** Multiple hardware and software fail-safes (BMS cut-offs, tilt sensors, and emergency stops) are implemented to ensure safe operation in residential or agricultural environments.

# System Impact

By transitioning to a solar-electric architecture, the robot provides a sustainable alternative to traditional maintenance tools. The result is a platform that reduces the carbon footprint of landscaping while offering a cost-effective, autonomous solution for long-term vegetation management.