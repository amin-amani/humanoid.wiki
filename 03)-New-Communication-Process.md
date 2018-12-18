To find the Ethernet name (EN):
~~~
ifconfig
~~~
To change the IP of the Ethernet:
~~~
sudo ifconfig EN IP
~~~
Note: IP should be something like this:
192.168.1.x -> 0<x<255 and x!=10 
192.168.1.10 is the IP of the Robot

To check the communication:
~~~
ping 192.168.1.10
~~~
To start the communication:
~~~
source /home/.../humanoid/surena4/devel/setup.sh
rosrun surena_eth surena_eth
~~~