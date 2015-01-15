## TUI - A line based Text User Interface framework for scripts

When writing scripts, arent you tired to write basic checks all the time over and over again?
You know, that basic stuff like, "Do you want to do this? (y/n)" ?
Or simply execute a command and have a cool init-style status message for it?
You have those scripts, structured by folders, but fail to get an usefull menu for this?

Here are the tools, for you to make your new masterpieces of scripts!

In most of the screenshots, you see the ***theme: default-blue***, though there are others.
Simply change it by typing:

    tui theme <tab>


They are best used in full screen terminals, but also work well in terminal windows, as long the minimum width is somewhat around 80-100 columns.

You can use it to verify your REGEX before using **mv**, for example:

	for f in *
	do	tui-echo "$f"	"${f/$STR_REMOVE/$STR_REPLACE}
	done
But one of the most used simplifiers is:

	if tui-yesno "Is it true?"
	then	tui-status $? "Success"
	else	tui-status $? "Failure"
	fi

And this is actualy almost the same:

	tui-yesno "Is it true?"
	
	if tui-status $? "Success"
	then	tui-echo "Do this on success"
	else	tui-echo "Do that on failure"
	fi

tui-yesno will simply print the question, and expecting (& accepting) ysjo as yes/true, everything else is no/false.
tui-status requires a number/exit status as first argument, that number is translated into a visual string and reported init-style'ish.

## Commands - Alphabetic order
* [tui](https://github.com/sri-arjuna/tui/wiki/TUI)
* [tui-bol-dir]()
* [tui-bgjob](https://github.com/sri-arjuna/tui/wiki/tui-bgjob)
* [tui-bol-sudo](https://github.com/sri-arjuna/tui/wiki/tui-bol-sudo)
* [tui-browser]()
* [tui-conf-editor]()
* [tui-conf-get]()
* [tui-conf-set]()
* [tui-dd]()
* [tui-download]()
* [tui-echo](https://github.com/sri-arjuna/tui/wiki/tui-printf)
* [tui-edit](https://github.com/sri-arjuna/tui/wiki/tui-edit)
* [tui-filemgr]()
* [tui-header](https://github.com/sri-arjuna/tui/wiki/tui-printf)
* [tui-indi]()
* [tui-install]()
* [tui-list]()
* [tui-log]()
* [tui-new-browser]()
* [tui-new-manpage]()
* [tui-new-script]()
* [tui-press]()
* [tui-printf](https://github.com/sri-arjuna/tui/wiki/tui-printf)
* [tui-progress]()
* [tui-psm]()
* [tui-read]()
* [tui-rnd]()
* [tui-select]()
* [tui-status](https://github.com/sri-arjuna/tui/wiki/tui-status)
* [tui-str-usb]()
* [tui-tar]()
* [tui-terminal]()
* [tui-title](https://github.com/sri-arjuna/tui/wiki/tui-printf)
* [tui-title]()
* [tui-wait]()
* [tui-web]()
* [tui-yesno]()

## Commands - Methodology
-------------------

Out of scale
--
* tui-browser, 
