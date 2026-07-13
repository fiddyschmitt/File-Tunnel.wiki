## Summary
As of v3.2.0, File Tunnel connects to the bucket directly - no mounted file share required. Works with AWS S3 and S3-compatible services (MinIO, Cloudflare R2, Hetzner Object Storage, etc).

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
| `--region` | The AWS region of the bucket. Default `us-east-1`. |
| `--endpoint` | For S3-compatible services. Example: `--endpoint https://minio.example.com`. Omit for AWS (derived from `--region`). |
| `--access-key` / `--secret-key` | The S3 credentials. Alternatively, set the `FT_S3_ACCESS_KEY` and `FT_S3_SECRET_KEY` environment variables to keep them out of the command line and process list. |

## Notes
* The credentials need `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` and `s3:ListBucket`. Without `s3:ListBucket`, S3 answers 403 (instead of 404) when a file doesn't exist yet, which prevents File Tunnel's existence checks from working. File Tunnel prints a hint if it encounters this.
* Each poll of the bucket is a billable API request. File Tunnel automatically paces requests (50 ms) and uses a 60 second tunnel timeout suited to high-latency services; override with `--pace` and `--tunnel-timeout` if desired.
* Versions up to v3.1.0 used `--s3` to optimise tunnelling through an rclone-mounted share instead. If you want to keep using a mounted share, mount it with `rclone mount s3:mybucket P: --vfs-cache-mode writes --poll-interval=1s --dir-cache-time=1s --vfs-write-back 1s --ignore-checksum` and run File Tunnel against `P:` with `--upload-download`.
