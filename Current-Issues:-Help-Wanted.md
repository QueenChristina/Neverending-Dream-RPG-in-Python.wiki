These are some problems that I am encountering as I try to code the game. Some are quite basic, as I am relatively new to Pygame, but I would be grateful for any kind of input! I appreciate any kind of help! Most of these problems I've done extensive research, but still can't find the answer too.
# Current Problems
_2/18/19_
<br>
1. Pygame's colliderect() not working?
<br>
I've scoured the Stack Overflow for similar threads, but can't find one pertaining to my problem exactly.
Though I've assigned images with .getrect(), when I try to call colliderect(), the function does not work. Testing by placing a print() statement into the conditional statement, it seems that two rectangles (as pertaining to their respective images) are perpetually confirmed to be intersecting, though they are not. By printing the rect.left, right, top, bottom, moreover, it returns the values of 0, width, 0, and height instead of the coordinates of the rectangle, as if the coordinate plane itself starts and ends on the image, instead of on the coordinate plane of the screen.
<br> <br>
<b> Why is this? How can I fix this so that colliderect() works and how do I obtain the coordinate points of the top, left, bottom, and right of the rectangles? </b>
<br>
The sample code (not all of it):
<br>
<br>

<pre id="tmp" style="display: none"> 
def draw_object(path, file, scale, x, y):
      global player_y, player_x
      obj = pygame.image.load (os.path.join (path, file))
      obj_rect = obj.get_rect()
      obj = pygame.transform.scale (obj, (obj_rect.width*scale , obj_rect.height*scale))
      DISPLAY.blit(obj, (x,y))
      player_rect = player.get_rect()
      if player_rect.colliderect(obj_rect):
          do stuff here </pre>


<br><br>
My end goal here to to make an object (image) into an impassible obstacle, so the player does not travel over the image eg. of a rock.

# Past Issues (Solved)
I will be putting past issues that have been solved here so I can see how far I've come (and also for reference)! :3 Hopefully I can see progress.