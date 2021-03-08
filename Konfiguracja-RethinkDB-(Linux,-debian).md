## Oryginał: [tutaj](https://www.howtoforge.com/how-to-install-rethinkdb-database-system-on-debian-10/)
### Na początek pobierzmy aktualizację systemu
```
apt-get update -y
apt-get upgrade -y
```
### Instalacja RethinkDB
```
echo "deb https://download.rethinkdb.com/apt buster main" | tee /etc/apt/sources.list.d/rethinkdb.list
```
### Po dodaniu repozytorium, zaktualizuj go i zainstaluj Rethinka za pomocą tych komend:
```
apt-get update 
apt-get install rethinkdb
```
### Skoro już masz zainstalowany RethinkDB, uruchom go tymi komendami:
```
systemctl start rethinkdb
systemctl restart rethinkdb
```
### Powinieneś otrzymać taki wynik:
```
rethinkdb.service is not a native service, redirecting to systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable rethinkdb
```
### Sprawdź, czy wszystko dobrze działa 
```
systemctl status rethinkdb
```
### Wynik:
```
? rethinkdb.service - LSB: This starts a set of rethinkdb server instances.
   Loaded: loaded (/etc/init.d/rethinkdb; generated)
   Active: active (exited) since Wed 2020-01-22 08:38:37 UTC; 1min 18s ago
     Docs: man:systemd-sysv-generator(8)
    Tasks: 0 (limit: 2359)
   Memory: 0B
   CGroup: /system.slice/rethinkdb.service

Jan 22 08:38:37 debian10 systemd[1]: Starting LSB: This starts a set of rethinkdb server instances....
Jan 22 08:38:37 debian10 rethinkdb[10189]: rethinkdb: No instances defined in /etc/rethinkdb/instances.d/
Jan 22 08:38:37 debian10 rethinkdb[10189]: rethinkdb: See http://www.rethinkdb.com/docs/guides/startup/ for more information
Jan 22 08:38:37 debian10 systemd[1]: Started LSB: This starts a set of rethinkdb server instances..
```

### Następnie, skopiuj plik konfiguracyjny tą komendą:
```
cp /etc/rethinkdb/default.conf.sample /etc/rethinkdb/instances.d/instance1.conf
```
### Zmodyfikuj za pomocą komendy NANO. 
```
nano /etc/rethinkdb/instances.d/instance1.conf
```
### Zmień te linijki:
```
bind=0.0.0.0
// musi być tak: 
bind=all
```
[Zobacz obrazek](https://imgur.com/a/K82bahV)

### Otwórz port 8080 ([dowiedz się tutaj jak to zrobić na Google Cloud Platform](https://cloud.google.com/vpc/docs/using-firewalls))
### Wejdź na adres https://twoje-ip:8080 i gotowe! ## 