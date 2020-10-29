# Table of Contents
* [How to debug the installation](#how-to-debug-the-installation)
* [Can fDOG work with non NCBI taxa](#can-fdog-work-with-non-ncbi-taxa)
* [More](#more)

## How to debug the installation?

For debugging the installation, please create a log file by running the setup as e.g. `fdog.setup | tee log.txt` for Linux/MacOS or `fDOG.setup --conda | tee log.txt` for Anaconda and send us that log file, so that we can trouble shoot the issues. Most of the problems can be solved by just re-running the setup.

## Can fDOG work with non NCBI taxa?

NCBI taxonomy ID is one of the important information for *fDOG*, but it is not strictly required for all of [fDOG's steps](https://github.com/BIONF/fDOG/wiki/How-fDOG-works). 

For the core compilation step, *fDOG* will traverses a taxonomy tree to find and add new members to the core orthologous groups. This taxonomy tree is generated based on the NCBI taxonomy IDs of the species that are considered for the core compilation. These **core taxa** are the one that can be found in the `blast_dir` folder in the fDOG data directory. 

For other steps, such as ortholog search or FAS score calculation, *fDOG* does not need the real NCBI taxonomy of the search taxa, as long as the user searches for orthologs in all the the species located in the `genome_dir` folder without limiting the search on any taxonomy rank.

Therefore, if you want to use *fDOG* for seaching orthologs in non-ncbi species, you can do that by putting all of your **search taxa** (doesn't matter if they have or don't have a valid NCBI taxonomy ID) in the `genome_dir` folder, and keep only **core taxa** that have NCBI IDs in the `blast_dir` folder. 

## More

If you have any more questions, please [open an issue on GitHub](https://github.com/BIONF/fDOG/issues/new) or get in touch via email.
