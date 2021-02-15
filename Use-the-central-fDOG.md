![](https://media.giphy.com/media/EIiJp9cQ3GeEU/giphy.gif)

*(for internal use only!)*

# Prerequisite
We provide a central installation of _fDOG_ that you can directly use with your data. To use this, you must however have all the dependencies ready on your computer. You can install these libraries/tools using the command
```
/path/to/central/fdog/fdog.setup -o /path/to/fdog/data --lib
```

The same as the standalone version, you still need a **genome_dir(\*)** folder, where all of your taxa of interest should be found, a **blast_dir(\*)** folder, where the blast DBs of taxa that should be included in the core sets are stored, as well as a **weight_dir(\*)** folder, where the annotation of all taxa in **genome_dir** and **blast_dir** are present in case you want to use *FAS* with *fDOG*. These data must also follow the format of _fDOG_. The easiest way to create the data from your genome files is using our functions `/path/to/central/fdog/fdog.addTaxon` or `/path/to/central/fdog/fdog.addTaxa` using [this instruction](https://github.com/BIONF/fDOG/wiki/Add-new-taxa-to-fDOG).

*(\*) Hint: If you find **genome_dir**, **blast_dir** and **weight_dir** do not sound good, you can rename them to anything you want :-)*

We prepare also the ready-to-use data for *some* taxa. Please make use of them before waisting time for creating them again.

# Usage
The usage of the central version of *fDOG* is not much different than the standalone version, you just **need** to specify these options to your own directories:

- `--hmmpath /path/to/your/core_orthologs`
- `--searchpath /path/to/your/genome_dir`
- `--blastpath /path/to/your/blast_dir`
- `--weightpath /path/to/your/weight_dir`
- `--outpath /path/to/your/output_directory`

Otherwise, *fDOG* will use the default directories, which are defined by the `pathconfig.txt` file in the installed `fdog/bin/` folder.

For example:
```
/path/to/central/fDOG/fdog.run --seqFile /path/to/mySeq.fa --seqName test --refspec HUMAN@9606@3 --blastpath ./blast_dir/ --searchpath ./genome_dir/ --weightpath ./weight_dir/ --hmmpath ./core_orthologs/ --outpath ./
```
where **blast_dir**, **genome_dir**, **weight_dir** are found in the current directory `./`. The core ortholog called *test* will be saved in the current directory under `core_orthologs/test/` folder. The final *fDOG* output will be generated within `./test/` folder.

To learn about all available options of fDOG, please use this command:
```
/path/to/central/fDOG/fdog.run -h
```
