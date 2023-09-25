### how do I add pkg-config to the project

Add new line to "Header Directories" that contains your pkg-config statement.
You will have to prefix it with a directory (e.g. "."), because PC will add -I when generating appropriate Makefile.
For example:

```
. `pkg-config --cflags udisks2` `pkg-config --cflags dbus-1`
```
