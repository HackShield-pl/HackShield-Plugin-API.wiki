## API

```java
import pl.hackshield.plugin.api.HackShield;
import pl.hackshield.plugin.api.HackShieldAPI;
import pl.hackshield.plugin.api.HsUser;

@EventHandler
public void onJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    // Pobranie HackShield API
    HackShieldAPI api = HackShield.getApi();
    // Pobranie obiektu użytkownika HackShield
    HsUser user = api.getUser(player.getUniqueId());

    // null jeśli gracz nie zalogował się za pomocą klienta HackShield
    if (Objects.isNull(user)) {
    return;
    }

    // Lista obiektów graczy używających klienta HackShield
    player.sendMessage("Na serwerze jest obecnie " + api.getUsers().size() + " graczy używających klienta HackShield!");
}
```