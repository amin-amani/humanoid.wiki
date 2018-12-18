To find the Ethernet name (enp3s0):
~~~
ifconfig
~~~
To change the IP of the Ethernet:
~~~
sudo ifconfig enp3s0 IP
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