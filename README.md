# Mace Click Switcher (Fabric 26.2)

Client-side Fabric mod for Minecraft 26.2.

## Behavior

- First left click: normal Minecraft attack.
- Second left click within 350 ms: switches to hotbar slot 3 and lets that same click attack immediately with the item in slot 3 (put your mace there).
- The two-click sequence repeats: normal attack, then mace-slot switch + attack.
- If the second click is more than 350 ms after the first, it starts a new sequence and attacks normally.

## Build requirements

- JDK 25
- Gradle 9.8.2 or compatible Gradle 9.x
- Fabric Loader 0.20.1+
- Minecraft 26.2
- Fabric API 0.161.2+26.2

Run `gradle build`. The jar will be in `build/libs/`.

This source project has not been compiled or tested in-game.
