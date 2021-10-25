### On/Off mods (FREE)

Włączenie lub wyłączenie modów na serwerze. Nie jest wymagany plugin HackShield.<br>
Enable or disable mods on server. The HackShield plugin is not required.

```java
PacketDataSerializer serializer = new PacketDataSerializer(Unpooled.buffer());
List<String> modList = Arrays.asList("FPS", "Minimap");

serializer.d(modList.size()); // writeVarInt
for (String modName : mods) {
    serializer.a(modName); // writeString
    serializer.writeBoolean(false); // enabled if true, disabled if false, default enabled
}

return new PacketPlayOutCustomPayload(new net.minecraft.resources.MinecraftKey("hs:mod_list"), serializer);
```
### Mods:
  *  Block_Outline
*  Crosshair
*  Item_Physics
*  OldAnimations
*  ActionBar
*  ActiveEffects
*  Armor_Status
*  BossBar
*  Auto_Sprint
*  Chat
*  Compass
*  Coordinates
*  FPS
*  Keystrokes
*  Minimap
*  ReachDisplay
*  Sidebar
*  Tablist
*  ChunkAnimator
*  Perspective
*  FullBright
*  Binds
*  BetterInfo
*  CPS_Counter
*  Tnt_Timer
*  Time_Changer
*  MotionBlur