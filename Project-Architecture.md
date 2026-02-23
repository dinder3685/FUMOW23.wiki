Project Architecture
I. System-Level Architecture

The proposed solar-powered autonomous lawn mower is structured as a modular cyber-physical system integrating renewable energy harvesting, energy storage, power electronics, actuation, and embedded control.

The architecture is divided into four primary subsystems:

Energy Generation Subsystem

Energy Storage and Management Subsystem

Actuation Subsystem

Embedded Control Subsystem

A future Autonomous Navigation Subsystem is planned but not yet implemented.

II. Energy Generation and Storage Architecture

The system is powered by a 50 W photovoltaic panel. The output of the panel is regulated using a Maximum Power Point Tracking (MPPT) charge controller to maximize energy extraction under variable irradiance conditions.

The regulated output feeds a custom-designed battery pack equipped with a Battery Management System (BMS). The BMS provides:

Overcharge protection

Over-discharge protection

Overcurrent protection

Cell balancing

The battery serves as the primary energy buffer, ensuring continuous operation independent of real-time solar availability.

Energy flow can be summarized as:

Photovoltaic Panel → MPPT → Battery Pack → Load Distribution Network

III. Power Distribution Strategy

The power distribution network is separated into two domains:

A. High-Power Domain

Four drive motors (locomotion)

Two brushless cutting motors

These loads are characterized by high transient current demand and are electrically isolated from low-power electronics to mitigate noise and voltage instability.

B. Low-Power Domain

Microcontroller

Control circuitry

Future sensor modules

This separation enhances system robustness and improves electromagnetic compatibility.

IV. Actuation Subsystem

The mechanical actuation system consists of:

Four drive motors for differential mobility

Two brushless motors for the cutting mechanism (trimmer-line based system)

Motor control is implemented via appropriate driver or ESC modules, depending on motor type. The actuation subsystem is dimensioned according to torque and current requirements of lawn mowing operations.

V. Embedded Control Architecture

The control layer is implemented using a microcontroller-based architecture responsible for:

Motor control logic

Power state monitoring

Safety enforcement mechanisms

Future navigation integration

The firmware is structured to allow modular extension for autonomous behavior and sensor fusion algorithms.

VI. Design Considerations

The architecture was developed with the following design constraints:

Energy autonomy

Modularity

Electrical safety

Scalability

Cost efficiency

Unlike conventional gasoline-based lawn mowers, the proposed architecture eliminates fossil fuel dependency and enables renewable-powered operation without grid connection.