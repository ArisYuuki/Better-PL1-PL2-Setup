# Intel PL1/PL2 Power Limits by Power Profile on Arch Linux

A simple and reliable way to automatically apply Intel CPU power limits based on the active `power-profiles-daemon` profile on Arch Linux and Arch-based distributions.

This setup applies custom PL1/PL2 values:

- **performance** → PL1 `70W`, PL2 `110W`
- **balanced** → PL1 `35W`, PL2 `60W`
- **power-saver** → PL1 `28W`, PL2 `30W`

It is designed to be:

- simple
- persistent across reboots
- easy to test
- safer for boot than overly complicated systemd dependency chains

---

## What this does

This project uses:

- a shell script to apply Intel RAPL power limits
- a systemd oneshot service to apply limits at boot
- an optional watcher service to re-apply limits when the active power profile changes

This runs **after the system is already booting normally**, so it does **not** affect the LUKS password prompt or initramfs stage directly.

---

## Power Limits Used

These are the original values used in this setup:

| Profile      | PL1  | PL2   | Tau 1 | Tau 2 |
|--------------|------|-------|-------|-------|
| performance  | 70W  | 110W  | 56s   | 8s    |
| balanced     | 35W  | 60W   | 20s   | 3s    |
| power-saver  | 28W  | 30W   | 16s   | 2s    |

---

## Requirements

Install the required packages:

```bash
sudo pacman -S power-profiles-daemon inotify-tools
```

Make sure `power-profiles-daemon` is enabled:

```bash
sudo systemctl enable --now power-profiles-daemon.service
```

---

## 1. Create the main script

Create the file:

```bash
sudo nano /usr/local/bin/set-pl-by-profile.sh
```

Paste:

```bash
#!/bin/bash
set -euo pipefail

RAPL="/sys/class/powercap/intel-rapl:0"

for _ in {1..20}; do
  [[ -d "$RAPL" ]] && break
  sleep 0.2
done

[[ -d "$RAPL" ]] || exit 0

PROFILE="$(powerprofilesctl get 2>/dev/null || echo balanced)"

set_limits() {
  local pl1="$1"
  local pl2="$2"
  local tau1="$3"
  local tau2="$4"

  echo "$pl1" > "$RAPL/constraint_0_power_limit_uw"
  echo "$pl2" > "$RAPL/constraint_1_power_limit_uw"
  echo "$tau1" > "$RAPL/constraint_0_time_window_us"
  echo "$tau2" > "$RAPL/constraint_1_time_window_us"
}

case "$PROFILE" in
  performance)
    # PL1 70W, PL2 110W, Tau 56s / 8s
    set_limits 70000000 110000000 56000000 8000000
    ;;
  balanced)
    # PL1 35W, PL2 60W, Tau 20s / 3s
    set_limits 35000000 60000000 20000000 3000000
    ;;
  power-saver)
    # PL1 28W, PL2 30W, Tau 16s / 2s
    set_limits 28000000 30000000 16000000 2000000
    ;;
  *)
    # Safe fallback
    set_limits 35000000 60000000 20000000 3000000
    ;;
esac

exit 0
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/set-pl-by-profile.sh
```

---

## 2. Test the script manually

Run:

```bash
sudo /usr/local/bin/set-pl-by-profile.sh
```

Check the applied values:

```bash
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw
cat /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw
cat /sys/class/powercap/intel-rapl:0/constraint_0_time_window_us
cat /sys/class/powercap/intel-rapl:0/constraint_1_time_window_us
```

Check the current power profile:

```bash
powerprofilesctl get
```

---

## 3. Create the boot service

Create the file:

```bash
sudo nano /etc/systemd/system/set-pl-by-profile.service
```

Paste:

```ini
[Unit]
Description=Set Intel PL1/PL2 based on current power profile
After=multi-user.target
Wants=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/set-pl-by-profile.sh

[Install]
WantedBy=multi-user.target
```

Reload systemd and enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable set-pl-by-profile.service
sudo systemctl start set-pl-by-profile.service
```

Check status:

```bash
systemctl status set-pl-by-profile.service
```

---

## 4. Optional: Re-apply limits when the power profile changes

If you want the limits to automatically update when switching between `performance`, `balanced`, and `power-saver`, use the watcher below.

Create the watcher script:

```bash
sudo nano /usr/local/bin/watch-power-profile.sh
```

Paste:

```bash
#!/bin/bash
set -euo pipefail

STATE_FILE="/var/lib/power-profiles-daemon/state.ini"
SCRIPT="/usr/local/bin/set-pl-by-profile.sh"

"$SCRIPT"

while inotifywait -e close_write,modify,move,create "$STATE_FILE" >/dev/null 2>&1; do
  sleep 0.5
  "$SCRIPT"
done
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/watch-power-profile.sh
```

Create the watcher service:

```bash
sudo nano /etc/systemd/system/watch-power-profile.service
```

Paste:

```ini
[Unit]
Description=Watch power-profiles-daemon and reapply PL1/PL2
After=multi-user.target power-profiles-daemon.service
Wants=power-profiles-daemon.service

[Service]
Type=simple
ExecStart=/usr/local/bin/watch-power-profile.sh
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable watch-power-profile.service
sudo systemctl start watch-power-profile.service
```

Check status:

```bash
systemctl status watch-power-profile.service
```

---

## 5. Testing profile switching

Switch profiles and verify the limits update:

### Balanced

```bash
powerprofilesctl set balanced
sleep 2
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw
cat /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw
```

### Performance

```bash
powerprofilesctl set performance
sleep 2
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw
cat /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw
```

### Power Saver

```bash
powerprofilesctl set power-saver
sleep 2
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw
cat /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw
```

---

## 6. Removing older conflicting setups

If you previously created older units, disable them first:

```bash
sudo systemctl disable --now pl-profile.service 2>/dev/null
sudo systemctl disable --now pl-profile.path 2>/dev/null
sudo systemctl disable --now cpu-plimits.service 2>/dev/null
sudo systemctl disable --now cpu-plimits-ppd.path 2>/dev/null
sudo systemctl disable --now cpu-plimits-ppd.service 2>/dev/null
sudo systemctl daemon-reload
```

If you created a `power-profiles-daemon` hook, move it out of the way:

```bash
sudo mv /etc/power-profiles-daemon/post-action /etc/power-profiles-daemon/post-action.bak 2>/dev/null
```

This helps avoid duplicate triggers and messy boot behavior.

---

## 7. Does this fix boot issues?

Maybe partially, depending on the cause.

### What it can help with
This setup can help if your previous PL-limit method contributed to:

- service ordering problems
- repeated triggers
- dependency loops
- post-login or post-unlock boot delays

### What it does not fix directly
This does **not** fix:

- LUKS password prompt issues
- initramfs problems
- root filesystem mount failures
- early kernel GPU hangs

If your system freezes **after** LUKS unlock and your logs show systemd/service oddities rather than encryption errors, cleaning up the PL-limit setup may improve boot reliability.

---

## 8. Safe rollout recommendation

For the cleanest testing process:

1. install the main script
2. enable only `set-pl-by-profile.service`
3. reboot and test boot behavior
4. only after that, add `watch-power-profile.service`

This makes it much easier to tell which part changes system behavior.

---

## License

MIT
