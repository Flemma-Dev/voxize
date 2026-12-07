# Voxize

Voice-to-text for Linux — a desktop overlay and a terminal client, built for devs who talk to AI.

<table>
<tr>
<td><img src="assets/dictation-ready.png" alt="Voxize desktop overlay — clean text ready to paste" width="420"></td>
<td><img src="assets/terminal-ready.png" alt="voxize-tui — the same dictation in a terminal" width="420"></td>
</tr>
</table>

I built Voxize because I spend most of my day talking to AI — writing prompts for Claude Code, describing bugs, explaining architecture decisions. Typing all of that was the bottleneck. With Voxize, I press a hotkey (or run `voxize-tui` in a terminal pane), speak naturally, and get clean text in my clipboard 2x faster than I could type it.

What you're reading right now was dictated, not typed.

## How it works

Press your global hotkey and a translucent overlay appears on top of whatever you're working on — or run `voxize-tui` and the same card fills your terminal. Start speaking — your words stream in live:

<table>
<tr>
<td><img src="assets/dictation-recording.png" alt="Live transcription streaming as you speak" width="420"></td>
<td><img src="assets/terminal-recording.png" alt="The same live transcription in the terminal client" width="420"></td>
</tr>
</table>

When you're done, hit **Stop** (Enter in the terminal). Voxize runs the full audio through OpenAI's batch transcription for maximum accuracy, then cleans up filler words and punctuation with a lightweight AI pass. The result goes straight to your clipboard — paste and move on.

Three phases, one hotkey:

1. **Live preview** — real-time streaming gives you visual feedback as you speak (via `gpt-transcribe`)
2. **Batch transcription** — full audio processed in one pass, dramatically more accurate than real-time segmentation (via `gpt-transcribe`)
3. **AI cleanup** — fixes filler words, punctuation, and formatting, keeping your own words (via `gpt-6-luna`)

The live preview is throwaway — just visual feedback. The real transcription happens after you stop, and it's [dramatically more accurate](https://blog.angeloff.name/post/2026/05/15/speeding-up-voxize-a-cautionary-tale-about-speech-benchmarks/).

## Why it nails technical terms

OpenAI's transcription models are surprisingly well-aligned with programming vocabulary. Terms like `subprocess`, `WebSocket`, `asyncio`, and `JWT` come through accurately without any hints.

For project-specific jargon, drop a `WHISPER.txt` file in your working directory:

```
Glossary: worktree, subagent, GLib.idle_add, libadwaita, PyGObject
```

Voxize detects the focused window's working directory (via the [Window Calls](https://extensions.gnome.org/extension/4724/window-calls/) GNOME Shell extension) and loads the file as vocabulary guidance. Domain-specific terms that would normally get mangled come through clean. The content is passed directly to the cleanup model, so it can be any free-form instructions — not just a glossary.

## Integrations

Voxize plugs into your desktop environment to work seamlessly. All of these are optional — Voxize degrades gracefully without them — but the experience is much better with them.

- **[Window Calls](https://extensions.gnome.org/extension/4724/window-calls/)** (GNOME Shell extension) — this is how Voxize knows *where* you're working. It detects the focused window's PID, resolves its working directory (even through Ghostty → tmux → nvim chains), and loads your `WHISPER.txt`. Also used for always-on-top in the meeting recorder. Without it, vocabulary guidance is silently skipped.
- **[PipeWire](https://pipewire.org/)** — the audio backbone. Dictation captures via [PortAudio](https://www.portaudio.com/)/sounddevice, meeting recording via `pw-cat --record` (two streams: mic + system audio). Ships with modern GNOME.
- **[FFmpeg](https://ffmpeg.org/)** — the meeting recorder uses `ffmpeg` to compress WAV → Opus after recording and to downmix stereo to mono before transcription. `ffprobe` reads recording duration. Not needed for dictation.
- **[ElevenLabs Scribe](https://elevenlabs.io/docs/api-reference/speech-to-text/speech-to-text)** — powers the meeting recorder's post-recording transcription with speaker diarization. Not needed for dictation or for recording meetings — only for transcribing them.
- **[GNOME Keyring](https://wiki.gnome.org/Projects/GnomeKeyring)** — API keys are stored securely via `secret-tool`, not environment variables or config files.

## Getting started

> [!NOTE]
> Voxize is Linux/Wayland/GNOME only. Pin a commit if you need a stable target.

### NixOS package

An example NixOS package is available at [StanAngeloff/nix-meridian](https://github.com/StanAngeloff/nix-meridian/blob/trunk/pkgs/voxize/package.nix). Add it to your system configuration and bind `voxize` to a global hotkey — no dev shell needed.

### Development workflow

1. Clone and enter the dev shell (all system deps handled by Nix):

   ```sh
   git clone https://github.com/Flemma-Dev/voxize.git
   cd voxize
   nix develop
   ```

2. Store your OpenAI API key in the GNOME Keyring:

   ```sh
   secret-tool store --label='OpenAI API Key' service openai key api
   ```

3. Run:

   ```sh
   uv run python -m voxize
   ```

To bind Voxize to a global hotkey (GNOME Settings → Keyboard → Custom Shortcuts):

```sh
nix develop /path/to/voxize --command bash -c "cd /path/to/voxize && uv run python -m voxize"
```

> [!TIP]
> Use [nix-direnv](https://github.com/nix-community/nix-direnv) to cache the dev shell — avoids the cold-start cost on every hotkey press.

### Terminal client

```sh
uv run voxize-tui
```

The same dictation, full screen in whatever terminal, tmux pane or popup it runs in (capped at 88×24 and centred on big screens). Both clients drive the same headless backend, so the three phases, vocabulary, costs and session logs are identical.

| Key | Does |
|---|---|
| Enter | Stop recording; at Ready, copy and exit |
| Esc | Cancel (asks first once recording has started); at Ready, exit |
| `c` | Copy again, at Ready |
| Ctrl+C | Same as Esc (the terminal's interrupt key, so it never copies) |
| `$` | Session cost breakdown, at Ready |
| `v` | The vocabulary in use (`WHISPER.txt`, glossaries) |
| `q` | Exit, at Ready or Error |

The transcript goes to the clipboard (`wl-copy`, `xclip` or `xsel`, else OSC 52) and is printed to stdout on exit — without a trailing newline when piped — so other tools can take it from there:

```sh
voxize-tui | tmux load-buffer -    # then paste into any pane
```

Vocabulary comes from the `WHISPER.txt` in the directory you launch it from. Set `VOXIZE_TUI_BACKGROUND=#100b06` (any colour) to tint the card, for example to match a tmux floating pane.

## Meeting recorder

Voxize also includes a meeting recorder that captures both your microphone and system audio into a stereo Opus file — left channel mic, right channel system.

```sh
uv run python -m voxize.meeting
```

<img src="assets/meeting-welcome.png" alt="Meeting session list" width="400">

> [!NOTE]
> The meeting recorder is deliberately plain. It picks up the dictation overlay's palette — same ember level meters, same sage "done" dot — but not its design language: these are ordinary GTK windows, not the floating card. The visual refresh covered the dictation overlay only. Everything here works; it just hasn't been designed.

After recording, a built-in workbench lets you transcribe with speaker diarization, rename speakers, and generate meeting titles — all without leaving the app. You can supply key terms before transcribing to improve accuracy on domain-specific vocabulary.

**Why ElevenLabs for meetings, not OpenAI?** Dictation prompts are short, technical, and latency-sensitive — OpenAI's `gpt-transcribe` excels there, especially with `WHISPER.txt` vocabulary guidance. Meetings are longer, more conversational, and need speaker diarization — ElevenLabs' Scribe v2 ranked [#1 across 49 models](https://artificialanalysis.ai/articles/aa-wer-v2) with a 2.3% word error rate, nearly twice as accurate as OpenAI's batch model, and Voxize now uses its successor, Scribe v3, at the same price. Voxize uses the best tool for each job.

Recording needs no API key. To enable transcription, store your ElevenLabs key in the GNOME Keyring:

```sh
secret-tool store --label='ElevenLabs API Key' service elevenlabs key api
```

## Voxize Remote

Voxize Remote dictates from an Android phone into a terminal on the machine: tap a floating microphone over [Termux](https://termux.dev/), speak, tap again, and this machine's Voxize transcribes and cleans up the speech and pastes it into the tmux pane Termux is showing, without pressing Enter. The phone only records; everything else is the same backend as the desktop, with the phone's audio in place of the microphone (`python -m voxize.backend --audio-fd FD`). I use it with Claude Code sessions reached over `ssh` from Termux.

The phone talks to the machine over [Tailscale](https://tailscale.com/) only. They pair once: the app shows six digits, and you type them on the machine. Every connection then proves the pairing both ways, the server first, and only a tap on the phone can open its microphone.

The app (`android/`) is built with Nix, without Gradle, and each release carries it signed as `voxize-remote-VERSION.apk` with its `.sha256`. With the phone on a USB cable (or Wireless debugging), this installs it, allows it the microphone, notifications, "Display over other apps" and Usage access, pairs it and checks it connects:

```sh
voxize-remote setup-client --apk voxize-remote-0.4.1.apk
```

The server runs as `voxize-remote serve`, best started on demand by systemd from two sockets named `clients` (the port the phone dials, kept to Tailscale's interface by a firewall) and `control` (`$XDG_RUNTIME_DIR/voxize-remote.sock`); `--idle-exit 300` ends it once no phone is connected. On the machine:

```sh
voxize-remote status          # the connected phone and the dictation in progress (--json for scripts)
voxize-remote devices         # paired phones
voxize-remote unpair DEVICE   # forget one
voxize-remote pair            # pair by hand: tap "Pair with server" in the app, type the code it shows
voxize-remote cancel          # stop a dictation; the machine can never start one
```

`ssh` arms the app with `am start -n dev.flemma.voxize.remote/.ArmActivity` (as an ssh `LocalCommand`); the button then shows while Termux has a session open, and while it records. The design, and the reasons behind it, are in [docs/architecture-decision-voxize-remote.md](docs/architecture-decision-voxize-remote.md).

## Configuration

Voxize reads `$XDG_CONFIG_HOME/voxize/voxize.toml` on startup. A commented template with all defaults is created on first run — uncomment any line to override.

Key settings:

- **Auto-close** — the desktop overlay closes after 30s of inactivity in the ready state. Override with `VOXIZE_AUTOCLOSE=0` to disable
- **Session retention** — 500 sessions / 14 days by default, configurable per-app (dictation and meetings prune independently)

Session data lives in `~/.local/state/voxize/` — audio, transcripts, costs, and debug logs for each session.

## License

[AGPL-3.0](LICENSE)
