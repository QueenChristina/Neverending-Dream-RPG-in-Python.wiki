<b> <u> 4/12/19: </u> </b>
<br>
&emsp; Streamlined movement to allow for BOTH looped and one-time-animation movements to points with just one function. Points can now also be moved IN SUCCESSION with just ONE LINE. Each directional movement also corresponds to a certain corresponding animation ex. if the object is moving right, the walk sequence for it moving right plays. This will be useful for enemy animations later on and automated pathways.
I'm very proud of how easy it will be to implement these animations (JUST ONE LINE!), though the base-code itself still can be cleaned up and be more efficient, which I will try to do in the future.
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%204-11-19%20Movement.gif" width="600" title="2-26-19">
</p>


<b> <u> 4/10/19: </u> </b>
<br>
&emsp; Made movement for sprites, which can be animated too. Different kinds of movement include specifying a point the sprite moves to (multiple points can be designated in succession), moving forever in one direction, and moving back and forth forever. Difficulties included being able to make a sprite move in one direction to a point, and then moving to another point ONLY when previous point has been done with. This was hard as Pygame works with a game loop, so one function in the loop would be called continuously. Very happy I was able to make this work, and now I can just call self.moveto((x,y)) for a sprite to move to a point ONLY when it has finished moving to previous points with just ONE LINE. This will be helpful is I have to animate a scene and sprite move onscreen, with minimal coding of the actual movement.
I can also just play through an animation once (will be helpful for a cool logo at the beginning or an animated scene), though Python is a bit too slow for my taste when handling the frame rate of displaying very large sized pictures.
<p align="center">
<pre id="tmp" style="display: none">
class Sprite(pygame.sprite.Sprite):
    def __init__(self, images, size, pos, dx, dy, run_once):
        pygame.sprite.Sprite.__init__(self)
        self.index = 0
        self.run_once = run_once
        self.done = False
        self.images = images
        self.size = size
        self.x = 0
        self.y = 0
        self.dx = dx
        self.dy = dy
        self.posx = pos[0]
        self.posy = pos[1]
        self.donex = False
        self.doney = True
        self.movecounter = 0
    def moveto(self, newlocations, order):
        if self.movecounter == order or self.movecounter == (order + 0.5):
            print ('moving')
            if (self.posx + self.x) >= (newlocations[0] - abs(self.dx)) and (self.posx + self.x) <= (newlocations[0] + abs(self.dx)):
                if self.donex == False:
                    self.movecounter += 0.5
                    self.donex = True
            elif (self.posx + self.x) <= newlocations[0]:
                self.x += self.dx
                self.donex = False
                if self.dx < 0:
                    self.dx *= -1
            elif (self.posx + self.x) >= newlocations[0]:
                self.x += self.dx
                self.donex = False
                if self.dx > 0:
                    self.dx *= -1
            if (self.posy + self.y) >= (newlocations[1] - abs(self.dy)) and (self.posy + self.y) <= (newlocations[1] + abs(self.dy)):
                if self.doney == False:
                    self.movecounter += 0.5
                    self.doney = True
            elif (self.posy + self.y) <= newlocations[1]:
                self.y += self.dy
                self.doney = False
                if self.dy < 0:
                    self.dy *= -1
            elif (self.posy + self.y) >= newlocations[1]:
                self.y += self.dy
                self.doney = False
                if self.dy > 0:
                    self.dy *= -1
            return self.x, self.y
        else:
            pass
    def backforth(self, lowlimx, highlimx, lowlimy, highlimy):
        print (objCalendar.x)
        if self.dx < 0 and self.x < lowlimx:
                self.dx *= -1
        elif self.dx > 0 and self.x > highlimx:
                self.x = highlimx
                self.dx *= -1
        if self.dy < 0 and self.y < lowlimy:
                self.dy *= -1
        elif self.dy > 0 and self.y > highlimy:
                self.y = highlimy
                self.dy *= -1
        self.x += self.dx
        self.y += self.dy
        return self.x, self.y
    def animate(self):
        global currentframe
        if self.done == True:
            pass
        else:
            currentframe+= 1
            if currentframe >= animationframe:
                currentframe = 0
                if self.run_once == True and self.index >= (len(self.images)-1):
                    self.done = True
                self.index =(self.index + 1)% len(self.images)
    def update(self):
        self.animate()
        image = self.images[self.index]
        image = pygame.transform.scale(image, self.size)
        DISPLAY.blit(image, (self.posx + self.x, self.posy + self.y))
...
while True:
...
    objCalendar.moveto((500, 300), 0)
    objCalendar.moveto((300, 80), 1)
    objCalendar.moveto((500, 300), 2)
</pre>
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%204-11-19%20Movement.gif" width="600" title="2-26-19">
</p>

<b> <u> 3/14/19: </u> </b>
<br>
&emsp; Created a _class_ for inanimate objects, which each have a text box that pops up (with the animated text) when the player is near the object and pressing either the space key or clicking the mouse. Player can interact with bed, food bowls, fridge, and calendar, each with a unique description.
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%203-14-19.gif" width="600" title="2-26-19">
</p>

<b> <u> 3/3/19: </u> </b>
<br>
&emsp; Rendered font animation (one character at a time)with for loop only once by space key or mouse down, and set different frames to be shown of player depending on last direction. Planning to optimize this code more later on.
<br>
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%203-3-19.gif" width="600" title="2-26-19">
</p>

<pre id="tmp" style="display: none"> 
def message(text):
    global currentframe, text_finished
    small_font = pygame.font.Font("PixelFont.ttf", 35)
    text_surface = small_font.render(text, False, (255, 255, 255))
    text_box = pygame.image.load('Text Box.png')
    text_box = pygame.transform.scale(text_box, (DISPLAY_X-10, int(DISPLAY_Y/3)))
    DISPLAY.blit(text_box, (0, int(2*DISPLAY_Y/3)))
    print_text = ''
    start_time = pygame.time.get_ticks()
    if text_finished == False:
        for i in text:
                print_text += i
                text_surface = small_font.render(print_text, False, (255, 255, 255))
                DISPLAY.blit(text_surface, (int(DISPLAY_X/18), int(2.2*DISPLAY_Y/3)))
                text_rect = text_surface.get_rect()
                pygame.display.update()
                pygame.time.wait(10)
                if print_text == text:
                    text_finished = True
    elif text_finished == True:
        text_surface = small_font.render(text, False, (255, 255, 255))
        DISPLAY.blit(text_surface, (int(DISPLAY_X/18), int(2.2*DISPLAY_Y/3)))        
        pass
</pre>
<br> <br>

<b> <u> 2/26/19: </u> </b>
<br>
&emsp; Created my own font and rendered font to screen in text box once space key is pressed.
<br>
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%202-26-19.jpg" width="600" title="2-26-19">
</p>
<br> <br>

<b> <u> 2/22/19: </u> </b>
<br>
&emsp; Created functions that defined obstacles that are impassable to the player, which can be used to draw multiple obstacles in one scene. Done so that I can add as many obstacles as I want in one room with just one line.
<br>
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Obstacles%20Demo.gif" width="600"  title="2-22-19">
</p>
<br> <br>

<b> <u> 2/16/19: </u> </b>
<br>
&emsp; Made player walking animation for front, back, and side, which runs with the arrow or WASD keys. Boundaries have been set so that the player can’t walk off the map. Drawings of objects in room such as calendar, fridge, and cat bowls have been made. Sound such as footsteps plays when player moves and clock ticking background music is set to loop. <br>
&emsp; Next: objects into obstacles, interactable objects with text boxes, and camera movement.
<br> &emsp; For now, my <b> goal </b> is to finish making a trash RPG to learn all about Pygame focusing on functionality rather than art or story. After that, I will remake the RPG while focusing on art, aesthetics, and story.
<br>
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%202-16-19.JPG" width="600" title="2-16-19">
</p>
<br> <br>

<b> <u> 2/11/19: </u> </b>
<br>
&emsp; Made sprite move with 8 directions and have footstep sounds as well as walking animation play when moving. Background sound loops forever. The Pygame RPG journey begins!
<br>
<p align="center">
  <img src="https://github.com/QueenChristina/Neverending-Dream-RPG-in-Python/blob/master/Pictures/Progress%202-11-19.JPG" width="600" title="2-11-19">
</p>
<br> <br>

&emsp; New updates coming soon! Let me know if you're interested.