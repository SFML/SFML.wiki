Displaying a custom with imGui can be a bit tricky, as there needs to be created a texture out of raw image data and an OpenGL handle needs to be assigned back to the ImFontAtlas.

So let's get into it!

```c++
#include <SFML/Graphics.hpp>

#include "imgui\imgui.h"
#include "imgui\imgui-SFML.h"

int main()
{
	sf::RenderWindow window(sf::VideoMode(512, 512), "imGui with custom Font!");

	ImGui::SFML::Init(window);
	//Lets get rid of the ini file
	ImGui::GetIO().IniFilename = nullptr;

	//Add the fonts (remember to fill in the correct path of your font
	ImGui::GetIO().Fonts->AddFontFromFileTTF("data/fonts/kenney space.ttf", 18);

	//Here we need to copy the pixels of the ImFontAtlas to a texture and assign the handle to the ImFontAtlas
	//--------------------------------------
	unsigned char* pixels;
	int width;
	int height;
	sf::Texture fontTexture;

	ImGuiIO& io = ImGui::GetIO();

	io.Fonts->Build();
	io.Fonts->GetTexDataAsRGBA32(&pixels, &width, &height);

	fontTexture.create(width, height);
	fontTexture.update(pixels);

	io.Fonts->SetTexID(reinterpret_cast<ImTextureID>(fontTexture.getNativeHandle()));
	//--------------------------------------

	sf::Clock clock;
	
	while (window.isOpen())
	{
		sf::Event event;
		while (window.pollEvent(event))
		{
			ImGui::SFML::ProcessEvent(event);

			if (event.type == sf::Event::Closed)
				window.close();
		}

		ImGui::SFML::Update(window, clock.restart());

		//As the default font is also loaded we need to push the newly loaded one.
		ImGui::PushFont(ImGui::GetIO().Fonts->Fonts[1]);
		ImGui::Begin("Hello, world!");
		ImGui::Button("Look at this pretty button");
		ImGui::End();
		ImGui::PopFont();

		window.clear();

		ImGui::SFML::Render(window);

		window.display();
	}

	ImGui::SFML::Shutdown();

	return 0;
}
```