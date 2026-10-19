# Settings

> **Image placeholder:** the current Settings menu with Keep Representations, Focus in Free Space, Font Size and Units.

| Setting | What it does |
|---|---|
| **Keep Representations** | Keeps your representations when you load a new topology. A workspace is not affected. |
| **Focus in Free Space** | Frames a double-clicked target in the largest uncovered part of the 3D view rather than behind floating windows. |
| **Font Size** | The size of the text of the interface. |
| **Units** | The unit in which each quantity is shown. |

## Units

A value keeps the unit its source gave it. The conversion is done on the way to the screen, so changing a unit changes the axes, tables and tooltips and never the data. A view with a unit of its own, such as an orbital energy in Hartree, is free to keep it.

| Quantity | Choices | Default |
|---|---|---|
| **Length** | Å, nm, pm, bohr, m | Å |
| **Angle** | °, rad | ° |
| **Time** | fs, ps, ns, μs, s | ps |
| **Energy** | kJ/mol, kcal/mol, eV, Ha, kJ, J | kJ/mol |
| **Mass** | u, kg | u |
| **Charge** | e, C | e |
| **Temperature** | K | K |
| **Pressure** | bar, Pa, kPa, MPa | bar |

The choices are saved with the layout of the windows (the `imgui.ini` file), not in the workspace, so they follow you from one workspace to the next.

## What is saved where

| Location | Settings |
|---|---|
| **Workspace (`.via`)** | input paths, camera, representations/groups, script, stored selections, periods, plot configuration, open windows, visual look and periodic-image counts |
| **Application preferences (`imgui.ini`)** | window layout, units, font size, Keep Representations, Focus in Free Space, VSync, render resolution, ambient occlusion, anti-aliasing and isosurface-rendering preferences |
| **Saved default look** | shading, background, tone mapping and depth of field used for new sessions; stored with application preferences |

Use **Visuals > save as default** to save a look, and **reset to default** to restore that saved look. These buttons do not reset every application preference. Opening a workspace loads its own look while keeping the computer's performance preferences.

## Numbers

VIAMD uses `.` as the decimal point in scripts, typed values and workspaces regardless of the operating-system locale. This is separate from the choice of display units.
