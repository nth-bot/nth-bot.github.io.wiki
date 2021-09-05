# Welcome to the NthBOT documentation

**NthBot, the 'not too high' bot engine**, is a deliberately simple chatbot engine. It is complete as it is now, with no more than 12 elements of syntax.

```
    Welcome to NthBOT, a minimalist & 'not too high' chatbot engine.

        op    type         description
        --    ----         -----------
        
        #     delimiter    rule
        <     condition    input
        >     action       output
        @     action       selfput
        *     condition    is in db
        /     condition    is not in db
        +     action       add to db
        -     action       remove from db
        {}    inline       capture
        []    inline       insert
        ()    inline       math /prefix
        
    In the toolbar:
    - List, shows a list of scripts saved in the browser's Localstorage
    - Open, opens a script from the browser's Localstorage
    - Save, saves the current script to the browser's Localstorage
    - Dump, replaces the current script by the content of the bot's database
    - Load, replaces the bot's database by the current script
    - Disc, opens the NthBOT discussion page on Github
    - Doc, opens the NthBOT documentation page on Github
```

Next read: [101](https://github.com/nth-bot/nth-bot.github.io/wiki/One-o-one)