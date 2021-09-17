## Posiadając tylko serwer gier
1. Gdy posiadamy jeden serwer typu spigot, plugin należy umieścić w folderze ``plugins``.
2. Konfiguracja następujących ustawień w pliku ``server.properties``:
```yml
online_mode: true
```

## Posiadając serwer proxy
1. Umieszczenie pluginu w folderze ``plugins`` serwera proxy typu BungeeCord.
2. Zmiana następujących opcji w pliku konfiguracyjnym ``config.yml`` serwera proxy.:

```yml
online_mode: true
ip_forward: true
```
3. Konfiguracja ustawień serwerów gry. Plik ``spigot.yml``:
```yml
bungeecord: true
```
Plik ``server.properties``:
```properties
online-mode=false
```
5. (_Punkt opcjonalny_) 
\
Jeśli chcemy mieć dostęp do [API HackShield](https://github.com/HackShield-pl/HackShield-Plugin-API) umieszczamy plugin dodatkowo na serwerze gry.
\
❗ Uwaga ❗
\
Plugin w tej konfiguracji czyta plik konfiguracyjny tylko z serwera proxy.