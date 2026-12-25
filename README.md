# Audition voiceovers with Fish Audio

<!-- adc-guide-date=2026-12-25 -->

You have a 15-second product walkthrough and the captions are already timed. Before synthesizing the whole script, use one short line to find a voice that sounds natural alongside the footage and finishes inside the available slot. This guide adapts an Ace Data Cloud listening exercise into a two-voice test: **change the voice, not the script**.

## Prerequisites

- Python 3.9+ and `requests` (`python -m pip install requests`).
- For live synthesis only: an Ace Data Cloud API token with Fish TTS access and one or two voice IDs you are authorized to use for this project. A public voice listing does not grant permission, and a generated clip is not a recording or endorsement by the person it may resemble. Use voices you own, have licensed, or have explicit permission to use; disclose synthetic narration where appropriate.
- A copy of the video and an editor or player that lets you check timing against the footage.

## 1. Make a short audition brief

Pick a line that matches the language and cadence of the final script. For a screen recording, try: “Open your project, choose Export, and wait for the preview before you share it.” Put the clip over the same scene for both takes. Keep the text, synthesis model, audio format, and playback level fixed; vary only the voice ID. Score each take on pronunciation, pause placement, fit to picture, and whether it ends before the next caption. Reject any take that misses the timing or makes the instruction hard to understand, even if the voice sounds good on its own.

## 2. Preview the request, then generate one take at a time

Save the code as `audition.py`. The default run uses a dummy voice ID, prints the request body, and makes no network call. The `model` HTTP header selects the synthesis model; `reference_id` in the JSON body selects the voice. This example calls **Ace Data Cloud’s Fish TTS endpoint**, not the direct Fish Audio API.

```python
import argparse
import json
import os
from urllib.parse import urlsplit

import requests

parser = argparse.ArgumentParser()
parser.add_argument("--live", action="store_true", help="Submit one billable preview")
args = parser.parse_args()
voice_id = os.environ.get("FISH_VOICE_ID") if args.live else "dry-run-voice"
token = os.environ.get("ACEDATACLOUD_API_TOKEN") if args.live else None
if args.live and not (voice_id and token):
    parser.error("Set FISH_VOICE_ID and ACEDATACLOUD_API_TOKEN before using --live")

payload = {
    "text": "Open your project, choose Export, and wait for the preview before you share it.",
    "reference_id": voice_id,
    "format": "mp3",
    "prosody": {"speed": 1.0, "volume": 0},
}
if not args.live:
    print(json.dumps(payload, indent=2))
else:
    try:
        response = requests.post(
            "https://api.acedata.cloud/fish/tts",
            headers={"Authorization": f"Bearer {token}", "model": "s2-pro"},
            json=payload,
            timeout=(10, 180),
            allow_redirects=False,
        )
    except requests.RequestException as exc:
        raise SystemExit(f"No confirmed response ({type(exc).__name__}); check usage before retrying.")
    if response.status_code != 200:
        raise SystemExit(f"Fish TTS returned HTTP {response.status_code}; see troubleshooting.")
    try:
        body = response.json()
    except ValueError:
        raise SystemExit("Expected a JSON response; check usage before retrying.")
    audio_url = body.get("audio_url") if isinstance(body, dict) else None
    if not (isinstance(audio_url, str) and urlsplit(audio_url).scheme == "https"
            and urlsplit(audio_url).hostname):
        raise SystemExit("No HTTPS audio_url in the response; check usage before retrying.")
    print(audio_url)
```

```sh
python audition.py         # Local preview: prints JSON with reference_id dry-run-voice
# Inject ACEDATACLOUD_API_TOKEN using your shell or secret manager first.
export FISH_VOICE_ID='replace-with-your-authorized-voice-id'
python audition.py --live  # Optional: submits one live synthesis request
```

A successful live run prints an `audio_url`, not audio bytes. Open the URL and import the resulting clip into the edit. Repeat with a second authorized voice ID only if you need another take. Keep the winning voice ID and settings with the script so you can use the same setup for pickups. If neither take fits, revise the line or try a small speed adjustment in a separate comparison. The API example was checked against the published contract; no billable request was sent for this guide.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| 400 or 401 | Check the header and token, the token’s access to this service, and the request fields. Do not paste the token into logs or issue reports. |
| 403 with `used_up` | Check the application balance before trying again. |
| Timeout or no `audio_url` | Check the response and usage history before resubmitting. A client timeout doesn't prove the work failed or that no credits were used. For longer jobs, see the documented callback and task-query flow. |
| Audio plays but doesn't fit | Compare both takes over the same footage. Fix pronunciation, phrasing, or timing before generating the full script. |

## Sources

- [Ace Data Cloud: Choosing a voiceover with Fish Audio](https://platform.acedata.cloud/blog/fish-audio-familiar-voices-listen-and-choose?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=fish_audio_voiceover_readme_source_blog) — original article and listening exercise.
- [Ace Data Cloud: Fish TTS API integration guide](https://platform.acedata.cloud/documents/fish-tts-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=fish_audio_voiceover_readme_docs) — request parameters and response contract.
