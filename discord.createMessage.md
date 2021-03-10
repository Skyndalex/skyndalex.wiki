# discord.createMessage
### Zwykła wiadomość

```
discord.createMessage({channel_id:"ID"},{content:"text"})
```
Wysyła **zwykłą** wiadomość.

### Wiadomość embed

```

   discord.createMessage(msg, {
            embed: {
                title: 'tText',
                description: "dText",
                footer: {
                    text: "footer"
                },
                color: 0x2ecc71
            }
        }) 
```

### Wysyła wiadomość embed