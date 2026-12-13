# Samba access to the media drive

The Toshiba's secondary HDD holds the media library. A Windows PC copies files to it through a Samba share mapped as `P:`. The media server runs in an unprivileged LXC on Proxmox and reads the library from a separate read-only mount. Both services run on demand with the container.

## Storage layout

| Location | Path | Access |
| --- | --- | --- |
| Proxmox host | `/mnt/media/library` | Library on the secondary ext4 HDD |
| Media LXC, Samba | `/srv/samba/media` | Read/write bind mount for file transfers |
| Media LXC, Plex | `/mnt/plex-library` | Read-only bind mount for playback |
| Windows PC | `P:\Movies` | Movies folder in the mapped share |

The two bind mounts expose the same files. Set ownership and write permissions on the library directory for the Samba account's mapped UID and GID. Keep those permissions scoped to the library. Plex needs read access to the files and traversal access through its own mount.

## Samba configuration

Run Samba inside the LXC. Give the share a dedicated Linux account and set its Samba password interactively with `sudo smbpasswd -a media-writer` from the container. Use the same account in `valid users`. This is a minimal example for `/etc/samba/smb.conf`. Replace the documentation subnet with the actual LAN subnet.

```ini
[global]
    server min protocol = SMB2_02
    map to guest = Never

[Media]
    path = /srv/samba/media
    browseable = yes
    read only = no
    guest ok = no
    valid users = media-writer
    hosts allow = 192.0.2.0/255.255.255.0
    hosts deny = ALL
```

Check the configuration with `testparm -s` in the container. Keep TCP 445 on the LAN and leave router port forwarding for SMB disabled. See the [Samba configuration reference](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html#HOSTSALLOW) for the host-access rules.

## What happens if the HDD is missing

The host can boot without the HDD because the filesystem entry uses `nofail`. The library path can still exist on the system disk when the HDD is absent. A Proxmox pre-start hook checks that the expected ext4 filesystem UUID is mounted at `/mnt/media` and is writable before allowing the media LXC to start. Samba also requires its own share path to be a writable mount. These checks keep Windows transfers from falling back to the host's system disk.

## Map the share in Windows

Wake the host using the [existing LAN WoL workflow](05-powershell-wol-automation.md), then start the media LXC. In Windows PowerShell, replace the example address with the LXC's LAN address. Use another drive letter if `P:` is occupied.

```powershell
net use P: '\\192.0.2.10\Media' '*' '/user:media-writer' /persistent:yes
Get-SmbMapping -LocalPath 'P:'
Test-NetConnection -ComputerName '192.0.2.10' -Port 445
Get-ChildItem -LiteralPath 'P:\Movies'
```

The asterisk prompts for the password. Open `P:\Movies` in Explorer and copy files there. In Plex, point the Movies library at `/mnt/plex-library/Movies` and enable automatic library scanning. The full automatic scan picked up the test file after partial scanning missed it.

## Verification

- **Windows transfer.** The mapped drive opened in Explorer. A copied test MP4 matched the source SHA-256 on the ext4 HDD.
- **Storage permissions.** The Samba account could write to its mount. Plex could read the library and write attempts through the read-only mount were denied.
- **Missing disk.** The startup hook refused both an absent mount and a replacement filesystem in an isolated mount namespace. The actual host mount stayed in place and the LXC started with the correct HDD.
- **Samba access.** `testparm` passed. The access-rule check accepted a LAN test address and rejected an off-LAN test address.
- **Playback.** Plex indexed the copied file and a short TV playback used Direct Play. Sustained playback and transfer performance were outside the test scope.

For a repeat check on Proxmox, run `findmnt --mountpoint /mnt/media -o TARGET,SOURCE,FSTYPE,OPTIONS`. Inside the LXC, run `findmnt --mountpoint /srv/samba/media` and `findmnt --mountpoint /mnt/plex-library` to check the read/write and read-only mounts respectively. A successful TCP check in Windows proves reachability. Browsing the share and verifying a copied file on the HDD check authentication, access and storage separately.
