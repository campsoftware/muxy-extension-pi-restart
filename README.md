<p align="center">
  <img src="assets/icon.svg" width="128" alt="pi-restart icon">
</p>

# Muxy extension: pi-restart

Restart [pi](https://pi.dev) in every idle Muxy terminal tab at once — busy tabs are left alone.

![pi-restart command picker](assets/screenshot-1.png)

## What it does

Press **⌘⌥R** (or run **pi: Restart idle tabs** from the command palette), confirm, and the extension:

- finds every live Muxy session,
- skips tabs that have no `pi` screen open,
- skips tabs where `pi` is busy (its interrupt hint is showing),
- skips the session you ran it from,
- quits `pi` with `/quit`, waits for the shell prompt, and relaunches `pi --continue` in the same directory.

The restart uses the Muxy CLI (`muxy session …`) instead of switching tabs, so hidden tabs are reached and the window does not flip through them. Per-tab results are written to `/tmp/pi-restart-all.log`.

## Status

Submitted to the Muxy extensions marketplace: [muxy-app/extensions#257](https://github.com/muxy-app/extensions/pull/257).

The extension source is on the [`add-pi-restart`](https://github.com/campsoftware/muxy-extension-pi-restart/tree/add-pi-restart/extensions/pi-restart) branch under `extensions/pi-restart/`.

## Permissions

- `commands:run-script` — run the extension's command script.
- `commands:exec` — run `/bin/bash` to drive `muxy session` commands.
- `notifications:write` — start, completion, and failure notices.

No file, git, project, tab, or pane permissions are requested.
