# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/PESB-Pi-Experimenter-Strip-Board/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/PESB-Pi-Experimenter-Strip-Board/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/PESB-Pi-Experimenter-Strip-Board/blob/e71eada6db8ca3a2f6107f4aff81b32657c8bbac/Datasheets%20and%20Information/Diagrams/pesb-Board-Devices-and-Interfaces-1.2504.102-r2.pdf?v=27d47bd5aed8843e" target="_blank" rel="noopener noreferrer">Printable PDF — PESB — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/PESB-Pi-Experimenter-Strip-Board/e71eada6db8ca3a2f6107f4aff81b32657c8bbac/Datasheets%20and%20Information/Diagrams/pesb-Board-Devices-and-Interfaces-1.2504.102-r2.png?v=0633e5dad1885c83" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/PESB-Pi-Experimenter-Strip-Board/e71eada6db8ca3a2f6107f4aff81b32657c8bbac/Datasheets%20and%20Information/Diagrams/pesb-Board-Devices-and-Interfaces-1.2504.102-r2.png?v=0633e5dad1885c83" alt="PESB board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **PESB**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Hardware source for the passive header and track diagram: **PESB STEM SDK 1.2504.102.sch**, revision **1.2504.102**.

PESB is a passive prototyping board. There is no fixed onboard device inventory or board firmware beyond the header and tracks; the user-added circuit determines the drivers required.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| Stripboard tracks and Pi header | Expose the Raspberry Pi connections and provide prototyping tracks for user-added circuitry. | No fixed controller or sensor protocol; software depends on the components added by the user |

## Interface and component references

See the project Wiki home for the board connection and layout illustrations.

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

This reference does not imply that board firmware is supplied. For host-controlled or passive boards, use the host application and the device interface described above.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
