This page gives an overview of the `pysh` CLI. I tried to design `pysh` (both the syntax and the CLI) to get out of the way so you can focus on your problem. As such, the CLI is equally simple:

* `-h, --help`: Prints help text, then exits successfully.
* `-v, --version`: Prints the CLI version, then exits successfully.
* `-t, --transpile`: Transpiles the file specified, but does not run it. I would have preferred to have `--transpile-only`, and could not figure it out after 15 minutes of fidgeting. So `--transpile` it is. Just use `-t`.
* `-i, --input`: Your input `pysh` file. If not specified, uses `main.pysh` by default. If file does not exist, exits with code `2`.
* `-o, --output`: Specifies the output file. If not specified, changes the extension to `.py`.
* `-s, --safe`: Turns on "safe mode". If the output file exists, exits with code `3`. Safe mode also affects `--recursive`, see below.
* `-r, --recursive`: Recursively transpiles all `.pysh` files to `.py` files. If that `.py` file already exists, overwrites it, unless safe mode is enabled--in which, case it exits with code `3`.