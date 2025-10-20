Welcome to the section dedicated to external source codes for SFML.

## SFML 3

### Drawables

* [C++] [[Simple Sprite Batcher|Source:-Simple-Sprite-Batcher]] Small, simple class that automatically batches normal sprites and draws them all together with one draw call. (by [Hapaxia](https://github.com/hapaxia))

### Views

* [C++] [[Zoom View At|Source:-Zoom-View-At-(specified-pixel)]] Free functions that zoom a view at a specified pixel rather the centre of the window/view.

### Images
* [C++] [[Image Expander|Source:-Image-Expander]] Free function that expands the edge pixels of rectangular portions of an image. (by [Hapaxia](https://github.com/hapaxia))

### Miscellaneous

* [C++] [[Get Character At Coord|Source:-Get-Character-At-Coord]] Free function that calculates which character of a text object is at a specific co-ordinate. (by [Hapaxia](https://github.com/hapaxia))
* [C++] [[Rectangular Boundary Collision|Source:-Rectangular-Boundary-Collision]] Templated free function that tests collision of any two objects using their local boundary box; this is not simply AABB collision. (by [Hapax](https://github.com/hapaxia))
* [C++] [[Triangles Extractor|Source:-Triangles-Extractor]] Free function(s) that extract triangles from one primitive type to create independent triangles. (by [Hapaxia](https://github.com/hapaxia))

## SFML 2

### Game Engines

* [C++] [[Basic Game Engine Source|Source:-Basic-Game-Engine]] (from tutorial [[Basic Game Engine|Tutorial:-Basic-Game-Engine]])
* [C++] [[gtkmm SFMLWidget|Source:-GTK-SFMLWidget]]: A class to integrate SFML into a gtkmm interface
* [C++] [[Particle System for SFML 2|Source:-Particle-System-for-SFML-2]]: An updated version of Lillebror's particle system for SFML 2.
* [C++] [[Simple Collision Detection for SFML 2|Source:-Simple-Collision-Detection-for-SFML-2]]: The same class for SFML 2
* [C++] [[Sprite Sheet|Source:-Sprite-Sheets]]: A class to handle sprite sheet and simple animations.
* [C#] [[SpriteAnimated|Source:-Sprite-Animated]]: A C# version of animated sprite class.
* [Ruby] [[Ruby Light Manager|Source:-Ruby-Light-Manager]]: Add lighting to your 2D game (by Groogy)

### Drawables

* [C++] [[AnimatedGif|Source:-Animated-GIF]]: Enjoy animated GIFs in SFML!
* [C++] [[AnimatedSprite|Source:-AnimatedSprite]]: A class that provides an easy interface to Animations and follow the design of sf::Sprite (by Foaly)
* [C++] [[Drawable Line Shape|Source:-Drawable-Line-Shape]]: A drawable-derived fast-rendering class for shapes made of lines
* [C++] [[Draw Rounded Rectangle|Source:-Draw-Rounded-Rectangle]]: A class that renders rounded rectangles
* [C++] [[Higher Performance Sprite Container|Source:-High-Performance-Sprite-Container]]: Both a faster way to use many sprites with the same texture and a shortcut container to make life easier. (by masskiller)
* [C++] [[Line segment with thickness|Source:-Line-segment-with-thickness]]: Two simple classes for drawing a line segment with thickness.a _TrianglesStrip_ representing a line along a set of points (e.g a Polygon).
* [C++] [[Round Ended Lines|Source:-Round-Ended-Lines]]: A class that renders round ended Lines (by Foaly)
* [C++] [[Shader Tile Map|Source:-ShaderTileMap]]: tile map drawing using one texture as data and other as graphics and swapping data pixels for graphic pixels using glsl fragment shader
* [C++] [[Simple bouncing ball example|Source:-Bouncing-ball]]: Simple example showing how you can bounce a ball around a window.
* [C++] [[Sprite3d|Source:-Sprite3d]]: A class similar to SFML's standard sprite that also includes ability to rotate around all three axes (by [Hapax](https://github.com/hapaxia))
* [C++] [[Tile Map with VertexArrays|Source:-TileMap]]: Load, cull, texture and display quads as tiles
* [C++/C#] [[TileMap renderer|Source:-TileMap-Render]]: efficient tilemap drawing
* [C++] [[Vertex Vector|Source:-VertexVector]]: drawable alternative to VertexArray that supports emplacement and foreach loops
* [C#] [[CurvedText class|Source:-CurvedText]]: Draws circularly arranged text and implements most of SFML.Graphics.Text's interface.
* [C#] [[Line with Thickness|Source:-Line-with-Thickness]]: _Lines_ or _LinesStrip_ `VertexArray`s always draw 1 pixel lines. This is a method to generate 

### Shaders

* [C++] [[Heat Haze Shader|Source:-HeatHazeShader]]: Simple shader that produces a heat haze effect using SFML (by [binary1248](https://github.com/binary1248))
* [C++] [[Radial Gradient Shader|Source:-Radial-Gradient-Shader]]: Shader that adds a controllable radial gradient to an untextured graphical object (by [Hapax](https://github.com/hapaxia))

### Network

* [C++] [[Simple chat example using sf::TcpSocket|Source:-Network-Chat-Example]]

### GUI

* [C++] [[Fader|Source:-Fader]]: Class to facilitate fading. (by cire)
* [C++] [[ImGui Loading Custom Font|Source:-ImGui-load-and-display-a-custom-font]]: An example on how to load and display a custom font in ImGui.
* [C++] [RichText](https://github.com/Skyrpex/RichText#readme): Class to handle rich text. (by Panithadrum)
* [C#] [[GTK Integration|Source:-GTK-Integeration]]: Using a Gtk# socket to render SFML inside GTK.


### Views

* [C++] [[Convert Point Of View|Source:-Convert-Point-Of-View]] Free function that directly converts a co-ordinate from one view's co-ordinate system to another. Can either take viewports into account or ignore them.
* [C++] [[Letterbox effect:|Source:-Letterbox-effect-using-a-view]] A small example to achieve a letterbox effect when resizing the window, having black bars appear either horizontally or vertically to keep the view's aspect ratio.
* [C++] [[Rotate View At|Source:-Rotate-View-At-(specified-co‐ordinate)]] Free function that rotates a view at any specified co-ordinate rather the center of the view/window.

### Miscellaneous

* [C++] [[2D Vector Manipulation|Source:-2D-Vector-Manipulation]] A more advanced class for manipulating and transforming 2D vectors.
* [C++] [[Analog Clock|Source:-Analog-Clock]] A simple program to draw a basic 2d analog clock.
* [C++] [[Animation Editor Effekseer with SFML example|Source:-Animation-Editor-Effekseer-with-SFML-example]]
* [C++] [[Calculating points of a Cubic Bézier Curve|Source:-Cubic-Bezier-Curve]] Allows drawing of a smooth curve approximation based on four points.
* [C++] [[FPS|Source:-FPS]]: A class that simplifies frame rate calculation.
* [C++] [[Frame Interpolation Example|Source:-Frame-Interpolation-Example]]: Example for interpolating between frames
* [C++] [[FrameClock|Source:-FrameClock]]: A class to track various frame time statistics.
* [C++] [[HSL Color|Source:-HSL-Color]]: A class for working with HSL and converting to and from RGB. (by masskiller)
* [C++] [[KeyValues|Source:-KeyValues]] Simple parser class
* [C++] [[LoadImageFromResource|Source:-Load-Image-From-Resource]]: An example of how to load data from a resource (.rc) into sf::Image.
* [C++] [[Loading resources using PhysFS|Source:-PhysicsFS-Input-Stream]]
* [C++] [[Redirect SFML Errors to Custom Logger|Source:-Redirect-SFML-Errors-to-Custom-Logger]] Class to redirect `sf::err()` to `spdlog::logger`
* [C++] [[Responsive window with continuous updating during resize and move operations via Win32 API & SFML|Source:-Responsive-window-with-continuous-updating-during-resize-and-move-operations-via-Win32-API-and-SFML]] Example how to make SFML application with no 'freezes' when you resizing or moving its window.
* [C++] [[Settings Parser|Source:-Settings-Parser]]: Simple class for reading and writing settings in text file. (by cristaloleg & Foaly)
* [C++] [[Simple and elegant File Logger|Source:-Simple-File-Logger-(by-mateandmetal)]] (by mateandmetal)
* [C++] [[sftools::Chronometer|Source:-Chronometer]]: This class provides the basic mechanism of a chronometer.
* [C++] [[SFML logo text using splines|Source:-SFML-Logo-Text-Using-Splines]] Free function to form the text of the SFML logo using splines.
* [C++] [[Verlet physic|Source:-Verlet-Physic]]: A simple example of physic circle body in space.
* [C++] [[wxScrolledSFMLWindow|Source:-wxScrolledSFMLWindow]] (by TricksterGuy) : Integrates an SFML window onto a scrolled wxWindow

### Audio

* [C++] [[Looping Music|Source:-Looping-Music]]: A class that enables music to loop between 2 specific time points
* [C++] [[MP3 Player|Source:-MP3-Player]]: Class inspired `sf::Music` for playing mp3 file using the library mpg123
* [C++] [[Mp3 Soundfile Reader|Source:-Mp3-Soundfile-Reader]]: A class that allows the read of mp3 file using the mpg123 library
* [C++] [[Mp3 Soundfile Reader|Source:-Mp3-Soundfile-Reader-minimp3]]: Implements a SoundFileReader for reading MP3 files with minimp3
* [C++] [[Simple Jukebox|Source:-Jukebox]]: A simple class to create, modify and play playlists from audio files in a given directory
* [C++] [[Synthesizer|Source:-Synthesizer]]: Synthesizer is a simple tool to enable creating sound effects programmatically

## SFML 1

### Game Engines

* [C++] [[Particle System|Source:-Particle-System]]: Enjoy colorful pixel explosions in your own home today!
* [C++] [[Masking using Sprites, Shapes or Strings|Source:-Masking-Alpha-Blending]]: Masking using Sprites, Shapes or Strings, and the Alpha Channel (by TurboLento)
* [C++] [[Simple Collision Detection|Source:-Simple-Collision-Detection]]: A Static Class implementing Circle, BoundingBox and PixelPerfect collision detection.

### Drawables

* [C++] [[Drawing Color Gradient|Source:-Color-Gradient]]: Draw and manage color gradient easily with this class

### Miscellaneous

* [C++] [[Loading Images in a Thread|Source:-Loading-Images-in-a-Thread]]: An example of how to load images in a background thread. (with boost)
* [C++] [[PhysFS|Source:-SFML-PhysFS]]: A class that adapts PhysFS to SFML with a custom sf::InputStream
* [C++] [[Smart Resource Manager|Source:-Smart-ResourceManager]]: Generic resource manager which keeps track of it's references. (by Groogy)

### Audio

* [C++] [[Audio Player|Source:-Audio-Player]]: Class inspired `sf::Music` for playing audio file using the library ffmpeg