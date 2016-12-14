PDB files are parsed in four steps:

## Collect all available and relevant information
 
All `ATOM` and `HETATOM` lines are mapped with a unique identifier. The identifier contains all information about the grouping of this particular atom and has the form `[PDBID]-[MODEL]-[CHAIN]-[LEAF]-[ATOM]`. This results in entries like:

`1F7V-0-B-494-1041` -> `HETATM 1041  C4  5MC B 949      31.851  17.685  47.989  1.00  0.00           C`

`1F7V-0-B-494-1042` -> `HETATM 1042  N4  5MC B 949      30.934  17.119  48.766  1.00  0.00           N`

In this context a **leaf** is the last grouping element of each atom, i.e. residue, nucleotide or ligand. Additionally the name of the leaf is remembered (e.g. 949 -> 5MC).

## Build parsing tree by contextual information

A temporary tree is recursively build to bring the information of each atom into context. The root of each tree is its PDBID. The next branches would be the MODELs for NMR Structures, otherwise this layer is omitted. The next layer is the CHAIN, followed by the individual leafs. Each leaf is assigned its identifier and name. Afterwards the atoms contained in this leaf are created and referenced.

## Tree traversal and structure creation

Now the created tree is traversed. The **branch** structures are created and all atoms are assigned as referenced in the parsing tree. Additionally it is decided how to treat each leaf based upon knowledge of the  name of each leaf. Leafs with residue names such as `ALA` or `VAL` are parsed as such, `T` or `dT`'s are parsed as nucleotides. Everything else is parsed in a generic atom container leaf. Based on the leaves they contain branches can be treated as nucleic acids or proteins or ligands.

## Bond creation

Since SiNGA handles molecular structures as graphs each residue and nucleotide is connected using knowledge classes. Backbones are connected as edges in the branch substructures.

**Not yet implemented:**

* Additionally ligands can be connected using the cif (`chem_comp_bond` section) files provided by the pdb. (e.g. https://files.rcsb.org/ligands/view/COB.cif).

* Using SIMLES or SMARTS Strings or previously parsed substructures a simplified modification of a [graph isomorphic approach](https://en.wikipedia.org/wiki/Graph_isomorphism_problem) can be used to identify parts of, or whole leafs based on their graph representation.