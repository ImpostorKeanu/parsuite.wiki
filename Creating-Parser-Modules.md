# Introduction: <br><br>It's all about the arguments...and reusing them to build an interface

`parsuite` is just a simple script that pulls arguments and attributes from a module file and integrates them into a central interface file (`parsuite.py`). I used the `argparse` module to avoid having to create a new cli because lazy sauce.

To make this work, I created a basic class (`parsuite.core.argument.Argument`) to represent an `argparse` argument since an `argparse` argument is bound to a `Argparse.parser` object -- which I didn't want to recreate each time for a parser module. Each of the arguments in a module are unpacked from an array named `args` and added to an `Argparse.parser` object by `parsuite.py` at runtime _after a module has been selected_.

This is the most confusing part of `parsuite`, everything else is cake.

# Modules Path

All modules are placed in the following path and detected/loaded by `parsuite.py` at runtime: `parsuite/modules`

# Module Structure

Modules couldn't be more basic. They're a simple Python file with the following required components:

- `help` string - this is what is displayed by `parsuite.py` when `--help` is passed to it without a module as the first argument.
- `args` list - a list of `parsuite.core.argument.Argument` objects. This will be unpacked an translated into `argparse` arguments bound to an parser.
- `parse` function - this is the function that is called by `parsuite.py`, which will receive the dictionary value of the parser object (think `**kwargs`).

## Module Template

This is the most basic module template:

```python3
from parsuite.core.argument import Argument,DefaultArguments
from parsuite import helpers
from parsuite.core.suffix_printer import *

help='Hello world!'
args = []

def parse(*args,**kwargs):
    print('Hello world!')
```

If you were to drop this into the modules directory and run it, you'd get the following output:

```
parsuite hello_world
[+] Starting the parser
[+] Loading modules
[+] Executing module: hello_world
Hello world!
[+] Module execution complete. Exiting.
```

# Working with Arguments

Arguments are declared just as they when using [argparse](https://docs.python.org/3/library/argparse.html) and you also have the option of using argument groups and mutually exclusive argument groups. Each positional and keyword argument will be passed to `argparse.parser.add_argument` as they are passed to the `parsuite` argument.

Here's a basic example, though there are many in the modules directory you can reference.

```python3
from parsuite.core.argument import Argument,DefaultArguments

args=[
    Argument('--foo','-f',
        help='This is foo',
        required=True)
]
```

Let's expand on `hello_world` module from earlier by adding an argument to `args`, which'll be reflected into the output printed in `parse`. *_Note:_* the `parse` function now has a `my_name` argument, which'll allow direct access to the `--my-name` commandline argument.


```python3
from parsuite.core.argument import Argument,DefaultArguments
from parsuite import helpers
from parsuite.core.suffix_printer import *

help='Hello world!'
args=[
    Argument('--my-name','-mn',
        help='Your name',
        required=True)
]

def parse(my_name,*args,**kwargs):
    print(f'Hello world! My name is {my_name}!')
```

Running this module with the `archangel` as an argument to the `-mn` parameter results in the following output:

```
parsuite hello_world -mn archangel
[+] Starting the parser
[+] Loading modules
[+] Executing module: hello_world
Hello world! My name is archangel
[+] Module execution complete. Exiting.
```

## Default Arguments

There are several default arguments available in `parsuite.core.argument` that can make development a bit faster. For instance, the `parsuite.core.argument.input_file` argument can be imported and used in the `args` array by simply:

```python3
from parsuite.core.argument import DefaultArguments
args = [
    DefaultArguments.input_file
]
```

When used at the command line, `parsuite.py` will now verify if the file is present before passing it along to the module for usage.