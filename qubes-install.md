# QubesOS Automated Install

1. Save the [script](https://github.com/kn0sys/i2nix/blob/main/qubes-install.sh) to a file in dom0, for example: `qubes-install.sh`. (`qvm-run --pass-io <QUBE_NAME> 'cat /home/user/qubes-install.sh' > ./qubes-install.sh` 
2. Make the script executable: `chmod +x qubes-install.sh`.
3. Verify you have the base `fedora-44` template installed (modify the `FEDORA_VER` variable at the top of the script if using a different version).
4. Run the script from your dom0 terminal: `./qubes-install.sh`.

### Enabling qBittorrent

1. `sam` is enabled by default in `/etc/i2pd/i2pd.conf` so just chill for now.
2. In `i2ix-workstation-f44` install qBittorrent `sudo dnf install -y qbittorrent`. Shutdown the template.
3. Add qBittorrent to the applications list in settings.

<img width="1920" height="1080" alt="qubes_qbittorrent1" src="https://github.com/user-attachments/assets/d565378b-fe76-4022-a3cd-314bc0168711" />


4. In `anon-i2nix` update `/rw/config/rc.local`

```bash
#!/bin/sh

# This script will be executed at every VM startup, you can place your own
# custom commands here. This includes overriding some configuration in /etc,
# starting services etc.
#
# Executable scripts located in /rw/config/rc.local.d with the extension
# '.rc' are executed immediately before this rc.local.
# Example:
#  /rw/config/rc.local.d/custom.rc
#
# Example for overriding the whole CUPS configuration:
#  rm -rf /etc/cups
#  ln -s /rw/config/cups /etc/cups
#  systemctl --no-block restart cups
# HTTP Proxy
qvm-connect-tcp 4444:@default:4444
# POP3
qvm-connect-tcp 7660:@default:7660
# SMTP
qvm-connect-tcp 7659:@default:7659
# SAM (e.g. qbittorrent)
qvm-connect-tcp 7656:@default:7656
```

5. Restart `sys-i2nix` and `anon-i2nix`

6. Open qBittorrent and enable `Tools -> Preferences -> I2P (experimental)`

<img width="1920" height="1080" alt="qubes_qbittorrent2" src="https://github.com/user-attachments/assets/5cdfa84e-6098-4074-bc32-767b88379c35" />

7. Happy torrenting!

<img width="1920" height="1080" alt="qubes_qbittorrent3" src="https://github.com/user-attachments/assets/48bbde48-1970-4b4c-9775-4c4493be3d37" />
