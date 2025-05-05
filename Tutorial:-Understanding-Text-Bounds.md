
# Understanding Text Bounds

## tl:dr;
When getting the bounds of a text, you should not just use its size but also its position, whether it be the global bounds or local bounds.

## What are Bounds?
The bounds of something is an axis-aligned rectangle that contains all of its content. It (usually) touches the edge of the content contained within.

> First, we need to be sure we are certain that we understand how rectangles are defined in SFML: a position and a size. The position is its top-left corner and its size is the difference between the bottom-right corner and the top-left corner.

> Note that a "rectangle" here is just this; it is not a drawable shape. So, a rectangle in SFML is defined by `sf::Rect` and a rectangle "shape" is defined by `sf::RectangleShape`.

Local bounds are the bounds of the shape defined locally (around the origin) and global bounds are the bounds of the shape after transformations (where it is actually displayed).

### Shape Examples
The local bounds of a rectangle shape are _quite_ simple:
The size is the same as the shape's size and the position is the origin negated.

So, a rectangle shape of size 10x10 - with its origin at its center (5,5) - has local bounds of:
- size = 10x10
- position = (-5,-5)

Its global bounds, however are affected by transformations. e.g. position are added to the local position, scale multiplies the size.

> Rotations, though, are more complicated. They affect both the (global) size and position. This is not the place for this explanation.

And, a circle's shape with radius of 5 - with its origin at its center (5,5), or (radius, radius) - has local bounds of:
- size = 10x10 (2*radius x 2*radius)
- position = (-5, -5) or (-radius, -radius)

Similarly to the rectangle shape, the global bounds are affected by transformations in the same way.

> Although rotations could be considered pointless for a circle's shape, it can actually affect its shape, depending on its vertex count. e.g. if it's only 3 points, it's a triangle and rotating that would affect its global bounds. In addition, rotating a circle can be required for adjusting a texture.

## Text Bounds
The bounds of a text, however, is not as simple as a shape.

Its size is quite simple: it's simply the size of the text drawn (either in local or global systems).

> In the local "system", the size is simply the rendered size of the text, using the rendered font character size.
> In the global "system", the size would be this size multiplied by its scale.

> Note: the global size can be affected by its rotation as with shapes.

**Its position, however, can confuse many and is the sole reason for this tutorial!**

Assuming an origin of (0, 0), then "normally", when a shape is drawn locally, it "starts" at (0, 0). e.g. a rectangle shape has its top-left corner at (0, 0).

However, with text, the visible text can be offset from that origin. Therefore, its (local) position is almost never (0, 0).

> The reason for this is to allow text to keep a consistent "baseline" and this "space above" allows characters that are larger to be added to the string without affecting the overall position of the text, all the way up to the tallest possible character in the font.

The local position is the position that the text "starts" locally.

This means that if you want to place the top-left corner of the text at a specific co-ordinate, you need to take into account this offset. There are two easy ways to do this: offset that value (the local position) from the destination position or set the text's origin to match its position.

### Examples
To show how this works in practice, here is an image of some text in SFML:  
![Text Bounds Image](https://i.imgur.com/l6871Px.png)

> At the end of this tutorial is a larger version of this image (scaled an additional 200%)

The green crosses are the actual positions given to the text, the blue horizontal line is a "baseline" and the red outlines represent the bounds given by that text.

Most of the texts reach its "x" green line (the vertical one). In fact, the only one that doesn't is the fifth one and that is because it contains a space at the beginning of  the text.

You can probably also notice that none of the texts reach their "y" green lines (the horizontal ones). This is the often confusing part.

This "gap" is "allocated" for the character in the font that might reach it, whether you use it in the string or not. This is a good thing; if not then if you had that character at the end of your string and then deleted it, it would change the effective y position of the rest of the text.

In fact, the reason there are multiple texts in the above image - even though they are the same string with the end characters removed each time - is to show that when you remove the tallest character, the rest of the characters are still at their same vertical position. This is shown by the baseline, which, here, is to represent that fact of them being level. Most often, text should be aligned by its baseline and this is preserved in this way. You can also note that whether the "lowercase p" is present, this also does not affect the vertical position.

This shows that text is more useable this way but it also means that the bounds of the text can "move around". Because of this, we need to adjust for the text local bound's offset.

> The local bound's offset is the position given by getLocalBounds(). Visually, you can see that that is the difference between the top-left corner of the red rectangle and the green cross.

So, if you want the exact bounds of the text as shown, you must use not only the size but the position as well.

As mentioned above, there are two simple ways to "fix" this if you want the position the top-left corner of the actual text to the given position.
1) Offset the text's position by the local bound's position:
```cpp
sf::Text text{};
// set up text
const sf::Vector2f targetPosition{ 100.f, 100.f };
text.getLocalBounds().position };
text.setPosition(targetPosition - text.getLocalBounds().position);
```
2) Set the text's origin to do this automatically for you:
```cpp
sf::Text text{};
// set up text
text.setOrigin(text.getLocalBounds().position);
const sf::Vector2f targetPosition{ 100.f, 100.f };
text.setPosition(targetPosition);
```

Both methods have their advantages.

Method 1 allows you set the origin to something different, which you may need to do if you need to rotate around a different point.

Method 2 has the advantage that you don't need to get the local bounds every time you set its position (if you are animating, you may be changing its position without changing its string). The only thing you need to do is update the origin each time you change the string.

> You can also set this offset (using either method) in advance to the highest character that you use (for certain) and then leave it to keep the baseline steady.
> To do this, simply set the text string to contain the highest character that it can ever contain in your code, perform the above method and then you can set the string to whatever you like.

## Conclusion
We now know that bounds is not just the size of an object (whether that be a shape or text) but is a rectangle that contains it. This rectangle can be a position other than (0, 0) so we need to use the position given by the bounds as well.

## Larger Image
Here is a larger version of the above image (it is zoomed another 200%):  
![Large Text Bounds Image](https://i.imgur.com/xjyxTim.png)
