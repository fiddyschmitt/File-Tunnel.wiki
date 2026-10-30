## Summary
File Tunnel can tunnel through a WebDAV server directly - no mounted file share required. Works with Nextcloud/ownCloud, nginx (dav module), IIS, mail.ru Cloud, and most other WebDAV servers.

Latency is typically 0.5 - 2 seconds depending on the server.

## Side A
`.\ft-win-x64.exe --webdav --url https://example.com/remote.php/dav/files/user/ -u foo -p bar -w 1.dat -r 2.dat -L 5000:192.168.1.20:3389`

This command listens for connections on port 5000. When one is received, it is forwarded through the file tunnel and then onto 192.168.1.20:3389.

## Side B
`.\ft-win-x64.exe --webdav --url https://example.com/remote.php/dav/files/user/ -u foo -p bar -r 1.dat -w 2.dat`

## Options

| Arg | Purpose |
|:---------|:---------|
| `--url` | The base URL of the WebDAV folder to tunnel through (required). |
| `-u` / `-p` | Username and password. Alternatively, set the `FT_WEBDAV_USERNAME` and `FT_WEBDAV_PASSWORD` environment variables to keep them out of the command line and process list. Omit both for servers that allow anonymous access. |
| `--user-agent` | The User-Agent header to send with each request, exactly as given. Some services only accept, or only serve at full speed, the clients they recognise. By default, none is sent. File Tunnel prints the value at start-up, so you can check that your shell didn't strip any quotes from it. |

## Notes
* Authentication uses HTTP Basic, so prefer an `https://` URL - over plain `http://` the credentials travel in cleartext.
* File Tunnel automatically paces requests (50 ms) and uses a 60 second tunnel timeout suited to high-latency services; override with `--pace` and `--tunnel-timeout` if desired.
