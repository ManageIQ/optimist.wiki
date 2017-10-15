When an unknown option is given, Trollop will return an unknown argument message by default.
```
$ ./lesshelp.rb -x
Error: unknown argument '-x'.
Try --help for help.
```

Adding `educate_on_error` will display the help message instead (via `educate`).

```
$ ./morehelp.rb -x
Error: unknown argument '-x'.

Options:
  -c, --cat     A cat option
  -h, --help    Show this message
```