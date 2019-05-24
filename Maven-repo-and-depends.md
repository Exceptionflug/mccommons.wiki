# Maven repository and dependencies

***

## Repository
```xml
<repository>
  <id>exceptionflug</id>
  <url>http://mvn.exceptionflug.de/repository/exceptionflug-public</url>
</repository>
```
## Dependencies

**mccommons-config-spigot** - _Module which provides the config api for the spigot platform_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-config-spigot</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```
This module inherits: mccommons-config-shared

**mccommons-config-proxy** - _Module which provides the config api for the bungeecord platform_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-config-proxy</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```
This module inherits: mccommons-config-shared

**mccommons-inventories-spigot** - _Module which provides the inventory api for the spigot platform_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-inventories-spigot</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```
This module inherits: mccommons-inventories-api

**mccommons-inventories-proxy** - _Module which provides the inventory api for the bungeecord platform_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-inventories-proxy</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```
This module inherits: mccommons-inventories-api

**mccommons-holograms** - _Module which provides the hologram api for the spigot platform (this module is only available for spigot)_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-holograms</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```

**mccommons-scoreboards** - _Module which provides the scoreboard api for the spigot platform (this module is only available for spigot)_
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>mccommons-scoreboards</artifactId>
  <version>2.0-SNAPSHOT</version>
</dependency>
```
This module inherits: mccommons-core