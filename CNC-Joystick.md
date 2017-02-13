The CNCJoystick is a small Arduino sketch.

Based on a Arduino Nano or Uno the sketch is sending commands to the PC. These
commands are modified and forwarded to CNC machine. Please use the CNCLib.Wpf
application to forward the joystick commands.

-   Analog X/Y

-   Analog button to toggle between fast and slow movement

-   6 Buttons (4 custom, shift and control)

Writing configuration values
============================

| Code           | Description                                          |
|----------------|------------------------------------------------------|
| `maxspeedfast` | mm/min, default 3000                                 |
| `maxspeedslow` | mm/min, default 400                                  |
| `interval`     | sending interval of analog stick, in ms, default 200 |
| `count`        | assign a value will reset counters                   |

Examples
--------

| Code               | Description                    |
|--------------------|--------------------------------|
| `maxspeedfast=500` | set the maxspeed to 500 mm/min |

Joystick messages
=================

The Joystick sketch is sending the messages

| Code                       | Description                       |
|----------------------------|-----------------------------------|
| `;CNCJoystick, Jan 2 2017` | Reply after sketch startup        |
| `;ERROR`                   | Reply after an Error              |
| `;btn1:0`                  | Button 1                          |
| `;btn2:0`                  | Button 2                          |
| `;btn1s:0`                 | Button 1 with shift-key           |
| `;btn1c:0`                 | Button 1 with control-key         |
| `;btn1sc:0`                | Button 1 with shift & control-key |
| `G1X100Y1F250`             | Analog X/Y                        |
| `G1Z10A10`                 | Analog with shift key             |

All replies from the CNCJoystick start with `;`

If the replies are sent to the CNC machine, it shouldn’t cause anything because
this is a comment.
