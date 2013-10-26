## TUI - Text User Interface for scripts

Runs in these shells: bash, csh, ksh, sh and zsh.
The inferface is based upon /bin/sh.

TUI does not try to emulate a Windowed environment, as it does not support mouse actions.
For it doesnt try to simulate windows, as it is focused on displaying text, giving you some options to display your output.

For one it may be configured per-user, giving the user the change to change the appearance of TUI.
Further users and/or sysadmins can change the defaults for {BROWSER,EDITOR}_{CLI,GUI}.
This gives any writer of the scripts to chance to just call: tui-edit [/path/to/]FILENAME, without the need to worry if or which editor is installed or whether the user is in GUI or TTY.

This said, you have figured it is highly recomended to 'configure' or 'setup' TUI before actualy using.
This can be done simply by calling TUI directly: **tui**


## Provides - Commands
* tui
* tui-echo
* [tui-edit](https://github.com/sri-arjuna/tui/wiki/tui-edit)
* tui-download
* tui-header
* tui-indi
* tui-press
* tui-printf
* tui-newscript
* tui-read
* tui-status
* tui-tar
* tui-title

Commands that might be renamed:
* tui-bol-dir
* tui-bol-yesno
* tui-str-usb
