+++
title = "Symlinking Images Straight From Thunar"
date = 2026-12-17T11:52:52Z
draft = false
tags = ["linux", "xfce", "thunar", "bash", "python"]
+++

Symlinking images is one of those little jobs I do constantly. My old method got there in the end, but it took a text editor, a terminal and a fair bit of careful typing. These days it's a right-click in Thunar: select the images, choose a folder and that's it.

## The old way

I had this small function in my `.bashrc`:

```bash
# Symlink images..
ninanina() {
    local dest="$1"
    shift
    for file in "$@"; do
        ln -sf "$PWD/$file" "$dest/$file"
        echo "Linked $file to $dest"
    done
}
```

The function was fine. Feeding it was the problem:

1. Select the images in Thunar and copy them.
2. Paste the paths into Sublime Text.
3. Use find and replace to turn each path into a `ninanina Hey/ "filename"` command.
4. Multi-cursor edit to add the closing quote on every line.
5. Run the commands in a terminal.

That's a lot of places to mistype something.

## The idea

Thunar already knows the full path of everything I've selected, and it supports **custom actions** that pass those paths to a script. GTK also has a built-in file chooser, the same family of dialog you see when saving a file, which Python can open through PyGObject.

So there's no need for something like yad or zenity here. It only needs Thunar, Python 3, GTK 3 and `python-gobject`. Most XFCE setups will have these already; on Arch (BTW !!), anything missing can easily be installed with `sudo pacman -S $packagename`.

## Installing it

Save the script below & then run:

```bash
./ninanina.sh
thunar -q
```

`thunar -q` closes Thunar so it reloads its actions. If the menu entry doesn't appear, Thunar probably hasn't fully quit (that caught me out), so run it again.

## Using it

1. Select one or more images in Thunar.
2. Right-click and choose **Symlink to...**
3. Pick a folder, or create a new one.
4. Click **Link here**.

It also works from a terminal, as long as `~/.local/bin` is on your `PATH`:

```bash
ninanina *.jpeg
```

## How it works

The installer does two things:

- Writes a small Python script to `~/.local/bin/ninanina`.
- Adds a custom action to `~/.config/Thunar/uca.xml`, keeping your existing actions intact & untouched.

The action runs `ninanina %F`, where `%F` is Thunar's placeholder for the paths of all selected files. The script opens the folder chooser, starting where the images are, and links each one into whatever folder you pick.

## Safety nets

The old function used `ln -sf`, which would happily replace a real file that had the same name. The new script is more careful:

- **Real files are never overwritten.** They're skipped and listed in a warning.
- **Existing links to the same image** are left alone.
- **Existing links pointing somewhere else** with the same name are repointed.
- **Re-running the installer is safe**, and it makes timestamped backups of files before changing them.

One thing to remember: these are symlinks, not copies. If you move, rename or delete the original image, the link breaks.

## The full script

```bash
#!/usr/bin/env bash
# Installs "Symlink to..." for Thunar. Safe to re-run.
set -euo pipefail

BIN="$HOME/.local/bin/ninanina"
UCA="${XDG_CONFIG_HOME:-$HOME/.config}/Thunar/uca.xml"
STAMP="$(date +%Y%m%d-%H%M%S)"

python3 -c 'import gi; gi.require_version("Gtk", "3.0"); from gi.repository import Gtk' 2>/dev/null || {
    echo "Missing PyGObject/GTK3 (python-gobject, gtk3). Nothing was changed." >&2
    exit 1
}

backup() {
    if [[ -e "$1" ]]; then
        cp -a -- "$1" "$1.bak-$STAMP"
        echo "Backed up $1 -> $1.bak-$STAMP"
    fi
}

mkdir -p "$(dirname "$BIN")" "$(dirname "$UCA")"
backup "$BIN"
backup "$UCA"

OLD="$HOME/.local/bin/ninanina-link"
if [[ -e "$OLD" ]]; then
    mv -- "$OLD" "$OLD.bak-$STAMP"
    echo "Retired $OLD -> $OLD.bak-$STAMP"
fi

cat > "$BIN" <<'PY'
#!/usr/bin/env python3
"""Pick a folder in the GTK file chooser and symlink the given files into it."""
import os
import shutil
import subprocess
import sys

import gi
gi.require_version("Gtk", "3.0")
from gi.repository import Gtk


def link_files(files, dest):
    linked, skipped = 0, []
    for path in files:
        src = os.path.abspath(path)
        name = os.path.basename(src)
        link = os.path.join(dest, name)
        try:
            if os.path.abspath(link) == src:
                skipped.append(f"{name}: already in that folder")
                continue
            if os.path.islink(link):
                if os.path.realpath(link) == os.path.realpath(src):
                    skipped.append(f"{name}: already linked")
                    continue
                os.remove(link)  # old link only, never a real file
            elif os.path.exists(link):
                skipped.append(f"{name}: a real file with that name exists")
                continue
            os.symlink(src, link)
            linked += 1
        except OSError as err:
            skipped.append(f"{name}: {err.strerror}")
    return linked, skipped


def pick_folder(start, count):
    dialog = Gtk.FileChooserDialog(
        title=f"Symlink {count} file(s) to...",
        action=Gtk.FileChooserAction.SELECT_FOLDER,
    )
    dialog.add_buttons("Cancel", Gtk.ResponseType.CANCEL,
                       "Link here", Gtk.ResponseType.ACCEPT)
    dialog.set_default_response(Gtk.ResponseType.ACCEPT)
    dialog.set_create_folders(True)
    dialog.set_current_folder(start)
    dest = None
    if dialog.run() == Gtk.ResponseType.ACCEPT:
        dest = dialog.get_filename()
    dialog.destroy()
    return dest


def show(text):
    dialog = Gtk.MessageDialog(message_type=Gtk.MessageType.WARNING,
                               buttons=Gtk.ButtonsType.OK, text=text)
    dialog.run()
    dialog.destroy()


def main():
    files = sys.argv[1:]
    if not files:
        return
    dest = pick_folder(os.path.dirname(os.path.abspath(files[0])), len(files))
    if not dest:
        return
    linked, skipped = link_files(files, dest)
    summary = f"Linked {linked} file(s) to {os.path.basename(dest)}"
    if skipped:
        more = f"\n...and {len(skipped) - 15} more" if len(skipped) > 15 else ""
        show(summary + "\n\nSkipped:\n" + "\n".join(skipped[:15]) + more)
    elif shutil.which("notify-send"):
        subprocess.run(["notify-send", "ninanina", summary], check=False)


if __name__ == "__main__":
    main()
PY
chmod +x "$BIN"

python3 - "$UCA" "$BIN" <<'PY'
import os, shlex, sys
import xml.etree.ElementTree as ET

uca, binary = sys.argv[1:]
# Start from the system defaults so "Open Terminal Here" isn't lost
source = uca if os.path.exists(uca) else "/etc/xdg/Thunar/uca.xml"
root = ET.parse(source).getroot() if os.path.exists(source) else ET.Element("actions")

for action in root.findall("action"):
    if action.findtext("unique-id") in ("ninanina", "ninanina-link"):
        root.remove(action)

action = ET.SubElement(root, "action")
for tag, text in [
    ("icon", "insert-link"),
    ("name", "Symlink to..."),
    ("submenu", ""),
    ("unique-id", "ninanina"),
    ("command", f"{shlex.quote(binary)} %F"),
    ("description", "Symlink the selected images into a folder"),
    ("range", "*"),
    ("patterns", "*"),
    ("image-files", None),
]:
    ET.SubElement(action, tag).text = text

ET.indent(root)
ET.ElementTree(root).write(uca, encoding="UTF-8", xml_declaration=True)
PY

echo
echo "Installed. Restart Thunar to load it:  thunar -q   (closes open Thunar windows)"
```

## Setting up the action by hand

If you'd rather add it yourself, go to **Edit → Configure custom actions...** and click **+**:

| Setting | Value |
| --- | --- |
| Name | `Symlink to...` |
| Command | `/home/YOUR_USER/.local/bin/ninanina %F` |
| File Pattern | `*` |
| Appears if selection contains | Image Files |

You'll still need the Python script in `~/.local/bin`.

## Picking your own name

`ninanina` is just what I call it. To use something else, run this on the installer **before** installing, swapping `newname` for your chosen name (one word, and not an existing command):

```bash
sed -i 's/ninanina/newname/g' ninanina.sh
./ ninanina.sh
thunar -q
```

The `sed` command finds every `ninanina` in the installer and replaces it with your name. **The only part you need to change is `newname`**; leave everything else exactly as it is.

That renames the script, the terminal command and the notification title. The menu entry still says **Symlink to...**, which you can change under **Edit → Configure custom actions...**.

## Final thoughts

What used to be a round trip through a text editor and a terminal is now a right-click. If you have a repetitive file chore, Thunar's custom actions are well worth a look before you reach for another application.