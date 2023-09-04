Tunnel is comprised of TunnelParticles that make up the top/bottom lines and the shapes in the middle. These particles are drawn individually in TunnelParticles.Draw()

```
Tunnel Draw(SpriteBatch spriteBatch) {
    TunnelEffects.Draw(spriteBatch);
}

TunnelEffects Draw(SpriteBatch spriteBatch) {
    foreach (TunnelParticle tunnelParticle in array) { //top/botton lines
        tunnelParticle.Draw(spriteBatch);
    }
    for (int j = 0; j < this.activeParticles2_; j++) { //middle shapes
        this.particles2_[j].Draw(spriteBatch);
    }
}

TunnelParticle Draw(SpriteBatch spriteBatch) {
    spriteBatch.Draw(Global.tunnelStar, position_, null, new Color(Global.tunnelColor, 0.75f), 0f, origin_, scale_, SpriteEffects.None, 0f);
}
```

Because there is only one Draw() function for everything, there is also only one color. In order to get the Nyan Pack rainbow effect, we would need to update the color of each particle according to the X value. Maybe we could do this in TunnelEffects.Draw() since it iterates through all particles.

To dynamically change the hue, we could use the code from Equalizer.Update() using 1080 as hueRate_

```
hue_ += 1080f * dt;
if (hue_ < 0f) {
    hue_ = 0f;
    1080f = 0f - 1080f;
}
if (hue_ > 360f) {
    hue_ = 360f;
    1080f = 0f - 1080f;
}
```

Edit: Making each star a different color also makes the colors change too fast, meaning you can't see the gradient. Attempts to add delays causes the entire game to shudder.