---
layout: default
title: Manual Installation
nav_order: 4
---

# Manual Installation

## Use this page if [Easy Mode](https://docs.asc.com/EasyModeInstall.html) won't work for you (for example, you don't have a computer with Chrome or Edge), or if you'd rather build the firmware yourself in ESPHome Device Builder.

You'll end up with the **same ASC firmware** as Easy Mode, and you'll still get firmware update notifications in Home Assistant. It's a few more clicks, and the first build takes a while, but there's no YAML editing beyond one copy and paste.

> **Power users:** if you want to build from the full YAML instead, skip to [Expert: build from the full YAML](#expert-build-from-the-full-yaml) at the bottom.

---

## What you'll need

- **Your device and the USB cable that came in the box.** The cable has to carry **data**, and charge-only cables are a very common source of grief.
- **Home Assistant with ESPHome Device Builder installed.** See [Requirements](https://docs.asc.com/requirements.html) if you don't have that yet.
- **Somewhere to plug the device in:** either a computer running **Chrome or Edge**, or a free USB port on your **Home Assistant machine** (handy if you only have a phone or tablet).
- **Your 2.4 GHz Wi-Fi name and password.** These devices do **not** support 5 GHz networks.
- **About 15 minutes.** The first build alone can take 5 minutes or more.

---

## 1) Create a new configuration in Device Builder

- In Home Assistant, open **ESPHome Builder** from the sidebar.
- Click **+ Create device**, then **Advanced set up options**, then **Empty Configuration**.

<!-- SCREENSHOT: images/manual_1_create_device.png
     "Create configuration" dialog with "Advanced set up options" expanded and "Empty Configuration" visible -->

- Type any name you like, for example **Bedroom SlumberTek**, and click **Finish setup**.

This name is only used for the file in Device Builder. In Home Assistant your device will show up as **SlumberTek xxxxxx** or **TTBlue xxxxxx**, where xxxxxx is the end of its MAC address, so every device gets a unique name. You can pick a nicer name in step 2 or rename it in Home Assistant afterwards.

---

## 2) Replace the starter code with the ASC code

Device Builder opens your new configuration with some starter code already in it. **Select all of it, delete it,** and paste in the block for your device.

**SlumberTek**

```yaml
substitutions:
  name: slumbertek
  friendly_name: SlumberTek

packages:
  asc: github://AppliedSensorCo/ASC-product-code/SlumberTek/SlumberTek_ESPHome.yaml@main

wifi:
  ssid: !remove
  password: !remove
```

**TrampleTek Blue**

```yaml
substitutions:
  name: ttblue
  friendly_name: TTBlue

packages:
  asc: github://AppliedSensorCo/ASC-product-code/TrampleTekBlue/TrampleTek_WebUSB_ESPHome.yaml@main

wifi:
  ssid: !remove
  password: !remove
```

Click **Save**.

<!-- SCREENSHOT: images/manual_2_paste_code.png
     Device Builder editor showing the SlumberTek block pasted in, Save button visible -->

### What these lines do
- **`packages:`** pulls ASC's firmware straight from our GitHub, the same code Easy Mode installs.
- **`name:`** please leave this one as it is. It's used behind the scenes, and changing it can cause problems.
- **`friendly_name:`** you can change this to something like `Master Bed` if you want. Home Assistant will show it as **Master Bed xxxxxx**. You can also just rename the device in Home Assistant later.
- **`!remove`** keeps your Wi-Fi out of the firmware. You'll give the device your Wi-Fi in step 4 instead, and that's what lets future firmware updates keep your Wi-Fi.

---

## 3) Build and install over USB

- Plug the device in with the USB cable from the box.
- Click **Install** and pick where the device is plugged in:
  - **Plug into this computer** if it's plugged into the computer you're using right now (Chrome or Edge only).
  - **Plug into your Home Assistant server** if it's plugged into your Home Assistant machine.

<!-- SCREENSHOT: images/manual_3_install_options.png
     "How do you want to install the firmware?" dialog showing the three options -->

- Wait for the build. **The first one takes 5 minutes or more**, and you'll mostly see a spinning circle. That's normal, it's building the firmware from scratch.

### If you picked "Plug into this computer"
- When it says **Firmware built**, click **Open USB flasher**. A new tab opens.
- Click **Connect & install** and pick your device's port. On most computers it's called **USB JTAG/serial debug unit**. If you're not sure which one it is, unplug the device and plug it back in while the list is open, and watch which one disappears and comes back.
- Keep that tab in front until it finishes. Switching tabs can interrupt the install.

<!-- SCREENSHOT: images/manual_3a_open_usb_flasher.png   ("Firmware built" with the Open USB flasher button) -->
<!-- SCREENSHOT: images/manual_3b_connect_install.png    (ESPHome Web "Connect & install" page) -->
<!-- SCREENSHOT: images/manual_3c_serial_port.png        (Chrome serial port picker, USB JTAG/serial debug unit highlighted) -->

### If you picked "Plug into your Home Assistant server"
- Device Builder shows a list of serial ports on your Home Assistant machine. Pick the one tagged **ESP DEVICE** (usually **/dev/ttyACM0**, called **USB JTAG/serial debug unit**).
- When it finishes, Device Builder switches to the device's logs. Seeing **Network not connected** there is expected, the device gets your Wi-Fi in the next step.

<!-- SCREENSHOT: images/manual_3d_ha_serial_port.png   (Device Builder "Select a serial port" with /dev/ttyACM0 ESP DEVICE) -->

If the install won't start or times out, put the device into [Boot Mode](https://docs.asc.com/bootmode.html) and try again.

---

## 4) Connect the device to your Wi-Fi

The device doesn't know your Wi-Fi yet, so about a minute after the install it starts its own hotspot:

- SlumberTek: **SlumberTek Fallback Hotspot**
- TrampleTek Blue: **TTBlue Fallback Hotspot**

To connect it:

- **Put your phone in airplane mode, then turn just Wi-Fi back on.** The hotspot has no internet, and without this your phone may quietly jump back to your home network.
- Join the hotspot (there's no password).
- A sign-in page should pop up. If it doesn't, open a browser and go to **http://192.168.4.1**.
- Pick your Wi-Fi network, type your password, and save. The device restarts and joins your network.

Step by step pictures are on [Reconnect after Factory Reset](https://docs.asc.com/SlumberTekReconnect.html). It's written for SlumberTek, but TrampleTek Blue works the same way, only the hotspot name is different.

---

## 5) Add the device to Home Assistant

- Go to **Settings → Devices & services**. Your device should show up under **Discovered** as **SlumberTek xxxxxx** or **TTBlue xxxxxx**.
- Click **Add**, then **Submit**, pick an area, and click **Finish**. There's no encryption key to enter.

<!-- SCREENSHOT: images/manual_5_discovered.png
     ESPHome integration page showing the device under Discovered with the Add button -->

**Don't see it?** Open the **ESPHome** integration, click **Add device**, and type the device's address: `slumbertek-xxxxxx.local` or `ttblue-xxxxxx.local` (xxxxxx is the end of the MAC address), or its IP address from your router. Leave the port at 6053.

You're done! Firmware updates will show up on the device's **Firmware** entity in Home Assistant, just like an Easy Mode install, and your Wi-Fi is kept through updates.

---

## Things that look odd but are normal

- **Device Builder says "Status tracking is unavailable while name_add_mac_suffix is set."** The MAC address ending is what keeps every device's name unique, so Device Builder can't show it as online. Home Assistant can, and that's the one that matters.
- **Device Builder shows an "API traffic is unencrypted" warning.** Easy Mode installs work the same way.
- **Device Builder always says "This device hasn't been installed yet."** Same reason as the status tracking. Install firmware updates from the **Firmware** entity in Home Assistant, not from Device Builder.
- **Save shows an error from inside the ASC file.** Device Builder only downloads the ASC code once a day, so it may be using an older copy. Wait a day and try again, or ask on [Discord](https://discord.gg/cB9P6NmYJg).

---

## Expert: build from the full YAML

If you run ESPHome some other way (Docker, the command line, your own dashboard) or want to change the code, the full YAML files are here:

- [SlumberTek YAML](https://github.com/AppliedSensorCo/ASC-product-code/blob/main/SlumberTek/SlumberTek_ESPHome.yaml)
- [TrampleTek Blue YAML](https://github.com/AppliedSensorCo/ASC-product-code/blob/main/TrampleTekBlue/TrampleTek_WebUSB_ESPHome.yaml)

A few things to keep if you build your own:

- **`wifi: output_power: 8.5dB`. Please don't skip this one.** It works around a known issue with the [boards](https://www.wemos.cc/en/latest/c3/c3_mini.html) we use ([more details](https://community.home-assistant.io/t/unable-to-connect-to-wifi-auth-expired-and-association-expired/678570/2)). Without it, Wi-Fi and updates over the air won't be reliable. It barely affects range.
- **`name_add_mac_suffix: true`**, so names stay unique.
- **The `update:` and `ota:` sections**, if you want update notifications in Home Assistant.
- **Wi-Fi:** if you put your Wi-Fi name and password in your YAML, they're built into your firmware. Installing an ASC update from Home Assistant replaces that firmware, and the device will fall back to its hotspot until you reconnect it (step 4 above). Setting Wi-Fi through the hotspot instead avoids that.

---

## Next Steps
Move on to understanding the [UI elements of TrampleTek Blue](https://docs.asc.com/usingHAui.html) or the [UI elements of SlumberTek](https://docs.asc.com/SlumberTek.html).

Please join the [ASC Discord server](https://discord.gg/cB9P6NmYJg) if you have questions or comments about this page.
