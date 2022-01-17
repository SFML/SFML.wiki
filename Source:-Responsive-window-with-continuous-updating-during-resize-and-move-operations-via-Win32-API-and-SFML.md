# The goal
If you want you SFML window and application logic overall to not 'freeze' when you resize or move its window, this topic is for you!

# Code example
Let's get to business. Here is a code example that slightly bigger than a minimal working one to demonstrate how it can be done.

    #include "SFML/Graphics.hpp"

    #define NOMINMAX
    #define WIN32_LEAN_AND_MEAN

    #include <windows.h>
    #include <thread>


    inline namespace Globals
    {
        inline namespace Constants
        {
            static const char* g_pszMainClassName       = "Main window";
            static const char* g_pszContentWndClassName = "Content";
            static const DWORD g_MainWndStyle           = WS_CAPTION | WS_SYSMENU | WS_THICKFRAME;

            static const long g_MinContentWidth     = 500;
            static const long g_MinContentHeight    = 500;
        }

        static HWND     g_hMainWnd = 0;
        static HWND     g_hContentWnd = 0;
        static DWORD    g_idMainThread = 0;
        static DWORD    g_idContentThread = 0;
    }

    inline namespace Windows
    {
        bool CreateMainWindow(HINSTANCE);

        void RunContentWndThread(HINSTANCE);

        void ContentDraw(sf::RenderWindow&);

        inline namespace Handlers
        {
            bool ProcessEvents(sf::RenderWindow&);

            auto CALLBACK MainWndEventProcessor(HWND, UINT, WPARAM, LPARAM) -> LRESULT;
            auto CALLBACK ContentEventProcessor(HWND, UINT, WPARAM, LPARAM) -> LRESULT;
        }
    }


    int APIENTRY WinMain(_In_ HINSTANCE hInst, _In_opt_ HINSTANCE, _In_ PSTR, _In_ int)
    {
        try
        {
            g_idMainThread = GetCurrentThreadId();

            if (!CreateMainWindow(hInst))
                return 1;

            std::thread contentWndThread(RunContentWndThread, hInst);
            contentWndThread.detach();

            MSG message {};
            message.message = static_cast<UINT>(~WM_QUIT);
            // Loop until a WM_QUIT message is received
            while (message.message != WM_QUIT)
            {
                if (PeekMessageA(&message, nullptr, 0, 0, PM_REMOVE))
                {
                    // If a message was waiting in the message queue, process it
                    TranslateMessage(&message);
                    DispatchMessageA(&message);
                }
            }

            // Destroy the main window (all its child controls will be destroyed)
            DestroyWindow(g_hMainWnd);

            // Don't forget to unregister windows classes
            UnregisterClassA(g_pszMainClassName, hInst);
            UnregisterClassA(g_pszContentWndClassName, hInst);
        }
        catch (const std::exception& ex)
        {
            MessageBoxA(nullptr, ex.what(), "Error", MB_ICONERROR | MB_OK);
            exit(1);
        }
        catch (...) { exit(-1); }

        return EXIT_SUCCESS;
    }


    namespace Windows
    {
        bool CreateMainWindow(HINSTANCE hInst)
        {
            WNDCLASS mainWndClass {};
            mainWndClass.lpszClassName  = g_pszMainClassName;
            mainWndClass.lpfnWndProc    = &MainWndEventProcessor;
            mainWndClass.hInstance      = hInst;
            mainWndClass.hbrBackground  = (HBRUSH)GetStockObject(BLACK_BRUSH);

            if (!RegisterClassA(&mainWndClass))
                return false;

            const auto screenResX = GetSystemMetrics(SM_CXSCREEN);
            const auto screenResY = GetSystemMetrics(SM_CYSCREEN);

            // Create the main window in the screen center.
            g_hMainWnd = CreateWindowExA(0UL, g_pszMainClassName, g_pszMainClassName, g_MainWndStyle,
                                         0, 0, g_MinContentWidth, g_MinContentWidth,
                                         nullptr, nullptr, hInst, nullptr);

            //  Adjusting main window size to contain 100% of inner window.
            //  Note: Function 'AdjustWindowRect' calculates client rect size wrong,
            //  that's why it cannot be used instead here (and anywhere else).
            RECT rect;
            GetClientRect(g_hMainWnd, &rect);
            const auto curWndWidth = rect.right - rect.left;
            const auto curWndHeight = rect.bottom - rect.top;
            const auto mainWndWidth  = 2 * g_MinContentWidth - curWndWidth;
            const auto mainWndHeight = 2 * g_MinContentHeight - curWndHeight;
            MoveWindow(g_hMainWnd, screenResX/2 - mainWndWidth/2, screenResY/2 - mainWndHeight/2,
                       mainWndWidth, mainWndHeight, false);
            ShowWindow(g_hMainWnd, SW_SHOW);

            return g_hMainWnd != 0;
        }

        void RunContentWndThread(HINSTANCE hInst)
        {
            WNDCLASS contentWndClass {};
            contentWndClass.lpszClassName  = g_pszContentWndClassName;
            contentWndClass.lpfnWndProc    = &ContentEventProcessor;
            contentWndClass.hbrBackground  = (HBRUSH)GetStockObject(BLACK_BRUSH);

            if (!RegisterClassA(&contentWndClass))
            {
                PostThreadMessageA(g_idMainThread, WM_QUIT, 0, 0);
                return;
            }

            //  Window that owns all client area inside the main window.
            g_hContentWnd = CreateWindowExA(0UL, g_pszContentWndClassName, g_pszContentWndClassName,
                                            WS_CHILD | WS_VISIBLE, 0, 0,
                                            g_MinContentWidth, g_MinContentHeight,
                                            g_hMainWnd, nullptr, hInst, nullptr);

            // Some adjustments for video context settings
            sf::ContextSettings contextSettings;
            contextSettings.depthBits = 24;
            contextSettings.antialiasingLevel = 4;

            sf::RenderWindow window(g_hContentWnd, contextSettings);
            window.setVerticalSyncEnabled(true);
            window.setActive(false);

            //  Start drawing thread. It should not own created RenderWindow.
            std::thread drawingThread(ContentDraw, std::ref(window));

            MSG message {};
            message.message = static_cast<UINT>(~WM_QUIT);
            // Loop until a WM_QUIT message is received
            while (message.message != WM_QUIT)
            {
                if (PeekMessageA(&message, nullptr, 0, 0, PM_REMOVE))
                {
                    // If a message was waiting in the message queue, process it
                    TranslateMessage(&message);
                    DispatchMessageA(&message);
                }
            }

            //  Note: use any sync method here to wait until draw thread is finished.
            //  In this example thread ended because of Esc or 'Close' button pressing.
            drawingThread.join();
            window.close();
        }

        void ContentDraw(sf::RenderWindow& window)
        {
            g_idContentThread = GetCurrentThreadId();

            window.setActive(true);

            sf::Clock clock;
            sf::Time  timePrev = clock.getElapsedTime();

            //  Background area visualization (except 10 pixels).
            sf::RectangleShape bgRectShape;
            bgRectShape.setFillColor({80, 80, 80});

            //  Active game object simulation.
            sf::RectangleShape rectShape;
            rectShape.setSize({200, 200});
            rectShape.setOrigin({100, 100});
            rectShape.setFillColor({100, 180, 100});

            // Game loop
            while (ProcessEvents(window))
            {
                window.clear(sf::Color::Black);

                //  Current time saving and the delta calculation
                const sf::Time& timeNow  = clock.getElapsedTime();
                const sf::Time& timeDiff = timeNow - timePrev;
                timeDiff;

                //  Updating states for game and its objects
                bgRectShape.setSize({window.getSize().x - 10.f, window.getSize().y - 10.f});
                bgRectShape.setOrigin({bgRectShape.getSize().x/2, bgRectShape.getSize().y/2});
                bgRectShape.setPosition(window.getSize().x / 2.f, window.getSize().y / 2.f);

                rectShape.setPosition(window.getSize().x / 2.f, window.getSize().y / 2.f);
                rectShape.rotate(360 * timeDiff.asSeconds() / 5);

                //  Draw everything
                window.draw(bgRectShape);
                window.draw(rectShape);

                //  Update window
                window.display();

                //  Update time
                timePrev = timeNow;
            }

            g_idContentThread = 0;
        }

        namespace Handlers
        {
            bool ProcessEvents(sf::RenderWindow& window)
            {
                sf::Event event;
                while (window.pollEvent(event))
                {
                    switch (event.type)
                    {
                        case sf::Event::Closed:
                            PostQuitMessage(0);
                            return false;

                        case sf::Event::Resized:
                        {
                            sf::FloatRect visibleArea(0.f, 0.f, float(event.size.width), float(event.size.height));
                            window.setView(sf::View(visibleArea));
                        } break;

                        case sf::Event::KeyPressed:
                            switch (event.key.code)
                            {
                                case sf::Keyboard::Escape:
                                    PostQuitMessage(0);
                                    return false;
                            }
                            break;
                    }
                }
                return true;
            }

            auto CALLBACK MainWndEventProcessor(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam) -> LRESULT
            {
                switch (message)
                {
                    case WM_SIZING:
                    case WM_SIZE:
                    {
                        RECT rect;
                        GetClientRect(g_hMainWnd, &rect);
                        const auto width = rect.right - rect.left;
                        const auto height = rect.bottom - rect.top;
                        MoveWindow(g_hContentWnd, 0, 0, width, height, true);
                    } break;

                    case WM_GETMINMAXINFO:
                    {
                        //  Setting up minimal size of the client area
                        auto* pMinMxInfo = reinterpret_cast<LPMINMAXINFO>(lParam);
                        pMinMxInfo->ptMinTrackSize.x = g_MinContentWidth;
                        pMinMxInfo->ptMinTrackSize.y = g_MinContentHeight;
                    } break;

                    case WM_CHAR:
                        //  Send message to 'Content' window
                        SendNotifyMessageA(g_hContentWnd, message, wParam, lParam);
                        switch (wParam)
                        {
                            case VK_ESCAPE:
                                PostQuitMessage(0);
                                break;
                        } break;

                    case WM_KEYDOWN:
                    case WM_KEYUP:
                    case WM_KEYLAST:
                    case WM_MOUSEACTIVATE:
                    case WM_MOUSEHOVER:
                    case WM_MOUSELEAVE:
                    case WM_MOUSELAST:
                        //  Send message to 'Content' window
                        SendNotifyMessageA(g_hContentWnd, message, wParam, lParam);
                        //  Note: mouse messages are not necessary to send,
                        //  'Content' window still can see them by its own.
                        break;

                    case WM_MOVE:
                    case WM_MOVING:
                        break;

                    case WM_CLOSE:
                        //  Send message to 'Content' window
                        SendNotifyMessageA(g_hContentWnd, message, wParam, lParam);
                        PostQuitMessage(0);
                        break;

                    default:
                        return DefWindowProcA(hWnd, message, wParam, lParam);
                }
                return 0;
            }
            auto CALLBACK ContentEventProcessor(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam) -> LRESULT
            {
                switch (message)
                {
                    case WM_CHAR:
                        switch (wParam)
                        {
                            case VK_ESCAPE:
                                PostQuitMessage(0);
                                break;
                        }
                        break;

                    case WM_CLOSE:
                        PostQuitMessage(0);
                        break;

                    default:
                        return DefWindowProcA(hWnd, message, wParam, lParam);
                }
                return 0;
            }
        }
    }

Feel free to copy it and use instead of standard one from tutorials.

# Details
So how it works? Here, as you can see, one main application window with typical style and one child window (placed inside of the parent). Speaking grossly, child window is just all free space inside the main window. Its size can be less or more, but for this the example it will be exactly the same size as client area. Every time when main window size changes we immediately change 'Content' window size respectively.  
Child 'Content' window is passed to sf::RenderWindow object right after creation. Now SFML is responsible for drawing inside of it and can recieve messages from OS **before** they come to our callback function 'ContentEventProcessor', which is not necessary here because all messages would be processed by SFML earlier (but we can't create a window without such callback so just ignore it and let's keep going).  
For both of the windows we have a thread to process messages incoming from OS ('WinMain' thread and manually created 'contentWndThread'). They process messages queues for each thread and for window inside of it (notice that messages not belong to any window if sent for thread).  
The third thread 'drawingThread' doesn't need to process messages because it gets them from SFML (who had already saved them inside of sf::RenderWindow object in 'contentWndThread' thread). Thus we can place all the program logic in one place (function 'ContentDraw' in example).  
Here is no threads synchronization provided for polling/pushing events to SFML operations, but it's not necessary in simplest case.  

# Afterword
That's all, thanks for reading. I wish you a great progress with developing!