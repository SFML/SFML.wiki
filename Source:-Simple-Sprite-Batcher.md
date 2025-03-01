# Introduction
*<SFML 3>*

SFML's sprites are very useful and easy to use but drawing many of them can affect frame-rates due to the large number of draw calls.  
The standard solution for this is to batch them into one drawable (that is drawn only once) and control them there instead of using SFML's sprite's easy controls.

With this Simple Sprite Batcher, you can have the best of both worlds! You can use the sprites as normal and send them to the batcher, letting it batch them itself. Afterwards, simply draw the batcher instead of all the sprites. The reduction in draw calls still improves performance despite the extra work needed to reconstruct the batcher's vertices from the sprites each time. A more dedicated batcher may improve performance to a greater degree but comes with a risk of reduction of simplicity and therefore easy usability.

Simple Sprite Batcher is a small class with only one method: batchSprites. There are two similar versions, depending on exactly what you are passing to the batcher. Simply instance the batcher and update its pointer to the texture you'd like to use and then - whenever your sprites change - send them all to the batcher in a vector. Afterwards, draw the batcher when you are ready.

```cpp
SimpleSpriteBatcher batcher;
batcher.texture = &texture;
// ...
batcher.batchSprites(sprites);
window.draw(batcher);
```

Yes, that's it. Really!

# Code
```cpp
#ifndef HAPAXIA_SFMLSNIPPETS_SIMPLE_SPRITE_BATCHER
#define HAPAXIA_SFMLSNIPPETS_SIMPLE_SPRITE_BATCHER

#include <SFML/Graphics.hpp>

class SimpleSpriteBatcher : public sf::Drawable
{
public:
	sf::Texture* texture{ nullptr };
	SimpleSpriteBatcher() = default;
	void batchSprites(const std::vector<sf::Sprite>& sprites)
	{
		m_vertices.resize(sprites.size() * 6u);
		for (std::size_t i{ 0u }; i < sprites.size(); ++i)
			setQuad(&(sprites[i]), i * 6u);
	}
	void batchSprites(const std::vector<sf::Sprite*>& sprites)
	{
		m_vertices.resize(sprites.size() * 6u);
		for (std::size_t i{ 0u }; i < sprites.size(); ++i)
			setQuad(sprites[i], i * 6u);
	}

private:
	std::vector<sf::Vertex> m_vertices{};
	void draw(sf::RenderTarget& target, sf::RenderStates states) const
	{
		states.texture = texture;
		target.draw(m_vertices.data(), m_vertices.size(), sf::PrimitiveType::Triangles, states);
	}

	void setQuad(const sf::Sprite* sprite, std::size_t startVertex)
	{
		const sf::Transform transform{ sprite->getTransform() };
		const sf::Color color{ sprite->getColor() };
		const sf::IntRect rect{ sprite->getTextureRect() };

		sf::Vector2f shapeTopLeft{ 0.f, 0.f };
		sf::Vector2f shapeBottomRight(rect.size);
		sf::Vector2f shapeTopRight{ shapeBottomRight.x, shapeTopLeft.y };
		sf::Vector2f shapeBottomLeft{ shapeTopLeft.x, shapeBottomRight.y };
		const sf::Vector2f textureTopLeft(rect.position);
		const sf::Vector2f textureBottomRight{ textureTopLeft + shapeBottomRight };
		const sf::Vector2f textureTopRight{ textureBottomRight.x, textureTopLeft.y };
		const sf::Vector2f textureBottomLeft{ textureTopLeft.x, textureBottomRight.y };
		shapeTopLeft = transform.transformPoint(shapeTopLeft);
		shapeBottomRight = transform.transformPoint(shapeBottomRight);
		shapeTopRight = transform.transformPoint(shapeTopRight);
		shapeBottomLeft = transform.transformPoint(shapeBottomLeft);

		m_vertices[startVertex + 0u].position = shapeTopLeft;
		m_vertices[startVertex + 0u].texCoords = textureTopLeft;
		m_vertices[startVertex + 0u].color = color;
		m_vertices[startVertex + 1u].position = shapeBottomLeft;
		m_vertices[startVertex + 1u].texCoords = textureBottomLeft;
		m_vertices[startVertex + 1u].color = color;
		m_vertices[startVertex + 2u].position = shapeBottomRight;
		m_vertices[startVertex + 2u].texCoords = textureBottomRight;
		m_vertices[startVertex + 2u].color = color;
		m_vertices[startVertex + 5u].position = shapeTopRight;
		m_vertices[startVertex + 5u].texCoords = textureTopRight;
		m_vertices[startVertex + 5u].color = color;

		m_vertices[startVertex + 3u] = m_vertices[startVertex + 0u];
		m_vertices[startVertex + 4u] = m_vertices[startVertex + 2u];
	}
};

#endif // HAPAXIA_SFMLSNIPPETS_SIMPLE_SPRITE_BATCHER
```

# Usage
## Header
To use the code above, you can simply save it as a header file and include it as necessary; it has include guards.

If you would prefer to have the code directly included in another file (header or source), you can remove the include guards (lines starting with `#ifndef`, `#define` and `#endif`)

## Setup
Simply create an instance of the batcher:  
`SimpleSpriteBatcher batcher;`

Then, set its pointer to a texture to match the texture you'd like it to use:
`batcher.texture = &texture;`  
> You can change this texture pointer whenever you like and it will use the new texture when it is drawn.

## Batching
There are two ways to send sprites to be batched but both are similar.

The first - and probably most obvious - is just send a vector of sprites.  
If you have your sprites stores in a vector like this:  
`std::vector<sf::Sprite> sprites;`  
then you can simply batch them like this:  
`batcher.batchSprites(sprites);`

The second way, however, is for if you have multiple vectors of sprites, sprites that are not in a vector, or you'd just simply like to re-order them. You can quickly create a vector of pointers to them all and send that to the batcher.  
e.g. to create a vector of pointers to the sprites that are actually in a vector but order them by y value:  
```cpp
std::vector<sf::Sprite> sprites; // vector of actual sprites
// .. set-up/use the sprites however you wish..
const std::size_t numberOfSprites{ sprites.size() };
std::vector<sf::Sprite*> pointers(numberOfSprites); // vector of just pointers
for (std::size_t i{ 0u }; i < numberOfSprites; ++i)
    pointers[i] = &sprites[i]; // create a pointer to each sprite
std::sort(pointers.begin(), pointers.end(), [](sf::Sprite* a, sf::Sprite* b) { return a->getPosition().y < b->getPosition().y; }); // sort by sprite's y value
batcher.batchSprites(pointers);
```
You, of course, don't need to sort the pointers; this is just added as an example.

## Drawing
Very simple. Just draw as normal:  
`window.draw(batcher);`

# License
This code is from https://github.com/Hapaxia/SfmlSnippets/tree/master/SimpleSpriteBatcher and [provided under the zlib license](https://github.com/Hapaxia/SfmlSnippets/blob/master/SimpleSpriteBatcher/LICENSE.txt).

It is from the GitHub repository [SfmlSnippets](https://github.com/Hapaxia/SfmlSnippets) by [Hapaxia](https://github.com/Hapaxia).

# Example
Here is a full example, showing many sprites in a vector that are set up with different texture rectangles along with random positions, sizes and rotations. The sprites are all rotated by 2 degrees on every frame and the frame-rate therefore affects the speed of their rotation. The sprites are not batched initially but you can toggle the batcher by pressing the SPACE key.

Here is a video showing this exact example being used to demonstrate sprite batching in SFML:  
https://www.youtube.com/watch?v=2P13hhMgeFs
> Note that YouTube's compression struggles with the video but it's still clear in the video how the sprites are affected by the batcher.

Here's the example's code:
```cpp
////////////////////////////////////////////////////////////////
//
// The MIT License (MIT)
//
// Copyright (c) 2023-2025 M.J.Silk
//
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
// SOFTWARE.
//
////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////
//
//
//       ------------
//       INTRODUCTION
//       ------------
//
//   Creates a large vector of sprites.
//   They are (trivially) randomly placed, scaled and rotated.
//   Each frame, all of them are rotated by a set amount. The frame-rate will affect their speed.
//   If the batcher is not used, all of the sprites are drawn separately.
//   If the batcher is used, all of the sprites are batches every frame and then drawn together as one.
//   This is a simple batcher that should always be no slower than drawing them separately but likely to have improvements, usually significant.
//   The batcher can more than double the frame-rate at lower frame-rates (when drawing is the biggest issue)
//
//
//       --------
//       CONTROLS
//       --------
//
//   SPACE			        toggle batcher (starts off)
//   ESC                    quit
// 
// 
//       -------------
//       CUSTOMISATION
//       -------------
//
//   You can (should) change the number of sprites ('n') created (but not too many!) so that they lower your frame-rate using this line: sprites.resize('n', sf::Sprite(texture));
//
//
//        ----
//        NOTE
//        ----
//
//    If the window is too large (1920u, 1080u) for your resolution, you can uncomment the following define line to halve the window size (to 960x540): #define HALVE_WINDOW_SIZE
//    If you'd like to push the window size a little larger (2880, 1620)!, you can uncomment: #define LARGER_WINDOW_SIZE. Note that halving the size affects this value as well.
//    The texture is available in the resources folder, which is in the root folder. You may need to adjust the path.
//    You may also need to adjust the path of the included header ("SimpleSpriteBatcher.hpp") depending on your approach.
//    Remember to test in both debug and release modes for comparisons. The batcher may be less effective in debug mode.
// 
//    This example is for use with SFML 3.
//
//
////////////////////////////////////////////////////////////////



#include <SFML/Graphics.hpp>

#include "../SimpleSpriteBatcher/SimpleSpriteBatcher.hpp"



//#define HALVE_WINDOW_SIZE
//#define LARGER_WINDOW_SIZE



int main()
{
	sf::Vector2u windowSize{ 1920u, 1080u };
#ifdef HALVE_WINDOW_SIZE
	windowSize /= 2u;
#endif // HALVE_WINDOW_SIZE
#ifdef LARGER_WINDOW_SIZE
	windowSize *= 3u;
	windowSize /= 2u;
#endif // LARGER_WINDOW_SIZE



	// texture
	sf::Texture texture;
	if (!texture.loadFromFile("resources/images/16colours(16x16_4x4each)-tex.png"))
		return EXIT_FAILURE;



	// sprites
	std::vector<sf::Sprite> sprites;
	// personal values for showcase: 5k, 50k, 100k, 250k, 500k, 1000k.
	sprites.resize(5000u, sf::Sprite(texture)); // change this to a value that is affects your frame-rate. this will be different on every system. first, try a few thousand. for fast computers/graphics cards, try tens (or even hundreds!) of thousands.
	for (auto& sprite : sprites)
	{
		sprite.setTexture(texture);
		const std::size_t randomTileIndex{ rand() % 16u };
		sprite.setTextureRect({ { (static_cast<int>(randomTileIndex) % 4) * 4, (static_cast<int>(randomTileIndex) / 4) * 4 }, { 4, 4 } });
		const float scale{ ((rand() % 950) + 50) / 100.f };
		sprite.setScale({ scale , scale });
		sprite.setPosition({ static_cast<float>(rand() % windowSize.x), static_cast<float>(rand() % windowSize.y) });
		sprite.setRotation(sf::degrees((rand() % 1000) * 0.36f));
	}



	// batcher (Simple Sprite Batcher)
	SimpleSpriteBatcher batcher;
	batcher.texture = &texture;



	// flag to determine whether to use batcher or not. this can be toggled by pressing SPACE
	bool useBatcher{ false };



	sf::Clock clock; // clock for measuring FPS
	sf::RenderWindow window(sf::VideoMode(windowSize), "");
	while (window.isOpen())
	{
		// update sprites
		for (std::size_t i{ 0u }; i < sprites.size(); ++i)
			sprites[i].rotate(sf::degrees(2.f));

		// batch sprites
		if (useBatcher)
			batcher.batchSprites(sprites);

		// show trivial FPS in window title
		window.setTitle(std::string("BATCHER ") + (useBatcher ? "ON:             " : "OFF:            ") + std::to_string(static_cast<int>(1.f / clock.restart().asSeconds())) + "\tFPS");

		// render
		window.clear();
		if (useBatcher)
			window.draw(batcher);
		else
		{
			for (auto& sprite : sprites)
				window.draw(sprite);
		}
		window.display();

		// events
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
				case sf::Keyboard::Key::Space:
					useBatcher = !useBatcher;
					break;
				}
			}
		}
	}
}
```

[This example](https://github.com/Hapaxia/SfmlSnippets/blob/master/SimpleSpriteBatcher/SimpleSpriteBatcher_example.cpp) is also available on the GitHub repository, along with [the texture used](https://github.com/Hapaxia/SfmlSnippets/blob/master/resources/images/16colours(16x16_4x4each)-tex.png).

The instructions for this example are contained in comments near the top of the example code.

As visible in the code, the example is licensed using the MIT license.


---
**Written by Hapaxia ([Github](http://github.com/hapaxia) | [Mastodon](https://mastodon.world/@hapaxia) | [Twitter](https://twitter.com/Hapaxiation) | [SFML forum](http://en.sfml-dev.org/forums/index.php?action=profile;u=13086))**