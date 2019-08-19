gazebo error memo

SUMMARY
========

PARAMETERS
 * /blue_bot/aruco_marker_publisher/use_camera_info: False
 * /blue_bot/robot_description: <?xml version="1....
 * /blue_bot/send_id_to_judge/judge_url: http://127.0.0.1:...
 * /blue_bot/send_id_to_judge/player_name: blue_bot
 * /blue_bot/send_id_to_judge/side: b
 * /red_bot/aruco_marker_publisher/use_camera_info: False
 * /red_bot/robot_description: <?xml version="1....
 * /red_bot/send_id_to_judge/judge_url: http://127.0.0.1:...
 * /red_bot/send_id_to_judge/player_name: red_bot
 * /red_bot/send_id_to_judge/side: r
 * /rosdistro: kinetic
 * /rosversion: 1.12.14
 * /use_sim_time: True

NODES
  /blue_bot/
    aruco_marker_publisher (aruco_ros/marker_publisher)
    send_id_to_judge (burger_war/sendIdToJudge.py)
    spawn_urdf (gazebo_ros/spawn_model)
  /red_bot/
    aruco_marker_publisher (aruco_ros/marker_publisher)
    send_id_to_judge (burger_war/sendIdToJudge.py)
    spawn_urdf (gazebo_ros/spawn_model)
  /
    gazebo (gazebo_ros/gzserver)
    gazebo_gui (gazebo_ros/gzclient)

ROS_MASTER_URI=http://localhost:11311

process[gazebo-1]: started with pid [13696]
process[gazebo_gui-2]: started with pid [13701]
process[blue_bot/spawn_urdf-3]: started with pid [13706]
process[blue_bot/aruco_marker_publisher-4]: started with pid [13707]
process[blue_bot/send_id_to_judge-5]: started with pid [13708]
process[red_bot/spawn_urdf-6]: started with pid [13709]
process[red_bot/aruco_marker_publisher-7]: started with pid [13710]
process[red_bot/send_id_to_judge-8]: started with pid [13711]
/usr/local/lib/python2.7/dist-packages/requests/__init__.py:83: RequestsDependencyWarning: Old version of cryptography ([1, 2, 3]) may cause slowdown.
  warnings.warn(warning, RequestsDependencyWarning)
/usr/local/lib/python2.7/dist-packages/requests/__init__.py:83: RequestsDependencyWarning: Old version of cryptography ([1, 2, 3]) may cause slowdown.
  warnings.warn(warning, RequestsDependencyWarning)
Send 0000 as init code To http://127.0.0.1:5000/submits
<Response [200]>
Send 0000 as init code To http://127.0.0.1:5000/submits
<Response [200]>
[ INFO] [1566222710.759609830]: Finished loading Gazebo ROS API Plugin.
[ INFO] [1566222710.760108475]: waitForService: Service [/gazebo/set_physics_properties] has not been advertised, waiting...
[ INFO] [1566222710.878206037]: Finished loading Gazebo ROS API Plugin.
[ INFO] [1566222710.878632161]: waitForService: Service [/gazebo/set_physics_properties] has not been advertised, waiting...
Killed
[gazebo_gui-2] process has died [pid 13701, exit code 137, cmd /opt/ros/kinetic/lib/gazebo_ros/gzclient __name:=gazebo_gui __log:=/home/first/.ros/log/6f1c7792-c285-11e9-bca1-fbb7c1c61faa/gazebo_gui-2.log].
log file: /home/first/.ros/log/6f1c7792-c285-11e9-bca1-fbb7c1c61faa/gazebo_gui-2*.log
Error [parser.cc:581] Unable to find uri[model://my_ground_plane]
Error [parser.cc:581] Unable to find uri[model://center_box]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://corner_box]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://corner_box]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://corner_box]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://corner_box]
Error [parser.cc:581] Unable to find uri[model://plate]
Error [parser.cc:581] Unable to find uri[model://plate]
[ INFO] [1566222923.974663279, 0.022000000]: waitForService: Service [/gazebo/set_physics_properties] is now available.
[ INFO] [1566222924.031066785, 0.072000000]: Physics dynamic reconfigure ready.
[ INFO] [1566222924.604547118, 0.291000000]: Camera Plugin: Using the 'robotNamespace' param: '/blue_bot/'
[ INFO] [1566222924.607816399, 0.291000000]: Camera Plugin (ns = /blue_bot/)  <tf_prefix_>, set to "/blue_bot"
[ WARN] [1566222924.607851521, 0.291000000]: dynamic reconfigure is not enabled for this image topic [image_raw] becuase <cameraName> is not specified
[ INFO] [1566222924.905542304, 0.291000000]: Laser Plugin: Using the 'robotNamespace' param: '/blue_bot/'
[ INFO] [1566222924.905634860, 0.291000000]: Starting Laser Plugin (ns = /blue_bot/)
[ INFO] [1566222924.907069905, 0.291000000]: Laser Plugin (ns = /blue_bot/)  <tf_prefix_>, set to "/blue_bot"
[ INFO] [1566222924.986191506, 0.291000000]: Starting plugin DiffDrive(ns = /blue_bot//)
[ INFO] [1566222924.986272642, 0.291000000]: DiffDrive(ns = /blue_bot//): <rosDebugLevel> = na
[ INFO] [1566222924.987126123, 0.291000000]: DiffDrive(ns = /blue_bot//): <tf_prefix> = /blue_bot
[ INFO] [1566222924.988365542, 0.291000000]: DiffDrive(ns = /blue_bot//): Advertise joint_states
[ INFO] [1566222924.989097843, 0.291000000]: DiffDrive(ns = /blue_bot//): Try to subscribe to cmd_vel
[ INFO] [1566222924.991741598, 0.291000000]: DiffDrive(ns = /blue_bot//): Subscribe to cmd_vel
[ INFO] [1566222924.992350635, 0.291000000]: DiffDrive(ns = /blue_bot//): Advertise odom on odom 
[blue_bot/spawn_urdf-3] process has finished cleanly
log file: /home/first/.ros/log/6f1c7792-c285-11e9-bca1-fbb7c1c61faa/blue_bot-spawn_urdf-3*.log
[ INFO] [1566222925.431967441, 0.493000000]: Camera Plugin: Using the 'robotNamespace' param: '/red_bot/'
[ INFO] [1566222925.434440941, 0.493000000]: Camera Plugin (ns = /red_bot/)  <tf_prefix_>, set to "/red_bot"
[ WARN] [1566222925.434558833, 0.493000000]: dynamic reconfigure is not enabled for this image topic [image_raw] becuase <cameraName> is not specified
[red_bot/spawn_urdf-6] process has finished cleanly
log file: /home/first/.ros/log/6f1c7792-c285-11e9-bca1-fbb7c1c61faa/red_bot-spawn_urdf-6*.log
[ INFO] [1566222926.092391222, 0.493000000]: Laser Plugin: Using the 'robotNamespace' param: '/red_bot/'
[ INFO] [1566222926.092449408, 0.493000000]: Starting Laser Plugin (ns = /red_bot/)
[ INFO] [1566222926.093492411, 0.493000000]: Laser Plugin (ns = /red_bot/)  <tf_prefix_>, set to "/red_bot"
[ INFO] [1566222926.139601230, 0.493000000]: Starting plugin DiffDrive(ns = /red_bot//)
[ INFO] [1566222926.139653071, 0.493000000]: DiffDrive(ns = /red_bot//): <rosDebugLevel> = na
[ INFO] [1566222926.140412126, 0.493000000]: DiffDrive(ns = /red_bot//): <tf_prefix> = /red_bot
[ INFO] [1566222926.141129816, 0.493000000]: DiffDrive(ns = /red_bot//): Advertise joint_states
[ INFO] [1566222926.141198576, 0.493000000]: DiffDrive(ns = /red_bot//): Try to subscribe to cmd_vel
[ INFO] [1566222926.143900771, 0.493000000]: DiffDrive(ns = /red_bot//): Subscribe to cmd_vel
[ INFO] [1566222926.144456820, 0.493000000]: DiffDrive(ns = /red_bot//): Advertise odom on odom 
