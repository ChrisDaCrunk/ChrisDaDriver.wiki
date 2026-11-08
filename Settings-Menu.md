# Settings Menu Guide

ChrisDaDriver features an interactive on-device **Settings Menu** that allows you to configure hardware pins, performance tunings, GPS parameters, and display brightness dynamically without needing to reflash the firmware. Changes are saved to `config.txt` on your SD card.

---

## How to Access the Settings Menu

1. Ensure the device is powered on and running.
2. **Long-press** `Btn 0` to open the **Main Menu**.
3. Use the **Up/Down arrow keys** (`;` / `.`) to highlight **Setup**.
4. Press **`Enter`** to open the Settings Menu.

---

## Navigation & Controls

| Key | Action |
| :--- | :--- |
| **`;` / `.` (Up / Down)** | Navigate through the settings list |
| `,` / `/` (Left / Right) | Change the value of the selected setting |
| **`Enter`** | Save the current value and write it to `config.txt` |
| **`Del`** | Exit the Settings Menu and return to the Main Menu |

*Note: Modified parameters that haven't been saved yet will display an asterisk (`*`) next to their value.*

---

## Available Settings & Options

| Setting Label | Description | Options / Range | Restart Required? |
| :--- | :--- | :--- | :--- |
| **Brightness** | Adjusts active display brightness (live preview) | `0` – `250` | No (Live) |
| **Dimm Brightness** | Adjusts display brightness in power-saving/dimmed state (live preview) | `0` – `120` | No |
| **WLAN Channels** | Sets active Wi-Fi channel hopping profiles (`1-13`, `1,6,11`, `1-11`) | `0` – `2` (Index) | No |
| **Autorun Mode** | Automatically starts wardriving upon acquiring a valid GPS fix (`0` = Off, `1` = On) | `0` or `1` | No |
| **GPS RX Pin** | Hardware RX pin for the GPS module | `0` – `48` | **Yes** |
| **GPS TX Pin** | Hardware TX pin for the GPS module | `0` – `48` | **Yes** |
| **GPS_BAUD** | Baud rate for serial GPS communication | `4800` – `230400` | **Yes** |
| **GPS_PCAS04** | GNSS constellations config (`1`=GPS, `3`=GPS+BeiDou, `7`=GPS+BeiDou+GLONASS) | `1`, `3`, `7` | **Yes** |
| **GPS_NMEA** | NMEA sentence output mode (`0` = Binary/Fast, `1` = Standard NMEA) | `0` or `1` | **Yes** |
| **LORA_CS_PIN** | Chip select pin for the LoRa transceiver module | `0` – `48` | **Yes** |

---

## Saving and Persistence

When you press **`Enter`** on a modified setting:
1. The new value is applied to the active runtime variables immediately.
2. A success message is logged to the Serial Console.
3. The configuration file (`/ChrisDaDriver/config.txt`) on the SD card is automatically updated with the new values. 

If you restart the device or update the firmware later, your customized settings will be cleanly reloaded from the SD card.