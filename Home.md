Welcome to the *fDOG* wiki!

_fDOG_ is a feature-aware directed ortholog search tool. For a single seed sequence, _fDOG_ can find its orthologs and co-orthologs from different strains of the seed species or from distantly related taxa to draw the complete picture about the evolutionary history of the sequence of interest. _fDOG_ is distributed as a python package called _fdog_. It is compatible with Python ≥ v3.7.

_fDOG_ integrates the prediction of orthologs and the calculation of the Feature Architecture Similarty (FAS) scores. FAS scores are computed pairwise between the query gene and it's predicted orthologous genes using [FAS tool](https://github.com/BIONF/FAS), which will be automatically installed during the setup of _fdog_ package. Combining both sequence similarity and feature architecture similarity, _fDOG_ results are suitable for analysing not only the sequences themselves but also their functions throughout the evolution.

On the bases of _fDOG_ the tool _fDOG-Assembly_ was developed. While _fDOG_ requires a protein set of every search species the tool _fDOG-Assembly_ can search for orthologs in un-annotated genome assemblies. Candidate regions with high sequence similarity to the seed gene are determined with tBLASTn. The following gene prediction step with the tools Augustus or MetaEuk result in candidate genes. The following orthology validation with a reciprocity criterion is identical to the fDOG workflow. 
 
In this wiki, you will find how to

* [Install fDOG](https://github.com/BIONF/fDOG/wiki/Installation), fDOG-Assembly and their [dependencies](https://github.com/BIONF/fDOG/wiki/Dependencies)
* Use the [standalone version](https://github.com/BIONF/fDOG/wiki/Use-standalone-version) as well as the [central installed version](https://github.com/BIONF/fDOG/wiki/Use-the-central-fdog)
* [Add new taxa to fDOG](https://github.com/BIONF/fDOG/wiki/Add-new-taxa-to-fdog)
* [Check the validity of your data](https://github.com/BIONF/fDOG/wiki/Check-data-validity) for running *fdog*
* [Merge outputs](https://github.com/BIONF/fDOG/wiki/Merge-outputs) of several *fdog* run into one single output

Besides, we provide also a quick-and-dirty explanation of [how fDOG works](https://github.com/BIONF/fDOG/wiki/How-fdog-works), a detailed information of the [input and output files](https://github.com/BIONF/fDOG/wiki/Input-and-Output-Files), some [specific use-cases]() of *fDOG* and a [FAQ](https://github.com/BIONF/fDOG/wiki/FAQ) section.

If this wiki cannot help you with your issue, please contact us! We are very happy to hear from your ;)
