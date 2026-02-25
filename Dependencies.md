# Install dependencies
_fdog_ requires the following dependencies

```
ncbi-blast+
hmmer
clustalw
mafft
muscle
```

as well as 
```
augustus=3.5.0
metaeuk
```

for *fdog_assembly*.

On Ubuntu, those tools can be installed using <kbd>apt-get</kbd>. For example:

```
sudo apt-get update
sudo apt-get -y install ncbi-blast+ hmmer clustalw mafft muscle augustus
```

To install MetaEuk, please follow [their instruction](https://github.com/soedinglab/metaeuk). For example:

```
wget https://mmseqs.com/metaeuk/metaeuk-linux-avx2.tar.gz
tar -xzf metaeuk-linux-avx2.tar.gz
export PATH=$(pwd)/metaeuk/bin/:$PATH
```

In MacOS, we suggest using [Homebrew](https://brew.sh) as a replacement for `apt-get`. After having Homebrew, you can install tools/libraries by using the command
```
brew install blast hmmer clustalw mafft muscle augustus
```

If you are using a Conda environment to install fDOG, probably those dependencies will be automatically installed when you run `fdog.setup`. If not, you can manually do that by using `conda install` or `mamba install`: 
```
mamba install -c bioconda blast hmmer fasta3=36.3.8i clustalw mafft muscle=5.1 augustus=3.5.0 metaeuk -y
``` 
__*Note:* Package name for <kbd>ncbi-blast+</kbd> on Anaconda is <kbd>blast</kbd>__