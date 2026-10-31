# Bonds and interactions

VIAMD can show bonds supplied by a structure or topology, inferred from distances, or added by the user. Some files also contain bond orders or non-covalent interactions. Inspect the bond count and its source in [System > Overview](System-window#overview).

## Display bonds

**Licorice** and **Ball And Stick** show covalent bonds among their selected atoms. When available, their geometry controls can also show bond orders, non-covalent bonds or elastic bonds. Bond orders are displayed when supplied; VIAMD does not infer them merely by enabling the control.

For independent styling, add a **Bonds** representation in [Representations](Representations#bonds-and-chain-gaps). Its filter accepts either a bond set or atoms, in which case it shows bonds among those atoms. For example:

```mdscript
bond(kind="hydrogen")
bond(origin="user")
bond(resname("LIG"))
```

An atom representation can use a bond-set expression to show the atoms of those bonds. Filters do not create interactions that were not present or marked.

> **Image placeholder:** a Bonds representation showing marked hydrogen bonds, alongside its filter and style controls.

## Add or inspect a pair

Set **Selection > Select by > Atom**, select exactly two atoms, and right-click the selection in the spatial view.

- If no bond exists between them, **Create Bond** offers **Bond**, **Hydrogen Bond** or **Interaction**. A Bond enters the covalent/coordinate bond graph and can join molecules. Hydrogen bonds and general interactions are non-covalent and drawn dashed; they do not join the molecules or become part of the tracked covalent graph.
- If a bond exists, **Show Bond ... In** can create a Bonds representation for it or add it to a suitable existing one.
- A user-created bond or interaction can be removed from the same menu.

These are edits to the VIAMD system, not edits to the original input file.

## Track changes across frames

In **Operations**, enable **Track bond changes** beside **Recompute Bonds**. Optionally enter a scope filter: bonds with at least one atom in that scope are considered; an empty filter covers all atoms. Formed and broken bonds are reported for the current frame and drawn relative to the persistent system bond graph, which stays unchanged.

**Advanced** controls the distance tolerance and which bond origins may break. The tolerance provides a band around the distance cutoff to avoid flicker. By default, bonds from a force-field topology or added by the user do not break; this is especially important for classical simulations with fixed topology. This is a geometric inference, not proof of a chemical reaction. Tracking does not infer bond changes in coarse-grained systems.

**Copy to Script** adds a matching `bond_delta(...)` expression. For example, with a scope appropriate to the loaded system:

```mdscript
d = bond_delta(resname("LIG"));
n_formed = count(formed(d));
n_broken = count(broken(d));
```

Evaluate the script to plot the counts over time. The [language reference](Language-reference#bond_delta) also describes `bond`, `formed`, `broken`, `count` and `length`.

**Recompute Bonds** is different: it changes inferred bonds in the persistent system graph based on the current frame, while preserving file-, topology- and user-given bonds. Use it deliberately rather than treating it as a per-frame change report.
