# Troubleshooting

> Draft. Entries are added as problems are reported.

## A file does not load

- A `.xtc` file must contain the same number of atoms as the `.gro` file loaded first. See [Load data and workspaces](Load-data-and-workspaces).

## A property does not appear in the Timeline

- Evaluate the script first. A line with a constant, such as `a = count(protein());`, is not a property and cannot be plotted. See the [Language reference](Language-reference).

## Something else

Open an [issue](https://github.com/scanberg/viamd/issues) with the VIAMD version, your operating system and, if possible, the workspace file.
