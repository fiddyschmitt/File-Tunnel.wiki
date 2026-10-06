## Summary
NFS network shares allow for high performance file tunnels.

<br/>

### Host A (Windows)

Install the NFS client:
1. Start -> Turn Windows features on or off
1. Services for NFS -> Client for NFS

Map the NFS share to a drive letter:

`mount.exe 192.168.0.81:/media/nfs_share X:`

If the mount fails with *Network Error 53*, the server probably only accepts reserved ports (the Linux default). Run this in an elevated PowerShell, then mount again:

`New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default' -Name UseReservedPorts -Value 1 -PropertyType DWord -Force; Restart-Service NfsRdr -Force`

Run file tunnel:

`ft.exe --write "x:\1.dat" --read "x:\2.dat" -L 5000:127.0.0.1:3389`

<br/>

### Host B (Linux)

`./ft --read "/media/nfs_share/1.dat" --write "/media/nfs_share/2.dat"`

<br/>


Now on Host A, connect the client to 127.0.0.1:5000 and it will be forwarded to the remote server.