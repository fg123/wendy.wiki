## Compiling and Running

Simply clone this repository, and run `./build.sh` to run a build, or `./build.sh -b` to build without running tests. The resulting binary is in `/bin/`. You will probably want to add `/path/to/wendy/bin` to your path so you can run `wendy` everywhere.

Typing `wendy --help` or `wendy -h` will display the usage details. There are options to print out the parsed abstract syntax tree, parsed tokens, generated code, as well as options to compile without running, and running it in REPL mode by simply running `wendy`.

## Useful Links
Basic tutorial can be found at: [felixguo.me/wendy](http://felixguo.me/wendy/)

Online compiler (courtesy of University of Waterloo) can be found at: [felixguo.me](http://felixguo.me/index.html#wendyScript)

Technical details of the language can be found in this Wiki.