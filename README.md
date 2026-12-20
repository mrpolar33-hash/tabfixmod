# TabFix

Client-side Fabric mod for Minecraft 26.4 (built against 26.4; also loads on 26.4.1) (works on Lunar Client's Fabric profile).

Minecraft 26.4 added keyboard navigation to inventory screens, with **Tab** hardcoded to jump between slot groups. That breaks setups where Tab is bound to a hotbar slot: pressing Tab moves focus instead of swapping the hovered item.

TabFix makes inventory slot-group navigation use your **List Players** keybind instead of hardcoded Tab.

- List Players still on Tab (default): no change from vanilla.
- List Players on another key: that key navigates slot groups (Shift = backwards), and Tab is free to act as a hotbar key.
- Only affects inventory/container screens. Adds no keybinds, translations or network channels.

## Build

Requires JDK 25.

```
./gradlew build
```

The mod jar is `build/libs/tabfixmod-<version>.jar`.

## How it works

`KeyboardHandlerMixin` wraps the call where the game passes a key press to the open screen, so it runs before vanilla's (or the client's) inventory key handling:

- **List Players key** (when it isn't Tab): runs slot-group focus navigation directly (Shift = backwards).
- **Tab bound to a hotbar slot**: runs the hotbar swap directly and never reaches the screen's Tab navigation.
- **Tab otherwise** (when List Players isn't Tab): ignored in inventories.
- Text boxes (search, rename) with focus get keys as normal.

It also stops Tab from switching the game into keyboard-input mode in inventories. In that mode 26.4 ignores mouse hover on slots, so the swap would hit the keyboard-focused slot instead of the hovered one.

