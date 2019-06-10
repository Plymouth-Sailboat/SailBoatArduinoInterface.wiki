The Arduino code is structured in such a way to be as generic as possible. Such that adding features or sensors are easy to do. We won't explain about polymorphism and Oriented-Object architecture here, but the global concept of the code inside the Arduino.

# Software Architecture

![SW-Archi](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/SWArch-Arduino.svg)

The architecture is quite simple : 
The main code revolves around the class Sailboat. You can see this class as the hardware container of all the components of the boat.

There are 3 interfaces : Actuator, Sensor and Controller. Each of these interfaces are self-explanatory but we will explain them in detail. 

## Sailboat Class
The Sailboat object contains all the sensors and actuators attached to it. It updates them and acts on them. It is also a container to a controller. Only one controller can be set a time on the sailboat so that there are no confusion in control schemes.

This class is a _Singleton_ so that it can be accessed easily by whatever scripts inside the arduino and ensures that only one class has control over its components.

This object can then give access to all it's component with which the controllers can act upon.

It has 3 main methods : 
```cpp
//The arguments of the methods are ignored here for simplification
void init();
void update();
void control();
```

* The `init()` method initialize all the components of the Sailboat i.e. handling the ROS node, setting up the members.
* The `update()` method updates all the sensors at their particular rate.
* The `control()` method calls the control method from the Controller it was set to.

A `config.hpp` is also given with the Sailboat class which defines all the hardware pin configuration and I2C addresses that the Arduino uses.

## Sensor Interface
The abstract Sensor Class is the interface to which the sensors have to derive. It asks to implement the `init()` and the `UpdateMeasurements()` methods. Basically, if you need to add a sensor to the boat, you only need to implement the `UpdateMeasurements()` method which should contain the code to acquire the data from the sensor.

## Actuator Interface
The abstract Actuator Class is the interface to which the actuators have to derive. It asks to implement the `init()` and the `applyCommand()` methods. The `applyCommand()` will be called by the controllers to set the motors (rudder or sail) to a particular angle.

## Controller Interface
The abstract Controller class is the interface to which the controllers have to derive. It asks to implement the `init()` and the `control()` methods. It is inside these classes that the low-level controls are done. See [Arduino Modes](/Plymouth-Sailboat/SailBoatArduinoInterface/wiki/Arduino-Mode) for a list of controllers to choose from in the arduino.

# Arduino Folder Structure
The libraries folder contain all the objects the sailboat uses except the controllers.

The controllers are given directly with the `.ino` file as they are the highest-level code accessible to the arduino.