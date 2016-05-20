## Navigation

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