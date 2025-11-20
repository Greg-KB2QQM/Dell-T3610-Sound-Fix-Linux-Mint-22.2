# Dell Precision T3610 Audio Fix Guide
## Linux Mint 22.2 Cinnamon - "Dummy Output" Issue

### Problem Description
After upgrading to Linux Mint 22.2, audio stopped working on Dell Precision T3610 (2013 model). Sound settings show "Dummy Output" instead of the Intel HDA audio device. This is caused by PipeWire not properly detecting older Intel C600/X79 chipset audio hardware.

### System Information
- **Computer:** Dell Precision T3610 (circa 2013)
- **Audio Chipset:** Intel C600/X79 series High Definition Audio Controller
- **Audio Codec:** ALC3220
- **OS:** Linux Mint 22.2 "Zara" Cinnamon
- **Kernel:** 6.14.0-34 (also affects 6.8.x kernels)

---

## Solution: Switch from PipeWire to PulseAudio

PipeWire (the new default in Mint 22.2) does not reliably detect this older hardware. PulseAudio works perfectly with this chipset.

### Step 1: Verify Your Hardware is Detected

Check if the kernel sees your audio hardware:

```bash
lspci | grep -i audio
```

You should see output similar to:
```
00:1b.0 Audio device: Intel Corporation C600/X79 series chipset High Definition Audio Controller
```

Check if ALSA loaded the driver:

```bash
aplay -l
```

You should see your card listed (e.g., "card 0: PCH [HDA Intel PCH]").

---

### Step 2: Remove PipeWire Components

Stop and remove all PipeWire packages:

```bash
sudo apt remove --purge pipewire-audio-client-libraries pipewire-pulse wireplumber pipewire pipewire-alsa
```

Clean up any leftover packages:

```bash
sudo apt autoremove --purge
```

---

### Step 3: Install PulseAudio

Install PulseAudio and required modules:

```bash
sudo apt install pulseaudio pulseaudio-module-bluetooth pavucontrol
```

---

### Step 4: Enable PulseAudio

Unmask and enable PulseAudio services:

```bash
systemctl --user unmask pulseaudio.service pulseaudio.socket
systemctl --user enable pulseaudio.service pulseaudio.socket
```

Kill any existing PulseAudio instances and start fresh:

```bash
pulseaudio --kill
sleep 2
systemctl --user start pulseaudio
```

---

### Step 5: Configure PulseAudio for Manual ALSA Loading

PulseAudio's auto-detection may not work with this hardware. We need to manually load the ALSA module.

Create or edit the PulseAudio user configuration file:

```bash
nano ~/.config/pulse/default.pa
```

Add these two lines to the file:

```
.include /etc/pulse/default.pa
load-module module-alsa-sink device=hw:0,0
```

Save and exit (Ctrl+X, then Y, then Enter).

---

### Step 6: Restart PulseAudio

Restart PulseAudio to load the new configuration:

```bash
pulseaudio --kill
sleep 2
systemctl --user start pulseaudio
```

---

### Step 7: Verify Audio is Working

Check that your audio device is now detected:

```bash
pactl list sinks short
```

You should see output like:
```
1    alsa_output.hw_0_0    module-alsa-sink.c    s16le 2ch 48000Hz    IDLE
```

**NOT:**
```
0    auto_null    module-null-sink.c    s16le 2ch 48000Hz    SUSPENDED
```

Test audio output:

```bash
speaker-test -c 2 -t wav
```

Press Ctrl+C to stop the test. You should hear sound from your speakers.

---

### Step 8: Reboot and Final Test

Reboot your system to ensure the fix persists:

```bash
sudo reboot
```

After logging back in, verify audio is still working:

```bash
pactl list sinks short
```

Your audio should now work consistently across reboots!

---

## Troubleshooting

### If audio still doesn't work after following all steps:

**Check if PulseAudio is running:**

```bash
systemctl --user status pulseaudio
```

**Check for error messages:**

```bash
journalctl --user -u pulseaudio.service -n 50
```

**Verify the configuration file was created correctly:**

```bash
cat ~/.config/pulse/default.pa
```

Should show:
```
.include /etc/pulse/default.pa
load-module module-alsa-sink device=hw:0,0
```

**Manually load the ALSA module (temporary fix):**

```bash
pactl load-module module-alsa-sink device=hw:0,0
```

---

## Why This Works

- **PipeWire:** The newer audio system in Mint 22.2 has issues detecting older Intel HDA chipsets, particularly on 2013-era hardware.
- **PulseAudio:** The previous audio system (pre-Mint 22) has mature support for Intel HDA chipsets and works reliably.
- **Manual ALSA Loading:** Even PulseAudio's auto-detection can miss older hardware, so we manually specify the device.

---

## Additional Notes

- This fix has been tested on kernel versions 6.8.x and 6.14.x
- The issue is hardware-specific, not kernel-specific
- Downgrading to kernel 5.15.x is **not necessary** - this fix works on current kernels
- You can keep your system up to date normally after applying this fix

---

## Credits

Solution developed through troubleshooting Dell Precision T3610 audio issues on Linux Mint 22.2. Tested and confirmed working on November 2, 2025.

---

**Last Updated:** November 2, 2025  
**Tested On:** Dell Precision T3610, Linux Mint 22.2 Cinnamon, Kernel 6.14.0-34