# Auto-Save GNOME Radio Tracks to a Markdown Note (with Offline Fallback)

This guide explains how to extend the **Yet Another Radio** GNOME Shell extension (`yetanotherradio@io.github.buddysirjava`) so that clicking its track-copy icon not only copies the artist and song title to your clipboard, but also appends, deduplicates, and alphabetically sorts the track inside a Markdown file stored on a WebDAV mount (e.g., `~/Koofr/radio-faves.md`), complete with automatic offline queuing and shell helper functions.


![screenshot](https://github.com/lsct133/YetAnotherRadio/blob/master/assets/faves-screenshot.png?raw=true)
---

## Why Patch the Extension Directly?

On GNOME Wayland sessions, Mutter blocks background clipboard watchers (`wl-paste --watch`) unless privileged data-control protocols are enabled, and many radio extensions stream audio via GStreamer without exposing an MPRIS player to `playerctl`. Hooking directly into the extension's `_copyToClipboard` function runs inside GNOME Shell's own process, triggers *only* when you explicitly click the player's copy icon, and avoids Wayland clipboard restrictions entirely.

---

## Step 1: Patch `metadataDisplay.js`

The copy icon click handler lives in `modules/metadataDisplay.js` inside the extension's local installation directory.

1. **Back up the original file:**
   ```bash
   cp ~/.local/share/gnome-shell/extensions/yetanotherradio@io.github.buddysirjava/modules/metadataDisplay.js{,.bak}
   ```

2. **Apply the hook with Python:**
   This script ensures `GLib` is imported and injects a non-blocking shell command right after `St.Clipboard.get_default().set_text(...)`. It checks whether your WebDAV directory (`~/Koofr`) is mounted:
   * **When mounted:** Merges any queued offline tracks, appends the new track if not already present, and sorts the list alphabetically (`sort -f -u`).
   * **When offline:** Appends the track to a local fallback file (`~/.local/share/radio-faves-offline.md`) for automatic syncing later.

   ```bash
   python3 - << 'EOF'
   import os

   path = os.path.expanduser("~/.local/share/gnome-shell/extensions/yetanotherradio@io.github.buddysirjava/modules/metadataDisplay.js")
   with open(path, "r") as f:
       src = f.read()

   if "gi://GLib" not in src:
       src = "import GLib from 'gi://GLib';\n" + src

   target = "        St.Clipboard.get_default().set_text(St.ClipboardType.CLIPBOARD, value);"
   hook = (
       target + "\n"
       "        const safeTrack = value.replace(/[\\r\\n]+/g, ' ').replace(/'/g, \"'\\\\''\");\n"
       "        GLib.spawn_command_line_async(`bash -c '"
       'F="$HOME/Koofr/radio-faves.md"; FB="$HOME/.local/share/radio-faves-offline.md"; T="- $1"; '
       'if mountpoint -q "$HOME/Koofr"; then '
       '[ -s "$FB" ] && { cat "$FB" >> "$F"; rm -f "$FB"; }; '
       'grep -Fxq -- "$T" "$F" 2>/dev/null || echo "$T" >> "$F"; '
       'sort -f -u -o "$F" "$F"; '
       'else grep -Fxq -- "$T" "$FB" 2>/dev/null || echo "$T" >> "$FB"; fi'
       "' _ '${safeTrack}'`);"
   )

   assert target in src, "Clipboard set_text line not found in metadataDisplay.js"
   if "radio-faves.md" not in src:
       with open(path, "w") as f:
           f.write(src.replace(target, hook, 1))
       print("Patched successfully.")
   else:
       print("Already patched.")
   EOF
   ```

3. **Verify the patch:**
   ```bash
   grep -n -C 3 "radio-faves.md" ~/.local/share/gnome-shell/extensions/yetanotherradio@io.github.buddysirjava/modules/metadataDisplay.js
   ```

4. **Reload GNOME Shell:**
   Log out of your GNOME desktop session and log back in so GNOME Shell reloads the modified JavaScript module.

---

## Step 2: Add Terminal Helper Functions (`faves` & `favesearch`)

Add two functions to `~/.bashrc` to display and search both your primary WebDAV list and any queued offline tracks without throwing errors when the offline file does not exist.

```bash
cat << 'EOF' >> ~/.bashrc

# Radio favorites list
faves() {
    for f in "$HOME/Koofr/radio-faves.md" "$HOME/.local/share/radio-faves-offline.md"; do
        [ -s "$f" ] && bat "$f"
    done
}

favesearch() {
    local files=()
    for f in "$HOME/Koofr/radio-faves.md" "$HOME/.local/share/radio-faves-offline.md"; do
        [ -s "$f" ] && files+=("$f")
    done
    [ ${#files[@]} -gt 0 ] && rg -i --no-filename -- "$*" "${files[@]}"
}
EOF
source ~/.bashrc
```

### Usage
* `faves` — Displays your full saved tracklist using `bat` (plus any queued offline tracks if disconnected).
* `favesearch <query>` — Case-insensitively searches your saved artists and song titles using `ripgrep` (`rg`).

---

## Step 3: Re-Applying After Extension Updates

When GNOME Extension Manager updates **Yet Another Radio**, it replaces the extension folder and removes custom edits. Save the patcher as a reusable executable script so you can re-apply it in one command after updates:

1. **Create `~/.local/bin/patch-yar-faves`:**
   ```bash
   mkdir -p ~/.local/bin
   cat << 'EOF' > ~/.local/bin/patch-yar-faves
   #!/usr/bin/env bash
   python3 - << 'PY'
   import os

   path = os.path.expanduser("~/.local/share/gnome-shell/extensions/yetanotherradio@io.github.buddysirjava/modules/metadataDisplay.js")
   with open(path, "r") as f:
       src = f.read()

   if "gi://GLib" not in src:
       src = "import GLib from 'gi://GLib';\n" + src

   target = "        St.Clipboard.get_default().set_text(St.ClipboardType.CLIPBOARD, value);"
   hook = (
       target + "\n"
       "        const safeTrack = value.replace(/[\\r\\n]+/g, ' ').replace(/'/g, \"'\\\\''\");\n"
       "        GLib.spawn_command_line_async(`bash -c '"
       'F="$HOME/Koofr/radio-faves.md"; FB="$HOME/.local/share/radio-faves-offline.md"; T="- $1"; '
       'if mountpoint -q "$HOME/Koofr"; then '
       '[ -s "$FB" ] && { cat "$FB" >> "$F"; rm -f "$FB"; }; '
       'grep -Fxq -- "$T" "$F" 2>/dev/null || echo "$T" >> "$F"; '
       'sort -f -u -o "$F" "$F"; '
       'else grep -Fxq -- "$T" "$FB" 2>/dev/null || echo "$T" >> "$FB"; fi'
       "' _ '${safeTrack}'`);"
   )

   assert target in src, "Clipboard set_text line not found—check if the extension refactored _copyToClipboard"
   if "radio-faves.md" not in src:
       with open(path, "w") as f:
           f.write(src.replace(target, hook, 1))
       print("Patched successfully. Log out and back in to reload GNOME Shell.")
   else:
       print("Already patched.")
   PY
   EOF
   chmod +x ~/.local/bin/patch-yar-faves
   ```

2. **Whenever the extension updates:** Run `patch-yar-faves` in your terminal, then log out and back in.
