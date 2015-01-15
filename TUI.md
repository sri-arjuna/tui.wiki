TUI - A linebased Text User Interface framework for scripts
---------------------

Calling **tui** by itself simply opens an informational display with the option to configure tui.

You can skip this question by entering:

    tui config

If you enter this, configure tui, as root user, you will change the system defaults of tui for all users.

This is highly recommended when you install tui, however, it is not necessary.

Also as user, it is highly recommended to configure it, as you can set your name, email and homepage information, which will be used by these two commands:

* tui-new-script

* tui-new-manpage


If you want to change the theme used, type:

    tui theme <tab>

to get a list of available themes.

They are located at /usr/share/tui/themes if you want to create your own.

Configuration Files:
---------------
These two folders contain possible files:

* /etc/tui
* $HOME/.config/tui

Obviously, the files in /etc/tui are the system wide settings, and all commands get their information at least from there.
That way you can set the default editor for a new user if your an administrator, however, the user still can change to another one.

That is done by the files in $HOME/.config/tui.
As already mentioned, you can change the files either manualy or by entering

    tui config

and (which) use(s) the text based configuration editor, well actualy, tui config was the template for tui-conf-editor.