## List of contents
1. [move_to](https://github.com/dudekw/rapp-api-elektron/wiki/#move_to)
2. [move_vel](https://github.com/dudekw/rapp-api-elektron/wiki/#move_vel)
3. [move_stop](https://github.com/dudekw/rapp-api-elektron/wiki/#move_stop)
4. [move_joint](https://github.com/dudekw/rapp-api-elektron/wiki/#move_joint)
5. [look_at_point](https://github.com/dudekw/rapp-api-elektron/wiki/#look_at_point)
6. [move_along_path](https://github.com/dudekw/rapp-api-elektron/wiki/#move_along_path)
7. [get_global_pose](https://github.com/dudekw/rapp-api-elektron/wiki/#get_global_pose)
8. [set_global_pose](https://github.com/dudekw/rapp-api-elektron/wiki/#set_global_pose)
9. [get_transform](https://github.com/dudekw/rapp-api-elektron/wiki/#get_transform)
10. [capture_image](https://github.com/dudekw/rapp-api-elektron/wiki/#capture_image)

## Navigation
###move_to:
####Description:
initiate move to specified point given by (x,y,theta) coordinates, with respect to current Elektron coordination frame.

* float x - X coordination of the goal point.
* float y - Y coordination of the goal point.
* float theta - Orientation of Elektron in the goal point.
* bool @return - call status (false - Failed, true - Success)

**This is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
        status = nav.move_to(1, 0, 0);
        return 0;
}
```
###move_vel:
####Description:
initiate move with the specified linear velocities in x axis direction and angular velocity theta.
* float x - velocity along robot X axis.
* float theta - velocity around robot Z axis.
* bool @return - call status (false - Failed, true - Success)

**this is a BLOCKING CALL**.

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
        status = nav.move_vel(1, 0);
        return 0;
}
```
###move_stop:
####Description:
Stop robot movement - movement initiated by move_to, move_vel and move_along_path methods.
* bool @return call status (false - Failed, true - Success)

**this is a BLOCKING CALL.**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
	nav.move_stop();
        
        return 0;
}
```
###move_joint:
####Description:
Move given joints to specified angle.
* std::vector<std::string> joint - joints/chain names that are being requested to move.
* std::vector<float> angle - Destination angle of joints.
* bool @return - call status (false - Failed, true - Success)

**this is a BLOCKING CALL**.

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>
#include <iostream>
#include <unistd.h>

int main() {
        rapp::robot::navigation nav;
	std::vector<std::string> joint_names;
	joint_names.clear();
	std::vector<float> joint_angles;
	joint_angles.clear();
	joint_names.push_back("head_pitch");
	joint_angles.push_back(-1); // turn head in pitch to -1 rad orientation
	joint_names.push_back("head_yaw");
	joint_angles.push_back(1.57); // turn head in yaw to 1.57 rad orientation

	nav.move_joint(joint_names, joint_angles);
	return 0;
}
```
###look_at_point:
####Description:
Move robot to point it's main camera to a given point (x,y,z).
* float x - X coordination of the point in the global frame.
* float y - Y coordination of the point in the global frame.
* float z - Z coordination of the point in the global frame.
* bool @return - call status (false - Failed, true - Success)

**this is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
        status = nav.look_at_point(1,1,1);
        return 0;
}
```
###move_along_path:
####Description:
Move robot along the given path. It moves with standard velocity, untill the end is reached or any obstacle was met.
* std::vector<rapp::object::pose_stamped> poses - vector of poses that specifies the desired path.
* bool @return - call status (false - Failed, true - Success)

**This is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>
#include "rapp/objects/pose_stamped/pose_stamped.hpp"
#include <iostream>
#include <unistd.h>
int main() {
        rapp::robot::navigation nav;
	rapp::object::pose_stamped pose_start;
	rapp::object::pose_stamped pose_mid;
	rapp::object::pose_stamped pose_goal;
	std::vector<rapp::object::pose_stamped> poses_list;
	poses_list.clear();
	// push the start pose for moveAlongPath method
	poses_list.push_back(pose_start);
	// determine mid pose for moveAlongPath method
	pose_mid.header.frame_id = "/map"; 
	pose_mid.pose.position.x = 1;
	pose_mid.pose.position.y = 1;
	poses_list.push_back(pose_mid);
	// determine goal pose for moveAlongPath method
	pose_goal.header.frame_id = "/map"; 
	pose_goal.pose.position.x = 2;
	pose_goal.pose.position.y = 0;
	poses_list.push_back(pose_goal);
	// move robot via combined path
	nav.move_along_path(poses_list);
        return 0;
}
```
###get_global_pose:
####Description:
returns robot pose given in the global frame.
* rapp::object::pose_stamped @return  - current robot pose in the global frame.

**this is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>
#include "rapp/objects/pose_stamped/pose_stamped.hpp"
#include <iostream>
#include <unistd.h>
int main() {
        rapp::robot::navigation nav;
        rapp::object::pose_stamped pose;
        pose = nav.get_global_pose();
        return 0;
}
```
###set_global_pose:
####Description:
sets new robot pose in the global frame. Usually is used to set new robots pose that was estimated by one of global localization methods (e.g. QR-localization).
* rapp::object::pose rapp_pose - pose to set.

**this is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>
#include "rapp/objects/pose/pose.hpp"
#include <iostream>
#include <unistd.h>
int main() {
        rapp::robot::navigation nav;
        rapp::object::pose pose;
        bool status;
        status = nav.set_global_pose(pose);
        return 0;
}
```
###get_transform:
####Description:
returns homogeneous transformation matrix of given chain in the given space.
* std::string chainName - Name of the item. 
     * Could be: any [joint](https://raw.githubusercontent.com/dudekw/elektron/master/wiki/pics/ELEKTRON_frames.png).
* int space - desired space.
     * space: Task frame {ROBOT_FRAME = 0, MAP_FRAME = 1}
* std::vector<std::vector<float>> @return - homogeneous transformation matrix of given item in the given space

**this is a BLOCKING CALL**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>
#include <iostream>
#include <unistd.h>
#include <vector>
int main() {
        rapp::robot::navigation nav;

        std::vector<std::vector<float>>  transform;
        transform = nav.get_transform("rgb_head_1", 0);
        return 0;
}
```

## Vision

###capture_image:
description:
Capture an image frame from the robot’s camera.<br/>

* **camera_id** - ID of the camera to be used <br/>
      * 0 - head rgb camera
      * 1 - bottom kinect rgb camera
      * 2 - top kinect rgb camera
* **camera_resolution** - not imoplemented<br/>
*  **encoding** output image encoding type (e.g. "png", "jpg")<br/>


example Rapp:

```c++
#include <iostream>
#include <rapp/objects/picture/picture.hpp>
#include <rapp-robots-api/vision/vision.hpp>

int main() {
        rapp::robot::vision vis;
        rapp::object::picture::Ptr picture;
        picture = vis.capture_image(0, 0, "png");
        picture->save("test_img.png");
        return 0;
}
```