# 3MS Quickstart

**Page Sections:**

- [Cloning Happy Hare Repo](#---cloning-happy-hare-repo)
- [Running Beta Installer](#---running-beta-installer)
- [Selecting your Configuration](#)

This quickstart guide explains how to install Happy Hare firmware for use with the [3MS](https://github.com/3DCoded/3MS) modular multimaterial system. 

> [!IMPORTANT]
> 3MS support is currently in a beta state.

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Cloning Happy Hare Repo

First, download the Happy Hare repository onto your Raspberry Pi using the `git` tool. Log into your Raspberry Pi via SSH (PuTTy on Windows):

```
ssh pi@klippy.local
```

> [!NOTE]
> Replace `klippy.local` with your Raspberry Pi's hostname. If you use a different username than `pi`, replace `pi` with your custom username.

Now, clone the Happy Hare repository onto your Raspberry Pi:

```
cd ~
git clone https://github.com/moggieuk/Happy-Hare.git
```

Happy Hare is now downloaded onto your Raspberry Pi. The next step is installing it.

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Running Beta Installer

To install Happy Hare firmware, run the following commands on your Raspberry Pi through SSH:

```
cd ~/Happy-Hare
./install.sh -i -b v3beta
```

This will open the interactive installer. You will be presented by several options, each of which are explained below.

### 1. MMU Type

This is the type of MMU you are setting up. In this case, it is a 3MS. Find it in the list, and type the number located next to it.

<img width="386" alt="Screenshot 2024-11-07 at 5 56 31 PM" src="https://github.com/user-attachments/assets/c37ef647-cf1d-4649-b9b4-b64341cf01f0">

### 2. Number of Gates

The installer will then ask for the number of gates you have. This corresponds to how many filament units you have set up on your 3MS. Type the number and press enter.

> [!NOTE]
> In the screenshot below, three filament units are present, so the number `3` is entered.

<img width="389" alt="Screenshot 2024-11-07 at 5 59 20 PM" src="https://github.com/user-attachments/assets/ff437c53-152e-4fb7-8e3e-22876569673b">

### 3. Control Board

Next, the installer will ask which controller you are using. If your controller is in the list, type the number next to its name in the list, and press enter. If not, press the number next to `Not in list / Unknown`. 

<img width="304" alt="Screenshot 2024-11-07 at 6 02 14 PM" src="https://github.com/user-attachments/assets/8a38becd-926d-4940-a25f-987172d0b435">

### 4. Serial Port

The installer will attempt to locate the serial port of your selected control board. If the displayed port is correct, type `y` and press enter. If not, type `n` and press enter.

> [!TIP]
> If you're unsure about the serial port, open a new SSH window, unplug your controller board, and run:
> ```
> ls /dev/serial/by-id
> ```
> Next, plug in your controller board, and re-run the command. The newly added line is your controller's serial address.

<img width="577" alt="Screenshot 2024-11-07 at 6 07 30 PM" src="https://github.com/user-attachments/assets/1af43a57-4905-44fa-901b-c4502d877717">

---

> [!IMPORTANT]
> Every other question the installer asks you after this point is **optional** and is not strictly required for a successful 3MS setup. However, most of these options are nice quality-of-life features, so they're worth looking over.

### 5. LEDs

Choose whether or not you want LEDs enabled for your 3MS.

<img width="433" alt="Screenshot 2024-11-07 at 6 10 05 PM" src="https://github.com/user-attachments/assets/dbaf5aa6-fcad-48c1-8d04-81b599f90a98">

### 6. EndlessSpool

Choose whether or not you want Endless Spool to be enabled. This let Happy Hare automatically load another spool if your current spool runs out.

<img width="753" alt="Screenshot 2024-11-07 at 6 11 08 PM" src="https://github.com/user-attachments/assets/5be79a54-e869-4871-b6eb-cc0b2a8afaa7">

### 7. printer.cfg

This is usually set to `y` on new Happy Hare installations, and `n` on existing ones.

<img width="641" alt="Screenshot 2024-11-07 at 6 11 56 PM" src="https://github.com/user-attachments/assets/20cc31a1-5452-4390-b01c-5414408dacb0">

---

🎉 Happy Hare is successfully installed! If you selected one of the default control boards, you don't need to follow the rest of this guide. If you selected `Not in list / Unknown`, read on.

