Włączenie lub wyłączenie modów na serwerze. Nie jest wymagany plugin HackShield.<br>
Enable or disable mods on server. The HackShield plugin is not required.

```java
PacketDataSerializer serializer = new PacketDataSerializer(Unpooled.buffer());
List<String> modList = Arrays.asList("FPS", "Minimap");

serializer.d(modList.size()); // writeVarInt
for (String modName : mods) {
    serializer.a(modName); // writeString
    serializer.writeBoolean(false); // enabled if true, disabled if false
}

return new PacketPlayOutCustomPayload(new net.minecraft.resources.MinecraftKey("hs:mod_list"), serializer);
```