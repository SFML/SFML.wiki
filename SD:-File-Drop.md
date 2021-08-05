## Links

- [Forum Discussion](https://en.sfml-dev.org/forums/index.php?topic=19096.0)
- [Windows Implementation](https://github.com/SFML/SFML/pull/1222)
- SDL Implementation: [SDL_DropEvent](https://wiki.libsdl.org/SDL_DropEvent)

## Current Situation

SFML has currently no built-in way to handle file drop events/requests, as such they are simply ignored.

On Windows file drop requests are initiated through the normal event pump, this makes it quite difficult for an external library/user code to implement this on their own. [There are ways](https://gist.github.com/FRex/3f7b8d1ad1289a2117553ff3702f04af) to work around it, but it's not very pretty.

Since it is a feature that is being requested every now and then, and the integration isn't easily possible, this solution design should help to look at the existing options, possible implementations, and the best way to integrate it into SFML.

## Target Situation

### Rationale

*Why do we need this?*
*What are the advantages?*
*What are limitations does this introduce?*
*Does this align with the principles of SFML?*

### OS APIs

#### Windows

- `DragAcceptFiles(...)`
- `DragQueryFile(...)`
- `DragQueryPoint(...)`
- `DragFinish(...)`
- Event `WM_DROPFILES`

See also: [Win32 API approach to Windows Drag-and-Drop](http://anton.maurovic.com/posts/win32-api-approach-to-windows-drag-and-drop/)

#### Linux

See also: [Drag-and-Drop Protocol for the X Window System](https://www.freedesktop.org/wiki/Specifications/XDND/)

#### macOS

### API Design