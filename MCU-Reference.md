**Page Sections:**
- [Flashing Firmware](#---flashing-firmware)
- [BigTreeTech BTT MMB CAN v1](#bigtreetech-btt-mmb-can-v1)
- [Fysetc ERB v2](#fysetc-erb-v2)
- [Mellow CAN v1](#mellow-can-v1)
- [Mellow CAN v2](#mellow-can-v2)
- [ERCF Easy Brd v1.1](#ercf-easy-brd-v11)
<!-- - [BigTreeTech BTT MMB CAN v2.0](#bigtreetech-btt-mmb-can-v20) -->
<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Flashing Firmware

When using any MCU with Klipper, it is important to first flash Klipper firmware. Follow these steps to flash your MCU with Klipper firmware.

> [!IMPORTANT]
> For MCU's using CANbus, follow [this guide](https://canbus.esoterical.online/toolhead_flashing.html).

1. SSH (PuTTy) into your Raspberry Pi
2. Run the following commands:

    ```
    cd ~/klipper
    make menuconfig
    ```

3. Enter your MCU board's firmware settings, as explained later in this page.
4. Save (Q)
5. Run the following command:

  > [!TIP]
  > To find your serial port, open a new SSH window, unplug your controller board, and 
  run:
  > ```
  > ls /dev/serial/by-id
  > ```
  > Next, plug in your controller board, and re-run the command. The newly added line is your controller's serial address.
  

  ```
  make flash FLASH_DEVICE=/dev/serial/by-id/<your-mcu-id>
  ```

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Reference of Popular MCU's used for MMU Designs

### BigTreeTech BTT MMB CAN v1

**[Firmware Guide](https://canbus.esoterical.online/toolhead_flashing/common_hardware/BigTreeTech%20MMB%20CAN%20V1.0/README.html)**

<p align="center"><img src="Mcu-Reference/MMB_CAN_v1.0_Pinout.jpg" alt="MMB_CAN_v1.0_Pinout"></p>

<br>

<!--
### BigTreeTech BTT MMB CAN v2.0
<p align="center"><img src="Mcu-Reference/MMB_CAN_v1.0_Pinout.jpg" alt="MMB_CAN_v1.0_Pinout"></p>

<br>
-->

### Fysetc ERB v2

<p align="center"><img src="Mcu-Reference/ERB_V2_Pinout_White.png" alt="ERB_v2_Pinout_White"></p>

<img width="695" alt="Screenshot 2024-11-10 at 5 00 22 PM" src="https://github.com/user-attachments/assets/7b0513c7-45eb-4249-bbbf-992ea9c846d5">

ERCF v2 Connection Diagram:
<p align="center"><img src="Mcu-Reference/ERB_v2_Connections.png" alt="ERB_v2_Connections"></p>

<br>

### Mellow CAN v1

**[Firmware Settings](https://canbus.esoterical.online/toolhead_flashing/common_hardware/Mellow%20Fly%20ERCF/README.html)**

<p align="center"><img src="Mcu-Reference/Mellow_CAN_v1.png" alt="Mellow_CAN_v1"></p>

<br>

### Mellow CAN v2

**[Firmware Settings](https://canbus.esoterical.online/toolhead_flashing/common_hardware/Mellow%20Fly%20SB2040/README.html)**

<p align="center"><img src="Mcu-Reference/Mellow_CAN_v2.png" alt="Mellow_CAN_v2"></p>

<br>

### ERCF Easy Brd v1.1

<p align="center"><img src="Mcu-Reference/Easy_Brd_Pcb.jpg" alt="Easy_Brd_Pcb"></p>

![flashing](https://github.com/user-attachments/assets/9ae8fd14-87ae-46b5-b367-34ab1c8aaee1)
