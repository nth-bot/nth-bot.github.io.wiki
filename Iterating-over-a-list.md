It is possible to iterate over a list, if we parse an input as a list, made of a **first** element and a **rest** element.

```
# list handling

< list: {items}
@ _list_all: [items] end



# intern

< _list_all: {first} {rest} 
> item: [first]
@ _list_all: [rest]
```

Since pattern matching is non-greedy, `{first} {rest}` will parse the input as only the first word, and then all the rest of the line. The first is shown, while the rest is handled again recursively.



Adding items to a list can be done like this:

```

# add to list

< add {something} to {this list}
- ## [this list] {content}
+ ## [this list] [content] [something]
> ok



# show list

< show {this list}
* ## [this list] {content}
> content: [content]



# iterate over a list

< iterate over {this list}, do {prefix}
* ## [this list] {content} 
@ _list_all [content] end

# recursion

< _list_all {first} {rest}
@ [prefix] [first]
@ _list_all [rest]



# say

< say {something}
> [something]

```

Next read: [Writing self-modifying code](https://github.com/nth-bot/nth-bot.github.io/wiki/Writing-self-modifying-code)