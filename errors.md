## Użycie 
```
client.events.error(client, "nazwa", msg);
```
### Lista wartości
> beta
* Tekst: "Komenda jest niedostępna!"
> notfound
* Tekst: "Nie znaleziono"
> gban
* Tekst: "Masz gbana"
> nopermission
* Tekst: "Nie masz permisji"
> nsfw
* Tekst: "Kanał musi być nsfw"
> noargs
* Tekst: Poprawne użycie komendy to: [nazwa komendy]
### Kod:
```
const errors = {
commandnotfound: "Nie znaleziono takiej komendy",
noargs: `Poprawne użycie komendy to \`${client.command.usage}\``,
cooldown: "Musisz poczekać 3 sekundy przed użyciem komendy",
nsfw: "Kanał musi być nsfw",
nopermission: "Nie masz uprawnień",
gban: "Posiadasz blokade",
notfound: "Nie znaleziono",
beta: 'Komenda jest niedostępna!',
unknown: text
}
```
Plik: `handler.js`