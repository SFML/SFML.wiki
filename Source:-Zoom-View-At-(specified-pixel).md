# ZoomViewAt free function
*<SFML 3>*

Free function that zooms a view at a specified pixel rather than the centre of the window/view.

Two versions are provided:
- `ZoomViewAt`  
  Zooms an sf::View at a specific pixel. This should be the default when using views.  
  This does not modify the window.
- `ZoomWindowViewAt`  
  Zooms the window's current view at a specific pixel. This can be used when a custom sf::View isn't used and the only view used is the one that the window is currently using.  
  This modifies the window (it manipulates its view).

> If you use multiple/custom views, you should used ZoomViewAt. If you use ZoomWindowViewAt, you would need to set the correct view to the window before using the function and then reassigning the view to the modified one that the window then has.

> If you don't care about views and want this to be performed automatically on the window's view, you can use ZoomWindowViewAt. Using ZoomViewAt would require you to get the window's current view before using the function and then setting the window to the newly modified view. This is effectively what ZoomWindowViewAt does for you automatically.

## Functions
```c++
void zoomViewAt(sf::View& view, sf::Vector2i pixel, const sf::RenderWindow& window, float zoom)
{
	const sf::Vector2f beforeCoord{ window.mapPixelToCoords(pixel, view) };
	view.zoom(zoom);
	const sf::Vector2f afterCoord{ window.mapPixelToCoords(pixel, view) };
	const sf::Vector2f offsetCoords{ beforeCoord - afterCoord };
	view.move(offsetCoords);
}
```
```c++
void zoomWindowViewAt(sf::Vector2i pixel, sf::RenderWindow& window, float zoom)
{
	const sf::Vector2f beforeCoord{ window.mapPixelToCoords(pixel) };
	sf::View view{ window.getView() };
	view.zoom(zoom);
	window.setView(view);
	const sf::Vector2f afterCoord{ window.mapPixelToCoords(pixel) };
	const sf::Vector2f offsetCoords{ beforeCoord - afterCoord };
	view.move(offsetCoords);
	window.setView(view);
}
```

Please note that the pixel is that actual pixel location in the window and not the co-ordinate of that pixel.

## Usage
To zoom at the mouse position when the mouse wheel is scrolled (placed inside the `.pollEvent()` loop):

```c++
if (const auto mouseWheelScrolled{ event->getIf<sf::Event::MouseWheelScrolled>() })
{
	if (mouseWheelScrolled->delta > 0.f)
		zoomViewAt(view, { mouseWheelScrolled->position }, window, (1.f / zoomAmount));
	else if (mouseWheelScrolled->delta < 0.f)
		zoomViewAt(view, { mouseWheelScrolled->position }, window, zoomAmount);
}
```
or
```c++
if (const auto mouseWheelScrolled{ event->getIf<sf::Event::MouseWheelScrolled>() })
{
	if (mouseWheelScrolled->delta > 0.f)
		zoomWindowViewAt({ mouseWheelScrolled->position }, window, (1.f / zoomAmount));
	else if (mouseWheelScrolled->delta < 0.f)
		zoomWindowViewAt({ mouseWheelScrolled->position }, window, zoomAmount);
}
```

where `event` is of type `std::optional<sf::Event>` (the type returned by `.pollEvent()`),  
and `zoomAmount` is of type **float**.  
If `zoomAmount` is 1.1f, it will zoom in or out by 10%;  
if `zoomAmount` is 1.3f, it will zoom in or out by 30%.

## Examples
Here are full examples (identical but shows the difference in usage between the two functions), which also include the function:

`zoomViewAt`:
```c++
#include <SFML/Graphics.hpp>

void zoomViewAt(sf::View& view, sf::Vector2i pixel, const sf::RenderWindow& window, float zoom)
{
	const sf::Vector2f beforeCoord{ window.mapPixelToCoords(pixel, view) };
	view.zoom(zoom);
	const sf::Vector2f afterCoord{ window.mapPixelToCoords(pixel, view) };
	const sf::Vector2f offsetCoords{ beforeCoord - afterCoord };
	view.move(offsetCoords);
}

int main()
{
	sf::RenderWindow window(sf::VideoMode({ 800u, 600u }), "\"Zoom View At\" example");
	sf::View view(window.getDefaultView());
	constexpr float zoomAmount{ 1.1f }; // zoom by 10%

	sf::Texture texture("ag80QzQ.png"); // feel free to download this image from here: http://i.imgur.com/ag80QzQ.png or just use your own

	sf::Sprite sprite(texture);
	sprite.setScale({ 0.51f, 0.51f }); // fit default image into default window size. you may need to adjust this if you use a different image

	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() })
		{
			if (event->is<sf::Event::Closed>())
				window.close();
			else if (const auto keyPressed{ event->getIf<sf::Event::KeyPressed>() })
			{
				switch (keyPressed->code)
				{
				case sf::Keyboard::Key::Escape:
					window.close();
					break;
				case sf::Keyboard::Key::Backspace:
					view = window.getDefaultView();
					break;
				}
			}
			else if (const auto mouseWheelScrolled{ event->getIf<sf::Event::MouseWheelScrolled>() })
			{
				if (mouseWheelScrolled->delta > 0.f)
					zoomViewAt(view, { mouseWheelScrolled->position }, window, (1.f / zoomAmount));
				else if (mouseWheelScrolled->delta < 0.f)
					zoomViewAt(view, { mouseWheelScrolled->position }, window, zoomAmount);
			}
		}

		window.clear();
		window.setView(view);
		window.draw(sprite);
		window.display();
	}
}
```
`zoomWindowViewAt`:
```c++
#include <SFML/Graphics.hpp>

void zoomWindowViewAt(sf::Vector2i pixel, sf::RenderWindow& window, float zoom)
{
	const sf::Vector2f beforeCoord{ window.mapPixelToCoords(pixel) };
	sf::View view{ window.getView() };
	view.zoom(zoom);
	window.setView(view);
	const sf::Vector2f afterCoord{ window.mapPixelToCoords(pixel) };
	const sf::Vector2f offsetCoords{ beforeCoord - afterCoord };
	view.move(offsetCoords);
	window.setView(view);
}

int main()
{
	sf::RenderWindow window(sf::VideoMode({ 800u, 600u }), "\"Zoom Window View At\" example");
	constexpr float zoomAmount{ 1.1f }; // zoom by 10%

	sf::Texture texture("ag80QzQ.png"); // feel free to download this image from here: http://i.imgur.com/ag80QzQ.png or just use your own

	sf::Sprite sprite(texture);
	sprite.setScale({ 0.51f, 0.51f }); // fit default image into default window size. you may need to adjust this if you use a different image

	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() })
		{
			if (event->is<sf::Event::Closed>())
				window.close();
			else if (const auto keyPressed{ event->getIf<sf::Event::KeyPressed>() })
			{
				switch (keyPressed->code)
				{
				case sf::Keyboard::Key::Escape:
					window.close();
					break;
				case sf::Keyboard::Key::Backspace:
					window.setView(window.getDefaultView());
					break;
				}
			}
			else if (const auto mouseWheelScrolled{ event->getIf<sf::Event::MouseWheelScrolled>() })
			{
				if (mouseWheelScrolled->delta > 0.f)
					zoomWindowViewAt({ mouseWheelScrolled->position }, window, (1.f / zoomAmount));
				else if (mouseWheelScrolled->delta < 0.f)
					zoomWindowViewAt({ mouseWheelScrolled->position }, window, zoomAmount);
			}
		}

		window.clear();
		window.draw(sprite);
		window.display();
	}
}
```

---
**Written by Hapaxia ([Github](http://github.com/hapaxia) | [Mastodon](https://mastodon.world/@hapaxia) | [Twitter](https://twitter.com/Hapaxiation) | [SFML forum](http://en.sfml-dev.org/forums/index.php?action=profile;u=13086) | [All Links](https://linktr.ee/hapaxia))**
