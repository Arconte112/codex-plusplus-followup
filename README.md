# Codex Follow-up

Codex++ tweak by Arconte112 that renders OpenWebUI-style follow-up items under
assistant messages.

The tweak adds a settings page under Tweaks -> Follow-up. The editable prompt
controls when follow-ups should appear. The JSON contract is locked and synced
after the prompt into:

`$CODEX_HOME/AGENTS.md` or the default Codex memory file under your home
directory.

## Installation

1. Download or clone this repository.
2. Copy the tweak folder into your Codex++ tweaks directory:

```text
macOS: ~/Library/Application Support/codex-plusplus/tweaks/co.Arconte112.followup
Linux: ~/.local/share/codex-plusplus/tweaks/co.Arconte112.followup
Windows: %APPDATA%\codex-plusplus\tweaks\co.Arconte112.followup
```

3. Restart Codex or use Force Reload from the Codex++ Tweaks page.
4. Open Settings -> Tweaks -> Follow-up to configure the prompt and sync
   behavior.

The folder must contain `manifest.json`, `index.js`, and `README.md` at its
top level.

The tweak only edits text between these markers:

```md
<!-- codex-plusplus:co.Arconte112.followup:start -->
...
<!-- codex-plusplus:co.Arconte112.followup:end -->
```

Locked payload format:

```json
{
  "codex_follow_up": true,
  "title": "Follow-up",
  "items": [
    {
      "prompt": "Specific follow-up instruction the user can click and send"
    }
  ]
}
```

The tweak hides that JSON block and renders the items below the assistant
message. When clickable items are enabled, clicking a row inserts its `prompt`
into the composer.
