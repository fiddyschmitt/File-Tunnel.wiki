## Summary
SSHFS mounts a folder from any SSH server. By using that mount for a File Tunnel, you can route traffic between the two hosts.

No extra arguments are needed. File Tunnel detects the SSHFS mount and uses `--isolated-io` there automatically.

<br/>

### Host A (Linux)

Mount a folder from Host B:

`sshfs user@192.168.1.20:/srv/share ~/share`

Run file tunnel:

`./ft --write ~/share/1.dat --read ~/share/2.dat -L 5000:192.168.1.50:8888`

<br/>

### Host B (the SSH server)

`./ft --read /srv/share/1.dat --write /srv/share/2.dat`

<br/>

Now on Host A, you can connect to 127.0.0.1:5000 and it will be forwarded to 192.168.1.50:8888

<br/>

Both hosts can also mount the same folder from a third SSH server. In that case, use the mount path on both.
