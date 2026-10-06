## Summary
A 9P share (for example one exported by `diod`) can carry a File Tunnel when both hosts mount it.

No extra arguments are needed. File Tunnel detects the 9P mount and uses `--upload-download` there automatically. This mode is slower than SMB or NFS.

<br/>

### Host A

Mount the share:

`sudo mount -t 9p -o trans=tcp,aname=/srv/9p 192.168.1.20 /mnt/9p`

Run file tunnel:

`./ft --write /mnt/9p/1.dat --read /mnt/9p/2.dat -L 5000:192.168.1.50:8888`

<br/>

### Host B

Mount the share the same way, then run file tunnel:

`./ft --read /mnt/9p/1.dat --write /mnt/9p/2.dat`

<br/>

Now on Host A, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888

<br/>

If Host B is the 9P server itself, it should still mount its own export (using `127.0.0.1` as the address) rather than use the exported folder directly.

WSL and QEMU's virtio-9p also use 9P but are set up differently. See [[Tunnel through WSL]] and [[Tunnel through virtiofs]].
