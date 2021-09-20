Insertions are resolved before captures, so we can do indirect variable assignment:

```

# indirect

< let {variable} be {_}
< let {_} be { [variable] }
> [variable] set


# inspect

< inspect {variable}
> [variable] is [ [variable] ]

```

Next read: [Writing conditional scripts](https://github.com/nth-bot/nth-bot.github.io/wiki/Writing-conditional-scripts)