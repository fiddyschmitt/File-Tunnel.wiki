## Summary
Citrix exposes local files to the remote host using the `\\client` share. By using that share for a File Tunnel, you can route traffic between the local and remotes hosts.

<br/>

### Host A
`ft.exe -L 5000:192.168.1.50:8888 --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" --citrix`

<br/>

### Host B
`ft.exe --read "\\client\c$\Temp\1.dat" --write "\\client\c$\Temp\2.dat" --citrix`

<br/>

Now on Host A, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888