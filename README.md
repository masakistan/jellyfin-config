# Jellyfin Stack

This directory is the source of truth for the Jellyfin container running on `tiny`.

## Why This Exists

Jellyfin was originally started with a one-off `docker run`. That works, but it is not a solid operational model because the runtime configuration only exists in Docker metadata and shell history.

This compose stack makes the deployment reproducible:

- GPU device mapping is explicit
- user and supplemental groups are explicit
- storage mounts are explicit
- restart policy is explicit

## Runtime Design

- Container name: `jellyfin`
- Image: `jellyfin/jellyfin:latest`
- Network mode: `host`
- Restart policy: `unless-stopped`
- Config path: `/var/lib/jellyfin`
- Cache path: `/var/cache/jellyfin`

## Hardware Acceleration Notes

This host uses an Intel Alder Lake-N iGPU (`Intel Alderlake_n (Gen12)`).

The container must have:

- `/dev/dri` mapped into the container
- `video` group access: GID `44`
- `render` group access: GID `992`

Jellyfin is configured to use Intel QSV.

Verified working:

- Hardware decode: `h264`, `mpeg2video`, `vc1`, `hevc`, `vp8`, `vp9`, `av1`
- Hardware encode: `h264`, `hevc`, `vp9`

Intentionally disabled:

- AV1 hardware encode

Reason:

`av1_qsv` failed on this GPU/runtime combination during live transcode tests, while `h264_qsv` and `hevc_qsv` worked.

## Operations

Start or update the stack:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml up -d
```

View status:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml ps
```

View logs:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml logs -f jellyfin
```

Restart Jellyfin:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml restart jellyfin
```

Stop Jellyfin:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml down
```

## Reboot Behavior

This stack relies on Docker starting at boot and the container restart policy being set to `unless-stopped`.

That is usually sufficient. If you later want stricter orchestration, add a small systemd unit that runs:

```sh
docker compose -f /home/masaki/jellyfin-config/docker-compose.yml up -d
```

on boot.

## Verification

Basic container health:

```sh
docker ps --format '{{.Names}}\t{{.Status}}' | rg '^jellyfin\b'
```

Verify `/dev/dri` is visible inside the container:

```sh
docker exec jellyfin sh -lc 'ls -l /dev/dri'
```

Verify Intel VAAPI/QSV initializes:

```sh
docker exec jellyfin sh -lc '/usr/lib/jellyfin-ffmpeg/ffmpeg -v error -init_hw_device vaapi=va:/dev/dri/renderD128 -init_hw_device qsv=qs@va -f lavfi -i nullsrc=s=1280x720:d=1 -frames:v 1 -vf "format=nv12,hwupload=extra_hw_frames=64" -f null -'
```

## Important Caveat

Jellyfin application settings still live in `/var/lib/jellyfin/config`. The compose file manages the container runtime. The Jellyfin web UI manages application-level settings such as codec selections and transcoding options.
