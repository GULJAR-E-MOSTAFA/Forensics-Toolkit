# Contributing to CTF Forensics Toolkit

Thanks for considering a contribution — this project grows through real techniques people actually used to solve challenges.

## Ground rules

- **Command-first.** Every entry should include the exact CLI invocation, not just a tool name or description.
- **Stay in scope.** Only CTF-applicable or clearly-authorized-use techniques. No guidance aimed at unauthorized access.
- **Place it correctly.** Add disk/host/OS-artifact content to `docs/digital-forensics-notes.md`; image/audio/video/text/GEOINT content to `docs/media-metadata-forensics.md`.
- **Keep the workflow order.** Each doc is organized by investigative stage — add your entry to the matching section rather than appending to the end.
- **Cite non-obvious sources.** If a technique is unusual or tool-specific, a one-line note on where it comes from helps others trust it.

## How to submit

1. Fork the repository.
2. Create a branch: `git checkout -b add-<short-description>`.
3. Make your edit in the relevant `docs/*.md` file.
4. Open a pull request describing:
   - What the technique does
   - When you'd reach for it (what clue or symptom triggers it)
   - Any caveats (OS version, tool version, false positives)

## Reporting issues

If a command is outdated, broken, or unclear, open an issue with:
- The command as currently written
- What happened when you ran it
- Your environment (OS, tool version)

## Code of conduct

Be respectful, keep discussion technical, and assume good faith. This is a learning resource — questions from beginners are welcome.
