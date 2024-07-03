This is a wiki for status updates and notes on the iOS decompilation.

Android:
* Game is now centered properly. Touch input works as intended.
* Need to create back button to go from Stage Select to Main Menu.

OpenGL:
* Shaders don't behave properly in OpenGL.

Nyan Pack:
* I have no idea how to get a rainbow gradient on the tunnel. Maybe do [an effect overlay](https://www.shadertoy.com/view/DlBfDh) since I can't do rapid color switching due to every star being the same color.
* The flipping camera effect is too stiff. It needs a flipping motion instead of suddenly switching to upside down.
  * I'm unsure if this is possible in XNA as the iOS version uses a different engine.
* The rotating camera effect may be taking too long. The iOS decompilation is extremely vague about how long this is supposed to take.
* The rainbow overlay effect honestly confuses me. It looks like the camera goes negative then overlays a rainbow gradient, but I did this and it still doesn't look right. Maybe there's a change to the alpha values to make them look dark?

Popaganda Pack:
* Shaders rewritten. May need some slight tweaking.

Main Game:
* Full screen seems to work.
* Upscaling and downscaling require more testing, but nothing is breaking so far.
* Save system needs to be implemented.