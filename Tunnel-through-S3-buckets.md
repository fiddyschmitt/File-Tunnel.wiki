## Summary
Tunneling through S3 buckets works, but the latency is bad (expect around 3 seconds). Bandwidth however is good - it's enough to stream a 1080P video from Youtube.

## Setup
Mount your S3 bucket as a drive letter.

To do this on Windows:
1. Install [RClone](https://rclone.org/) and [WinFsp](http://www.secfs.net/winfsp/)
1. Configure RClone to access your S3 bucket by running: `rclone.exe config`
1. Mount your S3 bucket as a drive letter by running:
`rclone.exe mount s3:ft P: --vfs-cache-mode writes --poll-interval=1s --dir-cache-time=1s --vfs-write-back 1s --ignore-checksum`

## Run the tunnel

### Host A
`ft.exe -w p:\1.dat -r p:\2.dat -L 5000:127.0.0.1:22 --s3`

### Host B
`ft.exe -r p:\1.dat -w p:\2.dat --s3`