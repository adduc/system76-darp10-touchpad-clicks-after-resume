# System76 Darter Pro (darp10): touchpad clicks lost after resume

A systemd sleep hook that fixes the touchpad on a System76 Darter Pro (darp10)
when it keeps moving the cursor after suspend/resume but stops registering
clicks.

## Symptom

After resume from suspend (`deep`), moving the cursor still works but clicks do
nothing. Tap-to-click and physical clicks are both affected.

## Environment

| Item       | Value                                             |
| ---------- | ------------------------------------------------- |
| Hardware   | System76 Darter Pro, `darp10`                     |
| Touchpad   | `FTCS1000:00 2808:0222`, I2C-HID (`i2c_hid_acpi`) |
| Driver     | `hid_multitouch`                                  |
| OS         | Fedora 43, kernel 7.3.4-100.fc43                  |
| Session    | GNOME on Wayland, libinput 1.30.3                 |

## Diagnosis

1. **The hardware and kernel are fine.** `libinput debug-events --device
   /dev/input/event6` showed `BTN_LEFT` press/release events for every click
   while the problem was happening. Clicks were being lost after the kernel,
   inside the compositor.
2. **The touchpad shows up as two devices.** The firmware exposes a "Mouse"
   node (`event5`) and a "Touchpad" node (`event6`) on the same I2C-HID device.
3. **Timers fire late on resume.** At resume, gnome-shell logged:

   ```
   libinput error: client bug: timer button-debounce-debounce-event5: scheduled expiry is in the past (-1581ms), your system is too slow
   libinput error: client bug: timer event5 middlebutton: scheduled expiry is in the past (-1556ms), your system is too slow
   ```

   The timers were due while the CPU was suspended, so they fired about 1.5 s
   late on wake. This seems to leave the "Mouse" node's button state stuck as
   pressed.
4. **Why only clicks break.** The compositor counts button presses per seat
   and only sends a click to apps when the count goes from 0 to 1. With one
   node stuck "pressed", the count never returns to 0, so real clicks from the
   Touchpad node look like repeats and are ignored. Cursor movement isn't
   counted this way, so it keeps working.

Unrelated, harmless noise in the same logs: `spd5118 ... failed to resume
async: error -6` (the DDR5 temperature sensor) and `kernel bug: Touch jump
detected and discarded`.

## Fix

Unbinding and rebinding the I2C-HID driver works like unplugging and
replugging the touchpad. The compositor drops the old devices and creates
fresh ones with clean button state. `touchpad-rebind` does this automatically
after every resume.

### Manual one-off

```sh
echo i2c-FTCS1000:00 | sudo tee /sys/bus/i2c/drivers/i2c_hid_acpi/unbind
sleep 1
echo i2c-FTCS1000:00 | sudo tee /sys/bus/i2c/drivers/i2c_hid_acpi/bind
```

### Install the hook

```sh
sudo install -o root -g root -m 0755 touchpad-rebind /usr/lib/systemd/system-sleep/touchpad-rebind
```

systemd 258 runs every executable in `/usr/lib/systemd/system-sleep/` with
`pre`/`post` arguments. The script only acts on `post`. It waits 2 s for the
I2C bus to settle, rebinds in the background so resume isn't delayed, and does
nothing if the device isn't present. On Fedora, the default SELinux label
(`bin_t`) is correct.

### Verify

After a suspend/resume cycle:

```sh
journalctl -t touchpad-rebind -b
```

You should see `rebound i2c-FTCS1000:00 after resume (suspend)`.

### Uninstall

```sh
sudo rm /usr/lib/systemd/system-sleep/touchpad-rebind
```

Remove the hook once a kernel, libinput or mutter update fixes the underlying
problem. To check, remove it and see whether clicks still survive resume.
