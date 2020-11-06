# Scripting

Resources for improving scripting in bash, unix tools, python, and so on.

## Bash

* [Safely Using Bash](https://github.com/beiko-lab/training_resources/wiki/Safe-Bash) ([source](https://github.com/anordal/shellharden/edit/master/how_to_do_things_safely_in_bash.md))

Key takeaways from this great guide: 

* Use `set -ue -o pipefail` at top of script, means errors, errors in pipes, or unused variables will cause the script to fail. See [here](http://redsymbol.net/articles/unofficial-bash-strict-mode/) for more details.

* Use [shellcheck](https://github.com/koalaman/shellcheck) to prevent common bash gotchas.

## Awk

* [Concise guide to AWK](https://jemma.dev/blog/awk-part-1)