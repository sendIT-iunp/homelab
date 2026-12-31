# Second Node: Build Log

What I actually did, in order, including what went wrong and how I fixed it.

---

## 2026-12-31: Rocky Linux installed, network and lid problems fixed

**Install**
- Put the Rocky Linux 10.3 Minimal ISO on a Ventoy USB drive and installed it on the laptop's internal SSD, replacing Windows 10.
- Created my own admin user and left the root account disabled.
- Named the machine:
```bash
sudo hostnamectl set-hostname drainlab-node
```

**Problem 1: no network**

`ip -br a` showed the Ethernet port as `DOWN`. After connecting the cable it changed to `UP`, but it still had no IP address, and `ping` failed with "Name or service not known".

- **Cause:** the cable had a signal, but the network connection itself was switched off, so the laptop never asked the router for an address (DHCP).
- **Fix:**
```bash
sudo nmcli device connect enp0s31f6
sudo nmcli connection modify enp0s31f6 connection.autoconnect yes
```
- **Verified:** the port got an address, `ping` had 0% packet loss, and the connection came back by itself after a reboot.
- **Lesson:** `UP` only means the cable has a signal. Check in order: cable, then address, then names (DNS).

**Problem 2: SSH dropped when I closed the lid**

I had already added a setting to ignore the lid, but closing it still cut the connection.

- **Finding the cause:** the system log showed the laptop had gone to sleep:
```bash
sudo journalctl -b -g "PM: suspend entry"
# kernel: PM: suspend entry (deep)
```
The settings file had `[login]` where it needed `[Login]`. Section names are case-sensitive, so the setting under it was skipped.
- **Fix:** corrected the file, then blocked sleep completely as a backup:
```bash
echo -e "[Login]\nHandleLidSwitch=ignore" | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
sudo reboot
```
- **Verified:** after the reboot, SSH keeps working with the lid closed.
- **Lesson:** a bad setting may not show any error on screen. Check spelling and capitals, then the logs.

---

## 2026-12-31: Tailscale, Docker and Pi-hole

**Tailscale and Docker**
- Installed both from their official RHEL 10 package repositories, and set them to start at boot.
- Tailscale gives this machine an address that never changes, so I can reach it from any of my devices.

**Pi-hole**
- Gave the Tailscale connection its own firewall zone that allows only what I use:
```bash
sudo firewall-cmd --permanent --new-zone=tailscale
sudo firewall-cmd --permanent --zone=tailscale --add-interface=tailscale0
sudo firewall-cmd --permanent --zone=tailscale --add-service={ssh,dns,http}
sudo firewall-cmd --reload
```
- Started Pi-hole with Docker Compose ([file and design decisions](../pihole-setup/)).

**Testing from my Windows laptop, over Tailscale**
```powershell
nslookup rockylinux.org <node address>     # returned a normal address
nslookup doubleclick.net <node address>    # returned 0.0.0.0, so it is blocked
```
- **Mistake:** my first test still had a placeholder where the server address goes. `nslookup` printed a warning, then quietly asked my router instead, so the answer looked fine but never touched Pi-hole.
- **Lesson:** check *which server* answered, not just that there was an answer.

**Next:** point my devices at Pi-hole through Tailscale's DNS settings.
