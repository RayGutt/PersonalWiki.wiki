Options to type 4 spaces instead of the tab `^I` characters, which is not interpreted by python3 as indentation:

```vim
:set tabstop=4
:set shiftwidth=4
:set expandtab
:set autoindent
```
Or:
```vim
:set expandtab ts=4 sw=4 ai
```

You can replace all the tabs with spaces in the entire file with

```vim
:%retab
```

To see special characters:

```bash
:set list
```

