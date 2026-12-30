# AI Camera Alert

AI-described camera notifications built on Home Assistant's own **AI Task**
(`ai_task.generate_data`). No HACS integration is needed. It replaces the
LLM Vision blueprint.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frschwarzjr%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fai_camera_alert%2Fai_camera_alert.yaml)

## How it works

1. **Trigger:** a person, vehicle or pet detection `binary_sensor` turns on.
   Use the camera's AI sensors, not plain motion.
2. **Snapshots:** three substream frames (`<camera>_<timestamp>_1..3.jpg`), or
   two if you choose the faster setting, are taken about 0.7 s apart and saved under `/media/snapshots/`.
3. **First AI pass:** one `ai_task.generate_data` call with the frames
   returns `notify`, `subject` (person, vehicle, animal or nothing),
   `summary` (15 words or fewer), `urgency`,
   `unknown_vehicle`, `needs_detail` and `best_image`.
4. **Notification:** the title is the camera name and the message is the
   summary. The image is the low-resolution frame the AI picked as showing
   the subject best, so it always matches what the AI saw. The
   full-resolution snapshot is never shown. A per-event `tag` is set, and
   tapping opens the camera.
5. **4K second pass (optional):** this runs when the first look is urgent, an
   unknown vehicle is seen, the AI asks for more detail, the person or vehicle
   is still there after the lingering time, or (off by default) it is dark.
   A full-resolution snapshot (`_4k.jpg`) is taken at that point (never
   earlier, so it can't slow down the first alert) and goes to the AI. The
   notification text is replaced (same tag) with a richer description of up
   to 40 words. The image
   stays the same. If the subject has already left the snapshot, the
   notification is left as it is.
6. **Quiet hours** (default 10 PM to 6 AM): no notifications unless the AI says
   the event is urgent. Urgent events use iOS critical alerts (or
   time-sensitive) and an Android "Camera urgent" channel.
7. **Cooldown:** `mode: single` plus a delay (default 60 s) give one alert per
   visit. A false trigger, where the AI finds nothing, gets a shorter cooldown
   (default 20 s), so a flapping sensor can't use up the daily AI quota.
8. **Animals:** with **Notify for animals** on, animals are reported too (say
   in the household description which pets to report or ignore). After an
   animal event, or one where the AI found nothing, the cooldown watches the
   person and vehicle sensors instead of just waiting. If one detected
   something, even briefly while the animal was still being checked, the
   automation takes new frames and checks again (up to 5 rounds). Someone who
   has already left by then won't be in the new frames. A sensor that just gave
   a false trigger is not watched until the cooldown ends.
9. **Person after a vehicle:** the cooldown after a vehicle alert watches the
   person sensors in the same way, so a driver who gets out and walks up gets
   their own alert. If the new frames only show the same animal or vehicle
   again, no second alert is sent.

If the AI call fails, for example because a free-tier rate limit was hit, the
optional **backup AI Task entity** is tried next. On Gemini's free tier each
model has its own quota, so a second AI Task entry on a different Flash-Lite
model doubles your headroom. If that fails too, a basic "<sensor> detected"
alert is still sent with the image; you can turn this off. In quiet hours this
basic alert is only sent for person sensors, as a time-sensitive notification.

## Requirements

- Home Assistant **2025.8** or newer (AI Task with attachments).
- An AI Task entity that supports attachments, for example the **Google
  Generative AI** integration on the free Gemini API tier. Use a Flash-Lite or
  Flash model with thinking off or at the minimum.
- A camera with a low-resolution substream entity and a full-resolution entity.
  On Reolink these are "Fluent" and "Clear"; the Clear entity is disabled by
  default.
- Home Assistant Companion app on the phones.

## Inputs

| Section | Input | Notes |
| --- | --- | --- |
| Camera | Camera name | Notification title, and the camera name used in the AI prompt |
| | Low-resolution camera | Substream; frames go to the AI |
| | Full-resolution camera | Main stream; used only by the second pass, never shown |
| | Detection sensors | Person, vehicle and optionally pet binary sensors |
| | Person sensors | Optional. Blank means any sensor with "person", "people" or "human" in its ID |
| | Animal sensors | Optional. Blank means any sensor with "pet" or "animal" in its ID |
| AI | AI Task entity | For example `ai_task.google_ai_task` |
| | Backup AI Task entity | Optional. Tried only if the main call fails; use a different model |
| | Household vehicles and regular visitors | Free text, so the AI can flag unknown vehicles |
| | What counts as urgent | Given to the AI |
| | Extra instructions | Optional |
| | Frames sent to the AI | 3 (default) or 2. Two is about 2 s faster; fine for views without cars |
| | Time between frames | Default 0.7 s |
| | Notify if the AI call fails | Default on |
| | Notify for animals | Default off |
| 4K second pass | Enable, plus one toggle per criterion and the lingering time | Urgent, unknown vehicle, more detail and lingering on; dark off; 30 s |
| Notifications | Phones | Mobile App devices; `notify.mobile_app_<original device name>` is derived |
| | Extra notify services | Exact names, if a derived name is wrong |
| | Tap action | Blank opens the camera's more-info dialog |
| | Urgent alerts use critical alerts | iOS critical alerts on or off |
| Quiet hours, cooldown and storage | Quiet hours on, start and end; cooldown; snapshot folder | |
| | Cooldown after a false trigger | Default 20 s; stops a flapping sensor using up the AI quota |

## Snapshot storage and cleanup

- Snapshots go to `/media/<folder>/`. On Home Assistant OS and Supervised
  installs `/media` is a media folder, and media folders are allowed for
  writing by default. If the trace shows `Cannot write ... no access to path`,
  add this to `configuration.yaml` and restart:

  ```yaml
  homeassistant:
    allowlist_external_dirs:
      - /media
  ```

- Old snapshots are deleted by the companion
  [AI Camera Snapshot Cleanup](../ai_camera_snapshot_cleanup/README.md)
  blueprint. It needs a one-time `shell_command` in `configuration.yaml`.

## Phone setup

- **iOS:** critical alerts need permission. Go to Settings → Notifications →
  Home Assistant → Critical Alerts.
- **Android:** after the first alerts arrive, open the app's notification
  settings. Set the **Camera urgent** channel to override Do Not Disturb.

## Testing

1. Open the automation, choose **Run actions**, and check the trace. A manual
   run has no trigger sensor, so the lingering check is skipped. Walk in front
   of the camera for a real test.
2. Confirm that the notification shows the image the AI picked and the
   summary, and that tapping it opens the camera.
3. At night, or with the second pass criteria on, confirm that the notification
   is replaced with the longer description.
4. Set quiet hours to cover the current time and walk past. The logbook shows
   "Not notified (quiet hours)".
5. Temporarily set "What counts as urgent" to `any person`. The urgent alert
   should arrive during quiet hours as a critical or time-sensitive alert.
   Restore the setting afterwards.
