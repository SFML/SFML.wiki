## Current Situation

While the title just talks about "resizing" there are actually three (or four) different situations that blocks that application flow inside the event loop.

1. Window is being resized
2. Window is being dragged
3. The window's system menu is opened
4. (Holding down one of the window's buttons)

In all of those cases, the normal main + event loop won't be executed for the duration of these actions.

One of the main concerns from users is, that they get a smearing effect while resizing of black borders until the resize is finished. This complicates things if you try to fit for example a specific UI sizing.

> [!NOTE]
> It's important to note, that if the application gets out of sync or disconnects, while resizing the window, it's really considered a logic issue. Blocked CPU time can happen in other cases as well, which should be properly handled in the application logic.

## Target Situation

See also the open issue: [#3016](https://github.com/SFML/SFML/issues/3016)

There are multiple potential approaches to solve this and none of them are trivial. Some will also not solve the issue for all the shown situations.

- Callback
- Threading
- Parent-Child Window
- Custom Resize Handler
- Win32 Fibers

### Callback

This is the approach that SDL has chosen in late 2023. See [the discussion](https://github.com/libsdl-org/SDL/issues/1059) and the commits for [SDL 2](https://github.com/libsdl-org/SDL/commit/509c70c6982b6927f5a8d4fb32f9319cbaf0c2ef) and [SDL 3](https://github.com/libsdl-org/SDL/commit/02f356439d1fedf0b4e5f96cd23c2d570e2f7be2).

This has also been the approach for specific implementations in [#1601](https://github.com/SFML/SFML/pull/1601), [#1604](https://github.com/SFML/SFML/pull/1604), and [#3390](https://github.com/SFML/SFML/pull/3390).

Example implementation: https://github.com/SFML/SFML/compare/master...JonnyPtn:resize_callback

### Threading

This is the approach that Allegro has been using for quite a while, see [here](https://github.com/liballeg/allegro5/blob/master/src/win/wwindow.c#L993-L1011).

It's also what mpv uses: [Issue](https://github.com/mpv-player/mpv/issues/126) & [fix](https://github.com/mpv-player/mpv/commit/97a82bcd5693a00d876ca17406e5f699f5890cc9)

### Parent-Child Window

This approach is a bit more involved, as you'll introduce threading and two windows. It was implemented in a way that doesn't require modifying SFML and publish on the [SFML Community Wiki](https://github.com/SFML/SFML/wiki/Source%3A-Responsive-window-with-continuous-updating-during-resize-and-move-operations-via-Win32-API-and-SFML).

### Custom Resize Handler

On Windows, if you handle `WM_SYSCOMMAND` yourself, you could also provide your own resize handler, as for example provided with [LooplessSizeMove](https://sourceforge.net/p/win32loopl/code/ci/default/tree/LooplessSizeMove.c).

### Win32 Fibers

This is what is [being proposed for GFLW](https://github.com/glfw/glfw/pull/1426) and works by switching the `PeakMessage/DispatchMessage` onto a [Win32 fiber](https://learn.microsoft.com/en-us/windows/win32/procthread/fibers) while letting the "main thread" continue.

There's also a minimal example: https://gist.github.com/MaidenJD/e292186f06473cc5445e1151c89e0a74