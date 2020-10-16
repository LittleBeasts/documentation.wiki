Movement class should manage the possibilities, where a character can move and handle all animations regarding the character model

```python
class Movement:
  def __init__ (self, aDirection, aAnimation, speed, aPosition, aSize):
    self.direction = aDirection #[up,down,left,right,stand]
    loadSprites(aAnimation)
    self.speed = speed
    self.position = aPosition #[x,y]
    self.size = aSize #[width,height]

  def loadSprites(self, aAnimation) # perhaps load from a folder
    for i in range(len(aAnimation)):
      for j in range(len(aAnimation[i])):
        self.animation[i][j] = pygame.image.load(aAnimation[i][j]) #load sprites into array for animation

  def move(self, aDirection)
    #key input sets aDirection
    if aDirection[0]: #top
      self.direction = [1,0,0,0,0]
      self.position[1] -= self.speed
      self.stepsUp += 1
    if aDirection[1]: #down
      self.direction = [0,1,0,0,0]
      self.position[1] += self.speed
      self.stepsDown += 1
    if aDirection[2]: #left
      self.direction = [0,0,1,0,0]
      self.position[0] -= self.speed
      self.stepsLeft += 1
    if aDirection[3]: #right
      self.direction = [0,0,0,1,0]
      self.position[0] += self.speed
      self.stepsRight += 1  

  def resetSteps(self):
    self.stepsUp = 0
    self.stepsDown = 0
    self.stepsLeft = 0
    self.stepsRigth = 0
    self.stand= 0

  def stand(self):
    self.direction = [0,0,0,0,1]
    self.resetSteps()

  def draw(self): #method is called in the draw loop
#reset counter for drawloop
    if self.stepsUp == 60:
      self.stepsUp = 0
    if self.stepsDown == 60:
      self.stepsDown = 0
    if self.stepsLeft == 60:
      self.stepsLeft = 0
    if self.stepsRight == 60:
      self.stepsRight = 0
    if self.stand== 60:
      self.stand= 0

#animations for each direction
    if self.dircetion[0]:
      screen.blit(aAnimation[0][self.stepsUp]//5], (self.position[0],self.position[1])
    if self.dircetion[1]:
      screen.blit(aAnimation[1][self.stepsDown]//5], (self.position[0],self.position[1])
    if self.dircetion[2]:
      screen.blit(aAnimation[2][self.stepsLeft]//5], (self.position[0],self.position[1])
    if self.dircetion[3]:
      screen.blit(aAnimation[3][self.stepsRight]//5], (self.position[0],self.position[1])
    if self.dircetion[4]:
      screen.blit(aAnimation[4][self.stand]//5], (self.position[0],self.position[1])

```