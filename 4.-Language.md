## Overview ##
The scripting language in VIAMD is designed as a declarative language meaning we declare variables and assign them values through expressions. There is no explicit control flow such as **for** **do/while**. Every statement must end up being assigned to a variable. Variables that involve computations specific to molecular structures become properties that can be visualized in the different windows within VIAMD.

## Types ##
- string
- int
- float
- irange
- frange
- bitfield
- distribution
- volume

## Arrays ##
Arrays 

### Extracting a subset from an array ###
Like most programming languages, this language supports selecting a subset from an array. This operation is performed using the bracket operator **[]**

## Operators ##

## Implicit Conversions ##

## Identifiers ##
Identifiers are variables that can be assigned values and later referenced in other expressions.

```Py
pi_half = PI / 2;
sel1 = resname("ALA");
```
### Dynamic vs. Constant ###
If the statement is 'constant', that is if the resulting value does not change

### Built-in Constants ###
**PI**

**TAU**

**E**

## Editor ##

### Visualization ###
Most functions have built-in visualizations to provide feedback on what action is performed or what atoms are involved. To visualize an expression, you hover it with your mouse. This will display the resulting type of the expression and if possible, visualize it.

## Context System ##
### What is it ###
Bitfields represent a set of atoms, every bitfield may also serve as a context for operations. Imagine the following scenario: we would like to compute the angle between three specific atoms within a certain residue type.

This can be realized by the usage of the keyword 'in' as shown in the following snippet:
```Py
# Computes the angle between atoms 1,2,3 within all residues named "ALA"
a1 = angle(1,2,3) in resname("ALA");
```

The selection **resname("ALA")** returns an array of bitfields where each bitfield represents one matching structure (residues with the name "ALA"). The expression on the left-hand side of **in** is then evaluated once for each of the bitfields which serve as the context. This means that the indices **(1,2,3)** refer to local indices within the context.
The operation (**angle**) returns a float result. Therefore when evaluated once for each of the **N** contexts, the resulting type of **a1** is **float[N]**.

## Functions ##
This section provides a comprehensive list of all functions available in the language with a short description and example. Functions that have no arguments are shown with (void) as an argument list. For these functions the empty parenthesis is optional.

### Selectors ###
The selectors generate selections (bitfields) that can be used as input for property computations.
The following selectors only depend on the current dataset and can thus be evaluated at compile time.

***all*** (void) -> bitfield

Selects all atoms in the dataset
```Py
# selects all atoms
sel1 = all;
sel2 = all(); # The parenthesis is optional when we don't have any arguments
```

***protein*** (void) -> bitfield[N]

Selects all atoms in protein structures. Returns an array of bitfields of size N, where N is the number of proteins.
```Py
# selects all protein structures
sel1 = protein;
sel2 = protein();
```

***water*** (void) -> bitfield[N]

Selects all atoms which belong to water molecules. Returns an array of bitfields of size N, where N is the number of water molecules.
```Py
# selects all water structures
sel1 = water;
sel2 = water();
```


***ion*** (void) -> bitfield

Selects all monatomic ions. Monatomic ions are identified as non bonded single atom residues which have the following element types:
|element|type|
---|---
|Hydrogen|H+ / H-|
|Lithium|Li+|
|Beryllium|Be2+|
|Nitrogen|N3-|
|Oxygen|O2-|
|Flouride|F-|
|Sodium|Na+|
|Magnesium|Mg2+|
|Aluminium|Al3+|
|Phosphorus|P3-|
|Sulfur|S2-|
|Chlorine|Cl-|
|Potassium|K+|
|Calcium|Ca2+|
|Chromium|Cr2+ / Cr3+|
|Manganese|Mn2+ / Mn3+|
|Iron|Fe2+ / Fe3+|
|Cobalt|Co2+ / Co3+|
|Copper|Cu1+ / Cu2+|
|Zinc|Zn2+|
|Selenium|Se2-|
|Bromine|Br-|
|Rubidium|Rb+|
|Strontium|Sr2+|
|Silver|Ag+|
|Admium|Cd2+|
|Tin|Sn2+ / Sn4+|
|Iodine|I-|
|Cesium|Cs+|
|Barium|Ba2+|
|Mercury|Hg2+|
|Lead|Pb2+ / Pb4+|

```Py
# selects all ions
sel1 = ion;
sel2 = ion();
```

***type*** / ***name*** / ***label*** (string[]) -> bitfield

Selects atoms with a label matching the supplied argument string (case sensitive).
```Py
# selects all atoms named CA
sel1 = label("CA");
# selects all atoms named SA2
sel2 = name("SA2");
```

***element*** (string[] / int[] / irange[]) -> bitfield

Selects atoms with the element(s) specified within the argument.
```Py
# selects all carbon atoms
sel1 = element("C");
# selects all atoms wich have the atomic element number 8 (Oxygen)
sel2 = element(8);
# selects all atoms with elements from atomic element 1 through 3 (Hydrogen, Helium, Lithium)
sel3 = element(1:3);
# selects atoms with elements 1 through 4 or 8 or 31
sel4 = element({1:4, 8, 31});
```

***atom*** (int[] / irange[]) -> bitfield

Selects atoms with indices specified by the argument
```Py
# selects atoms 1 through 10
sel1 = atom(1:10);
# selects atoms 1, 5 and 10 through 20
sel2 = atom({1,5,10:20});
```

***resname*** (string[]) -> bitfield[N]

Selects all atoms in residues that have a residue name corresponding to the supplied argument. Returns an array of bitfields of size N, where N is the number of residues that had matching names.
```Py
# selects residues with the name ALA
sel1 = resname("ALA");
# selects residues with the name LYS or VAL
sel2 = resname({"LYS", "VAL"});
```

***residue*** (int[] / irange[]) -> bitfield[N]

Selects all atoms in residues that have a residue index corresponding to the supplied argument. Returns an array of bitfields of size N, where N is the number of residues that had matching indices. (*Note: This is the index in which the residues are specified in the dataset. Which may differ from **resid***)
```Py
# selects residues 1 through 10
sel1 = residue(1:10);
# selects residues 1, 5, and 10 through 20
sel2 = residue({1,5,10:20});
```


***resid*** (int[] / irange[]) -> bitfield[N]

Selects all atoms in residues that have a residue id corresponding to the supplied argument. Returns an array of bitfields of size N, where N is the number of residues that had matching indices. (*Note: This is the id, not the index in which residues were supplied in the dataset.)
```Py
# selects residues with id 1 through 3
sel1 = resid(1:3);
# selects residues with id 1, 5, and 10 through 13
sel2 = resid({1,5,10:13});
```

***chain*** (int[] / irange[] / string[]) -> bitfield[N]

Selects all atoms in chains that match the supplied argument. Returns an array of bitfields of size N, where N is the number of chains that had matched. 
If an **int** or **irange** is supplied, this is matched against the index of the chain.
If strings are supplied, this is matched to the label of the chains.
```Py
# selects chains with index 1 to 3
sel1 = chain(1:3);
# selects chains that have labels 'A', 'B' or 'C'.
sel2 = chain({'A','B','C'});
```

### Dynamic Selectors ###
Dynamic selectors are functions that generate selections (bitfields) but depend on the atomic positions and thus need to be re-evaluated for every trajectory frame.

***x / y / z*** (frange) -> bitfield

Selects all atoms with atomic positions (x, y, or z) within a coordinate range.

```py
# selects all atoms with x coordinate within range 10 to 20.
sel1 = x(10:20);
# selects residues 1, 5 and 10 through 20
sel2 = residue({1,5,10:20});
```

***within*** (float / frange) -> bitfield

### Property Compute ###
The following functions compute atomic/molecular properties and all depend on the atomic positions. Thus they need to be evaluated for every trajectory frame.

***angle*** (float[3], float[3], float[3]) -> float


***distance*** (float[3], float[3]) -> float

***distance_min*** (float[3][], float[3][]) -> float

***distance_max*** (float[3][], float[3][]) -> float

***distance_pair*** (float[3][N], float[3][M]) -> float[N*M]

***rmsd*** (bitfield[N]) -> float[N]

***rdf*** (float[3][] reference_positions, float[3][] target_positions, float cutoff) -> distribution

Computes the radial distribution function from a set of given positions. The distance from each reference position to each target position is accumulated into a distribution.

***sdf*** (bitfield[N] reference_structures, float[3][] target_positions, float cutoff) -> volume

Computes the spatial distribution function from a set of given reference structures. Each target position is transformed into the internal reference frame of each reference structure. The occurrence of each target position with respect to each reference frame is aggregated into a density volume.

***com*** (float[3][] positions) -> float[3]

Computes the center of mass from a given set of positions.