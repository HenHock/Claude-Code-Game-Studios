# Phase 6: Parse check and capture on Unity

Report the command, its exit code
and any error lines. No executable: `parse NOT VERIFIED — engine binary not
available`.

**Parse check:** `commands.compile` when set; run it and read its exit code:
`0` the project compiles with no errors or warnings, `1` it does not (quote the
error lines), `3` could not verify (no editor reachable for this project). Exit
`3`, or a command that cannot run, is `parse NOT VERIFIED`, never a pass: use the
project's documented compile fallback when it names one, and report which tool
answered.

`commands.compile` unset: the `commands.smoke` command (`-batchmode -quit
-projectPath . -logFile -`). Exit 1 with `error CS…` lines means a script does not
compile. It cannot run while an editor has the project open. Report which of the
two commands ran.

**Capture** needs `Assets/Scripts/Core/Capture/ScreenshotOnArg.cs`, given word for word in
`run-and-observe.md` (named in `SKILL.md`, Phase 6). When the project has none
(look for `Assets/**/ScreenshotOnArg.cs`), ask "May I write
`Assets/Scripts/Core/Capture/ScreenshotOnArg.cs`?" and write it exactly as given before
launching. Declined: nothing can capture, so report
`Run result: NOT VERIFIED — ScreenshotOnArg.cs not written`.
