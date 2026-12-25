# claude-skill-voice

Voice-to-text input skill for Claude Code. Records audio from your microphone, transcribes locally with [local-transcribe](https://github.com/jewzaam/local-transcribe), and feeds the transcript back as your prompt.

## Prerequisites

- Python 3 with `tkinter` (used by local-transcribe for the recording GUI)
  - **Fedora**: `sudo dnf install python3-tkinter`
  - **Ubuntu/Debian**: `sudo apt install python3-tk`
  - **Windows/macOS**: included with standard Python
- [local-transcribe](https://github.com/jewzaam/local-transcribe) installed and on your `PATH` (see Installation)
- A local-transcribe config file at `~/.config/local-transcribe-config.json` (see [SKILL.md](SKILL.md))
- A working microphone

## Installation

Clone (or add as a git submodule) into your Claude Code skills directory:

```bash
# As a submodule in your global skills directory
cd ~/.claude/skills
git submodule add https://github.com/jewzaam/claude-skill-voice.git voice
```

Then install [local-transcribe](https://github.com/jewzaam/local-transcribe) so that `local-transcribe` is on your `PATH`:

```bash
uv tool install local-transcribe
# or
pipx install local-transcribe
```

### Migrating from the `make install` venv

Earlier versions installed local-transcribe into a virtual environment at `~/.claude/claude-skill-voice/venv/` with `make install`. That venv is no longer used and can be deleted. Install local-transcribe as shown above instead.

## Usage

In a Claude Code session, type:

```text
/voice
```

A GUI window appears with **Cancel**, **Pause**, and **Done** buttons. Speak into your microphone, then press **Done** (or hit Enter). The audio is transcribed locally and the resulting text is treated as if you had typed it.

### Keyboard shortcuts

| Key     | Action         |
|---------|----------------|
| Enter   | Done recording |
| Space   | Pause/Resume   |
| Escape  | Cancel         |

### Whisper model selection

The skill uses the `small` model by default. You can request a different model when invoking `/voice` by telling Claude which model to use:

- `tiny` -- fastest, least accurate
- `base` -- fast, good accuracy
- `small` -- default balance of speed and accuracy
- `medium` -- slower, more accurate
- `large` -- slowest, most accurate

The first run downloads the selected model automatically (requires internet).

### Listing audio devices

```bash
local-transcribe devices
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
