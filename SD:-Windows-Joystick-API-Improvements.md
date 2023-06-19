# Overview

## Discussions
- https://github.com/SFML/SFML/issues/2428
- https://en.sfml-dev.org/forums/index.php?topic=23926.0

# Current Situation

For Xbox Controllers on Windows, the sf::joystick does not recognize the two analog triggers as separate input devices, considering them as a single axis - holding down both will send the application the same signal as neither being held down at all. This would be especially problematic for games such as racing titles where variable braking whilst accelerating is a valid input scenario. 

# Target Situation

With minimal consuming API changes, allow applications to receive input on both triggers simultaneously for Xbox controllers. 

## Comparison

|              | DirectInput | XInput | Raw Input | Windows.Gaming.Input | Game Input |
|--------------|-------------|--------|-----------|------------|----------| 
| Availability | Windows 2000 and above | Windows XP and above | Windows 95 and above |            | |
| ...          |             |        |           |            |   |
|              |             |        |           |            |   |