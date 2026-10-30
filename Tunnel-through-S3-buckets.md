## Summary
File Tunnel connects to the bucket directly - no mounted file share required. Works with AWS S3 and S3-compatible services (MinIO, Cloudflare R2, Hetzner Object Storage, etc).

Latency is typically 0.5 - 2 seconds depending on the provider, and bandwidth is good. This is around 5-18x faster than the old approach of tunnelling through an rclone-mounted share, which is no longer required (or supported by the `--s3` arg).

## Side A
`.\ft-win-x64.exe --s3 --bucket mybucket --region us-east-1 --access-key AKIAXXXXXXXX --secret-key XXXXXXXX -w 1.dat -r 2.dat -L 5000:192.168.1.20:3389`

This command listens for connections on port 5000. When one is received, it is forwarded through the file tunnel and then onto 192.168.1.20:3389.

## Side B
`.\ft-win-x64.exe --s3 --bucket mybucket --region us-east-1 --access-key AKIAXXXXXXXX --secret-key XXXXXXXX -r 1.dat -w 2.dat`

## Options

| Arg | Purpose |
|:---------|:---------|
| `--bucket` | The bucket name (required). |
| `--region` | The AWS region of the bucket. Default `us-east-1`, or for AWS itself (no `--endpoint`) the `AWS_REGION` or `AWS_DEFAULT_REGION` environment variable if set. |
| `--endpoint` | For S3-compatible services. Example: `--endpoint https://minio.example.com`. Omit for AWS (derived from `--region`). |
| `--access-key` / `--secret-key` | The S3 credentials. Alternatively, set the `FT_S3_ACCESS_KEY` and `FT_S3_SECRET_KEY` environment variables to keep them out of the command line and process list. If neither gives a key, File Tunnel uses the standard `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` variables. |
| `--session-token` | The session token that comes with temporary credentials, such as AWS keys beginning `ASIA`. Alternatively, set `FT_S3_SESSION_TOKEN`, or `AWS_SESSION_TOKEN` when the keys come from the `AWS_*` variables. |
| `--user-agent` | The User-Agent header to send with each request, exactly as given. Some services only accept, or only serve at full speed, the clients they recognise. By default, none is sent. File Tunnel prints the value at start-up, so you can check that your shell didn't strip any quotes from it. |

## Notes
* The credentials need `s3:GetObject`, `s3:PutObject` and `s3:ListBucket`. Without `s3:ListBucket`, S3 answers 403 (instead of 404) when a file doesn't exist yet, which prevents File Tunnel's existence checks from working. File Tunnel prints a hint if it encounters this.
* `s3:DeleteObject` is optional. Without it, File Tunnel empties its files instead of deleting them, and leaves them in the bucket. If either side can't delete, both sides need v3.5.6 or later.
* Temporary credentials expire, and File Tunnel can't renew them. When they expire, start File Tunnel again with fresh ones.
* File Tunnel automatically paces requests (50 ms) and uses a 60 second tunnel timeout suited to high-latency services; override with `--pace` and `--tunnel-timeout` if desired.
