# OPNsense encrypted backup restore test

## Scope and result

An encrypted OPNsense configuration backup was restored to a separate VirtualBox VM. The restored firewall booted with the expected hostname and interface addresses, and its dashboard, WireGuard instance, and HTTP firewall rule were inspected. This validates the selected configuration restore and specific settings below; it does not validate a live VPN connection or every configuration item.

## Backup and integrity

- Backup: `config-fw01.lab.example-20261119215347.xml` (reported size 1.70 MB).
- The user reported enabling encryption during export and copied the file from ADMIN01 to Windows. The backup and password are kept outside this repository.
- ADMIN01's SHA-256 hash was `f632300fb9332708dd3e567fb65bbc99befb2039afe29fdd28ec7f280ca66dfd`. A Windows PowerShell comparison of the complete SHA-256 hash returned `True`.
- The subsequent successful encrypted restore demonstrates that the backup was accepted with its password. A matching hash alone verifies copy integrity, not restorability.

## Isolated test environment

`FW01-RESTORE-TEST` was installed from `OPNsense-26.7-dvd-amd64.iso` onto a separate 20 GB virtual disk. The console showed `/dev/gpt/rootfs` mounted at `/`, with a 19G filesystem. WAN (`em0`) used `RESTORE-WAN`, LAN (`em1`) used a VirtualBox host-only adapter, and SERVERS (`em2`) used `RESTORE-SERVERS`. The host-only adapter connected the Windows host for management; it was separate from the live lab networks. Adapter 4 was disabled.

The test VM initially booted the installer ISO, identified by `/dev/iso9660/OPNSENSE_INSTALL` mounted read-only. After ejecting the ISO and rebooting, the disk-backed root filesystem confirmed the installed system was running. The interfaces were assigned to match the original firewall before restoration.

## Restore procedure and troubleshooting

The Windows host accessed the test firewall at its temporary LAN address `192.168.56.101`. The first restore attempt returned “The configuration could not be restored.” The restore form showed **Configuration file is encrypted** unchecked; the user had not been prompted for a password. The user then selected that checkbox, supplied the backup password, and restored the complete configuration. Console settings were excluded from import, and the VM rebooted.

## Verification

After reboot, the supplied console screenshot showed hostname `fw01.lab.example`, OPNsense 26.7, LAN `em1` at `10.77.30.1/24`, and SERVERS `em2` at `10.77.40.1/24`. WAN `em0` showed no IPv4 address in that screenshot.

The user added `10.77.30.20/24` temporarily to the Windows host-only adapter and confirmed the restored dashboard opened. On the restored firewall, the user confirmed:

- WireGuard instance `wg_aws` existed with tunnel address `10.77.50.1/30` and peer `aws_ec2`.
- The WireGuard firewall rule existed for source `10.77.50.2` to `10.77.40.10`, TCP destination HTTP (80), with source port any.

These interface details are screenshot-confirmed; dashboard and settings checks are user-confirmed. No screenshot of the inspected rule or WireGuard settings was provided. No live tunnel, service traffic, or complete ruleset validation was performed on the restored VM.

## Cleanup and remaining work

The user reported powering off the test VM and removing the temporary Windows host-only address. Keep the restore VM isolated: the restored configuration contains the live firewall's WireGuard identity. Recovery duration was not measured. A clean web-interface reboot, broader firewall review, and periodic restore tests remain separate tasks.

Do not publish the backup XML, backup password, private keys, or configuration exports.
