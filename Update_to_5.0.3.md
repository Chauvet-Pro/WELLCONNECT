# Manual Update Guide: Box Firmware 5.0.3 (WebUI)

Use this guide to update a box to firmware **5.0.3** from a computer, through the box's WebUI. It works from any older firmware (1.x, 2.x, 3.x, 4.x, 5.0.0 to 5.0.2).

If the box can reach the internet, the phone app's **Upgrade** button is easier. Use this guide when that isn't possible or fails, for example with a ["GitHub could not fetch"](GitHubIssue.md) error.

> [!IMPORTANT]
> **Back up your project in the phone app before you start.**
> Use phone app **5.0.x** with this firmware.

---

## 🛠 What You Need

1. **WebUI 5.1.0:** [`webui_v5.1.0.zip`](https://github.com/Chauvet-Pro/WELLCONNECT/raw/refs/heads/main/firmware/webui_v5.1.0.zip)
2. **Box firmware 5.0.3:** [`well_connect_firmware_v5.0.3.zip`](https://github.com/Chauvet-Pro/WELLCONNECT/raw/refs/heads/main/firmware/well_connect_firmware_v5.0.3.zip) (about 70 MB)
3. A computer with an Ethernet port (or USB Ethernet adapter) and a CAT-5 or better Ethernet cable.

> [!NOTE]
> **Do not unzip or rename the files.** Upload each `.zip` exactly as downloaded. The WebUI checks the file name (`webui_v…` or `well_connect_firmware_v…`) to know what you are installing.

---

## 🌐 Network Setup

The WebUI is always at **`192.168.2.1`**. This address can't be changed. The Art-Net/sACN address in the box's settings (often `2.0.0.x`) is separate and is not used here.

1. Connect the computer to the box with the Ethernet cable.
2. Give the computer a static IP address:
   - **IP address:** `192.168.2.100`
   - **Subnet mask:** `255.255.255.0`
   - Leave the router/gateway empty.
3. Turn off Wi-Fi on the computer if the browser can't reach the box.

> [!NOTE]
> The WebUI only starts up during the first **30 minutes** after the box is powered on. If `192.168.2.1` doesn't load, power-cycle the box and try again. On 5.x boxes, opening **Info > Web Address** on the box also starts it.

---

## 📥 Installation Steps

Do the two stages in order. **Do not disconnect power while an upload is in progress.**

### Stage 1: Update the WebUI to 5.1.0

1. **Power on** the box and wait for the home screen.
2. In a web browser, go to **`http://192.168.2.1`**.
3. Click **Upgrade** to open the **Firmware Manager**.

   ![WebUI home page with the Upgrade button](images/update_5.0.3/webui_home.png)

4. Click **Choose File** and select `webui_v5.1.0.zip`.
5. Click **Upgrade** and wait for **"Upgrade successful! Please restart the Connect box"**.

   ![Upgrade successful message](images/update_5.0.3/webui_upgrade_successful.png)

6. **Power-cycle** the box.

> If the WebUI is already 5.1.0, the upload reports that there is no update. That's fine; go on to Stage 2.

### Stage 2: Update the Box Firmware to 5.0.3

1. Wait for the box to finish starting, then go to **`http://192.168.2.1`** again and open **Upgrade**.
2. Click **Choose File** and select `well_connect_firmware_v5.0.3.zip`. The button shows the file name.

   ![Firmware Manager with the 5.0.3 firmware file chosen](images/update_5.0.3/webui_file_chosen.png)

3. Click **Upgrade**. The upload is about 70 MB, so the progress bar takes a little while. Then the box installs it (about 1 minute).
4. Wait for **"Upgrade successful! Please restart the Connect box"**.
5. **Power-cycle** the box.

> [!IMPORTANT]
> **The first start after updating takes longer than usual.** Boxes coming from firmware older than 5.0.2 install a new runtime (Node 26) on this first start. Leave the box powered on until the home screen appears.

### Stage 3: Check the Version

On the box, turn the knob to **Info > Firmware Version**. It should show **5.0.3**.

Then reconnect the phone app and restore your project if needed.

---

## ❓ Troubleshooting

| Problem | What to do |
|:--------|:-----------|
| `192.168.2.1` doesn't load | Check the cable and the computer's static IP, then power-cycle the box and try again within 30 minutes. |
| "Invalid file name" | The file was renamed. Download it again and upload it without renaming. |
| The upload says the version is already installed | The box is already on that version. Check **Info > Firmware Version**. |
| The box still shows the old version after updating | If 5.0.3 can't start, the box automatically goes back to the previous version so it stays usable. In the WebUI's **Upgrade** page, download the debug logs and send them to support. |
| "GitHub could not fetch" in the phone app | See the ["GitHub could not fetch" Fix](GitHubIssue.md). |

> [!CAUTION]
> **Destroy Data** in the WebUI erases all projects and settings on the box. You do not need it for this update.
