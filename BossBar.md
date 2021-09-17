## BossBar
```java
import pl.hackshield.plugin.api.HackShield;
import pl.hackshield.plugin.api.HackShieldAPI;
import pl.hackshield.plugin.api.HsUser;
import pl.hackshield.plugin.api.bossbar.BossBarPacket;
import pl.hackshield.plugin.api.bossbar.BossInfo;

@EventHandler
public void onJoinPlayer(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    // Pobranie instancji API
    HackShieldAPI api = HackShield.getApi();
    // Pobranie obiektu użytkownika HackShield
    HsUser user = api.getUser(player.getUniqueId());

    // null jeśli gracz nie zalogował się za pomocą klienta HackShield
    if (Objects.isNull(user)) {
        return;
    }

    // Tworzymy obiekt zawierający dane BossBar
    BossInfo bossInfo = new BossInfo(fixColor("&6I <3 HackShield"), BossInfo.Color.PURPLE, BossInfo.Overlay.PROGRESS);
    // Tworzymy pakiet z operacją dodania nowego BossBar
    BossBarPacket addBossPacket = new BossBarPacket(BossBarPacket.Operation.ADD, bossInfo);
    // Wysłanie pakietu od BossBar
    api.sendPackets(user, Collections.singleton(addBossPacket));


    // Zmiana wyświetlanego tekstu na BossBar
    bossInfo.setName(fixColor("&4HackShield API"));
    // Pakiet aktualizujący tekst BossBar
    BossBarPacket updateNamePacket = new BossBarPacket(BossBarPacket.Operation.UPDATE_NAME, bossInfo);
    // Wysłanie pakietu od BossBar
    api.sendPackets(user, Collections.singleton(updateNamePacket));


    // Zmiana wartości BossBar (0.0F - 1.0F)
    bossInfo.setPercent(0.5F);
    // Pakiet aktualizujący wartość BossBar
    BossBarPacket updatePctPacket = new BossBarPacket(BossBarPacket.Operation.UPDATE_PCT, bossInfo);
    // Wysłanie pakietu od BossBar
    api.sendPackets(user, Collections.singleton(updatePctPacket));


    // Zmiana stylu BossBar
    bossInfo.setOverlay(BossInfo.Overlay.NOTCHED_20);
    // Zmiana koloru BossBar
    bossInfo.setColor(BossInfo.Color.YELLOW);
    // Pakiet aktualizujący styl or kolor BossBar
    BossBarPacket updateStylePacket = new BossBarPacket(BossBarPacket.Operation.UPDATE_STYLE, bossInfo);
    // Wysłanie pakietu od BossBar
    api.sendPackets(user, Collections.singleton(updateStylePacket));


    // Włączenie mgły
    bossInfo.setCreateFog(true);
    // Włączenie ciemnego nieba
    bossInfo.setDarkenSky(true);
    // Włączenie muzyki
    bossInfo.setPlayEndBossMusic(true);
    // Pakiet aktualizujący styl oraz kolor BossBar
    BossBarPacket updatePropPacket = new BossBarPacket(BossBarPacket.Operation.UPDATE_PROPERTIES, bossInfo);
    // Wysłanie pakietu od BossBar
    api.sendPackets(user, Collections.singleton(updatePropPacket));
}
```