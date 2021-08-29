Insertions are resolved before captures, so we can do indirect variable assignment:

```

# indirect

< let {variable} = {_}
< let {_} = { [variable] }
> [variable] set


# inspect

< inspect {variable}
> [variable] = [ [variable] ]

```