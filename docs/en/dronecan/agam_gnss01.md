# Agam GNSS01 CAN

<Badge type="tip" text="main (PX4 v2.0)" />

The [Agam GNSS01 CAN](https://www.agamrobotics.com/product-page/agamgnss-can) is an L1 GNSS receiver that connects to the flight controller using [DroneCAN](../dronecan/index.md).
It is based on the u-blox NEO-M9N and includes a compass, barometer, IMU, safety switch, buzzer and LEDs.
It can track four GNSS constellations at once, and has two CAN connectors so that other CAN devices can be connected through it.

![Agam GNSS01 CAN: black triangular GNSS module on a mast, with the Agam Robotics logo at the front and the safety switch at the rear](../../assets/hardware/gps/agam/agam_gnss01.webp)

## Specifications {#specifications}

- **Receiver:** u-blox NEO-M9N
- **Constellations:** GPS, Galileo, GLONASS, BeiDou (up to four concurrently), QZSS, SBAS
- **Bands:** L1
- **Protocol:** u-blox UBX (between the receiver and the module's processor)
- **Update rate:** 8Hz (PX4 default)
- **Position accuracy:** 1.5m CEP (with SBAS), 2.0m CEP (without SBAS)
- **Time to first fix:** Under 25s (cold start), under 2s (hot start)
- **Compass:** Bosch BMM350
- **Barometer:** Bosch BMP390 (off by default; see [PX4 Configuration](#px4_configuration))
- **IMU:** InvenSense ICM-42688-P (not used by PX4 by default)
- **Other:** Safety switch, buzzer, LEDs
- **Antenna:** Integrated 18 x 18mm ceramic patch (ANT-GNSSCP-TH18L1)
- **Processor:** STM32F412CE, running [PX4 DroneCAN Firmware](../dronecan/px4_cannode_fw.md)
- **Interface:** DroneCAN, two CAN connectors
- **Connectors:** 4-pin JST-GH (CAN, x2), 6-pin JST-SH (debug)
- **Input voltage:** 5V (CAN connector)
- **Operating temperature:** -25°C to +85°C
- **Dimensions:** 62.47 x 54.39mm triangular board (without enclosure)
- **Weight:** 38g (with enclosure), 19.5g (without enclosure)
- **Origin:** Designed, manufactured and assembled in India

## Where to Buy {#store}

- [Agam GNSS01 CAN](https://www.agamrobotics.com/product-page/agamgnss-can) (with enclosure, or OEM version without enclosure and mounts)

## Receiver Configuration {#receiver_configuration}

The module runs [PX4 DroneCAN Firmware](../dronecan/px4_cannode_fw.md), and works with PX4 without changing its configuration.

If needed, you can set the following parameters on the module itself (see [QGC CANNODE Parameter Configuration](../dronecan/index.md#qgc-cannode-parameter-configuration)):

- [CANNODE_TERM](../advanced_config/parameter_reference.md#CANNODE_TERM): Set to `1` if the module is the last node on the CAN bus, to enable its termination resistor (off by default).
- [CANNODE_NODE_ID](../advanced_config/parameter_reference.md#CANNODE_NODE_ID): Set to `1`–`125` for a static node ID.
  The default (`0`) uses dynamic node allocation.

To update the firmware from the flight controller's SD card, follow the instructions in [DroneCAN > Firmware Update](../dronecan/index.md#firmware-update).
To build it yourself, see [PX4 DroneCAN Firmware > Building the Firmware](../dronecan/px4_cannode_fw.md#building-the-firmware), using these targets:

- Firmware: `agam_gnss01_default`
- Bootloader: `agam_gnss01_canbootloader`

The bootloader can only be flashed over SWD, using the debug connector (see [Pinouts](#pinouts)).

## Hardware Setup {#hardware_setup}

### Mounting {#mounting}

Mount the receiver with the Agam Robotics logo pointing towards the front of the vehicle (and the connectors towards the rear), as far away from the flight controller and other electronics as possible, and with a clear view of the sky.
For more information, see [Mounting a Compass](../assembly/mount_gps_compass.md).

### Pinouts {#pinouts}

The two CAN connectors are 4-pin JST-GH, and have the same pinout:

| Pin | Signal |
| --- | ------ |
| 1   | VCC 5V |
| 2   | CAN_H  |
| 3   | CAN_L  |
| 4   | GND    |

The debug connector is a 6-pin JST-SH that follows the [Pixhawk Debug Mini](../debug/swd_debug.md#pixhawk-debug-mini) pinout.
It provides SWD and the [System Console](../debug/system_console.md).

### Wiring {#wiring}

Connect either CAN connector to a `CAN` port on the flight controller (such as `CAN1`), using a 4-pin JST-GH CAN cable.
The module is powered from the CAN port.
The other connector can be used to connect the next device on the bus.

If the module is the last node on the bus, enable its termination resistor (see [Receiver Configuration](#receiver_configuration)).
For more information, refer to the [CAN Wiring](../can/index.md#wiring) instructions.

## PX4 Configuration {#px4_configuration}

::: info
The flight controller needs an SD card to allocate node IDs and to update the module's firmware.
Without one the module is not assigned a node ID, and is not detected.
:::

Enable DroneCAN by setting [UAVCAN_ENABLE](../advanced_config/parameter_reference.md#UAVCAN_ENABLE) to `2` (`Sensors Automatic Config`), or `3` if you also use [DroneCAN ESCs](../dronecan/escs.md), and reboot.
The GNSS and compass subscriptions ([UAVCAN_SUB_GPS](../advanced_config/parameter_reference.md#UAVCAN_SUB_GPS), [UAVCAN_SUB_MAG](../advanced_config/parameter_reference.md#UAVCAN_SUB_MAG)) are enabled by default.

Set the position of the antenna relative to the vehicle's centre of gravity using [SENS_GNSS0_OFFX](../advanced_config/parameter_reference.md#SENS_GNSS0_OFFX), [SENS_GNSS0_OFFY](../advanced_config/parameter_reference.md#SENS_GNSS0_OFFY) and [SENS_GNSS0_OFFZ](../advanced_config/parameter_reference.md#SENS_GNSS0_OFFZ).

Optionally, set the following parameters and reboot:

- [UAVCAN_SUB_BARO](../advanced_config/parameter_reference.md#UAVCAN_SUB_BARO) to `1` to use the module's barometer.
- [UAVCAN_SUB_BTN](../advanced_config/parameter_reference.md#UAVCAN_SUB_BTN) to `1` to use the module's safety switch.
  You also need to set [COM_SAFETY_MODE](../advanced_config/parameter_reference.md#COM_SAFETY_MODE) to `1` or `2`, as the safety switch is ignored by default.

For more information, see [DroneCAN > GPS](../dronecan/index.md#gps).

## LED Meanings {#led_meanings}

The status LED (`STATUS` on the enclosure) shows the state of the module:

| LED colour                        | Status indicator              | Description                                                                                                                                                         |
| --------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Green, blinking slowly            | Waiting for CAN bus           | The module is detecting the CAN bus bit rate.                                                                                                                       |
| Blue, blinking                    | Waiting for node ID           | The module is waiting for the flight controller to allocate a node ID.                                                                                              |
| Green and blue, blinking together | Node ID allocated or updating | A node ID has been allocated, or a firmware update is in progress.                                                                                                  |
| Green, blinking fast              | Normal operation              | The module's firmware is running.                                                                                                                                   |
| White, blinking fast              | Receiver passthrough          | The safety switch was held while powering up, which connects the GNSS receiver directly to the debug connector. Power cycle the module without pressing the switch. |
| Red, blinking                     | Firmware update error         | See [Status LED Blinks Red](#status-led-blinks-red).                                                                                                                |

The green GPS fix LED blinks when the receiver has a fix.
The safety switch LED is not used by PX4, and stays off.

## Testing {#testing}

In the [QGroundControl MAVLink Console](../debug/mavlink_shell.md#qgroundcontrol-mavlink-console), run `uavcan status`.
The module should be listed under `Online nodes` with mode `OPERAT`, and the `gnss`, `mag` and (if enabled) `baro` sensors should each show a channel with the module's node ID.

Run `listener sensor_gnss` to see the published data, including the fix type and number of satellites.
`fix_type` is `3` for a 3D fix.

## Troubleshooting {#troubleshooting}

### Module Not Detected

If the module is not listed by `uavcan status`:

- Make sure the flight controller has an SD card installed.
- If the module is only connected to `CAN2`, set a static node ID (see [Receiver Configuration](#receiver_configuration)), as PX4 does not [allocate node IDs](../dronecan/index.md#node-id-allocation) on that port.
- Check that the CAN cable is fully inserted at both ends.
  If `RX frames` stays at `0` for the port that the module is connected to, nothing is being received from the bus.

### Status LED Blinks Red

There was an error updating the module's firmware:

- Make sure the flight controller has an SD card installed.
- Make sure the module has `agam_gnss01_canbootloader` installed before flashing `agam_gnss01_default`.
- Remove binaries from the root and `ufw` directories of the SD card, then build and flash again.

## Further Information {#further_information}

- [Agam GNSS01 CAN Documentation](https://agamrobotics.gitbook.io/docs/gnss-and-rtk-systems/agam-gnss01-can) (agamrobotics.gitbook.io)
