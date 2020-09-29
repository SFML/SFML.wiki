# SFML Logo Text Using Splines

## Introduction
This is a free function that will prepare a vector of (disconnected) splines to form the text of the SFML logo.

## What It Does
It creates the control points of the splines starting at a specified position with a specified size.
It can automatically set the thickness required for the splines based on its size.
It can also automatically set the height based on the width (ignoring the height given in the specified size) to use a standard proportional size.
It also returns the height used.

It takes a vector of splines - one for each disconnected spline/polyline - and modifies it to form the text.

It's worth noting that the actual size would be larger due to the size being of the control points and the thickness is added to the size. The final size would be size.x+thickness x size.y+thickness.

## Requirements
This code - the free function and the example code - uses C++11 features.

Note that this function uses [Spline](https://github.com/Hapaxia/SelbaWard/wiki/Spline) (part of the [Selba Ward](https://github.com/Hapaxia/SelbaWard/wiki) collection of SFML drawables) to create the splines but it can be modified to use any polyline drawables.

## Function
```c++
float initSplines(std::vector<sw::Spline>& splines, const sf::Vector2f position, sf::Vector2f size, const bool autoHeight = false, const bool autoThickness = true)
{
	// ensure splines vector is as required
	splines.resize(5u);

	// set up splines
	for (auto& spline : splines)
	{
		if (spline.getVertexCount() > 0u)
			spline.removeVertices(0u);
		spline.setThickCornerType(sw::Spline::ThickCornerType::Round);
		spline.setThickStartCapType(sw::Spline::ThickCapType::Round);
		spline.setThickEndCapType(sw::Spline::ThickCapType::Round);
		spline.setBezierInterpolation(false);
	}
	splines[0].setBezierInterpolation(true);
	splines[2].setThickStartCapType(sw::Spline::ThickCapType::None);
	if (splines[0].getInterpolationSteps() < 1u)
		splines[0].setInterpolationSteps(1u);

	// prepare spline references for clarity
	sw::Spline& s{ splines[0] };
	sw::Spline& f{ splines[1] };
	sw::Spline& fBar{ splines[2] };
	sw::Spline& m{ splines[3] };
	sw::Spline& l{ splines[4] };

	// sizes
	if (autoHeight)
		size.y = size.x / 4.5f;
	if (autoThickness)
	{
		for (auto& spline : splines)
			spline.setThickness(size.y * 0.25f);
	}
	const float sCurve{ size.y * 0.25f };
	const float sBez{ sCurve * 0.525f };

	// vertical positions
	const float top{ position.y };
	const float bottom{ position.y + size.y };
	const float left{ position.x };
	const float right{ position.x + size.x };
	const float centerY{ position.y + size.y / 2.f };

	// horizontal positions
	const float sShortRight{ position.x + size.x * 0.177f };
	const float sRight{ position.x + size.x * 0.189f };
	const float fLeft{ position.x + size.x * 0.267f };
	const float fBarRight{ position.x + size.x * 0.396f };
	const float fRight{ position.x + size.x * 0.425f };
	const float mLeft{ position.x + size.x * 0.506f };
	const float mRight{ position.x + size.x * 0.75f };
	const float lLeft{ position.x + size.x * 0.839f };
	const float mCenterX{ (mLeft + mRight) / 2.f };
	const float mCenterY{ position.y + size.y * 0.56f };

	// S
	s.addVertex({ sShortRight, top });
	s.addVertex({ left + sCurve, top });
	s.addVertex({ left, top + sCurve });
	s.addVertex({ left + sCurve, centerY });
	s.addVertex({ sRight - sCurve, centerY });
	s.addVertex({ sRight, centerY + sCurve });
	s.addVertex({ sRight - sCurve, bottom });
	s.addVertex({ left , bottom });
	s.setFrontHandle(1u, { -sBez, 0.f });
	s.setBackHandle(2u, { 0.f, -sBez });
	s.setFrontHandle(2u, { 0.f, sBez });
	s.setBackHandle(3u, { -sBez, 0.f });
	s.setFrontHandle(4u, { sBez, 0.f });
	s.setBackHandle(5u, { 0.f, -sBez });
	s.setFrontHandle(5u, { 0.f, sBez });
	s.setBackHandle(6u, { sBez, 0.f });

	// F 
	f.addVertex({ fRight, top });
	f.addVertex({ fLeft, top });
	f.addVertex({ fLeft, bottom });

	// F horizontal bar
	fBar.addVertex({ fLeft + f.getThickness() / 2.f, centerY });
	fBar.addVertex({ fBarRight, centerY });

	// M
	m.addVertex({ mLeft, bottom });
	m.addVertex({ mLeft, top });
	m.addVertex({ mCenterX, mCenterY });
	m.addVertex({ mRight, top });
	m.addVertex({ mRight, bottom });

	// L
	l.addVertex({ lLeft, top });
	l.addVertex({ lLeft, bottom });
	l.addVertex({ right, bottom });

	// update all
	for (auto& spline : splines)
		spline.update();

	return size.y;
}
```

## Example Code
This example will create the splines and customise them how we want them.
It will also create a "frame" - a background rectangle with a thick outline - to show exactly where the boundaries of the final text are.
Note that it also adds anti-aliasing to the window so that it shows nice and smooth!

Apart from that set-up, and calling our free function, there is only a simple window loop that draws our frame and text and allows it to close.

```c++
#include <SFML/Graphics.hpp>
#include <SelbaWard.hpp>

// include the free function here, either by copying directly or by including it from a separate file

int main()
{
	std::vector<sw::Spline> splines(5u);
	for (auto& spline : splines)
	{
		spline.setColor(sf::Color::White);
		spline.setRoundedThickStartCapInterpolationLevel(10u);
		spline.setRoundedThickEndCapInterpolationLevel(10u);
		spline.setRoundedThickCornerInterpolationLevel(10u);
	}
	splines[0].setInterpolationSteps(10u);

	constexpr float width{ 600.f };
	const sf::Vector2f position{ 100.f, 233.f };
	const float height{ initSplines(splines, position, { width, 0.f }, true, true) }; // this is the call to our free function (auto height and thickness)
	const float thickness{ splines[0].getThickness() };

	sf::RectangleShape frame;
	frame.setSize({ width + thickness, height + thickness });
	frame.setFillColor(sf::Color(0u, 48u, 0u));
	frame.setOutlineColor(sf::Color(0u, 96u, 0u));
	frame.setOutlineThickness(10.f);
	frame.setPosition(position - sf::Vector2f(thickness, thickness) / 2.f);

	sf::ContextSettings contextSettings;
	contextSettings.antialiasingLevel = 16u;
	sf::RenderWindow window(sf::VideoMode(800u, 600u), "SFML logo using Selba Ward's Spline", sf::Style::Default, contextSettings);

	while (window.isOpen())
	{
		sf::Event event;
		while (window.pollEvent(event))
		{
			if (event.type == sf::Event::Closed)
				window.close();
		}
		window.clear();
		window.draw(frame);
		for (auto& spline : splines)
			window.draw(spline);
		window.display();
	}
}

```
This example displays:  
![example](https://i.imgur.com/LolKS7B.png)

**Written by Hapaxia ([Github](http://github.com/hapaxia) | [SFML forum](http://en.sfml-dev.org/forums/index.php?action=profile;u=13086))**