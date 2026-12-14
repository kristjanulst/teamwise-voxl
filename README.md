# teamwise-voxl

Prebuilt `voxl` binaries for the Teamwise sandbox image.

`voxl` streams a Linux desktop to a browser as H.264 over a WebSocket. It is an
open-source project: <https://github.com/tembo/voxl> (MIT). This repository holds
no source code. Each release carries two files, one per architecture:

- `voxl-linux-amd64.gz`
- `voxl-linux-arm64.gz`

## What the build changes

Each release names the `tembo/voxl` commit it is built from. The build applies
these changes to that commit:

1. The default page title is "Teamwise Computer", and the favicon is replaced.
2. A viewer that sends no acknowledgement for 1 s leaves the pacing group
   (upstream: 4 s).
3. One viewer sizes the desktop: the change proposed in
   <https://github.com/tembo/voxl/pull/86>.

The binaries link the x264, libyuv, opus and pulse libraries of Ubuntu 24.04.

## Licence

MIT, the licence of `voxl`. See `LICENSE`.
