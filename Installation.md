Clone this repository into your user’s home directory.

## Profile

Create an alias of dotfizzles’ `.bash_profile`:

```console
# Navigate to your home directory:
$ cd && ln -s dotfizzles/src/.bash_profile
```

## Inputrc

> User configuration file of [GNU readline](https://tiswww.case.edu/php/chet/readline/rltop.html), which provides customizable command line user interfaces for many important interactive programs, such as Bash and Python interactive shell.

From your home directory, run:

```console
$ ln -s dotfizzles/src/.inputrc
```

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

## OS X defaults

To get `defaults write ...` working, **restart your computer!**