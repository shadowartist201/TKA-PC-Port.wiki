This is what I managed to translate from the assembly. Previous cases would suggest there's also a Letter class to go along with LetterManager, but I don't see one listed.

ClapperManager Class
```
void ClapperManager init()
{
  private Clapper[] clappers_ = new Clapper[2];
  
  clappers_[0] = new Clapper();
  clappers_[1] = new Clapper();
  
  clappers_[0].setPosition_(1280*0.3125, 720*0.5); //these were originally variable according to display resolution
  clappers_[1].setPosition_(1280*0.6875, 720*0.5); //we can use static values now
}

void ClapperManager update(float dt)
{
  if (this.visible)
  {
    clapper[0].update(dt);
    clapper[1].update(dt);
  }
}

void ClapperManager turnOn()
{
  this.visible = true;
  clapper[0].reset();
  clapper[1].reset();
}

void ClapperManager turnOff()
{
  this.visible = false;
}
```

Clapper Class
```
void Clapper init()
{
  base.SetAnimation(new Rectangle(0,0,170,247), 6, frameTime_);
  v2.setScale(0.5);
  
  frameTimes_[5] = {0.54588, 0.08, 0.08, 0.08, 0.08, 0.54588};
  numFrames_ = 6;
  currFrame_ = 0;
}

void Clapper update(float dt)
{
  base.Update(dt); //uses AnimatedSpriteA to animate
}

void Clapper reset()
{
  frameTime_ = 0;
  numFrames_ = 0;
  this.setTextureRect(0,0,170,247);
}
```

LetterManager Class
```
void LetterManager init()
{
	bool isVisible;
	
        private Rectangle[] letterRects_ = new Rectangle[40];
	
	for (int i = 0; i < 20; i++) { //20x lowercase n
		letterRects_[i] = new Rectangle(0, 0, 32.0, 50.0);
	}
	
	for (int i = 0; i < 10; i++ { //10x lowercase y
		letterRects_[20 + i] = new Rectangle(32.0, 0, 32.0, 50.0);
	}
	
	for (int i = 0; i < 10; i++) { //10x lowercase a
		letterRects_[30 + i] = new Rectangle(64.0, 0, 32.0, 50.0);
	}
	
	private Vector2[] letterPositions_ = new Vector2[40];
	
	for (int i = 0; i < 40; i++) {
		letterPositions_[i] = new Vector2(x,y); //randomized positions
	}
	
	private Vector2[] letterVelocities_ = new Vector2[40];
	
	for (int i = 0; i < 40; i++) {
		letterVelocities_[i] = new Vector2(x,y); //i think the velocities are the same for each letter
	}
}

void LetterManager update(float dt)
{
	if (isVisible) {
		for int i = 0; i < 40; ++i) 
		{
		  x = letterPositions_[i].X + (letterVelocities_[i].X * dt); //this only updates the position based on linear velocity
		  y = letterPositions_[i].Y + (letterVelocities_[i].Y * dt);
		  letterPositions_[i] = new Vector2(x,y);
		}
	}
}

void LetterManager turnOn()
{
  isVisible = true;
}

void LetterManager turnOff()
{
  isVisible = false;
}
```