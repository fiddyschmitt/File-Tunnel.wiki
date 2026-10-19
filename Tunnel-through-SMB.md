## Summary
SMB network shares allow for high performance file tunnels.

<br/>

### Host A

`ft.exe --write "\\server\share\1.dat" --read "\\server\share\2.dat" -L 5000:127.0.0.1:3389`

<br/>

### Host B

`ft.exe --read "\\server\share\1.dat" --write "\\server\share\2.dat"`

<br/>


Now on Host A, connect the client to 127.0.0.1:5000 and it will be forwarded to the remote server.

<br/>

## Notes
* On a Linux host that mounts the share, use File Tunnel v3.5.5 or later. With kernel 6.12.92, 6.18.34, 7.0.11 or later, earlier versions stall.
