Andrew Lang presents this awesome(not really) rewrite of coe's vision system!

## Why?
* The old vision system had many little points of friction. For example, every time you wanted to access the robot's current position, you would have to writ ```RobotState.getRobotState().getLatestPose2d()``` which is annoying af. The new one has shorter names and static methods to make things a little easier. ```RobotState.getPose()```. Cool! I also switched from a WPILib subsystem to just a blank class because why not

* Cleaning up the code. Coe, I'm sorry to say this, but the old vision system was wack as heck. I couldn't find anything. I split things up a little bit (Vision filters are now in their own little file). 