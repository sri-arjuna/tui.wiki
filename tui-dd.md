Description:
------------

This command for User interactions : External commands, simply shows how much data has been transfered.

Its main purpose is to write an image towards a device.
I have not had an opportunity to test it vice-versa.


Examples:
---------
Recomended usage:

	IMAGE=file.iso
	TARGET=/dev/sdX
	tui-bol-sudo && \
		sudo tui-dd $IMAGE $TARGET || \
		su -c "tui-dd $IMAGE $TARGET"

Of course, if already loged as root, and not knowing which device your USB is, this is already enough:

	tui-dd file.img