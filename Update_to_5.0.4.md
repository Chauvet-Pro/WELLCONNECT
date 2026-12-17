# Manual Update to Box Firmware 5.0.4 (WebUI)

Update a box to **5.0.4** from a computer, from any older firmware. If the box can reach the internet, the phone app's **Upgrade** button is easier.

> [!IMPORTANT]
> **Back up your project in the phone app first.** Use phone app **5.0.x** with this firmware.

## 1. Get Ready

- **Download** (don't unzip or rename): [`webui_v5.1.0.zip`](https://github.com/Chauvet-Pro/WELLCONNECT/raw/refs/heads/main/firmware/webui_v5.1.0.zip) and [`well_connect_firmware_v5.0.4.zip`](https://github.com/Chauvet-Pro/WELLCONNECT/raw/refs/heads/main/firmware/well_connect_firmware_v5.0.4.zip) (about 70 MB).
- **Connect** the computer to the box with an Ethernet cable.
- **Set the computer's IP** to `192.168.2.100`, subnet mask `255.255.255.0`, no gateway.
- **Open** `http://192.168.2.1` within **30 minutes** of powering on the box, then click **Upgrade**.

## 2. Install

Do both, in order. **Don't disconnect power during an upload.**

| Step | WebUI 5.1.0 | Firmware 5.0.4 |
|:-----|:------------|:---------------|
| Click **Choose File**, pick | `webui_v5.1.0.zip` | `well_connect_firmware_v5.0.4.zip` |
| Click **Upgrade**, wait for | "Upgrade successful!" | "Upgrade successful!" (upload takes a while, then about 1 min to install) |
| Then | Wait **1 minute**, then power-cycle the box | Wait **1 minute**, then power-cycle the box |

If the WebUI is already 5.1.0, it reports no update; go straight to the firmware.

<table><tr>
<td><img src="images/update_5.0.4/webui_home.png" width="260" alt="WebUI home page: click Upgrade"><br><sub>Click <b>Upgrade</b></sub></td>
<td><img src="images/update_5.0.4/webui_file_chosen.png" width="260" alt="Firmware file chosen"><br><sub>File chosen</sub></td>
<td><img src="images/update_5.0.4/webui_upgrade_successful.png" width="260" alt="Upgrade successful message"><br><sub>Done: wait 1 minute, then power-cycle</sub></td>
</tr></table>

> [!IMPORTANT]
> **Wait 1 minute after "Upgrade successful!" before you power-cycle.** The box is still saving the update to its memory card; switching it off too soon can lose part of it.

> [!NOTE]
> The first start after the firmware update takes longer on boxes older than 5.0.2 (they install a new runtime). Leave the box on until the home screen appears.

## 3. Check

On the box: **Info > Firmware Version** shows **5.0.4**. Reconnect the phone app and restore your project if needed.

## Troubleshooting

- **`192.168.2.1` won't load:** check the cable and static IP, power-cycle the box, and try again within 30 minutes.
- **"Invalid file name":** the file was renamed; download it again.
- **Box still shows the old version:** 5.0.4 couldn't start, so the box went back to the previous version. On the **Upgrade** page, click **Download Debug Logs** and send them to support.
- **"GitHub could not fetch" in the app:** see the [fix](GitHubIssue.md).
- **Don't use Destroy Data:** it erases all projects and settings, and this update doesn't need it.
