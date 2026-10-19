## Summary
QEMU can share a host folder with a guest VM using virtio-fs. By using that share for a File Tunnel, you can route traffic between the host and the guest.

No extra arguments are needed.

<br/>

### On the VM host

`./ft --write /srv/share/1.dat --read /srv/share/2.dat -L 5000:192.168.1.50:8888`

<br/>

### In the VM guest

Mount the share, using the tag it was given on the host (here `myshare`):

`sudo mount -t virtiofs myshare /mnt/share`

Run file tunnel:

`./ft --read /mnt/share/1.dat --write /mnt/share/2.dat`

<br/>

Now on the VM host, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888

## virtio-9p
If the folder is shared using QEMU's older virtio-9p instead, mount it in the guest with:

`sudo mount -t 9p -o trans=virtio,version=9p2000.L myshare /mnt/share`

Then run File Tunnel as above. Versions before 3.5.5 also need `--isolated-io` added to the guest's command. Without it, the tunnel drops after about 10 MB of traffic.
