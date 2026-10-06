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