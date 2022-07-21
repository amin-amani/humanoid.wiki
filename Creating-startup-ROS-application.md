assume we have created robot_startup package


change cmake file like below:
```
 catkin_install_python(PROGRAMS
   src/counter.py
   DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
 )

```
create launch file inside the package in robot_startup/launch folder

```
<launch>
    <param name="/counter_publisher_rate" type="int" value="5" />
    <node name="counter_publisher" pkg="robot_startup" type="counter.py" output="screen"/>
</launch>
```
```
#!/usr/bin/env python

import rospy
from std_msgs.msg import Int64

if __name__ == "__main__":
    rospy.init_node("counter_publisher")

    rate = 6# rospy.get_param("/counter_publisher_rate")
    counter = 0
    pub = rospy.Publisher("counter", Int64, queue_size=1)
    rate = rospy.Rate(rate)
    rospy.loginfo("Starting publishing...")

    while not rospy.is_shutdown():
        pub.publish(counter)
        counter += 1
        rate.sleep()
```
use catkin make to compile package and then use below command:

```
rosrun robot_upstart install robot_startup/launch/robot.launch --job surena_robot_ros --symlink
```
to uninstall startup demon: 
```
rosrun robot_upstart uninstall surena_robot_ros
```
after each change cycle we should kill ros launch and ros master in linux monitor process list, then start it again.