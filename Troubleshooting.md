

# GuiVM problem

After qubes-prefs default_guivm sys-gui, dom0 sends qubes.UpdateAppMenusFor for every qube at once. 
Several qvm-appmenus runs in sys-gui crash, and each crash shows an ABRT popup
("qubes-desktop-linux-common quit unexpectedly"). The errors are QubesDaemonAccessError: ... Data 
vchan connection failed or an AssertionError in qubesadmin/base.py:273. At the same time, dom0's 
qrexec.sys-gui.log shows vchan connection error/timeout. Cause: xenstored's limit of 10 open 
transactions per domain, which libxenvchan doesn't retry.

Possible solution:  system where /etc/sysconfig/xencommons has an extra line:
`XENSTORED_ARGS="$XENSTORED_ARGS --watch-nb 150 --transactions 50"`
[](https://github.com/QubesOS/qubes-issues/issues/11277#issuecomment-8094786711)
