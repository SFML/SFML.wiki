# Current Situation

SFML 1 & 2 don't provide any API to the user to infer monitor information nor any way to define on which monitor to open a window on.

Currently, SFML will always use the default monitor, which is usually the primary monitor.

`sf::VideoMode` serves multiple purposes:
- Querying desktop (`getDesktopMode`) and fullscreen resolutions (`getFullscreenModes`) of the "default" monitor
- Hold a fullscreen resolution or window size
- Hold a color bit depth (`bitsPerPixel`)

# Traget Situation

## Overview

![Multi-Monitor](https://github.com/SFML/SFML/assets/920861/82571eb5-4b72-481e-a999-e0e6084e7fb0)

Looking at the bigger picture you have three objects interacting with each other:
- Monitor / Display
- Window
- Context

A **monitor** can provide information about its available/supported resolutions, be it for fullscreen or desktop modes. It's also the one that has a specific color bit depth set.

A **window** can have a size either in a floating of fullscreen state. It can also have other states (minimized, maximized), as well as different styling (usually only relevant in floating state).

A **context** (usually OpenGL context) will have a size, which in most cases will match the window's size, and a color bit depth, which in most cases will match the monitor's color bit depth.

## Use Cases

- Create a window on a specific monitor
- Provide a sensible default monitor for most users
- Retrieve a list of monitors
- Retrieve the primary monitor
- Retrieve supported fullscreen resolutions for a specific monitor

## API

## Naming