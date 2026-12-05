# Deletion control

Deletes, folder create, folder rename, and the storage refresh are allowed only from configured IP addresses. Upstream's role check does not block these when login is not forced, so this allowlist still applies in that open mode.

Other actions (move, copy, favorite, upload) are unchanged.

## Environment variables

`GALLERY_DELETION_ALLOWED_IPS` is a comma-separated list of addresses and CIDR blocks.

- Unset: the built-in allowlist is used (`107.204.190.58`). Deletion does not open up just because the variable is missing.
- Set to an empty string: any IP may delete (`ENABLE_DELETION` still applies).
- `GALLERY_ENABLE_DELETION=false`: deletion is off for every address.

```bash
export GALLERY_ENABLE_DELETION=true
export GALLERY_DELETION_ALLOWED_IPS="192.168.1.100,10.0.0.0/8"
```

The client address is the first `X-Forwarded-For` hop, then `X-Real-IP`, then the socket address. That matches the ingress in front of this app. A caller who can reach the process directly can spoof `X-Forwarded-For`.

Disk deletes that are not the original gallery routes are covered too: saved OmniQuery prompts and queries, and Remix workflow templates. A route that removes a file returns 403 when the IP is not allowed. The gallery hides the delete, create-folder, and rename controls for those clients. The Refresh button is shown only to an allowed IP.

## AKS environment aliases

The cluster still sets the older `GALLERY_*` names. Those win when they are non-empty. Otherwise the upstream name is used.

| Fork name | Upstream name |
| --- | --- |
| `GALLERY_BASE_OUTPUT_PATH` | `BASE_OUTPUT_PATH` |
| `GALLERY_BASE_INPUT_PATH` | `BASE_INPUT_PATH` |
| `GALLERY_CACHE_DIR` | `BASE_SMARTGALLERY_PATH` |
| `GALLERY_SERVER_PORT` | `SERVER_PORT` |
| `GALLERY_FFPROBE_MANUAL_PATH` | `FFPROBE_MANUAL_PATH` |
| `GALLERY_PAGE_SIZE` | `PAGE_SIZE` |
| `GALLERY_THUMBNAIL_WIDTH` | `THUMBNAIL_WIDTH` |
| `GALLERY_WEBP_ANIMATED_FPS` | `WEBP_ANIMATED_FPS` |

`GALLERY_CACHE_DIR` is where SQLite and thumbnails go. Point it at a local volume, not the object-storage mount.

`GALLERY_RCLONE_RC_URL` (for example `http://127.0.0.1:5572`) makes Refresh call rclone `vfs/forget` and then `vfs/refresh` with `recursive=true` before that folder is synced. Leave it empty on a normal disk; Refresh still succeeds and skips rclone.
