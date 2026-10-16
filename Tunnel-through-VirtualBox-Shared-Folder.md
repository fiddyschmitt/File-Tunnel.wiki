## Summary
VirtualBox allows Guest VMs to access the Host's files using Shared Folders. By using that share for a File Tunnel, you can route traffic between the local and remote hosts.

<br/>

### On the VM host

`ft.exe --write "C:\Temp\1.dat" --read "C:\Temp\2.dat" -L 5000:192.168.1.50:8888`

Edit the VM's settings to share the folder:

<img width="779" height="488" alt="image" src="https://github.com/user-attachments/assets/397f7063-aaf5-4c20-9cfd-1f6464b774c4" />

Run the VM.


<br/>

### In the VM Guest (Windows)

Ensure Guest Additions are installed (Devices -> Install Guest Additions)

`ft.exe -r "\\vboxsvr\c_drive\Temp\1.dat" -w "\\vboxsvr\c_drive\Temp\2.dat"`

<br/>

<br/>

### In the VM Guest (Linux)

Ensure Guest Additions are installed (Devices -> Install Guest Additions)

`sudo mkdir /mnt/c`

`sudo mount -t vboxsf C_DRIVE /mnt/c`

`./ft -r "/mnt/c/Temp/1.dat" -w "/mnt/c/Temp/2.dat"`

<br/>

Now on the VM host, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888

<br/>

## Notes
* A Windows guest can, rarely, freeze while File Tunnel runs there with `--isolated-io`: it stops responding and its CPUs stay busy. That mode opens and closes the tunnel files for every read and write. When Microsoft Defender scans one of them just as File Tunnel opens the next, Windows can spin forever on a request from the Guest Additions' shared folder driver. It's a fault in Windows or the Guest Additions, not in File Tunnel. Without `--isolated-io`, File Tunnel keeps its files open, and the freeze hasn't been seen. If it happens, power the VM off and start it again. Seen with VirtualBox 7.2.16 and 7.2.20, Guest Additions 7.2.14 and Windows 11 25H2.
