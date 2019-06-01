# Arduino PathFinder

The Arduino PathFinder is the c++ class providing all functionalities required from the SmartCar.

It combines a HeadingCar, the two Odometers on the car, the Bluetooth sensor and a UV sensor into a vehicle keeping track of its own position, current status (rotating, moving forward, stopped, etc.) and the path the server expects it to follow at any moment. 
After initialisation, the pathfinder stays in contact with the server, receiving commands via bluetooth and updating the server of its current position. Every time the update-function is called, the PathFinder makes a decision as to what its next actions are and executes the necessary steps fully autonomously.

We are happy to announce that our PathFinder brings ride sharing to the next level using the driverless vehicle of the future. Our prototype solves the following difficult tasks:

## Functional Requirements
* The PathFinder should connect to the server
* The PathFinder should receive paths from the server (list of points)
* The PathFinder should send its current position to the server
* The PathFinder should follow the current path
* The PathFinder should avoid collisions
## Non-Functional Requirements
* The PathFinder should use bluetooth to connect to the server
* The PathFinder should have a stable connection to the server 
* The PathFinder should do everything in a non-blocking manner doing all its tasks in parallel
* The PathFinder should have a latency of less than 5ms

Referenced in [Real World Execution of Our Service!](https://github.com/DIT112-V19/group-04/milestone/6)