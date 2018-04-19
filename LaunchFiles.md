# Launch Files

## sample.launch

In the sample program the HSR grasps the space on the right regardless of the task.  
After that the robot moves to the back, opens the gripper, and the task ends.


```
$ roslaunch interactive_cleanup sample.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- interactive_cleanup_sample

You can change port numbers by modifying the launch file.

	
## teleop_key.launch

Participants can control and move the robot with a keyboard by starting this tool instead of the robot controller.

```
$ roslaunch interactive_cleanup teleop_key.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- teleop_key_interactive_cleanup

You can change port numbers by modifying the launch file.

### How to Operate

The operational controls for this program are as follows:

<table>
<tr><th></th>                  <th> Key </th><th> Description </th></tr>
<tr><td rowspan=3>Move</td>    <td> Arrow Keys </td><td> Move HSR </td></tr>
<tr>                           <td> s </td><td> Stop HSR </td></tr>
<tr>                           <td> q/z </td><td> Increase/Decrease Moving Speed </td></tr>
<tr><td rowspan=8>Move Arm</td><td> y </td><td> Move Arm Up </td></tr>
<tr>                           <td> h </td><td> Stop Arm </td></tr>
<tr>                           <td> n </td><td> Move Arm Down </td></tr>
<tr>                           <td> a </td><td> Rotate Arm - Vertical </td></tr>
<tr>                           <td> b </td><td> Rotate Arm - Upward </td></tr>
<tr>                           <td> c </td><td> Rotate Arm - Horizontal </td></tr>
<tr>                           <td> d </td><td> Rotate Arm - Downward </td></tr>
<tr>                           <td> g </td><td> Grasp/Open hand </td></tr>
<tr><td rowspan=5>Message</td> <td> 0 </td><td> Send Message "I_am_ready" </td></tr>
<tr>                           <td> 1 </td><td> Send Message "Object_grasped" </td></tr>
<tr>                           <td> 2 </td><td> Send Message "Task_finished" </td></tr>
<tr>                           <td> 6 </td><td> Send Message "Is_this_correct?" </td></tr>
<tr>                           <td> 9 </td><td> Send Message "Give_up" </td></tr>
</table>


## teleop_key_with_rviz.launch

Start teleop_key_with_rviz.launch to boot other programs such as rviz simultaneously.

```
$ roslaunch interactive_cleanup teleop_key_with_rviz.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- teleop_key_interactive_cleanup
- rviz

You can change port numbers by modifying the launch file.

