## Summary
Citrix allows access to the client's files using the `\\client` share. By using that share for a File Tunnel, you can route traffic between the local and remote hosts.

<br/>

### Host A
`ft.exe --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" -L 5000:192.168.1.50:8888 --citrix`

<br/>

### Host B
`ft.exe --read "\\client\c$\Temp\1.dat" --write "\\client\c$\Temp\2.dat" --citrix`

<br/>

Now on Host A, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888

If the tunnel drops out regularly, add `--pace 400` (or higher) to the Host A command.