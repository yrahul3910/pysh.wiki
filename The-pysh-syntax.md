## Basics

The fundamental extension in Pysh is a *formatted expression*. A formatted expression is a Shell command wrapped in backticks. A formatted expression is transpiled into a `subprocess.Popen` call. Across formatted expressions, changes in working directory persist, so that running `cd XYZ` in one expression means that in future formatted expressions, you can expect to be in the `XYZ` directory as well. Let's demonstrate with simple examples. We'll create a file called `file.txt`:

```
1
2
3
```

And we'll write the following, in `test.pysh`:

```
f = list`cat file.txt`
print(type(f), f)
```

This will print out:
```
<class 'str'> 1
2
3
```

Not particularly interesting: we ran a command that printed out three lines, and got those three lines in a string. Now let's modify this to give us a list of strings instead:

```
f = list`cat file.txt`
print(type(f), f)
```

The `list` prefix is a *formatter*. We're telling `pysh` we want a `list` as output. This is split by newlines. Currently, we do not support other split mechanisms. If we run the code now, we get:

```
<class '__main__.list'> ['1', '2', '3']
```

Note that the type is `__main__.list`, instead of just `list`. Pysh adds a `map` function to the list class, that takes a lambda and returns a list with that lambda applied to each element. But say we now want to cast each element to an int, as we know they are. It's a simple modification:

```
f = list.int`cat file.txt`
print(type(f), f)
```

`list.int` tells pysh to split the string by `\n`, and cast each element to `int`. Although the `list` is built-in (and so this won't work with, for example, `set.int`, the `int` part can be changed as you wish--so you can cast each element to any type you want. On running this, we get:

```
<class 'list'> [1, 2, 3]
```

Note that we're back to a standard `list` class. This is because a list comprehension is used behind the scenes. That's all for the basics! Note that you can run a command without capturing output, like so:

```
`pdflatex main.tex && bibtex main && bibtex main && pdflatex main.tex`
```

We can use local variables using the f-string syntax: in the previous example, we could just as easily have had `file.txt` in a variable called `file`, and used:

```
f = list.int`cat {file}`
print(type(f), f)
```

## Capturing errors

While the output from `stdout` is returned, you can also access the return code and `stderr` of the process you just ran. Note that this will be overwritten each time you run a new command. These are exposed in two variables: `STDERR` and `EXIT_CODE`. As expected, if you try using a formatter that cannot be cast to, a `TypeError` will be raised.

## Advanced formatters

A specific use case that is explicitly not supported is formatted expressions in a list or dict comprehensions. Instead, use an advanced formatter. Here's an example. We'll create three files:

```sh
echo "1" > 1.txt && echo "2" > 2.txt && echo "3" > 3.txt
```

and create our `test.pysh` file:

```
files = ['1.txt', '2.txt', '3.txt']
files = files.foreach(idx, file)`cat {file}`
print(files)
```

As much as it looks like it, the `foreach` is *not* a function call: it's an advanced formatter. In fact, all of `files.foreach(idx, file)` is the formatter. This transpiles to a loop over `enumerate(files)`, and the command is run over all the values. The above prints out:

```
['1', '2', '3']
```

But we want integers! Not to worry: the advanced formatter syntax provides for this like so:

```
files = ['1.txt', '2.txt', '3.txt']
files = files.foreach(idx, file):int`cat {file}`
print(files)
```

Anything after the colon, till the backtick, is used as a casting expression. Note that this means you could use any callable as a formatter here: classes with a constructor that takes one argument, a class with a `__call__` method that takes one argument, or a function that takes one argument.