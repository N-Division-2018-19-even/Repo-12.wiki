Welcome to the Gesture-controlled-robotics.

![](https://camo.githubusercontent.com/c2086146bfa394ebd64ece1832b6ed3af6da5612/687474703a2f2f736d617274726f626f74696373696e6469612e636f6d2f696d672f64756d6d6965732f6267352e6a7067)

Introduction.

the robot is usually an electro-mechanical machine that can perform task automatically.Some robots require some degree of guidance which may be done using a remote control or with a computer interference.Robots can be done autonomous semi autonomous or remotely controlled.Robots have evolved so much and are capable of mimicking humans and they seem to have a mind of their own.

An important aspect of a successful robotic system is the human machine interaction.In the early years the only way to communicate with a robot is science and robotics was to program which required extensive hard work.With the development in science and robotics gesture based recognition came into picture.Gesture originated from face to hand.Gesture recognition came into life.Gesture recognition can be considered as a way or a computer to understand human body language.This has minimize the need of the text interfaces and guis.Gesture recognition technologies are much younger in the world of today.At this time there is much active research in the field and little in the way of publicly available implementations. A Gesture Controlled robot is a kind of robot which can be controlled by hand gestures and not the old fashioned way by using buttons. The user just needs to wear a small transmitting device on his hand which includes a sensor which is an accelerometer in our case. Movement of the hand in a specific direction will transmit a command to the robot which will then move in a specific direction. The transmitting device includes a Comparator IC for assigning proper levels to the input voltages from the accelerometer and an Encoder IC which is used to encode the four bit data and then it will be transmitted by an RF Transmitter module. At the receiving end an RF Receiver module will receive the encoded data and decode it by using a decoder IC. This data is then processed by a microcontroller and passed onto a motor driver to rotate the motors in a special configuration to make the robot move in the same direction as that of the hand.

WORKING PRINCIPLE.

Gesture controlled robot works on the principle of accelerometer which records hand movements and sends that data to the comparator which assigns proper voltage levels to the recorded movements. That information is then transferred to an encoder which makes it ready for RF transmission. On the receiving end, the information is received wirelessly via RF, decoded and then passed onto the microcontroller which takes various decisions based on the received information. These decisions are passed to the motor driver IC which triggers the motors in different configurations to make the robot move in a specific direction.

**Excisting Solution for need statement **

1.Manually working.

2.Using rollers.

3.Use of magnets for diffrent type of mechanism.

DIY PROJECTS.

1.MOBILE ROBOTICS.

2.SENSOR BASED ROBOTICS.

3.BLUETOOTH ROBOTICS.

4.VOICE CONTROLLED ROBOTICS.

5.GESTURE BASED ROBOTICS.

Applications of gesture based robotics.

Robots are used in military applications to operate robots

Robots are used in medical applications for the purpose of surgery

Robotics are used in the construction field

Robotics are used in industries to control trolly and lift.

Robotics are used in controlling remotely hand held devices

Robotics are used in medical field providing artificial arm.

Robotics are used in navigation.

Robotics are used in VR (virtual reality)

Components .

ELECTRICAL EQUIPMENTS.

AUDRINO UNO

ACCELEROMETER

COMPARATOR

RF TRANSMITTER.

RF RECEIVER

IR SENSOR

MOTOR DRIVER

MICRO CONTROLLER

GPS MODULE

BLUETOOTH MODULE

SUPER SENSOR

MECHANICAL COMPONENTS.

ROBOTIC CLAW

ACRYLIC SHEETS

TILT BRACKET

NUTS AND BOLTS

RC WHEELS.

MECHANISM OF ELECTRICAL COMPONENTS.

#AUDRINO UNO.


![](https://camo.githubusercontent.com/937e81005763d15232a57b7facb898a3748a80de/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f332f33382f41726475696e6f5f556e6f5f2d5f52332e6a70672f32323070782d41726475696e6f5f556e6f5f2d5f52332e6a7067)


The Arduino UNO is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits.The board has 14 Digital pins, 6 Analog pins, and programmable with the Arduino IDE (Integrated Development Environment) via a type B USB cable. It can be powered by a USB cable or by an external 9 volt battery, though it accepts voltages between 7 and 20 volts. It is also similar to the Arduino Nano and Leonardo. The hardware reference design is distributed under a Creative Commons Attribution Share-Alike 2.5 license and is available on the Arduino website. Layout and production files for some versions of the hardware are also available. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE).The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases.The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform.The ATmega328 on the Arduino Uno comes preprogrammed with a bootloader that allows uploading new code to it without the use of an external hardware programmer. It communicates using the original STK500 protocol. The Uno also differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead, it uses the Atmega16U2 (Atmega8U2 up to version R2) programmed as a USB-to-serial converter.

1.Accelerometer .

![](https://camo.githubusercontent.com/a6384f4c84ec827a18ae673f2874867bd22ad437/68747470733a2f2f7777772e766578726f626f746963732e636f6d2f6d656469612f636174616c6f672f70726f647563742f63616368652f312f696d6167652f39646637386561623333353235643038643665356662386432373133366539352f322f372f3237362d323333322d616e616c6f672d616363656c65726f6d657465725f312e6a7067)

An accelerometer is a device that measures proper acceleration. Proper acceleration, being the acceleration (or rate of change of velocity) of a body in its own instantaneous rest frame, is not the same as coordinate acceleration, being the acceleration in a fixed coordinate system. For example, an accelerometer at rest on the surface of the Earth will measure an acceleration due to Earth's gravity, straight upwards (by definition) of g ≈ 9.81 m/s2. By contrast, accelerometers in free fall (falling toward the center of the Earth at a rate of about 9.81 m/s2) will measure zero. An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. Put another way, at any point in spacetime the equivalence principle guarantees the existence of a local inertial frame, and an accelerometer measures the acceleration relative to that frame. Such accelerations are popularly denoted g-force; i.e., in comparison to standard gravity.

2.Comparator.
![](https://camo.githubusercontent.com/bce3cb451e24029c22f4a71016bc014129cc3f79/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f662f66322f46656e737465726b6f6d70657261746f722e7376672f34303070782d46656e737465726b6f6d70657261746f722e7376672e706e67)


In electronics, a comparator is a device that compares two voltages or currents and outputs a digital signal indicating which is larger. It has two analog input terminals and and one binary digital output . The output is ideally.A dedicated voltage comparator will generally be faster than a general-purpose operational amplifier pressed into service as a comparator. A dedicated voltage comparator may also contain additional features such as an accurate, internal voltage reference, an adjustable hysteresis and a clock gated input.

A dedicated voltage comparator chip such as LM339 is designed to interface with a digital logic interface (to a TTL or a CMOS). The output is a binary state often used to interface real world signals to digital circuitry (see analog to digital converter). If there is a fixed voltage source from, for example, a DC adjustable device in the signal path, a comparator is just the equivalent of a cascade of amplifiers. When the voltages are nearly equal, the output voltage will not fall into one of the logic levels, thus analog signals will enter the digital domain with unpredictable results. To make this range as small as possible, the amplifier cascade is high gain. The circuit consists of mainly Bipolar transistors. For very high frequencies, the input impedance of the stages is low. This reduces the saturation of the slow, large P-N junction bipolar transistors that would otherwise lead to long recovery times. Fast small Schottky diodes, like those found in binary logic designs, improve the performance significantly though the performance still lags that of circuits with amplifiers using analog signals. Slew rate has no meaning for these devices.

3.Rf transmitter module.
![](https://camo.githubusercontent.com/8585811a3046ba0aa9b7be37e6d5bdef70f403f5/68747470733a2f2f726f626f6b6974732e636f2e696e2f626d7a5f63616368652f302f30363538626138613933633438303961323465313161323539613234656337642e696d6167652e31303636783830302e6a7067)


An RF module (radio frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices. In an embedded system it is often desirable to communicate with another device wirelessly. This wireless communication may be accomplished through optical communication or through radio frequency (RF) communication. For many applications the medium of choice is RF since it does not require line of sight. RF communications incorporate a transmitter and a receiver. They are of various types and ranges. Some can transmit up to 500 feet. RF modules are widely used in electronic design owing to the difficulty of designing radio circuitry. Good electronic radio design is notoriously complex because of the sensitivity of radio circuits and the accuracy of components and layouts required to achieve operation on a specific frequency.

An RF transmitter module is a small PCB sub-assembly capable of transmitting a radio wave and modulating that wave to carry data. Transmitter modules are usually implemented alongside a micro controller which will provide data to the module which can be transmitted. RF transmitters are usually subject to regulatory requirements which dictate the maximum allowable transmitter power output, harmonics, and band edge requirements.

4.Micro controller .
![](https://camo.githubusercontent.com/d54659f77c9843489f15ab06cd953676eddcc415/68747470733a2f2f7072656469637461626c6564657369676e732e636f6d2f496e74726f4d43552f53544d33322e6a7067)


A microcontroller (MCU for microcontroller unit, or UC for μ-controller) is a small computer on a single integrated circuit. In modern terminology, it is similar to, but less sophisticated than, a system on a chip (SoC); an SoC may include a microcontroller as one of its components. A microcontroller contains one or more CPUs (processor cores) along with memory and programmable input/output peripherals. Program memory in the form of ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips.

Microcontrollers are used in automatically controlled products and devices, such as automobile engine control systems, implantable medical devices, remote controls, office machines, appliances, power tools, toys and other embedded systems. By reducing the size and cost compared to a design that uses a separate microprocessor, memory, and input/output devices, microcontrollers make it economical to digitally control even more devices and processes. Mixed signal microcontrollers are common, integrating analog components needed to control non-digital electronic systems. In the context of the internet of things, microcontrollers are an economical and popular means of data collection, sensing and actuating the physical world as edge devices.

5.Motor driver.

![](https://camo.githubusercontent.com/42b4bef11942fabcc7863fd8ac4339c55b2c6479/687474703a2f2f66722e686f62627974726f6e6963732e636f2e756b2f696d6167652f63616368652f646174612f706f6c6f6c752f647276383833332d6475616c2d6d6f746f722d6472697665722d353030783530302e6a7067)

A motor controller is a device or group of devices that serves to govern in some predetermined manner the performance of an electric motor.[1] A motor controller might include a manual or automatic means for starting and stopping the motor, selecting forward or reverse rotation, selecting and regulating the speed, regulating or limiting the torque, and protecting against overloads and faults.

6.GPS MODULE.
![](https://camo.githubusercontent.com/522c4e39a542be5bcd3df715776bd2c5473dcd60/68747470733a2f2f7777772e656c656374726f6e696377696e67732e636f6d2f7075626c69632f696d616765732f757365725f696d616765732f696d616765732f53656e736f722532302532362532304d6f64756c65732f4750532532304d6f64756c652f70696e2532306465736372697074696f6e2e6a7067)


A GPS navigation device, GPS receiver, or simply GPS is a device that is capable of receiving information from GPS satellites and then to calculate the device's geographical position. Using suitable software, the device may display the position on a map, and it may offer directions. The Global Positioning System (GPS) is a global navigation satellite system (GNSS) made up of a network of a minimum of 24, but currently 30, satellites placed into orbit by the U.S. Department of Defense.[1]

The GPS was originally developed for use by the United States military, but in the 1980s, the United States government allowed the system to be used for civilian purposes. Though the GPS satellite data is free and works anywhere in the world, the GPS device and the associated software must be bought or rented.

7.IR SENSOR.
![](https://camo.githubusercontent.com/a184f1bc682fe3ba3ef6e0f5cb01b934529dfbe4/68747470733a2f2f696d616765732d6e612e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f36316762664d7844253242724c2e5f53583334325f2e6a7067)


An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor.

8.BLUETOOTH MODULE.
https://camo.githubusercontent.com/ee2aa537f14565da64ca51caab2c3907fc03bd11/68747470733a2f2f352e696d696d672e636f6d2f64617461352f57452f4c432f4d592d31323332393932392f68632d30352d626c7565746f6f74682d6d6f64756c652d627265616b6f75742d353030783530302e6a7067


Bluetooth is a wireless technology standard for exchanging data over short distances using short-wavelength UHF radio waves in the ISM band from 2.400 to 2.485 GHz from fixed and mobile devices, and building personal area networks (PANs). It was originally conceived as a wireless alternative to RS-232 data cables.

Bluetooth is managed by the Bluetooth Special Interest Group (SIG), which has more than 30,000 member companies in the areas of telecommunication, computing, networking, and consumer electronics. The IEEE standardized Bluetooth as IEEE 802.15.1, but no longer maintains the standard. The Bluetooth SIG oversees development of the specification, manages the qualification program, and protects the trademarks.[3] A manufacturer must meet Bluetooth SIG standards to market it as a Bluetooth device.[4] A network of patents apply to the technology, which are licensed to individual qualifying devices.

MECHANISM OF MECHANICAL COMPONENTS.

ROBOTIC CLAW.
![](https://camo.githubusercontent.com/f246e7adeffd4b73ee35f5294334c3e6b5fb034a/687474703a2f2f7777772e686f62627974726f6e6963732e636f2e756b2f696d6167652f63616368652f646174612f737061726b66756e2f726f626f7469635f636c61772d353030783530302e6a7067)


A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.[1][2] The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.

1.Acrylic sheet:
![](https://camo.githubusercontent.com/a464e203b1842c55d2e407263554285f5ce0d387/68747470733a2f2f352e696d696d672e636f6d2f64617461352f52592f51422f4d592d35383134323732342f7472616e73706172656e742d326d6d2d7076632d73686565742d353030783530302e6a7067)


Cast acrylic sheet is a material with unique physical properties and performance characteristics. It weighs half as much as the finest optical glass, yet is equal to it in clarity and is up to 17 times more impact resistant. Cast acrylic sheet is made in over 250 colors, in thicknesses from .030" to 4.25' and can transmit ultraviolet light or filter it out, as required. Aircraft manufacturers use Cast Acrylic sheet in jets and helicopters. Because of its light and energy transmission properties architects find Cast acrylic sheet ideal for skylights, sun screens, fascia panels and dome structures. Expansion and Contraction: Cast acrylic sheet responds to temperature changes by expanding or contracting at a far greater rate than glass Flexibility: Cast acrylic sheet is much more flexible than glass or many other building materials. When using large sheets for windows, it is important that rabbets or channels be deep enough to provide support against high winds.

2.Tilt brackets:
![](https://camo.githubusercontent.com/ec218068a76e51c3d9ae633bfadd2b4ff06dcee4/687474703a2f2f7777772e686f62627974726f6e6963732e636f2e756b2f696d6167652f63616368652f646174612f737061726b66756e2f70616e2d74696c742d627261636b65742d332d353030783530302e6a7067)


The Pan Tilt Bracket from Syrp allows you to create dynamic 2-axis and 3-axis time-lapse and real-time videos with varied combinations of Genie and Genie Minis. Two individual brackets are included: one to mount a Genie Mini in a vertical orientation onto a second Genie Mini (or Genie), and one to mount your camera. Used together, the two brackets allow you to use the base Genie/Genie Mini to control pan axis, with the vertically oriented Genie Mini controlling the tilt axis. For 3-axis movements, use with brackets in conjunction with a slider-mounted Genie.

3.Glove
![](https://camo.githubusercontent.com/c5a0ba1236674fba97899dec1960381477b72a09/687474703a2f2f7777772e6b6579676c6f76652e6e65742f77702d636f6e74656e742f75706c6f6164732f323031302f31302f7375646f676c6f76652e6a7067)


Various sensor technologies are used to capture physical data such as bending of fingers. Often a motion tracker, such as a magnetic tracking device or inertial tracking device, is attached to capture the global position/rotation data of the glove. These movements are then interpreted by the software that accompanies the glove, so any one movement can mean any number of things. Gestures can then be categorized into useful information, such as to recognize sign language or other symbolic functions. Expensive high-end wired gloves can also provide haptic feedback, which is a simulation of the sense of touch. This allows a wired glove to also be used as an output device. Traditionally, wired gloves have only been available at a huge cost, with the finger bend sensors and the tracking device having to be bought separately.

4.NUTS AND BOLTS
![](https://camo.githubusercontent.com/2439cc8326c16007e28bcab3d2b3184c8907ab75/68747470733a2f2f692e65626179696d672e636f6d2f696d616765732f672f704a4141414f5377314a565a3754796f2f732d6c3330302e6a7067)


**SOME OF THE OBSTACLES **

Gesture complexity.

The biggest obstacle described by researchers at Linnaeus University is the sheer complexity of physical gestures; to be effective, their recognition systems need to be able to gather and recognize thousands of tiny data points and interpret complex patterns to “understand” what movement is being attempted. Moreover, this big data-based interpretation needs to happen in real-time—especially for applications like live robotics control, or engagement in a VR-based video game. That demands not only an incredibly intelligent system, but a processor that can operate quickly.

Accessibility.

Gesture recognition systems would likely be developed to accommodate a “standard” human model, such as a “standard” right human hand. How would the system accommodate somebody whose hand was missing, or who is missing a few fingers? What about left-handed people? And people with Parkinson’s disease, or who are unable to operate their hands with precision control?

Applications.

For gestures to be accepted as a mainstream way to interact with robotics and virtual environments, robotics and virtual environments need to be available. Virtual reality (VR) technology has been advancing strongly for the past several years and is poised to take a big step forward in user adoption by 2020, but until those user adoption numbers are reliable, the demand for gestural systems is relatively low. Using hand movements and other physical gestures to control a two-dimensional screen, for example, would be largely ineffective.

Reference links.

https://www.youtube.com/watch?v=rejZmqRrKMc 1

https://www.youtube.com/watch?v=9evF9PnZ3dw 2

diy https://www.instructables.com/id/Gesture-Control-Robot/ 3

diy https://www.skyfilabs.com/workshops/gesture-based-robotics 4

https://www.instructables.com/id/Gesture-Controlled-Robotic-Arm/ 5

https://www.youtube.com/watch?v=iiUXG7elxWE 6

http://www.project-jarvis.com/dting-worlds-first-gesture-controlled-robot/ 7

https://www.youtube.com/watch?v=_-4Qo0dxLqo 8

https://www.youtube.com/watch?v=JKWuiXcfezQ 9

https://www.instructables.com/id/GESTURE-controlled-Arduino-based-Rover/ 10

https://www.youtube.com/watch?v=zGZeEcbcP8A 11

NITIN AND NARESH "GESTURE CONTROLLED ROBOT PPT",URL AVAILABLE (http../seminarproject.com/s/hand-gesture control-robot-ppt

NAVNEET KUMAR,NEERAJ PUROHOIT GESTURE CONTROLLED TANK TOY USER GUIDE URL AVAILABLE (http://www.slideshare.net/neeraj18290/wireless-gesture-controlled-tank-toy-transmitter)

BHOSLE PRASAD S,BUNAGE YOGESH B AND SINDHE SWAPNIL.B.HAND GESTURE CONTROLLED ROBOT URL AVAILABLE(http:/www.enginersgarage.com/contribution/accelerometer-hand-gesture-controlled-robot).

 Pages 1

Find a Page…
Home
Clone this wiki locally

https://github.com/VivekSJ28/Gesture-controlled-robotics.wiki.git
© 2019 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
