## Dodawanie reakcji do wiadomości
```
discord.createReaction(msg.channel_id, botMsg.id, "emoji");
```
### Przykłady
```
discord.getCurrentUser().then(bot => {
            discord.createMessage(msg, {
                embed: {
                    author: {
                        name: msg.author.username + "#" + msg.author.discriminator,
                        icon_url: `https://cdn.discordapp.com/avatars/${msg.author.id}/${msg.author.avatar}.png`
                    },
                    title: "Dodano głosowanie!",
                    description: client.args.join(' '),
                    footer: {
                        text: "Głosowanie wygenerowane przez bota skyndalex",
                        icon_url: `https://cdn.discordapp.com/avatars/${bot.id}/${bot.avatar}.png`
                    },
                    color: 0x2ecc71
                }
            }).then(botMsg => {
                discord.createReaction(msg.channel_id, botMsg.id, "%F0%9F%91%8D");
                setTimeout(() => discord.createReaction(msg.channel_id, botMsg.id, "%F0%9F%91%8E"), 500);
            })
        })
```
Wzięte z komendy `vote`
