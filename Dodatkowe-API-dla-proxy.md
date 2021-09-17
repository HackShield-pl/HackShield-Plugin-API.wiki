## Dodatkowe funkcje dla silników proxy

```java
import pl.hackshield.plugin.api.HackShield;
import pl.hackshield.plugin.api.HackShieldAPI;

@Override
public void onEnable() {
    // Pobranie instancji API
    HackShieldAPI api = HackShield.getApi();

    // Dodanie do listy serwerów na które można dołączyć bez użycia klienta HackShield
    // Można użyć tylko na silnikach typu proxy
    // Pasywna Weryfikacja musi być włączona
    api.addPassiveVerificationServer("lobby");

    // Usunięcie z listy serwerów na które można dołączyć bez użycia klienta HackShield
    // Można użyć tylko na silnikach typu proxy
    // Pasywna Weryfikacja musi być włączona
    api.removePassiveVerificationServer("spawn");
}
```