**1st iteration**

For the robot we initially tried an implementation where the robot would only turn when it would bump into a wall, this however had a problem where it would only be able to solve up until after the bridge.

![robot.drawio.png](uploads/dba9dc65941c044fa17d69fcb5aa28c8/robot.drawio.png)

**2nd iteration**

We then decided to go for a method where the robot tries to hug the right wall (like how you would classically solve mazes), whenever the distance to the wall is too big, the robot would make a 90 degree turn. In order to deal with the bridge properly we decided to use the color sensor and make it so that the robot ignores walls for a bit when crossing the red tape on the bridge. However the sharp turns seem a bit too much and if the robot doesn't enter the bridge on the right angle it'll still fall off anyways.

![robot.drawio (1).png](uploads/969576ff99b646f037753cf7a852d930/robot.drawio__1_.png)

**3rd iteration**

We then decided on a method where the robot would constantly check for the distance to the wall and make slight adjustments whenever it changes. Not only can the robot smoothly solve the maze, it can also solve mazes with round walls! 

![robot2.drawio__1_](uploads/7700418d73c545149bb865a76b611eb4/robot2.drawio__1_.png)