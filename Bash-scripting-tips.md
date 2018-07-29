## Find/replace text in file

Use `sed` to find/replace text in a file:

```bash
sed -i 's/EnableSendfile on/EnableSendfile off/i' /etc/httpd/conf/httpd.conf
```

## Root

If you need to be root, do this:

```bash
# Switch to `root` user and start in `/root`:
$ sudo -i
# Same as above, but no directory switch:
$ sudo -s
# Invoke login shell after switching user (resets most environment variables, providing a clean base):
$ sudo su -
# Same as above, more explicit:
$ sudo su - root
# ... or, to switch to another user account:
$ sudo su <user>
```

## Semi colons `;`

Semi colons are use when EOL is missing; if EOL exists, no semi colon is required.

## Assignment

When assigning, no spaces around the `=`.

```bash
foo='baz'
echo $foo
```

## Conditionals

When comparing, put spaces before and after the `=`.

```bash
foo='baz';
if [ $foo = 'baz' ]
    then
        echo $foo
fi
```

## Scope

```bash
var="$(fdisk -l)"
```

The above variable is only available to the current shell. If it's an environment variable, you can export it to descendant shells:

```
export VAR="$(fdisk -l)"
```

See: [Thread: How can I redirect stdout to a variable](https://forums.opensuse.org/showthread.php/390664-How-can-I-redirect-stdout-to-a-variable)