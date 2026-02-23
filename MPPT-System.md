MPPT Subsystem
Overview

The photovoltaic module operates at a maximum power voltage of 20.84 V, whereas the actuation system is designed around a 12 V bus. This voltage mismatch necessitates an intermediate power conversion stage.

An MPPT (Maximum Power Point Tracking) charge controller is therefore implemented between the solar panel and the battery subsystem.

System energy path:

Solar Panel → MPPT → 12 V Battery → Motor Bus

Electrical Rationale

At standard test conditions:

Maximum Power: 50 W

Maximum Power Voltage: 20.84 V

Maximum Power Current: 2.40 A

The MPPT maintains the panel near its maximum power point and performs controlled buck conversion to the 12 V battery domain.

If the panel were directly connected to the battery:

Operating voltage would collapse toward battery voltage

Extracted power would be significantly reduced

Charging efficiency would degrade

The MPPT prevents this by dynamically adjusting the duty cycle of the DC-DC stage to maintain optimal operating conditions.

Power Availability in a 12 V System

Under ideal irradiance:

Available current at 12 V ≈ 50 W / 12 V ≈ 4.1 A

This current is sufficient for battery charging but insufficient to directly sustain motor startup peaks. Therefore, the battery acts as a transient power buffer.

The solar subsystem primarily:

Extends operational runtime

Reduces depth of discharge

Supports partial energy autonomy

It does not directly drive high-current loads.

System-Level Significance

The combination of a ~21 V MPP panel with MPPT regulation is electrically consistent with a 12 V motor architecture because it:

Provides sufficient voltage headroom for efficient buck conversion

Ensures stable charging under temperature and irradiance variations

Improves overall energy utilization

Enhances battery lifespan

This configuration enables a renewable-assisted 12 V robotic platform with improved operational sustainability.