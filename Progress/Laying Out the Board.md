# Laying Out the Board

The quadcopter is made out of a 4 layer PCB. We decided to put the hardware components on the bottom of the board so that we could have a Geisel library silkscreen design on the top layer.

## The Shape and Design

The shape and design of the quadcopter was inspired by Geisel Library at our university, UC San Diego. Geisel looks like a spaceship ready for liftoff, so we made it take flight. Below is the reference design for board, and we also wanted to add lightning bolts which is also inspired by a picture of Geisel taken during a thunderstorm our first year at university.

![Geisel Reference](../images/GeiselReference.png)
<img src="../images/GeiselLightning.png" width="500" height="375"/>

Below is the board shape and silksreen design. The rectangular bit at the base of Geisel is for the antenna as it must be isolated from any metal in order for communication to be reliable.

![Geisel Design](../images/GeiselDesign.png)

## The Top Layer

The top layer's only electrical components are LED's for decoration. In the history of this course, most people choose to have all electrical components on the top layer, but this would interfere with the silkscreen, so we chose to only have decorative electrical components on top. The top layer was also a GND layer, allowing for any component to be connected to ground while keeping a low resistance. There are also routing traces on this layer for connecting specific electrical components that were impossible to connect in other layers.

![PCB Top Layer](../images/TopLayerBoard.png)

## The Second Layer

The second layer's main focus was the GND layer. Like the top layer and the other two layers, there are a few routing traces between electrical components. You may also notice that the layer is cut into two main components, making an almost C-shape in the layer. This seperates regular GND and BAT_GND. There are some components that need the maximum power, such as the motor drivers, while others need a regulated power supply such as the microcontroller and the IMU. It is important to keep the grounds seperate because they are only ground relative to their respective voltage sources. We do include a gound bridge to establish a common reference while reducing noise.

![PCB Second Layer](../images/GNDLayerBoard.png)

## The Third Layer

The third layer's main focus is VBAT and 3V. You can see that it has the same two main components as the inner GND layer. Again, certain components require full power like high voltage and current, while others need a regulated voltage source. The main challenge in creating two main components what how we were supposed to organize the components such that those that needed 3V and VBAT were seperated. The 10 pin header on the right of the board made this especially difficult because it required both 3V and VBAT to be close together. Due to the length of the 10 pin header, we also needed enough space on either side to not have a pinchout which would result in high resistance, defeating the purpose of a large area fanout. We used an autorouter for the bulk of routing, however, this would sometimes cut off parts of the fanout, requiring us to manually reroute while maintaining electrical design rules. After hours of trial and error and reorganizing, we came up with this shape.

![PCB Third Layer](../images/VBATLayerBoard.png)

## The Bottom Layer

The bottom layer has a fanout for GND. This is where the bulk of the electrical components reside in order to preserve the silkscreen design at the top. As you can see, the antenna is isolated without any metal nearby. 

![PCB Bottom Layer](../images/BottomLayerBoard.png)

## The Next Step

After laying out the board and waiting for the manufacturing, it was time to [assemble the PCB.](https://github.com/UCSD-Quadcopter-Class/quadcopter-jingles/blob/main/Progress/Assembling%20the%20PCB.md)
