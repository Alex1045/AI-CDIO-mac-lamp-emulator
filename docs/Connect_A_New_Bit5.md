# Scan a new Bit5 and connect it to BitDIY

Replace `PROFILE_NAME` in every command with a name you choose, such as `classroom_bit5`. Use the same name when saving and loading the profile; keep the `.json` extension. Run all commands from the project folder, in the Python environment already set up for this project.

## Understand the two files

A **profile** is a JSON file containing information about a physical Bit5, including its unique macOS Bluetooth identifier. A **launcher** is a shell script that starts the bridge with a particular profile.

Scanning creates a profile. It does **not** create a launcher or rename any existing launcher.

For example, saving `profiles/PROFILE_NAME.json` does not create `start_PROFILE_NAME.sh`. You can use the profile directly with the Python command below; no new launcher is needed.

## 1. Prepare the new Bit5

Stop any existing bridge with **Ctrl-C** in the terminal running it. Power on the new Bit5 and disconnect it from other phones or apps.

If several Bit5 devices have the same name, turn off the others temporarily so you can identify the new one during scanning.

## 2. Scan and save its profile

```sh
.venv/bin/python inspect_bit_device.py --output profiles/PROFILE_NAME.json
```

The script scans for at least 15 seconds and lists discovered devices. Look for a name containing `Bit`, such as `Bit5_L1`.

At `Device number:`, type the number beside your device and press **Enter**.

Leave the script running while it connects, inspects the device and listens for notifications for at least 30 seconds. Interact with the hardware when prompted. Let inspection finish before starting the bridge.

You should see:

```text
Saved machine-readable profile: profiles/PROFILE_NAME.json
```

Check that inspection connected and completed successfully. A saved file from a failed inspection may be incomplete. Running this command again replaces the file at the same path.

The UUID-style Bluetooth identifier shown on macOS is normal. The bridge uses it to select this specific physical Bit5 rather than another device with the same name.

## 3. Start Pixel_7

```sh
./launch_pixel7.sh
```

Wait for Android to finish booting. If the emulator runs in this terminal, keep it open. If Pixel_7 is already running, the helper reuses it.

## 4. Start the bridge with your new profile

Open another terminal in the same project folder and run:

```sh
.venv/bin/python bit5_live.py --profile profiles/PROFILE_NAME.json
```

The filename after `--profile` must match the file saved in step 2.

Wait for:

```text
REAL_CONNECTED
```

This means the Mac connected to the physical Bit5 identified by that profile. Keep this terminal open while using the bridge.

## 5. Connect through BitDIY

Open BitDIY inside Pixel_7. In its connection screen, refresh the device list and select the active virtual device with address:

```text
F0:F1:F2:F3:F4:F7
```

Its displayed name comes from the profile, for example `Bit5_L1`. Ignore any stale entry ending in F6.

BitDIY connects to the virtual device. The bridge then passes commands and sensor data between Android and your new physical Bit5.

When BitDIY shows **Online**, try changing the lamp color. A visible response from the physical lamp confirms the complete command path is working.

## Check the connection

In a separate terminal:

```sh
tail -f logs/bit5-live.log
```

| Message | What it confirms |
|---|---|
| `REAL_CONNECTED` | The Mac reached the physical Bit5. |
| `ANDROID_CONNECTION` | Android reached the virtual Bit5. |
| `FFF1_SUBSCRIPTION ... notify=True` | BitDIY enabled sensor notifications. |
| `ANDROID_TO_REAL` | A command is being forwarded toward the physical Bit5. |
| `ANDROID_NOTIFICATION_SENT` | Sensor bytes were sent toward Android. |

`REAL_NOT_FOUND` means the physical device saved in your selected profile was not found. Check its power, other Bluetooth connections and whether you selected the right device during scanning.

`REAL_NOTIFICATION_NO_ANDROID_SUBSCRIBER` means physical data arrived, but BitDIY has not enabled notifications on the virtual device.

## Which command uses which profile?

| Command | Profile it loads |
|---|---|
| `./start_bit5.sh` | `profiles/bit-device.json` |
| `./start_bit5_second.sh` | `profiles/bit5-second.json` |
| `.venv/bin/python bit5_live.py --profile profiles/PROFILE_NAME.json` | `profiles/PROFILE_NAME.json` |

`bit5-second.json` and `PROFILE_NAME.json` are different filenames. For this walkthrough, use the direct Python command in step 4.

## Stop and reconnect later

Press **Ctrl-C** in the bridge terminal to stop it. Ctrl-C in the log-viewer terminal stops only `tail`, not the bridge.

You normally do not need to scan again to reconnect the same device on the same Mac. Power on the Bit5, start Pixel_7, and repeat step 4 with the existing profile, then connect through BitDIY.

For setup from a fresh GitHub clone, see [the full command guide](Bit5_Command_Guide.md).
