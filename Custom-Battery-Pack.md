**Custom Battery Subsystem**

# Overview

The energy storage unit serves as the primary power buffer for the autonomous mower. Since the solar panel provides a steady but low-current stream of energy, a custom-built battery pack is required to handle the high transient current demands of the mowing and propulsion motors.

For this project, a **Lithium Iron Phosphate ($LiFePO_4$)** chemistry is utilized due to its superior safety profile and cycle life compared to traditional lead-acid or standard Li-ion cells.



# Operational Logic

The battery pack is positioned as the central hub of the electrical system, balancing the energy harvested from the solar subsystem with the consumption of the actuators.

**Power Distribution Flow:**

Battery Pack → BMS → Motor Drivers → High-Torque DC Motors

# Technical Justification

The selection of a custom $LiFePO_4$ architecture is based on three engineering pillars:

* **Thermal Stability:** $LiFePO_4$ is inherently non-combustible, which is critical for a device operating in high-temperature outdoor environments under direct solar load.
* **Cycle Longevity:** The battery can withstand thousands of charge-discharge cycles with minimal capacity fade, supporting the project's goal of long-term sustainability.
* **Voltage Profile:** Unlike other chemistries, $LiFePO_4$ maintains a stable voltage plateau during discharge, ensuring the cutting motor maintains consistent RPM and torque.

# The Role of the BMS (Battery Management System)

A dedicated management layer is integrated into the pack to regulate cell health and safety.

* **Over-Discharge Protection:** Prevents the motors from draining the cells below safe voltage limits, which would otherwise cause permanent chemical damage.
* **Cell Balancing:** Ensures each series-connected cell reaches the same state of charge, preventing localized overheating and maximizing usable capacity.
* **Short-Circuit Mitigation:** Provides a hardware-level disconnect in the event of a motor stall or wiring fault.



# System-Level Impact

Implementing a custom $LiFePO_4$ pack within the mower’s architecture provides:

* **High Power Density:** Reduces the overall weight of the robot, decreasing the energy required for propulsion and increasing overall efficiency.
* **High Current Delivery:** Provides the necessary "burst" energy for the cutting motor when encountering thick vegetation, which the solar panel cannot provide alone.
* **Decoupled Charging:** Allows the robot to charge via the solar subsystem even when the main control system is in a low-power state.

This configuration ensures that the mower has a reliable, safe, and long-lasting energy reservoir that perfectly complements the high-voltage output of the solar harvesting subsystem.