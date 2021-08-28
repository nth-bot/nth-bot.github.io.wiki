It is possible to iterate over a list, if we parse an input as a list, made of a **first** element and a **rest** element.

```
# list handling
< list: {items}
@ _listAll: [items] end

# intern
< _listAll: {first} {rest} 
> item: [first]
@ _listAll: [rest]
```

Since pattern matching is non-greedy, `{first} {rest}` will parse the input as only the first word, and then all the rest of the line. The first is shown, while the rest is handled again recursively.