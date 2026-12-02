# Raspberry Pi 5: Automatic Physical-to-Virtual Display Fallback for RustDesk

This guide explains how to configure a Raspberry Pi 5 (running X11) to automatically switch between a **physical screen** (HDMI monitor or DSI/DPI 5-inch LCD) and a **software virtual (dummy) screen** for headless RustDesk access.

When a physical screen is connected at boot, the system uses it normally. When no physical screen is connected, a boot-time systemd service activates an X11 dummy display driver so RustDesk always has an active desktop session to capture.

---

## Prerequisites

- **Hardware:** Raspberry Pi 5 (with optional HDMI monitor on `HDMI0` or DSI/DPI 5-inch LCD).
- **OS & Display Server:** Raspberry Pi OS running **X11** (`Type=x11`).
  - *Note:* If your system is currently using Wayland, switch to X11 via `sudo raspi-config` → **Advanced Options** → **Wayland** → **X11**, then reboot.
- **Software:**
  - `rustdesk` installed and enabled (`rustdesk.service`).
  - X11 dummy video driver (`xserver-xorg-video-dummy`).

---

## Step 1: Install the X11 Dummy Driver (New Systems Only)

If setting up a fresh Raspberry Pi 5 that does not yet have the dummy display driver installed, run:

```bash
sudo apt update
sudo apt install -y xserver-xorg-video-dummy
```

---

## Step 2: Create the Stored Dummy X11 Configuration

Store the virtual display configuration in `/etc/X11/display-modes/` rather than `/etc/X11/xorg.conf.d/` so X11 does not load it unconditionally when a physical screen is attached.

```bash
sudo mkdir -p /etc/X11/display-modes

sudo tee /etc/X11/display-modes/10-dummy.conf >/dev/null <<'EOF'
Section "Device"
    Identifier "DummyDevice"
    Driver "dummy"
    VideoRam 256000
EndSection

Section "Monitor"
    Identifier "DummyMonitor"
    HorizSync 28.0-80.0
    VertRefresh 48.0-75.0
    Modeline "1920x1080_60.00" 172.80 1920 2040 2248 2576 1080 1081 1084 1118 -HSync +Vsync
EndSection

Section "Screen"
    Identifier "DummyScreen"
    Device "DummyDevice"
    Monitor "DummyMonitor"
    DefaultDepth 24
    SubSection "Display"
        Depth 24
        Modes "1920x1080" "1280x720"
    EndSubSection
EndSection
EOF
```

> **Note:** If you already had an existing `/etc/X11/xorg.conf.d/10-dummy.conf` file, move it instead:
> ```bash
> sudo mv /etc/X11/xorg.conf.d/10-dummy.conf /etc/X11/display-modes/10-dummy.conf
> ```

---

## Step 3: Create the Physical Display Detection Script

Create `/usr/local/bin/check-physical-display.sh` to inspect kernel DRM connector statuses (`HDMI-A-*`, `DSI-*`, `DPI-*`) and `xrandr` outputs. It exits with `0` if a physical display is found, or `1` if none is detected.

```bash
sudo tee /usr/local/bin/check-physical-display.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
for status_file in /sys/class/drm/card*-*/status; do
  [ -e "$status_file" ] || continue
  connector="${status_file%/status}"
  connector="${connector##*/card[0-9]-}"
  case "$connector" in
    HDMI-A-*|DSI-*|DPI-*)
      if [ "$(cat "$status_file")" = "connected" ]; then
        exit 0
      fi
      ;;
  esac
done

if DISPLAY=:0 xrandr 2>/dev/null | grep -E " connected" | grep -qvE "DUMMY|VIRTUAL|NONE"; then
  exit 0
fi

exit 1
EOF

sudo chmod +x /usr/local/bin/check-physical-display.sh
```

### Verify the Detection Script
```bash
/usr/local/bin/check-physical-display.sh && echo "PHYSICAL" || echo "VIRTUAL"
```
- Prints **`PHYSICAL`** when an HDMI monitor or 5-inch LCD is connected.
- Prints **`VIRTUAL`** when no physical screen is connected.

---

## Step 4: Create and Enable the Boot-Time Fallback Service

Create a systemd service that runs right before `display-manager.service`:
- If a physical display is detected (`exit 0`), it removes `/etc/X11/xorg.conf.d/10-dummy.conf` so X11 drives the physical screen.
- If no physical display is detected (`exit 1`), it copies `/etc/X11/display-modes/10-dummy.conf` into `/etc/X11/xorg.conf.d/` so X11 starts a virtual desktop for RustDesk.

```bash
sudo tee /etc/systemd/system/x11-display-fallback.service >/dev/null <<'EOF'
[Unit]
Description=Select Physical or Software Dummy X11 Screen Before Display Manager
Before=display-manager.service
Wants=display-manager.service

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'if /usr/local/bin/check-physical-display.sh; then rm -f /etc/X11/xorg.conf.d/10-dummy.conf; elif [ -f /etc/X11/display-modes/10-dummy.conf ]; then cp /etc/X11/display-modes/10-dummy.conf /etc/X11/xorg.conf.d/10-dummy.conf; fi'

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable x11-display-fallback.service
sudo systemctl enable rustdesk.service
```

---

## Step 5: Verification & Usage

### 1. Physical Screen Mode
1. Connect your HDMI monitor (to **HDMI0**, next to the USB-C power port) or attach your 5-inch LCD.
2. Reboot the Raspberry Pi 5:
   ```bash
   sudo reboot
   ```
3. **Expected Result:**
   - The desktop appears on your HDMI monitor or 5-inch LCD.
   - `/etc/X11/xorg.conf.d/10-dummy.conf` does **not** exist.

### 2. Headless RustDesk Mode
1. Disconnect the HDMI cable and 5-inch LCD.
2. Reboot the Raspberry Pi 5:
   ```bash
   sudo reboot
   ```
3. **Expected Result:**
   - `/etc/X11/xorg.conf.d/10-dummy.conf` is automatically copied into place.
   - Connecting via **RustDesk** displays a full desktop session (`1920x1080`).

---

## Troubleshooting

- **Check service execution logs:**
  ```bash
  systemctl status x11-display-fallback.service --no-pager
  ```
- **Check active X11 configuration files:**
  ```bash
  ls -la /etc/X11/xorg.conf.d/
  ```
- **Important Note on Switching Displays:** Because X11 reads `/etc/X11/xorg.conf.d/` when the display manager starts, always **reboot** the Raspberry Pi 5 after plugging in or unplugging a physical display so `x11-display-fallback.service` can switch modes cleanly.