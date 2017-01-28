G-CODE
======

G-Commands
----------

| Code                 | Support       | Description                            |
|----------------------|---------------|----------------------------------------|
| ‘\#’                 | Extended      | Parameter                              |
| G0                   | Basic         | Rapit move, not cutting                |
| G1                   | Basic         |                                        |
| G2 / G3              | Basic         | Arc move clockwise or counterclockwise |
| G4                   | Basic         | Dwell                                  |
| G10                  | Extended      | Specify G54 Preset                     |
| `G17, G18, G19`      | Basic         | `plan selection`                       |
| G20                  | Basic         | `set inch`                             |
| G21                  | Basic         | `set mm (I use)`                       |
| G28                  | Basic         | `reference move`                       |
| G31                  | Basic         | `probe, e.g. for tools length`         |
| `G40,G41,G42`        | Not supported | `cutter radius compensation, in work`  |
| `G43, G49`           | Extended      | `tools height`                         |
| `G53-G59`            | Extended      | `Offset`                               |
| `G61, G64`           | Basic         | `Velocity mode`                        |
| `G68, G69`           | Extended      | `Rotation`                             |
| `G73, G81, G82, G83` | Extended      | `drill cycle`                          |
| `G90`                | Basic         | `absolut mode`                         |
| `G91`                | Basic         | `relative mode`                        |
| `G98, G99`           | Extended      | `cycle drill mode`                     |

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

M-Commands
----------

| Code   | Support  | Description                         |
|--------|----------|-------------------------------------|
| `M0`   | Extended | `Pause (only if executing from SD)` |
| `M1`   | Extended | `Pause (only if executing from SD)` |
| `M2`   | Extended | `No effect`                         |
| `M3`   | Basic    | `set spindel speed (relay 1 on)`    |
| `M4`   | Basic    | `set spindel speed (relay 1 on)`    |
| `M5`   | Basic    | `spindle off (relay 1 off)`         |
| `M7`   | Basic    | `coolant (relay 2 on)`              |
| `M8`   | Basic    | `coolant food (relay 2 on)`         |
| `M9`   | Basic    | `coolant off (relay 2 off)`         |
| `M106` | Basic    | `Laser On`                          |
| `M107` | Basic    | `Laser Off`                         |
| `M111` | Extended | `Set debug level`                   |
| `M114` | Extended | `get position`                      |

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
T - Select Tool - The tool library is stored in the flash
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

CNCLib- Extension Commands
--------------------------

| Code  | Support  | Description               |
|-------|----------|---------------------------|
| `?`   | Basic    | `Print OK and position`   |
| `&`   | Extended | `Print Debug information` |
| `!`   | Extended | `Kill/Abort`              |
| `!!!` | Extended | `Resurrect after Kill`    |
| `$`   | Basic    | `EEprom configuration`    |

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

M-Commands for SD
-----------------

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
SD Commands from http://reprap.org for 3D Printer
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

| Code | Support  | Description               |
|------|----------|---------------------------|
| M20  | Extended | `List content of SD card` |
| M21  | Extended | `Init SD card`            |
| M22  | Extended | `Release SD card`         |
| M23  | Extended | `Select file on SD card`  |
| M24  | Extended | `Start file on SD card`   |
| M26  | Extended | `Set file position`       |
| M27  | Extended | `Status of SD print`      |
| M28  | Extended | `Start write to SD`       |
| M29  | Extended | `Stop Write to SD`        |
| M30  | Extended | `Delete file on SD`       |

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
