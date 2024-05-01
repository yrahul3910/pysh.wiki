## What is pysh?

`pysh` is a superset of Python. Most valid Python code is valid pysh code (I say "most", but I don't know of any valid Python code that is not valid `pysh` code--if you spot something, please raise an issue). `pysh` provides a wrapper around the `subprocess` module, making calling Shell commands easy. The outputs of the commands can be cast to any type including user-defined types. pysh is most effective in use cases where you need to automate a process that uses Python code as well as Shell commands.

## Why pysh?

pysh was born from a need to merge the capabilities of existing Shell commands with the power of the Python language. A lot of my code was built on Python, but sometimes Shell provided some commands that were simply more clean. For example, my ML experiments would often print stuff out somewhat randomly (and I did not have decent MLOps), so I'd have to look for lines starting with some keyword, look after the colon, and parse that. It's fairly easy in Python: open the file, use a list comprehension or `filter`, and then perform the actual analysis. Once I had done this a dozen times, it got old--and instead of writing better logging code, I decided I wanted the functionality of tools like `grep` in my code directly. I wanted Shell stuff, but in Python. Yes, you can do this via `subprocess` (and internally, that's exactly what `pysh` does)--but it's kind of a clunky library. I wanted a way to make this *trivial*, and have considerations like `stderr` output *just work*.

To merge the two, I created the pysh syntax. I now use pysh in my research to analyze results from experiments, and in my programmable resumes tool, [progres](https://github.com/yrahul3910/programmable-resumes), where I needed to call `pdflatex` and other commands, and I refused to use `subprocess` (or write a helper function).

## How hard is pysh?

If you're currently familiar with Python, it shouldn't take you more than 15 minutes to get used to the pysh syntax. As mentioned, most valid Python code is valid Pysh code. 