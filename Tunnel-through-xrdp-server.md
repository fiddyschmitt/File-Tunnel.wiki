## Summary
xrdp server allows access to the client's files using the `~/thinclient_drives` share. By using that share for a File Tunnel, you can route traffic between the local and remote hosts.

<br/>

### Host A
`ft.exe --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" -L 5000:192.168.1.50:8888`

Run an RDP client and ensure local drives are shared as shown [here](https://github.com/fiddyschmitt/file_tunnel/assets/15338956/eb890310-47f5-4b46-9f74-471ec1735450).

RDP to Host B.

<br/>

### Host B
`./ft -r ~/thinclient_drives/C:/Temp/1.dat -w ~/thinclient_drives/C:/Temp/2.dat --isolated-io`

xrdp does not refresh a redirected file while it is held open, so `--isolated-io` is needed on Host B. This mode is slower than the default.

Now on Host A, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888