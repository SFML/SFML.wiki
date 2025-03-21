# Current Situation

SFML 1 & 2 don't provide any API to the user to infer monitor information nor any way to define on which monitor to open a window on.

Currently, SFML will always use the default monitor, which is usually the primary monitor.

`sf::VideoMode` serves multiple purposes:
- Querying desktop (`getDesktopMode`) and fullscreen resolutions (`getFullscreenModes`) of the "default" monitor
- Hold a fullscreen resolution (for fullscreen windows) or window size (for non-fullscreen windows)
- Hold a color bit depth (`bitsPerPixel`)

# Target Situation

## Overview

![Multi-Monitor](https://github.com/SFML/SFML/assets/920861/82571eb5-4b72-481e-a999-e0e6084e7fb0)

Looking at the bigger picture you have three objects interacting with each other:
- Monitor / Display (These terms are used interchangeably on this wiki page to refer to the same concept)
- Window
- Context

A **monitor** can provide information about its available/supported resolutions, be it for fullscreen or desktop modes. It's also the one that has a specific color bit depth set.

A **window** can have a size either in a floating of fullscreen state. It can also have other states (minimized, maximized), as well as different styling (only relevant in floating state).

A **context** (usually OpenGL context) will have a size, which in most cases will match the window's size, and a color bit depth, which in most cases will match the monitor's color bit depth.

## Use Cases

### Primary

- Create a window on a specific monitor
- Provide a sensible default monitor for most users
- Retrieve a list of available monitors
- Retrieve the primary (or default) monitor
- Retrieve supported resolutions for a specific monitor
- Retrieve the active resolution of a selected monitor
- Retrieve the monitor a window is currently on
- Retrieve the active bit depth of a selected monitor

### Secondary

- Retrieve the refresh rates for a specific monitor
- Retrieve the active refresh rate of a selected monitor
- Change the refresh rate of a monitor

### Tertiary

- Retrieve the relative relation of the monitors to each other
- Retrieve the active color format of a selected monitor

## API

Given below is a proposed API architecture, some details unrelated to Monitor support were ommitted.

![API proposal](https://github.com/user-attachments/assets/518815c3-a771-45bf-922d-2cac7fc66f4c)

### List of Breaking Changes from API 2.x

This Chapter contains only the necessary breaking changes in the API compared to 2.x. Everything that is not in this list, can be added at a later time in the 3.x lifecycle.
#### `VideoMode::getDesktopMode()`/`VideoMode::getFullscreenModes()` -> `auto display = Display::getDefaultDisplay(); display.getDesktopMode()`:  
- Currently these functions make the assumption that you are only interested in the default monitor. It is not possible to get this information about other monitors.
- The `VideoMode`s are very much linked to the monitor they are being requested from, and it is not a good idea to add an overload `VideoMode::getDesktopMode(Display display = Display::Default)` as this would encourage writing deceptive code. For this reason, it is better to outright remove the 2.x functions and replace them with something else.

#### `Window::Window()`:  

- This constructor needs to be made aware of what monitor to spawn the fullscreen window on.
- This constructor should be made aware of what position to spawn the windowed window on.
- Rather than pile on even more arguments that are conditionally useless depending on the fullscreen/windowed switch, this is a good opportunity to address this now.

### Rationale

#### `WindowState` separated from fullscreen/windowed:  

Different platforms support different combinations of FullscreenState x WindowState: For example on windows you can minimize a fullscreen window just like a windowed window, on macos you cannot.

#### platform-independent `Display` class vs platform-independent `DisplayIndex` type:  

- Index would require querying and sorting all the displays upon every usage of a display. This is somewhat wasteful compared to a direct `Display` class, but low impact overall due to infrequent usage of the monitor API.
- `DisplayIndex` lends itself slightly better to functions with default parameters, while a `Display` class is more explicit.
    - However default displayparameter should not be overused. `Window(display = default_display)` is okay, `VideoMode::getDesktopMode(display = default_display`) is not because the `VideoMode` concept does not make any sense outside of the context of a specific monitor. Therefore, `Display::getDesktopMode()` is the better option in this case.

### Example Interfaces

```cpp
    // Provide a sensible default monitor for most users (i.e. as-is)
    sf::RenderWindow window = sf::RenderWindow{size, title, style, state, contextSettings};
    sf::RenderWindow window = sf::RenderWindow{size, title, state, contextSettings};
    sf::RenderWindow window = sf::RenderWindow{handle, contextSettings};

    // Retrieve a list of available monitors
    std::vector<sf::Display> displays = sf::Display::getAllDisplays();

    // Retrieve the primary (or default) monitor
    sf::Display display = sf::Display::getPrimaryDisplay();

    // Retrieve supported resolutions for a specific monitor
    std::vector<sf::Vector2u> resolution = display.getResolutions();

    // Retrieve the active resolution of a selected monitor
    sf::Vector2u resolution = display.getResolution();

    // Retrieve the active bit depth of a selected monitor
    int bitDepth = display.getBitDepth();

    // Create a window on a specific monitor
    sf::RenderWindow window = sf::RenderWindow{display, size, title, style, state, contextSettings};
    sf::RenderWindow window = sf::RenderWindow{display, size, title, state, contextSettings};

    // Retrieve the monitor a window is currently on
    sf::Display display = window.getDisplay();
```

## Ownership Discussion

SFML is object oriented in its design and leverages RAII, which also implies that an object in-use needs to remain alive for the duration of its usage. This poses some question regarding life-time and ownership of `sf::Monitor` instances:

- Should `sf::Monitor` just be an aggregate with monitor information?
- How does a `sf::Monitor` instance identify a specific monitor?
- Relying on a sensible default, who owns the implicit `sf::Monitor` instance?

## Naming

> There are 2 hard problems in computer science: cache invalidation, naming things, and off-by-1 errors.  
> -- [Leon Bambrick](https://twitter.com/secretGeek/status/7269997868)

### Monitor / Display / Screen

I think there's a good argument to be had, why *monitor* is too specific, given that it mostly refers to a device purpose build to the PC. While *display* is much more generic in anything that can display something (monitor, phone screen, tv, etc.), while still representing a complete displaying device. A *screen* limits itself to just the displaying surface and doesn't represent the specific device itself, as such I feel it's unfit, since certain properties aren't direct properties of the physical surface itself. Then there could be a generic term like *VideoDevice*, which might be technically correct, but not something anyone would really use when talking about a monitor or display, plus it most likely will cause confusion with people thinking it's about video playback.

Library/API | Term Used
-- | --
GLFW | [Monitor](https://www.glfw.org/docs/latest/group__monitor.html)
SDL | [Display](https://wiki.libsdl.org/SDL2/CategoryVideo)
X11 | Screen/Display
macOS | Display
Windows API | [Monitor](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getmonitorinfoa) / [Display](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-changedisplaysettingsw)

Initially I've been leaning more towards **Display**, but it felt like **Monitor** was also a perfectly valid naming.  
After writing some pseudo code, I feel like **Display** gets more in the way, as it can be used as verb and noun and already has a usage as verb on the window (`window.display()`). Talking about "Display API" also makes it ambiguous whether this is about a rendering API or monitor API. As such I feel like **Display** is not a clear enough term and I believe that **Monitor**, while technically maybe a bit too specific, is unambiguous and everyone will immediately know, what you're referring to ("put the window on monitor 1" vs" put the window on display 1").

### Primary / Default / Main

OS | Term Used
-- | --
Windows | Primary
macOS | Main display
Linux | Primary