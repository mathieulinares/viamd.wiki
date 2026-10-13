# Tutorial 4: Sodium Through a Membrane

In this tutorial, we follow sodium ions as they cross a membrane under an electric field. The dataset is available [here](https://drive.google.com/drive/folders/16dKDKavxZLwZM5zOKuShInsriSrTvUxZ?usp=drive_link). It was provided by Koushik Choudhury and Lucie Delemotte and comes from their study, [“Modulation of Pore Opening of Eukaryotic Sodium Channels by π-Helices in S6”](https://doi.org/10.1021/acs.jpclett.3c00803), *Journal of Physical Chemistry Letters* 14 (2023), 5876–5881.

## Prerequisites
This tutorial builds on the [first](Tutorial-1-Alanine-chain), [second](Tutorial-2-Aspirin-and-phospholipase) and [third](Tutorial-3-Amyloid-probes) tutorials.

## Load the System
Load `step7_production_rest.gro` with **File > Open File...**, then load its trajectory, `ef.xtc`, the same way. You can also drag and drop the two files into VIAMD, one at a time.

VIAMD creates representations for the protein, ions, membrane and water. Water is hidden by default. Clear the Script Editor, then enable **Wrap into Box** and **Make Whole** in the **Operations** menu to keep the system inside the periodic box and draw each molecule as a whole.

![The loaded sodium-channel system with the protein, membrane and ions visible](img/Tutorial-4-Sodium-through-a-membrane/loaded.png)

## Follow Sodium Through the Membrane

### Plot Sodium Positions
The membrane lies across the XY plane, so track the sodium ions along the Z axis:

```text
NA = coord_z(resname("SOD"));
```

`NA` contains one position series for each of the 138 sodium ions. Evaluate the script. Add `NA` to the Timeline and Distributions from each window's **Properties** menu, or drag it from the [Attributes](Attributes) window. In the Timeline, use the series context menu to choose **Scatter** and **Colormap**. Add `NA` to the Distributions as well, then compare the ion distributions to find ions that spend time within the membrane.

![Timeline and distribution of sodium positions along Z](img/Tutorial-4-Sodium-through-a-membrane/sodium-positions.png)

### Compare Component Densities
Use `density_z` to compare the distributions of sodium, water, protein and membrane along Z:

```text
dNA = density_z(resname("SOD"));
dwat = density_z(water());
dprot = density_z(protein());
dmem = density_z(resname("POPC"));
```

Evaluate the script and add the four series to a second subplot in the Distributions window.

![Sodium, water, protein and membrane densities along Z](img/Tutorial-4-Sodium-through-a-membrane/densities.png)

## Find the Bottleneck
Use the sodium position plots to identify an ion as it enters the channel. Move the animation to a frame where the ion is in the pore, then create a representation for that ion. Hide the other representations so the protein and selected ion remain visible.

<!-- TODO screenshot: show the selected sodium ion inside the pore, with the protein visible and other representations hidden; capture while the ion is in the channel. -->

Set **Select by** to **Component** in the Selection menu. Shift-click the ion, right-click the selection and choose **Selection > Grow**. In the **Selection Grow** window, choose **Radial**, set the radius to **5 Å**, and select **Apply**. Keep the protein visible while growing the selection; radial growth is limited to visible atoms. Shift-right-click the ion to remove it from the selection, then right-click one of the highlighted residues and send the selection to the Script Editor.

<!-- TODO screenshot: show Selection Grow in Radial mode at 5 Å and the reached protein residues highlighted; capture after setting Select by to Component and applying the grow. -->

Rename the saved residue selection `bn` (for bottleneck). Create a representation filtered by `bn` so the bottleneck residues remain visible independently of the full protein representation.

<!-- TODO screenshot: show the bottleneck residues as their own representation alongside the sodium ion; capture with the `bn` filter visible in Representations. -->

## Count Nearby Sodium Ions
Count the sodium ions within 7 Å of the bottleneck:

```text
c = count(resname("SOD") and within(7.0, bn));
```

Evaluate the script and add `c` to a new Timeline subplot.

<!-- TODO screenshot: show the `c` count series in its own Timeline subplot and the `bn` selection in the Script Editor. -->

## Workspace
Save the workspace with **File > Save Workspace** to keep the script, representations and plot setup. For details, see [Load data and workspaces](Load-data-and-workspaces). A ready-to-open Tutorial 4 workspace will be added after the current series-model merge.
