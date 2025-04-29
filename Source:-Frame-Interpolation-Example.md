With the use of frame interpolation, even when we are updating our game logic a mere 10 times per second, we can make our entities appear to move as smoothly as our hardware will let us.

    #include <SFML/Graphics.hpp>
    #include <iostream>

    static const sf::Time TimePerFrame = sf::seconds(1.f / 10.f);

    int main() 
    {
        sf::RenderWindow window(sf::VideoMode(1200, 100), "Frame Interpolation");

        sf::Clock Clock;
        sf::Time TimeSinceLastUpdate = sf::Time::Zero;

        unsigned int FrameCount = 1;
        unsigned int UpdateCount = 1;

        sf::CircleShape circle(10.f);

        sf::Vector2f PreviousPosition = circle.getPosition();
        sf::Vector2f CurrentPosition = circle.getPosition();

        while (window.isOpen()) 
        {
            std::cout << "* Frame No: " << FrameCount++ << std::endl;

            sf::Event event;

            while (window.pollEvent(event)) 
            {
                if (event.type == sf::Event::Closed) { window.close(); }
            }

            sf::Time ElapsedTime = Clock.restart();
            TimeSinceLastUpdate += ElapsedTime;

            while (TimeSinceLastUpdate >= TimePerFrame) 
            {
                TimeSinceLastUpdate -= TimePerFrame;

                // Logic update:
                PreviousPosition = CurrentPosition;

                if (CurrentPosition.x < 1000.f) 
                {
                    std::cout << "+ Update No: " << UpdateCount++ << std::endl;
                    CurrentPosition += sf::Vector2f(5.f, 0.f);
                    std::cout << "Logic update has determined new destination: " << CurrentPosition.x << ", " << CurrentPosition.y << std::endl;
                }

                else { window.close(); }
            }

            // Interpolate position based on the time since last update
            float alpha = TimeSinceLastUpdate.asSeconds() / TimePerFrame.asSeconds();
            sf::Vector2f InterpolatedPosition = PreviousPosition + (CurrentPosition - PreviousPosition) * alpha;

            circle.setPosition(InterpolatedPosition);

            std::cout << "InterpolatedPosition = " << InterpolatedPosition.x << ", " << InterpolatedPosition.y << std::endl;

            window.clear();
            window.draw(circle);
            window.display();

            std::cout << std::endl;
        }

        return 0;
    }