Welcome to the *fDOG* wiki!

_HaMStR-oneSeq_ is a feature-aware orthology prediction tool. For a single seed sequence, _HaMStR-oneSeq_ can find its orthologs and co-orthologs from different strains of the seed species or from distantly related taxa to draw the complete picture about the evolutionary history of the sequence of interest. _HaMStR-oneSeq_ is distributed as a python package called _h1s_. It is compatible with Python ≥ v3.7.

_HaMStR-oneSeq_ integrates the prediction of orthologs and the calculation of the Feature Architecture Similarty (FAS) scores. FAS scores are computed pairwise between the query gene and it's predicted orthologous genes using [FAS tool](https://github.com/BIONF/FAS), which will be automatically installed during the setup of _h1s_ package. Combining both sequence similarity and feature architecture similarity, _HaMStR-oneSeq_ results are suitable for analysing not only the sequences themselves but also their functions throughout the evolution. 

In this wiki, you will find how to 

* [Install HaMStR-oneSeq](https://github.com/BIONF/HaMStR/wiki/Installation) and its [dependencies](https://github.com/BIONF/HaMStR/wiki/Dependencies)
* Use the [standalone version](https://github.com/BIONF/HaMStR/wiki/Use-standalone-version) as well as the [central installed version](https://github.com/BIONF/HaMStR/wiki/Use-the-central-HaMSt-oneSeq)
* [Add new taxa to HaMStR-oneSeq](https://github.com/BIONF/HaMStR/wiki/Add-new-taxa-to-HaMStR)
* [Check the validity of your data](https://github.com/BIONF/HaMStR/wiki/Check-data-validity) for running *HaMStR-oneSeq*
* [Merge outputs](https://github.com/BIONF/HaMStR/wiki/Merge-outputs) of several HaMStR-oneSeq run into one single output

Besides, we provide also a quick-and-dirty explanation of [how h1s works](https://github.com/BIONF/HaMStR/wiki/How-h1s-works), a detailed information of the [input and output files](https://github.com/BIONF/HaMStR/wiki/Input-and-Output-Files), some [specific use-cases]() of *HaMStR-oneSeq* and a [FAQ](https://github.com/BIONF/HaMStR/wiki/FAQ) section.

If this wiki cannot help you with your issue, please contact us! We are very happy to hear from your ;)