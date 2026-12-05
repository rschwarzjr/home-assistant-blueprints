# AI Camera Snapshot Cleanup

Deletes old `.jpg` snapshots from a folder under `/media` once a day. It
pairs with the [AI Camera Alert](../ai_camera_alert/README.md) blueprint, which
saves 4–5 images per alert.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frschwarzjr%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fai_camera_snapshot_cleanup%2Fai_camera_snapshot_cleanup.yaml)

## One-time setup

A blueprint can't create a `shell_command`, and Home Assistant has no built-in
action that deletes files. So add this once to `configuration.yaml` and
restart Home Assistant:

```yaml
shell_command:
  camera_snapshot_cleanup: >-
    find /media/{{ folder | default('snapshots', true) }} -maxdepth 1 -type f -name '*.jpg'
    -mmin +{{ minutes | default(10080, true) | int(10080) }} -delete
```

If you already have a `shell_command:` section, add only the
`camera_snapshot_cleanup` entry under it. If you use packages, you can use
[`packages/ai_camera_snapshot_cleanup.yaml`](../../../packages/ai_camera_snapshot_cleanup.yaml)
instead.

The blueprint passes the folder and the age to this command, so the line never
needs to change. Change the settings in the blueprint instead.

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| Snapshot folder under /media | `snapshots` | Must match AI Camera Alert's folder. Letters, numbers, `-`, `_` and `/` only |
| Keep snapshots for | 7 days | Older `.jpg` files are deleted |
| Time of day | 03:17 | When the daily cleanup runs |

## Safety

- Only `.jpg` files directly in the folder are deleted. Subfolders are left
  alone.
- If the folder name is empty, contains `..`, or contains other characters,
  the run is skipped and a logbook entry explains why.

## Testing

Open the automation and choose **Run actions**. The logbook should show
"Deleted snapshots older than 7 days". If it says "Failed", the shell_command
is missing or Home Assistant hasn't been restarted since you added it.
