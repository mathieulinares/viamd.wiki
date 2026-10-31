# DNA analysis

> **Branch preview / placeholder:** the dedicated Lavery DNA-analysis window is on the fork's [`Lavery` branch](https://github.com/mathieulinares/viamd/tree/Lavery), not in the `docu` baseline. This page is an overview, not a claim that the window is available in the current build.

The branch analyzes nucleic-acid geometry and its changes over a trajectory. Its views include base-pair and step/helical geometry, outliers, parameter and state heatmaps, state switches, sequence profiles and distributions. It shares Timeline periods and supports CSV exports and representative-frame workflows.

For the branch's complete controls, formulas, validation and example, see the [illustrated quick start](https://github.com/mathieulinares/viamd/blob/Lavery/docs/lavery-quickstart.md) and [full Lavery reference](https://github.com/mathieulinares/viamd/blob/Lavery/docs/lavery.md). These are the authoritative guides for that branch; the wiki page can be expanded after the feature is merged.

**Interpretation limits:** pair types are assigned from frame 0, and the analysis follows fixed pairs; unpaired nucleotides in overhangs or loops are not analyzed. Outliers and heuristic warnings are not automatically structural transitions. Consult the branch reference for the complete limitations and scientific validation.

> **Image placeholder:** the Lavery window with a DNA sequence profile, linked heatmap and a named Timeline period.

This analysis is separate from the nucleic-acid [Cartoon representation](Representations#protein-lipid-and-nucleic-cartoons), which is available in the baseline when the necessary anatomy is recognized.
