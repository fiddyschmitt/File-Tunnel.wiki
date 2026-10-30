## Summary
File Tunnel can tunnel through a Dropbox account directly - no mounted file share required.

## Setup
Create a Dropbox app to get credentials:
1. Go to https://www.dropbox.com/developers/apps and click **Create app**.
2. Choose **Scoped access**, then **App folder** (File Tunnel is confined to its own folder).
3. On the **Permissions** tab, enable `files.content.read`, `files.content.write` and `files.metadata.read`, then click **Submit**.
4. On the **Settings** tab, note the **App key** and **App secret**.
5. Get a refresh token - open this URL (with your app key), click **Allow**, and copy the code shown:
   `https://www.dropbox.com/oauth2/authorize?client_id=APP_KEY&token_access_type=offline&response_type=code`
   then exchange the code for the refresh token:
   `curl https://api.dropboxapi.com/oauth2/token -d code=CODE -d grant_type=authorization_code -u APP_KEY:APP_SECRET`
   The `refresh_token` in the response is what File Tunnel needs.

## Side A
`.\ft-win-x64.exe --dropbox --app-key <key> --app-secret <secret> --refresh-token <token> -w 1.dat -r 2.dat -L 5000:192.168.1.20:3389`

This command listens for connections on port 5000. When one is received, it is forwarded through the file tunnel and then onto 192.168.1.20:3389.

## Side B
`.\ft-win-x64.exe --dropbox --app-key <key> --app-secret <secret> --refresh-token <token> -r 1.dat -w 2.dat`

## Options
| Arg | Purpose |
|:---------|:---------|
| `--app-key` / `--app-secret` | Your Dropbox app's key and secret. |
| `--refresh-token` | The OAuth2 refresh token from setup. |
| `--user-agent` | The User-Agent header to send with each request, exactly as given. Some services only accept, or only serve at full speed, the clients they recognise. By default, none is sent. File Tunnel prints the value at start-up, so you can check that your shell didn't strip any quotes from it. |

The credentials can also be supplied via the `FT_DROPBOX_APP_KEY`, `FT_DROPBOX_APP_SECRET` and `FT_DROPBOX_REFRESH_TOKEN` environment variables, to keep them off the command line.
