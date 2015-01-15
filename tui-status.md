### tui-status

Description
------------

This is a very nice tool to display diffrent kind of a status. it can also help to code, or make tasks easier.
Like all other display commands, it accepts up to 3 commands, however, the first one is always required and must be numeric.

The numeric value is a must, so diffrent exit status can be catched by simply passing **$?** as the numeric value.


Examples
-----------

A very simple demonstration:

    [[ -f filename ]]
    tui-status $? "File exists"

This will print an init-style message, with "File exists" on the left side, and either a DONE or a FAIL.
tui-status has another neat trick, it passes the numeric value as exit status.
That way, you can simply catch it, or, use it with an if-then-codeblock.

    [[ -f filename ]]

    if tui-status $? "File exists"
    then    cp filename target
    fi


	tui-yesno "Is it true?"
	
	if tui-status $? "Success"
	then	tui-echo "Do this on success"
	else	tui-echo "Do that on failure"
	fi