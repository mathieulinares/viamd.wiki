# Settings

![The Settings menu with the Units list open](img/Settings/settings-menu.png)

| Setting | What it does |
|---|---|
| **Keep Representations** | Keeps your representations when you load a new topology. A workspace is not affected. |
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
