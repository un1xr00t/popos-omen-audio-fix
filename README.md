# HP Omen Audio Persistence Fix for Pop!_OS 🛠️

A permanent solution for disabling persistent HDMI audio auto-switching on HP Omen laptops running Pop!_OS (PipeWire/WirePlumber).

---

## The Issue
HP Omen laptops using the **Raptor Lake-P/U/H cAVS** controller often experience "phantom" HDMI/DisplayPort audio switching. Because the internal speakers and HDMI outputs share the same controller, the system frequently defaults to HDMI during power-state changes or when audio playback begins.

---

## Method 1: WirePlumber Node Disabling (Recommended)

This method instructs the WirePlumber policy manager to ignore the HDMI endpoints entirely.

1. **Create the configuration directory:**
   ```bash
   mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
   ```

2. **Create the rule file:**
   ```bash
   nano ~/.config/wireplumber/wireplumber.conf.d/51-disable-hdmi.conf
   ```

3. **Paste the following configuration:**
   ```json
   monitor.alsa.rules = [
     {
       matches = [
         {
           node.name = "~alsa_output.pci-0000_00_1f.3.*HDMI*"
         }
       ]
       actions = {
         update-props = {
           node.disabled = true,
           priority.session = 1,
           priority.driver = 1
         }
       }
     }
   ]
   ```

4. **Clear WirePlumber's state and restart services:**
   ```bash
   rm -rf ~/.local/state/wireplumber/
   systemctl --user restart wireplumber pipewire pipewire-pulse
   ```

---

## Method 2: ALSA Auto-Mute Disable

Disabling hardware-level auto-switching via ALSA.

1. Open `alsamixer` in your terminal.
2. Press **F6** and select the **Raptor Lake-P/U/H cAVS** card.
3. Locate **Auto-Mute Mode** and set it to **Disabled**.
4. Save the configuration:
   ```bash
   sudo alsactl store
   ```

---

## Method 3: Kernel Driver Mask (Last Resort)

Mask the HDMI audio codec at the kernel level to prevent the OS from detecting it.

1. **Create a modprobe configuration:**
   ```bash
   sudo nano /etc/modprobe.d/blacklist-hdmi.conf
   ```

2. **Add the following line:**
   ```text
   options snd-hda-intel enable_msi=1 probe_mask=1
   ```

3. **Update initramfs and reboot:**
   ```bash
   sudo update-initramfs -u
   sudo reboot
   ```

---

## Verification
Run `wpctl status` to confirm the changes. HDMI sinks should no longer be listed or should appear as `[off]`.
