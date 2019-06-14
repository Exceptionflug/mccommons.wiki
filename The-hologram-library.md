# How to use mccommons-holograms

Maven dependency:
```xml
<dependency>
     <groupId>de.exceptionflug</groupId>
     <artifactId>mccommons-holograms</artifactId>
     <version>1.0-SNAPSHOT</version>
     <scope>provided</scope>
</dependency>
```
## Create a localized hologram
Creating a localized hologram is quite easy. Just create an instance of LocalizedHologram by using its builder:
```java
final LocalizedHologram hologram = LocalizedHolograms.createBuilder(messageConfig).build();
```
This is a very basic use case. You can append lines while building the hologram:
```java
final LocalizedHologram hologram = LocalizedHolograms.createBuilder(messageConfig)
                .appendLine("messages.welcome", "Willkommen")
                .appendLine(new ItemStack(Material.WOOD_AXE))
                .appendLine("messages.test", "Ein Text!")
                .build();
```
This is also a very basic use case. Sometimes you need to add placeholders to fill in some player dependent values:
```java
final LocalizedHologram hologram = LocalizedHolograms.createBuilder(messageConfig)
                .appendLine("messages.welcome", "Willkommen, &9%player%", (p) -> new String[] {"%player%", p.getName()})
                .appendLine(new ItemStack(Material.WOOD_AXE))
                .appendLine("messages.test", "Ein Text!")
                .build();
```
Please note that everytime when you append a line using the appendLine method, a full rebuild of the hologram is being performed. To avoid this, use `hologram.getLines().add(...)` instead.
## Create basic holograms
If you only need simple holograms, then you can use `final Hologram hologram = Holograms.createHologram(hologramSpawn);`
## Restrict view
You can hide the hologram for some players. Everything you need to do is the following:
```java
final Player toHide = Bukkit.getPlayer("Erdmannboy");
hologram.despawnFor(toHide);
```
**NOTE:** Then a full respawn of the hologram is performed, all players will see the hologram again. To cancel this, simply cancel the HologramLineShowEvent for that player.