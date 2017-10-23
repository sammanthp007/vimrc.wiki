## To remove the first word:
```
# Get to the first space with:
^[^\s]*\s

# And replace it with nothing
53,89s/^[^\s]*\s//g
```