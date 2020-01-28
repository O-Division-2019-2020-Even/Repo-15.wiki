### 1. Gathering Pertinent Information:
 Lead-Through Programming:

This method is used to teach Robots to carry out such tasks as paint spraying or Applying adhesive to an irregular surface. The Robot arms using this teaching method are typically ones with wrist motion plus three degrees of freedom and having revolute joints. The Robot is taken through its operating cycle manually and the movements of each axis are logged automatically at frequent intervals. The joint position sensors ( potentiometer or encoded discs ) provide position information as the Robot is moved through its cycle. The positional information is sampled periodically and stored in the computer memory. When played back the end effector appears to follow a continuous path. Moving the limbs of an undriven Robot can impair the free hand movements of the teacher, in order to overcome this problem the programming can be done using a skeleton arm or counter balanced arm just for the teaching process. This method has the advantage of simplicity but requires reprogramming for each new task eg. painting a different component.

Lead Through Programming • lead the robot physically through the required sequence of motions • trajectory and endpoints are recorded, using a sampling routine which records points at 60-80 times a second • when played back results in a smooth continuous motion • large memory requirements

On-Line/Lead Through • Advantage: – Easy – No special programming skills or training • Disadvantages: – not practical for large or heavy robots – High accuracy and straight-line movements are difficult to achieve, as are any other kind of geometrically defined trajectory, such as circular arcs, etc. – difficult to edit out unwanted operator moves – difficult to incorporate external sensor data – Synchronization with other machines or equipment in the work cell is difficult – A large amount of memory is required.

Capabilities and limitations of Lead through methods
During this programming method, the traveling of robots is based on the desired movements, and it is stored in the external controller memory.
 
There are two modes of a control system in this method such as a run mode and teach mode. The program is taught in the teach mode, and it is executed in the run mode.  The lead through programming method can be done by two methods namely: 
•	Powered Lead through Method
•	Manual Lead through Method
 
Powered Lead through Method:
The powered lead through is the common programming method in the industries.
 
A teach pendant is incorporated in this method for controlling the motors available in the joints. It is also used to operate the robot wrist and arm through a sequence of points.
The playback of an operation is done by recording these points. The control of complex geometric moves is difficult to perform in the teach pendant. As a result, this method is good for point to point movements.
Some of the key applications are spot welding, machine loading & unloading, and part transfer process.
Manual Lead through Method:
 
In this method, the robot‘s end effectors desired movements.
Sometimes, it may be difficult to move large robot arm manually. To get rid of it a teach button is implemented in the wrist for special programming.
The manual lead through method is also known as Walk Through method. It is mainly used to perform continuous path movements. This method is best for spray painting and arc welding operations.
 
Limitation:
 
Lead through programming is not readily compatible with modern computer based technology.Robot cannot be used in production, while it is being programmed.
Lead-through is a method of online programming and the simplest of all robot teachings (Rahimi & Karwowski, 1992). With the robot’s servo controls turned off, the operator can simply move the robot arm manually to its desired path. Along this path, significant points can be saved for later use when the robot will travel through the path it has been taught. Another type of lead-through programming is the use of a smaller model of the robot communicating with the real one and its robot controller. This approach is used if the robot does not have a free movement mode by its own, that the servo controls can be turned off. The robot model is identical to the real robot except that it doesn’t have any drives or transmission elements (Rahimi & Karwowski, 1992). Lead-through is a method with low precision but after the robot has been taught its desired path the operator may have editing options to reach higher precision. Rather than having technical skills, lead-through programming promotes skilful workers who have the knowledge to do the job manually with high precision instead, thus does not require workers to have any knowledge in computer programming.
 
Lead through programming projects:

A lead-through robot programming solution with a 6-DOF motion tracking device is presented. The motion tracking device is flexible-linked and can be fixed on the end-effector of a robot to realize lead-through teaching. The programming solution covers data acquiring from the six string sensors of the motion tracking device, data processing, kinematical calculation which converts the sensor signals to the motion tracking device pose, motion planning which generates robot jogging command based on poses of the tracking device and the robot, path recording, smoothing and final robot program generating which takes the recorded path as the input thus a robot can repeat the taught path. A prototype has been built up to verify the programming solution with sound results. With the prototype, different teaching modes can be applied to adapt to different teaching requirements and different application areas.

https://www.sciencedirect.com/science/article/abs/pii/S073658451500126X

https://www.youtube.com/watch?v=EA6pWwNI_wg

Painting using Arduino
*** https://create.arduino.cc/projecthub/H0meMadeGarbage/robot-arm-with-controller-2038df?ref=tag&ref_id=robotics&offset=0 (final)


Stringent Wall plotter :
**** https://create.arduino.cc/projecthub/fredrikstridsman/stringent-the-15-wall-plotter-d965ca?ref=tag&ref_id=robotics&offset=12
*** https://create.arduino.cc/projecthub/me_zain/mini-arduino-cnc-7e4e30?ref=tag&ref_id=robotics&offset=75 (final)
***** https://create.arduino.cc/projecthub/mega-das/arduino-cnc-plotter-drawing-machine-a73ea2?ref=tag&ref_id=robotics&offset=80


Pick and place: https://create.arduino.cc/projecthub/ahmedibrrahim/bluetooth-controlled-pick-and-place-robot-992d06?ref=tag&ref_id=robotics&offset=46

Robotic arm using matlab and Arduino:
https://create.arduino.cc/projecthub/wittkonrad/robotic-arm-arduino-matlab-be8fa6?ref=tag&ref_id=robotics&offset=83
App
Control Arduino Robot Arm with Android App
https://create.arduino.cc/projecthub/slantconcepts/control-arduino-robot-arm-with-android-app-1c0d96?ref=tag&ref_id=robotics&offset=97
20 Arduino Projects with DIY Instructions - 
https://howtomechatronics.com/arduino-projects/
https://www.youtube.com/watch?v=EA6pWwNI_wg






