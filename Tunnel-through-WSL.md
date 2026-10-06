## Summary
WSL allows access to the host's files using the `/mnt/c` share. By using that share for a File Tunnel, you can route traffic between the local and remote hosts.

<br/>

### On the Windows host

`ft.exe --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" -L 5000:192.168.1.50:8888`

<br/>

### In WSL

`./ft -r "/mnt/c/Temp/1.dat" -w "/mnt/c/Temp/2.dat" --normal`

`--normal` is required from v3.1.0 onwards. WSL 2 shares Windows drives over 9P, so File Tunnel would otherwise switch the WSL side to `--upload-download`. The Windows side is not in that mode, so the tunnel would never come online.

With `--normal`, File Tunnel prints a warning that `--upload-download` is recommended for 9P. On WSL it can be ignored.

<br/>

Now on the Windows host, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888