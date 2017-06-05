# Setup

> Note: Always reset the robot before you run these, use the `deadman` switch

1. Be sure you are connected to the robot. 
2. Open up terminal windows for each of the following: `SSH`, `move_group`, `michael_node.py`, `botLearner.py`, `nav_rviz` and `pyServer`
3. Make sure you have built the latest code by `cd`-ing into the `cse481c`

## Set the Home and Bar_Table markers
1. SSH into the robot (x@astro), cd into the folder, run catkin_build (make sure its all upto date)
2. run `roslaunch barbot michael.launch`
3. For all the following first run `setrobot astro`
4. In a different window `roslaunch applications nav_rviz.launch` 
5. In a third window `rosrun applications botLearner.py` 
6. Ensure the robot knows where he is and then rotate it to find exact Bar and Home locations.
7. The robot should be almost left to center of the table, at a distance of 28" from Home and 25" from the Bar, measuring from the table farend to the robot torso

## Run the main code
1. **Reset the robot using the deadman switch** _**IMPORTANT!!**_
2. cd into `barbot/frontend` and run `pyServer` or the python simplehttpserver
3. For the following steps `setrobot astro`
4. Run `roslaunch fetch_api move_group.launch`
5. In a different window cd into `barbot/nodes` and run `rosrun barbot michael_node.py`

**BARBOT SHOULD BE ALIVE**
