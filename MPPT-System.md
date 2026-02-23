**MPPT Subsystem**
# Overview

The photovoltaic module operates at a maximum power voltage of 20.84 V, while the actuation system is based on a 12 V DC bus. Due to this voltage mismatch, a regulated power conversion stage is required.

An MPPT (Maximum Power Point Tracking) charge controller is implemented between the solar panel and the battery subsystem to ensure optimal energy harvesting and stable charging.

**Energy flow:**

Solar Panel → MPPT → 12 V Battery → Motor Bus

**Electrical Justification**

At standard test conditions:

Maximum Power: 50 W

Maximum Power Voltage (Vmp): 20.84 V

Maximum Power Current (Imp): 2.40 A

The MPPT maintains operation near the maximum power point and performs controlled buck conversion to the 12 V battery domain.

**Without MPPT:**

Panel voltage would collapse toward battery voltage

Extracted power would decrease significantly

Charging efficiency would degrade

The MPPT dynamically adjusts the DC-DC converter duty cycle to maximize power transfer.

Power Availability in a 12 V Architecture

Under ideal irradiance:

Available current at 12 V ≈ 50 W / 12 V ≈ 4.1 A

This current supports battery charging but does not cover high transient motor startup currents. Therefore, the battery functions as a power buffer.

The solar subsystem primarily:

Extends runtime

Reduces battery discharge rate

Improves energy sustainability

It does not directly supply high-current motor peaks.

System-Level Impact

Using a ~21 V MPP panel with MPPT regulation in a 12 V robotic system provides:

Sufficient voltage headroom for efficient buck conversion

Stable charging under irradiance variation

Improved solar utilization

Increased battery lifespan

This configuration enables renewable-assisted operation while maintaining electrical stability for the 12 V motor system.