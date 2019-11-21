I might incorporate these at a later date …

## Python environment

```bash
function pyenviron() {
  # Get Python 3 virtual environment:
  if [[ $VIRTUAL_ENV != "" ]]; then
    # Strip out the path and just leave the env name
    echo -e " (${VIRTUAL_ENV##*/})"
  fi
}
```

## Last command’s exit status

```bash
function prompt_command() {
  local STATUS=$?
  PS1=$("$DOTFIZZLES/prompt_command $STATUS")
  export PS1
}

# In `prompt_command`:

# Get status:
STATUS="$1"

function exitcode() {
  if [ "$STATUS" != 0 ]; then
    echo "○"
  fi
}
```
```