This is a wiki for status updates on various parts of the project. I will try to keep this updated.

Android:
* Game is now centered properly. Touch input works as intended.
* Need to create back button to go from Stage Select to Main Menu.

Nyan Pack:
* I have no idea how to get a rainbow gradient on the tunnel. Maybe do [an effect overlay](https://www.shadertoy.com/view/DtVBRh) since I can't do rapid color switching due to every star being the same color.
* The flipping camera effect is too stiff. It needs a flipping motion instead of suddenly switching to upside down.
  * I'm unsure if this is possible in XNA as the iOS version uses a different engine.
* The rotating camera effect may be taking too long. The iOS decompilation is extremely vague about how long this is supposed to take.
* The rainbow overlay effect honestly confuses me. It looks like the camera goes negative then overlays a rainbow gradient, but I did this and it still doesn't look right. Maybe there's a change to the alpha values to make them look dark?
* Clappers and Nyan Letters still need to be implemented. iOS Decomp describes the classes for these, but in vague ARM assembly that spends more time loading from registers than doing actual math.
  * Currently missing some important values for letter placement and velocity.

Popaganda Pack:
* Rewriting the shaders. Two left.

Full Screen/Resolution Change:
* Full screen seems to work.
* Upscaling and downscaling require more testing, but nothing is breaking so far.