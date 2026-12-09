# Shadow Client — Eaglercraft 1.12.2

Modular utility client for Eaglercraft 1.12.2 (TeaVM / browser).

Built on top of [eaglercraft-base-client](https://github.com/lenabena67/eaglercraft-base-client).

## Features

- **Architecture**: ClientCore, reflection-free EventBus, Module system, Settings, Config (VFile2), Commands, Friends, Notifications
- **Combat**: KillAura, AimAssist, AutoClicker, Criticals, Velocity, Reach, TriggerBot, AutoArmor, AutoTotem, AutoPotion, BowAimbot, Hitboxes
- **Movement**: Sprint (omni), Speed, Fly, BHop, Step, LongJump, Jesus, Spider, NoSlow, NoFall, SafeWalk, Scaffold, ElytraAssist, InventoryMove, Timer, AirJump
- **Player**: AutoRespawn, FastPlace, FastBreak, AutoTool, ChestStealer, InventoryCleaner, AutoEat, Freecam, Blink, NoRotate, AntiHunger, FastUse
- **Render**: ESP, Tracers, Nametags, Fullbright, Xray, StorageESP, BlockESP, Trajectories, NoHurtCam, NoWeather, Zoom, Breadcrumbs
- **World**: Nuker, AutoMine, FastLadder
- **Misc**: AutoReconnect, ChatFilter, AntiBot, Spammer, MiddleClickFriend, NameProtect, FakeLag, ServerInfo, ClickGUI
- **HUD**: ArrayList, Watermark, Coordinates, FPS, Ping, ArmorHUD, PotionHUD, Keystrokes, CPS, Speed, Notifications, Radar

## Commands (chat prefix `.`)

| Command | Description |
|---------|-------------|
| `.help` | List commands |
| `.toggle <module>` / `.t` | Toggle module |
| `.bind <module> <key>` | Set keybind |
| `.set <module> <setting> <value>` | Change setting |
| `.config save/load/list [name]` | Profiles |
| `.modules` | List modules |
| `.friend add/remove/list` | Friends |
| `.panic` | Disable all + hide HUD |

## Keybinds

- **RSHIFT** (key 54): ClickGUI
- Module keybinds configurable in ClickGUI / `.bind`

## Build

Requirements: Java 17+ (Java 21 works), Gradle wrapper or system Gradle.

```bash
# Web / TeaVM JS
./CompileEPK.sh
./CompileJS.sh
# output: javascript/classes.js

# Offline download
./MakeOfflineDownload.sh

# Desktop runtime
./gradlew runclient
```

## Vanilla hooks (marked `// Shadow:`)

- `Minecraft.startGame` → ClientCore.init
- `Minecraft.runTick` → TickEvent
- `Minecraft.runTickKeyboard` → KeyEvent
- `EntityPlayerSP.onUpdateWalkingPlayer` → MotionPreEvent
- `EntityPlayerSP.sendChatMessage` → commands + ChatSendEvent
- `GuiIngame.renderGameOverlay` → Render2DEvent

## Package layout

```
net.shadow.core          ClientCore
net.shadow.event         EventBus + events
net.shadow.module        Module, ModuleManager, settings
net.shadow.module.impl.* All modules by category
net.shadow.command       CommandManager
net.shadow.config        ConfigManager (VFile2)
net.shadow.friend        FriendManager
net.shadow.gui           ClickGuiScreen
net.shadow.util          NotificationManager
```

## Limitations (TeaVM / 1.12)

- No reflection-based event systems
- No `java.io.File` — config uses Eagler VFile2 / browser storage
- Some modules are structural stubs pending deeper packet/render hooks
- Reach limited by what the 1.12 protocol and server accept
- Singleplayer/LAN safe: client-side only

## License

Same as upstream base client. Minecraft assets belong to Mojang.
