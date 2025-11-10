# Summary
Follow these steps use a remote computer's internet connection. Host A will use Host B's internet such that it appears the connection originates from Host B.

# Steps
Choose a desired [file system](https://github.com/fiddyschmitt/File-Tunnel/wiki). In this example we'll use S3.

<img width="1019" height="356" alt="image" src="https://github.com/user-attachments/assets/3580ac28-c0c5-4c94-aafc-f520c60356c3" />


## Host A
- Run the following command to forward port 5000 to the remote PC.
- `ft.exe -w p:\1.dat -r p:\2.dat -L 5000:127.0.0.1:1080 --s3`
- Configure Windows to use a SOCKS proxy:
<img width="1048" height="858" alt="image" src="https://github.com/user-attachments/assets/b9448fb5-1c27-4216-8cde-0acc2f13b9a7" />

## Host B
### Run a SOCKS proxy on the local machine.
- If using Linux: `ssh -D 1080 user@127.0.0.1`
- If using Windows: Download [simple-proxy](https://github.com/jthomperoo/simple-proxy/releases/latest) and run: `simple-proxy.exe -bind 127.0.0.1 -port 1080`
### Start the file tunnel
- `ft.exe -r p:\1.dat -w p:\2.dat -L --s3`

### The tunnel should be online
<img width="880" height="533" alt="image" src="https://github.com/user-attachments/assets/386581c0-93f1-4ad6-9b34-55cf42302cbc" />


<br />
<br />
Now run a browser on Host A and it will use Host B's internet connection.