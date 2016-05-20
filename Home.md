## Navigation
###moveTo:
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
        status = nav.moveTo(1, 0, 0);
        return 0;
}
```
###moveVel:
####Description:
initiate move with the specified linear velocities in x axis direction and angular velocity theta.
* float x - velocity along robot X axis.
* float theta - velocity around robot Z axis.
* bool @return - call status (false - Failed, true - Success)
**this is NOT a BLOCKING CALL**.

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
        status = nav.moveVel(1, 0);
        return 0;
}
```
###moveStop:
####Description:
Stop robot movement - movement initiated by moveTo, moveVel and moveAlongPath methods.
* bool @return call status (false - Failed, true - Success)

**this is NOT a BLOCKING CALL.**

####Example Rapp:

```c++
#include <rapp-robots-api/navigation/navigation.hpp>

int main() {
        rapp::robot::navigation nav;
        bool status;
	sleep(5);
	nav.moveStop();
        
        return 0;
}
```
###moveJoint:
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

	nav.moveJoint(joint_names, joint_angles);
	return 0;
}
```
###lookAtPoint:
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
        status = nav.lookAtPoint(1,1,1);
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