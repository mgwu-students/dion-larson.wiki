**Objective**

Collide the main character with balls whose color is not same as main character. The color of the main character will change each time it collides. The balls are moving from top to bottom at certain speed. Colliding with wrong balls will reduce life and colliding with right balls will add points.

**Gameplay Mechanics**

The world contains the main character and different colored balls. The main character can move sideways only. The balls will be moving from top to bottom of screen. The player has to move the main character such that it avoids the balls of color same as the color of main character and collide with balls of different color. The color of the main character will change to the ball color with which it collides.
Different Levels will have variations in speed and number of balls.

**Level Design**

Initial levels will have the balls moving slowly and there will be fewer balls coming. As the levels progress the reaction time for player will reduce. Additionally there will be some special balls in higher levels. These special balls will either blow up all wrong balls in one go or change the color of few balls. These special balls will again be of two types - good and bad. And hence it will either help player or make it more difficult.

**Technical**

Scenes

* Main Menu
* Gameplay
* Level Select (levels will be unlocked only if the user clears previous)

Controls/Input

* Touch based controls
* Slide left/right to move left/right the main character

Classes/CCBs

* Scenes
* Main Menu
* Level Select
* Gameplay
* Nodes/Sprites
* Entity (abstract superclass)
* MainCharacter
* WorldObject (abstract superclass)
* Ball

**MVP Milestones**

Week 1 (2/17 - 2/24/2015)

* Design the board
* Implement Moving Balls
* Design Main Character
* Main Character movement

Week 2 (2/24 - 3/3/2015) - finishing a playable build

* Implement Collision
* Points and Life Part

Week 3 (3/3 - 3/10/2015)

* Finish and polish basic implementation
* Level design
* Design and Implement Special Balls

Week 4 (3/10 - 3/17/2015) 

* Adding Sound and other graphic to make it more attractive
* Testing

Week 5 (3/17 - 3/24/2015)

* Level select scene
* Determine what other polish is needed

Week 6 (3/24 - 3/31/2015) - finishing the polish

* Screenshots
* Write game description for App store