You can control execution of multiple bash commands with a single ahoy command like so:

* `&&` means continue if success (exit 0)
* `;` means always run the next command
* `||` means to run the next command if the previous one failed. (exit non-zero)