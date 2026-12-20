# Board devices and functions

This is the canonical device reference for **PESB**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Hardware source: the project overview and board track/header illustrations. A component schematic revision is not applicable to the passive stripboard.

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
