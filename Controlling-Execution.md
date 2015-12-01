You can control execution of multiple bash commands with a single ahoy command like so:

* `&&` means continue if success (exit 0)
* `;` means always run the next command
* `||` means to run the next command if the previous one failed. (exit non-zero)

Example:

Using confirmation with other commands. See [[Multiple-line commands]]
```
$ ahoy confirm "Delete your /tmp directory?" && \
  rm -rf /tmp/* || \
  echo "Skipping..."
  Delete your /tmp directory? [y/N]
$ n # (or anything besides y)
  Skipping...
```