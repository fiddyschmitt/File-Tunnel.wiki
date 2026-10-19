## Summary
WSL allows access to the host's files using the `/mnt/c` share. By using that share for a File Tunnel, you can route traffic between the local and remote hosts.

<br/>

### On the Windows host

`ft.exe --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" -L 5000:192.168.1.50:8888`

<br/>

### In WSL

`./ft -r "/mnt/c/Temp/1.dat" -w "/mnt/c/Temp/2.dat"`

Versions 3.1.0 to 3.5.4 need `--normal` added to this command. Without it, the tunnel never comes online.

<br/>

Now on the Windows host, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888