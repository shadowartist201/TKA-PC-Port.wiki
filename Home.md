This is a wiki for status updates on various parts of the project. I will try to keep this updated.

Android:
* Game isn't centered on screen. This is messing up touch input and causes the activation zones to be somewhere else. Unsure what the root cause is.
* Hiding status bar still leaves an empty spot where the bar used to be, which shifts the game down by 20px. Maybe this can be fixed by redrawing the game after the status bar is hidden?

Nyan Pack:
* I have no idea how to get a rainbow gradient on the tunnel.
* The flipping camera effect is too stiff. It needs a flipping motion instead of suddenly switching to upside down.
  * I'm unsure if this is possible in XNA as the iOS version uses a different engine.
* The rotating camera effect may be taking too long. The iOS decompilation is extremely vague about how long this is supposed to take.
* The rainbow overlay effect honestly confuses me. It looks like the camera goes negative then overlays a rainbow gradient, but I did this and it still doesn't look right. Maybe there's a change to the alpha values to make them look dark?
* Clappers and Nyan Letters still need to be implemented. iOS Decomp describes the classes for these, but in vague ARM assembly that spends more time loading from registers than doing actual math.
  * Currently missing some important values for letter placement and velocity.

Popaganda Pack:
* The effect files can't be saved here. They need to be rewritten but I don't know anything about shaders. Hoping the source code shows up eventually.
  * The .cso (Compiled Shader Object) files could theoretically be decompiled if we had a reference for ps_2_0 DirectX assembly instructions.

Full Screen/Resolution Change:
* Full screen seems to work.
* Upscaling and downscaling require more testing, but nothing is breaking so far.