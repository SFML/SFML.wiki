# Overview

## Discussions
- https://github.com/SFML/SFML/issues/2428
- https://en.sfml-dev.org/forums/index.php?topic=23926.0

# Current Situation
SFML currently uses `DirectInput` as its method of handling joystick events for users on Windows. This is now considered a legacy API, and has issues with supporting certain device types that are common joystick peripherals that users of SFML may like to support. For instance a developer attempting to use `sf::Joystick` to support an Xbox 360 game controller (and subsequent controllers for recent Microsoft Xbox consoles) would find it unusable. This is because when using DirectInput the left and right triggers will behave as a singular button, not as independently (see [here](https://learn.microsoft.com/en-gb/windows/win32/xinput/xinput-and-directinput?redirectedfrom=MSDN#using-the-xbox-controller-with-directinput) for more info). This limitation is fairly substantial and renders supporting a very common game controller on Windows difficult (if not for some, impossible).

To remedy this it is necessary for SFML to consider the various APIs available on Windows and decide on a way to allow `sf::Joystick` to be able to handle this common device type.

# Target Situation

With minimal consuming API changes, allow applications to receive input on both triggers simultaneously for Xbox controllers, bringing them up to the same standard of support available on other operating systems when using SFML.

## Comparison

*1 - Windows Update will push GameInput.dll (dependency), but if not present a redistributable exists to install it on client installations (E.g.: Could be part of the installation process)


|              | DirectInput | XInput | Raw Input | Windows.Gaming.Input | GameInput |
|--------------|-------------|--------|-----------|------------|----------| 
| Availability | Windows 2000 and above | Windows XP and above | Windows 95 and above | Windows 8.1 and above | Windows 10 and above *1 |
| Xbox Triggers | One Axis | Two Axes | One Axis | Two Axes | Two Axes |
| Limitations | One Axis for Xbox Controllers | Only works with Xbox Controllers | Annoying to use, uses the WM_INPUT window message, and only one axis for Xbox controllers. | Only provides values whilst the window is in focus. No background input. | Requires the GDK to develop applications with, the license for GameInput.h precludes redistributing the header or keeping it in source-control. |
| Header | dinput.h | xinput.h | hidpi.h, winuser.h | winrt/Windows.Gaming.Input.h | gameinput.h |
| Header file found in | Windows SDK | Windows SDK | Windows SDK | Windows SDK | Microsoft GDK |
| API Style | NanoCOM | Simple C-API | Windows Messaging and HID | WinRT classes | NanoCOM | 

## SDL Gamepad Database

SDL uses a [community sourced database of gamepad identifiers and default mappings](https://github.com/mdqinc/SDL_GameControllerDB). This allows for the detection of various gamepads and automatic mapping of axis, buttons, etc. which is something that currently needs to be done manually with SFML for each "special" controller.

Existing attempts:

- https://github.com/GuidoBisocoli/SFML_GamepadSupport

### Discussion

RazorSharpFang
```
Turns out the SDL Gamepad GUIDs are actually Vendor-Product-Version squashed and smushed into 128 bytes
So if we can get these parameters out of the APIs we're using for Joystick then we can also utilize the Gamepad Database for better support

I've had some more chats with MSFT folk and I think the way forward is to dual-wield XInput and RawInput with filtering on the devices that are XInput compatible, using RawInput for everything else. 
Here's what I've gotten with RawInput, obtaining all of the readings and the device information out of the gamepad. 
WM_INPUT: Type: 2, Device: 0xc1927, Size: 16, Count: 1, data: 0,  Name:[\\?\HID#VID_045E&PID_02FF&IG_00#8&28df4356&0&0000#{4d1e55b2-f16f-11cf-88cb-001111000030}] GetRawInputDeviceInfoW says buffer size of 940 required. We have 1 buttons and 6 axes I think you have 16 buttons  No buttons are down! HidP_GetValueCaps needs [432] additional bytes i = [0], Value = 31892 i = [1], Value = 34291 i = [2], Value = 30943 i = [3], Value = 33374 i = [4], Value = 32768 i = [5], Value = 0
 
And that name is apparently made up of \\?\PREFIX#IDENTIFIER#INSTANCE#{INTERFACE_GUID}
Identifier apparently has three parts
VendorId 16 bits, Product Id, 16 bits, and an indicator, but I'm not sure about the indicator.
And the Instance-Id just has a bunch of numbers that I have no idea what to do with
If anyone has controllers such as PS3/PS4/PS5/Switch/ThirdParty I would be interested to see what their fully qualified device names are. 
Specifically the one with \\?\HID in front.

With help, we might be able to close the issue about not being able to read the axes independently of the two triggers
```

Lorenzooone
```
If this is Windows, you're not supposed to do it like this. I think? 🤔
The instance ID differentiates between different devices. 

Here is what you do for a generic USB device:

1) You get a class GUID for the driver which handles your product.
2) You call SetupDiGetClassDevs with said GUID.
3) You get all its devices with SetupDiEnumDeviceInterfaces.
4) You get the path by using 2 consecutive calls to SetupDiGetDeviceInterfaceDetail (one for the size, the other for the actual string). It will have all those numbers.
5) You finally get additional info, like the VID and PID of the device, by using a DeviceIoControl call. You shouldn't extract them from the path. That is not guaranteed, from what I've seen. 

Idk if HID/Controller stuff has a different workflow which is easier, but that's how it's done normally.

https://github.com/Lorenzooone/ndev_activator/blob/0863a99fbdaaee9989b084c24eec20933a5bfe50/source/ndev_driver_communications.cpp#L265
```

#### List

Lorenzooone
```
PS4: HID\VID_054C&PID_09CC&MI_03\8&2291C5CE&0&0000 - Class GUID: {745a17a0-74d3-11d0-b6fe-00a0c90f57da}
PS5: HID\VID_054C&PID_0CE6&MI_03\8&199F2F54&0&0000 - Class GUID: {745a17a0-74d3-11d0-b6fe-00a0c90f57da}
Nintendo Switch Pro Controller: HID\VID_057E&PID_2009\7&35C399E5&0&0000 - Class GUID: {745a17a0-74d3-11d0-b6fe-00a0c90f57da}
NSO SNES Controller: HID\VID_057E&PID_2017\7&3B41BD4A&0&0000 - Class GUID: {745a17a0-74d3-11d0-b6fe-00a0c90f57da}
Wii U Pro Controller: HID\VID_0B6A&PID_A132\7&39EF4C49&0&0000 - Class GUID: {745a17a0-74d3-11d0-b6fe-00a0c90f57da}
```

texus
```
Controller                        Class GUID                               Device instance path
Logitech F310 (DirectInput mode)  {745a17a0-74d3-11d0-b6fe-00a0c90f57da}   HID\VID_046D&PID_C216\7&23527D88&1&0000
Logitech F310 (XInput mode)       {d61ca365-5af4-4486-998b-9db4734c6ca3}   USB\VID_046D&PID_C21D\FBC3A028
EasySMX X05 (wired)               {d61ca365-5af4-4486-998b-9db4734c6ca3}   USB\VID_045E&PID_028E\3286969F
EasySMX X05 (wireless, dongle)    {d61ca365-5af4-4486-998b-9db4734c6ca3}   USB\VID_045E&PID_028E\5E60AC8E
Xbox One Controller (wired)       {05f5cfe2-4733-4950-a6bb-07aad01a3a84}   USB\VID_045E&PID_02EA\3032363030323433303636383337
```

