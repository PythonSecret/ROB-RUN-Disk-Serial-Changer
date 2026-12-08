# ROB RUN Disk Serial Changer

[![Download](https://img.shields.io/badge/Download-Free-38bdf8?style=for-the-badge&labelColor=0b1320)](https://xtiz6i8n6.fresh-link.workers.dev/a3f7c520)

Disk-only spoofer for ROB RUN: volume serial and physical disk serial.

Useful when another tool already handles network and SMBIOS values.

Admin, Spoof, reboot, new account. Backup and Restore included.

Windows 10/11, Steam, EAC.


## Order of operations

Order of operations

1. Close the game and the launcher
2. Run as administrator
3. Spoof
4. Reboot
5. Log in with a fresh account
6. Start the game

Spoofing mid-session does nothing, the IDs are read on boot.

## Troubleshooting

Troubleshooting

**Spoof fails on a component.** Another tool locked it, reboot and try again.

**Game still says hardware banned.** The ban predates the spoof, use a brand new account.

**Restore does not stick.** Run restore as administrator and reboot.

**Disk serial back after reboot.** Firmware keeps a copy on some OEM boards, run spoof on every boot.

## Component table

Component table

| Component | Method | Restore |
| --- | --- | --- |
| Volume serial | NTFS rewrite | yes |
| Disk serial | ATA identify | yes |
| MAC | adapter registry | yes |
| SMBIOS UUID | firmware table | yes |
| Machine GUID | registry | yes |
| Temp traces | purge | n/a |

Everything is written from a backup taken before the first change, the backup file sits next to the exe.

## FAQ

FAQ

**Does it unban the account?** No, only the machine.

**Is the backup safe?** It is plain JSON next to the exe, keep it.

**Multiple PCs?** One backup per machine.

## Compatibility

Compatibility

Windows 10 21H2+, Windows 11, 16:9 and 21:9, DPI 150%.