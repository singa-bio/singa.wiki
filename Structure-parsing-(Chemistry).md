Within the chemistry package SiNGA provides convenience methods to parse Structures from PDB files.

## Structure retrieval

One or multiple structures can be parsed using the `StructureParser` class. First the location of the files to be 
parsed needs to be determined using the `online()` or `local()` options. Choosing `online()` provides the options to 
assign PDB identifiers that are fetched from the [Protein Data Bank](http://www.rcsb.org/pdb/home/home.do).
  
    Structure structure = StructureParser.online()
        .identifier("1BUW")
        .parse();

To parse a single PDB structure.

    List<Structure> structures = StructureParser.online()
        .identifiers(Arrays.asList("5F3P", "5G5T", "5J6Q", "5MAT"))
        .parse();

To parse a multiple PDB structure.

Additionally structures can be parsed using local files or local installations of the PDB for a time critical 
applications by using `local()`. Here files can be provided using `File`, `Path`, or a `String` of the file location.

    StructureParser.local()
        .fileLocation("/home/cl/myPDBFile.pdb")
        .parse();

To parse a single structure from the given file.

    StructureParser.local()
        .fileLocation("/home/cl/myPDBFile.gz")
        .parse();
        
[Gzip](https://en.wikipedia.org/wiki/Gzip) files will be recognized and extracted automatically.

    LocalPDB localPdb = new LocalPDB("/srv/pdb");
    List<Structure> structures = StructureParser.local()
        .localPDB(localPdb, Arrays.asList("5K2C", "5K2D", "5IU4", "5IU7"))
        .parse();
                
Additionally a local PDB installations can be setup and used to provide multiple structures.

## Additional options

### Reducing 

Structures can be parsed in a reduced form to omit parts that are not needed for further analysis to speed up the 
parsing process and in some cases the further processing speed.

    Structure structure = StructureParser.online()
        .identifier("1PQS")
        .model(2)
        .parse();

To only get model 2 fo a multi model NMR structure.

    Structure structure = StructureParser.online()
        .identifier("1BRR")
        .chain("A")
        .parse();

To only get chain A of a homomeric structure.

    Structure structure = StructureParser.online()
        .identifier("2N5E")
        .model(3)
        .chain("B")
        .parse();

Reducers can also be combined.

## General considerations

### Meta information

SiNGA parses some information, that can not be retrieved from the pdb file by default. Ligands and modified amino 
acids and modified nucleotides are enriched with data from .cif files. Modified leaf substructures are recognizable as 
such by calling the `isModified()` method. Ligands are connected with bonds using this information.

### Parsing multiple files

Parsing multiple structures should be done using the provided methods such as `identifiers(List<String>)` or 
`paths(List<Path>)`. This has the advantage, that meta information of ligands, modified residues and modified 
nucleotides are only parsed once even if they are occurring across several structures.
