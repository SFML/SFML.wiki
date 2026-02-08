## Current Situation

SFML offers `setString` and `getString` to store a string in the clipboard

## Target Situation

Support more types so users can set and get various types of data via the clipboard. SFML (via the clipboard) effectively just acts as a bridge between the source (the copy) and the destination (the paste). The source specifies which type(s) are supported by the data it is providing, and the destination can check if a type(s) of data is available on the clipboard, and request data for a specific type(s) if so.

### API Design

[This issue](https://github.com/SFML/SFML/issues/3657) requests an API just for images (`getImage`/`setImage`) however the API is somewhat hobbled by the clipboard being in the window module so it would just have to pass a `uint8*` for pixel (or possibly image file) data. This causes some problems:
- The SFML developer (or SFML itself) has to ensure the integrity of the data (i.e, that it's valid pixel or image file data)
- Pasting from external clipboard sources in most cases will be image file data, so the window module would then need to do some processing to validate and process the data into whatever we provide the user (e.g. loading the image file into pixel data). Effectively the window module would need to reimplement parts of the `sf::Image` implementation
- The user then _still_ needs to load that data into an `sf::Image` (or possibly some other third party image code type)

From an API perspective, all the user needs to know is does the clipboard contain a certain type, and be able to request the data for the type if so.

While I would not normally say we should blindly follow API from another library, in this case I think it's very useful to look at the [discussion when this sort of API was implemented for SDL](https://github.com/libsdl-org/SDL/issues/7625), as well as the [docs](https://wiki.libsdl.org/SDL3/CategoryClipboard) for the resulting API, which I think is roughly what SFML should be aiming to provide, with a sprinkling of c++ sugar, something like this:

```cpp
namespace Clipboard
{
    enum class Type
    {
        ...
    }

    void set( set<Type>, function<data(Type)> );
    bool has( Type );
    Data get( Type );
}
```

It's intentionally pseudo-vague as there's quite a range of possibilities depending on how much work SFML wants to do and what use cases we want to support. For example:
- If we want to keep SFML's work to a minimum and allow users full control over their types we could mostly mirror the underlying system types, like `PNG`, `BMP` then it's up to the user to do what they want to do with the data which might still be just passing it to `sf::Image`
- We may want to support multiple types (as SDL does, and most systems provide for), e.g. copying an image to the clipboard may make the data available multiple image formats, so the receiver can choose which one they want, so the type parameter may be a collection of types (possibly as an overload)
- Instead of taking the data directly, we may want to take a callback which provides the data as SDL chose to do. This gives users maximum flexibility and is especially useful for large data types, as they can decide whether the work to generate/populate the data is done at the time of copying(setting) or pasting(getting)


### Available Types

For Mac: https://developer.apple.com/documentation/appkit/nspasteboard/pasteboardtype?language=objc
For Windows: https://learn.microsoft.com/en-us/windows/win32/dataxchg/standard-clipboard-formats

We don't necessarily need to offer only types which are supported by the platforms, but I think getting clipboard data from other sources on the system would be limited to those types

We also shouldn't be restricted to only types that work with other SFML API's - if someone is using an SFML window for a video player using a separate video library, there's no reason they shouldn't be able to receive a video file from the clipboard

We may want to consider users putting custom types on the clipboard, perhaps via template methods