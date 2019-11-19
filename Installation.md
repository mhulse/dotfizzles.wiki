Coming soon!

## OS X defaults

To get `defaults write ...` working, restart your computer.

## Git

Create a `~/.gitconfig` file and add this:

```
[include]
  path = ~/dotfizzles/src/.gitconfig
```

Next, set your `name` and `email`:

```console
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```