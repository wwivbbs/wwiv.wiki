# What to do with Menus in 5.3.

Right now Menus are the same as 4.3, with a couple of cleanups.  I think here's what needs to happen to make menus great again.

1) Make the matrix logoff (logoff.mat) into a menu we provide by default.  This way you can run scripts on entering this menu easily.
2) Make chaining menus happen after a ; character, or better yet on each line.
3) Change the on-disk format of these, so that we can have more data per menu item.  I.e. your command can be:
```
RunBasic foo.bas
DoSomethingElse Bar
RunBasic baz.bas
```
4) Add help in the menu editor for what are the available commands
5) Maybe move the menu editor to init?
6) Add ability to delete and remove a menu item.
