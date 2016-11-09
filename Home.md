Purpose of the Wiki is the collection of relevant information for the project.
Please check the wiki on a regular basis.

Feel free to add any information which might be important.
-------------------------------------------------------------------------------------------------------------------------

##HapRing: A Wearable Haptic Device for 3D Interaction

Hapring is a haptic device that provides touch feedback in spatial interactive applications. Hapring comprises the design and creation of a finger-worn device, avoiding cables by using a low-energy wireless technology. A vibrational element is managed and controlled by embedded software to provide haptic feedback at different frequencies according to signals received from the computer.
The embedded software running on the Hapring is managed and controlled by an RF51822 SoC(System on Chip), it has a 32-bit ARM Cortex, supporting Bluetooth for low power wireless application. It has power connectors, I/O ports used to connect joystick with command button and Linear Resonant Actuator. It also has a rechargeable battery.
The commands are transmitted through UDP port.
The Hapring was manufactured using the 3D printing to make a comfortable and reliable device.
The latency measurement is done by sending vibration signal through UDP port and measuring the time, which was 23ms and this latency is acceptable for common interactive tasks.
The Hapring can be integrated with Stereoscopic multi-touch tabletops, head mounted device and Leap Motion. 

##Quaternions
Quaternions represent orientations and rotations of objects in three dimensions. Quanternions are simple and avoid the problem of gimbal lock. When used to represent rotation is called *rotation quaternions* and which is used for representing orientation is called *orientation quaternions*.
Quternions give a simple way to encode the axis-angle representation in four numbers.
A Euclidean vector such as (2, 3, 4) or (ax, ay, az) can be rewritten as 2 i + 3 j + 4 k or ax i + ay j + az k, where i, j, k are unit vectors representing the three Cartesian axes. A rotation through an angle of θ around the axis defined by a unit vector
u =(ux+uy+uz)
can be represented by a quaternion.
q=cos(theta/2)+(ux+uy+uz)sin(theta/2)





