---
name: transcribe-with-hebrish-server
description: 'Transcribe audio files (voice notes, recordings, meetings, podcasts; mp3, wav, m4a, ogg, flac and anything ffmpeg reads) on a Hebrish Server (github.com/Hebrish-ASR/Server), a self-hosted Hebrish transcription server on a VPS, home server or another machine, through its OpenAI-compatible endpoint for short files and its jobs API for long ones. English with Hebrew words written correctly in romanized form (makolet, arnona), with optional time-based paragraphs. Use when a user asks to transcribe audio with their Hebrish server, on a remote machine rather than this computer, or a recording too long for the desktop app. Do NOT use for transcribing through the Hebrish desktop app on this computer (use transcribe-with-hebrish), for installing or running the server, or for audio that is entirely in Hebrew.'
license: MIT
compatibility: A running Hebrish Server reachable from this machine (its base URL, and its API key if it was started with HEBRISH_API_KEY); curl and python3.
---

# Transcribe with a Hebrish Server

Hebrish Server is the self-hosted version of Hebrish (hebrish.app), a personal project by Daniel
Rosehill: the same models as the desktop app, served over HTTP from a VPS, a home server or any
other machine. It returns English with Hebrew words in romanized form (*makolet*, *arnona*),
never Hebrew script. A server gives faster and more consistent results than a laptop CPU, and
keeps working when the laptop sleeps.

## Rules for the agent

- You need the server's **base URL** (for example `https://asr.example.com` or
  `http://192.168.1.20:8870`) and, if the server requires one, its **API key**. Ask the user for
  them if they are not in the environment as `HEBRISH_SERVER_URL` and `HEBRISH_API_KEY`. Never
  print the key, write it to a file or put it in a URL.
- Before sending a recording to a server on another machine, say in one line that the file is
  leaving this computer and where it is going.
- Send files as they are: the server converts any format ffmpeg reads and splits long audio
  itself. Do not resample or cut them first.
- **Short files (under about a minute) can use the synchronous endpoint. Anything longer goes
  through the jobs API.** A server behind a proxy such as Cloudflare has its requests cut off at
  about 100 seconds (HTTP 524), and a long recording takes longer than that to decode.
- The text comes back as one block unless you ask for time-based paragraphs. Ask for them
  (`paragraphs=time`) for anything a person will read.

The examples below set these once:

```bash
URL="${HEBRISH_SERVER_URL%/}"
AUTH=()
[ -n "${HEBRISH_API_KEY:-}" ] && AUTH=(-H "Authorization: Bearer $HEBRISH_API_KEY")
```

## 1. Check the server

```bash
curl -s "$URL/api/health"
```

The health check needs no key. A JSON reply shows the engine, the model and its version, and
the device. No reply: the URL is wrong, or the server is down or not reachable from this
machine. A `401` with `missing or wrong bearer token` on the calls below means the key is
missing or wrong.

## 2. A short file

Plain text:

```bash
curl -s "${AUTH[@]}" "$URL/v1/audio/transcriptions" \
  -F file=@"/path/to/note.m4a" -F response_format=text
```

`response_format` is `json` (default, `{"text": "..."}`), `text` or `verbose_json`. Add
`-F paragraphs=time` for paragraphs (one about every 30 seconds, split at a pause). `model` is
ignored: the server's own model answers.

## 3. A long file: the jobs API

Start a job, then poll it until it is done. Statuses are `queued`, `running`, `cleaning`,
`done` and `error`; `progress` runs from 0 to 1.

```bash
f="/path/to/recording.mp3"
job=$(curl -s "${AUTH[@]}" "$URL/api/jobs" -F file=@"$f" -F paragraphs=time)
id=$(printf '%s' "$job" | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')
while :; do
  r=$(curl -s "${AUTH[@]}" "$URL/api/jobs/$id")
  st=$(printf '%s' "$r" | python3 -c 'import json,sys; print(json.load(sys.stdin)["status"])')
  case "$st" in done|error) break ;; esac
  sleep 10
done
printf '%s' "$r" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["text"] if d["status"] == "done" else "error: " + str(d["error"]))' > "${f%.*}.txt"
```

When the job is done, the reply also has `audio_s` (length of the audio), `decode_s` and
`realtime_x` (how many times faster than real time it ran), and `model`. Jobs are kept in the
server's memory only: if the server restarts during a job, start it again.

`paragraphs` is `none` (default) or `time`. `cleanup=true` runs the optional clean-up model
afterwards, if the server has one configured (`GET /api/health` says whether it is reachable);
it can drop a Hebrew word, so leave it off for anything that must be verbatim.

## 4. A folder of recordings

Run section 3 for each file, one at a time (the server decodes one request at a time and queues
the rest), and skip files that already have a `.txt` next to them. Ask before writing into a
folder the user did not name.

## 5. From code

The synchronous endpoint follows the OpenAI audio transcription API, so the OpenAI SDKs work
with the server's base URL and its key:

```python
import os
from openai import OpenAI

client = OpenAI(base_url=os.environ["HEBRISH_SERVER_URL"].rstrip("/") + "/v1",
                api_key=os.environ.get("HEBRISH_API_KEY") or "none")
with open("note.m4a", "rb") as f:
    print(client.audio.transcriptions.create(model="hebrish", file=f).text)
```

Use it for short files only, for the reason in the rules above.

## Limits

- The models are trained on one speaker's voice; other voices work, with more errors.
- Speech that is entirely in Hebrew is not what Hebrish is for: it writes English, with Hebrew
  words romanized.
- The text is a machine transcript: expect some misheard words. Do not correct them silently;
  if the user wants a cleaned-up version, make it separately and say what you changed.
