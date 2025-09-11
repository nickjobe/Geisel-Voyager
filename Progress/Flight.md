# Flight

Once we assembled the board and the firmware was debugged, it was time for flight.

## Fine Tuning

Because of the fast nature of a 10 week course, we developed the firmware and designed the board in parallel. We tested the firmware on a test board that would be transfered over to our own PCB. The problem is that since they are different boards, with different weights and weight distributions, the PID coefficient values did not match one to one. We ended up assembling two functioning boards, one for each partner, and even the PID coefficient values for those boards were different. So, we had to try to make the test board as stable as possible. There were a lot of variables we also had to keep in mind. The battery charge affected the motor output, the motors themselves had different outputs. There were two different types of propellers, so we had to choose one type and stick to it. If a propeller was even slightly damaged, then the lift generated from it would be way off compared to the other propellers. We had an issue where some propellers would become loose and fly off, so we made sure to where protective lenses. The test board that we tested the PID on did not rotate around the center of the board, but a little below it, which is not how our PCB would fly. To account for this, we had to set up the flight stand to rotate as close to the center of the board as possible. Keeping all these in mind, after figuring out good PID coefficient settings, piloting the drone was also very difficult.

<img src="../images/FlatTestStand.jpg" width="500" height="450"/> <img src="../images/TiltedTestStand.jpg" width="500" height="450"/>

## Practice Piloting

Even with all the preperation to create a stable quadcopter, piloting was still pretty hard to learn. The gimbal values were sensitive, making it very easy to overcorrect. Originally, the gimbal movements allowed for a max of 10 degrees in change, so we reduced it to 5 degrees. Trim had also showed its worth in this stage. All of the motors operated differently at different battery levels, so trim helped compensate for the hardware discrepencies.

There were 7 flight levels outlined to us that built up to stable, sustained flight:

1. "Roombaing" -- moving around the floor with dowels installed with direction control and minimal yaw.
2. Repeated, vertical hopping (>1 inches, >0.25 seconds)
3. Repeated, vertical hopping (>6 inches, >1 second)
4. Repeated, vertical hoppinh (>12 inches, >3 seconds)
5. Short Flight (>12 inches, >6 seconds)
6. Sustained flight (>12 inches, >10 seconds, demonstrate yaw control)
7. Sustained flight (fly long enough to consume an entire battery)

This served as a guidline on how to slowly improve out piloting skills.

## Final Flight

We ended up achieving flight level 7! Here is a clickable link for a video of our final flight demo! It is a bit boring, but that reflects excellent hardware design, robust firmware development, and precise piloting.

[![Here is the final flight!](../images/FinalFlightThumbnail.PNG)](https://youtu.be/9YGEftC19dw)
