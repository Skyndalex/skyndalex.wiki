### Przykłady
```
discord.getChannel('channel_id')
```
### Do console.log
```
discord.getChannel('804797889464893460').then(h => {
console.log(h.name)
})
```
### Wartości
1. `type` - Typ kanału 
2. ` topic` - Temat kanału
3. `name` - Nazwa kanału
4. `last_message_id` - ID ostatniej wiadomości wysłanej na kanale
5. `position` - Pozycja
6. `bitrate` - Bitrate
#### Bezpośredni link do dokumentacji discorda
https://discord.com/developers/docs/resources/channel