There are many _text editors_ available on a Linux system.  Nano is one of
the simplest to learn and use.

A text editor is just what it sounds like, a program to edit text, which is
typically what is needed when you are editing files on the cluster.  To start
nano, you simply type its name, which will give you a terminal window that
looks like this.

![Nano started with no file specified](img/nano.png)

That's it.  Just start typing.  Nano is most commonly used for editing files
that contain commands, so it does not wrap lines as you type.  If you want
text on a new line, you must use the Return/Enter key.

Once you have some text, the arrow keys, Page Up/Down, Home and End keys
should Just Work.

At the bottom of the screen common nano commands are listed.  Nano commands
use the Ctrl key, so `^X` means Ctrl-X, which is how you exit.

Your first file will be a script that prints "Hello, world" to the terminal
window.  So, now you should enter these lines.

```
#!/bin/bash

echo "Hello, world"
```

Press `^X`, and the line at the bottom of the screen will ask if you want to
"Save the modified buffer?"  Pressing `y` will then prompt you for the name of
the file into which to save what you typed.  Enter `hello.sh` and press Return.

You now have your first script.  Before we run the script, enter the command
at the terminal prompt.

```
$ echo "Hello, world"
Hello, world
```

Now run it from the script.

```
$ bash hello.sh
Hello, world
```

Note:  If you type `hello.sh`, you'll get a message saying the command is
not found.  That happens for two reasons:  The directory that contains
`hello.sh` is not in your `PATH`, and `hello.sh` is not yet executable,
that is, it's not a command.

You fix that by setting the execute permission with the `chmod` command
shown below.  The `#!/bin/bash` line at the top of `hello.sh` is what
makes it possible to convert the file from just text to a runnable command.

To fix the former, you need to specify the directory in which to
find `hello.sh`, and you do that with the special dot (`.`) directory.

```
$ chmod +x hello.sh
$ ./hello.sh
Hello, world
```


