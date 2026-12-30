# whisper helpers

[Superwhisper] (voice-to-text) configs. Mac-only submodule of [runsascoded/.rc]; nothing here is `source`d.

- [`cc-prompt.txt`]: custom-mode prompt for dictating into Claude Code. It inserts speech verbatim, handles spoken Markdown ("tick code tick", "fence"), and corrects common mis-hearings ("clod" → "claude").

To use it, paste the file's contents into a Superwhisper custom mode's instructions.

[Superwhisper]: https://superwhisper.com/
[`cc-prompt.txt`]: cc-prompt.txt
[runsascoded/.rc]: https://github.com/runsascoded/.rc
