# Summary
Follow these steps to use a remote computer's internet connection. Host A will use Host B's internet, so connections appear to originate from Host B.

File Tunnel has a built-in SOCKS proxy (v3.4.0 and later), so no other software is needed on either host.

<img alt="On Host A, the browser connects to ft.exe's SOCKS proxy. The tunnel runs through S3 to ft.exe on Host B, which connects to the internet." src="https://raw.githubusercontent.com/wiki/fiddyschmitt/File-Tunnel/images/use-a-remote-internet-connection.png" />

# Steps
Choose a desired [file system](https://github.com/fiddyschmitt/File-Tunnel/wiki). In this example we'll use [S3](https://github.com/fiddyschmitt/File-Tunnel/wiki/Tunnel-through-S3-buckets).

## Host A
- Run the following command. `-D 5000` starts a SOCKS proxy on port 5000. Each connection made through it is dialed from Host B.
- `.\ft-win-x64.exe --s3 --bucket mybucket --region us-east-1 --access-key AKIAXXXXXXXX --secret-key XXXXXXXX -w 1.dat -r 2.dat -D 5000`
- Configure Windows to use the SOCKS proxy. In **Settings > Network & internet > Proxy > Manual proxy setup**, set the address to `SOCKS=127.0.0.1` and the port to `5000`.
<img width="502" height="1068" alt="Windows proxy settings with the address SOCKS=127.0.0.1 and port 5000" src="https://github.com/user-attachments/assets/30309e99-b63e-4efe-84df-104c8749931e" />

## Host B
- Run the following command. Nothing else needs to be installed on Host B.
- `.\ft-win-x64.exe --s3 --bucket mybucket --region us-east-1 --access-key AKIAXXXXXXXX --secret-key XXXXXXXX -r 1.dat -w 2.dat`

## The tunnel should be online
Host A starts the proxy once it reaches Host B:
```
Started SOCKS proxy on 127.0.0.1:5000
Counterpart: Online    Rx: 0 b/s        Tx: 0 b/s
```
Host B shows each connection it makes on Host A's behalf:
```
Counterpart: Online    Rx: 0 b/s        Tx: 0 b/s
Connected to example.com:443
```

<br />
Now run a browser on Host A and it will use Host B's internet connection.

# Tips
* **Set it up from Host B instead.** Leave `-D` off Host A's command and add `-R 5000` to Host B's. This opens the same SOCKS proxy on Host A, still dialing out via Host B.
* **DNS.** With the Windows proxy setting, website names are looked up on Host A, so Host A still needs working DNS. To look them up on Host B instead, use an app that sends names to the proxy, such as Firefox (SOCKS v5 with *Proxy DNS when using SOCKS v5*) or `curl --socks5-hostname 127.0.0.1:5000 https://example.com`.
* **Apps that only support HTTP proxies.** Use `--http-proxy 5000` instead of `-D 5000`. It handles `https://` sites, but not plain `http://` ones.
* **Other devices.** The proxy listens on `127.0.0.1` by default, so only Host A can use it. `-D 0.0.0.0:5000` lets other machines on Host A's network use it too. It has no authentication, so anyone who can reach that port can use it.
* The proxy supports SOCKS4, SOCKS4a and SOCKS5, including SOCKS5 UDP.
