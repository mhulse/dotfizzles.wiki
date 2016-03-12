### Semi colons `;`
Semi colons are use when EOL is missing; if EOL exists, no semi colon is required.

### Assignment

When assigning, no spaces around the `=`.

```bash
foo='baz'
echo $foo
```

### Conditionals

When comparing, put spaces before and after the `=`.

```bash
foo='baz';
if [ $foo = 'baz' ]
    then
        echo $foo
fi
```

### Scope

> ```bash
var="$(fdisk -l)"
```

> The above variable is only available to the current shell. If it's an environment variable, you can export it to descendant shells:

> Code:
```
export VAR="$(fdisk -l)"
```

> – <https://forums.opensuse.org/showthread.php/390664-How-can-I-redirect-stdout-to-a-variable>