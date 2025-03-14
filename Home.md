Welcome to the Ecoli-Project1 wiki!
# Ecoli-Project1
## Design Doc
### Overview
Escherichia coli is a major component that surrounds life on Earth, varying from causing disease to providing benefits within human microbiomes. In just the human colon alone, there are around a billion E. coli cells (LTEE Introduction)! Research of E. coli has allowed for significant discoveries in the dynamics and attributes of microbial life. E. coli plays a pivotal role in this research as it can proliferate rapidly. The bacteria only take a few hours to grow 100-fold from its initial population size, representing 6 and ⅔ generations. Because of this rapid duplication that occurs in bacteria, horizontal gene transfer and genome rearrangement occur at a significantly greater rate than in other types of populations. The variation between different generations of bacteria can develop quickly as the proliferation time is minimal. As a result, the documentation of each generation can provide insight into the development of variation. The Long Term Evolution Experiment is a great example of the documentation of E. coli, especially since E. coli can be preserved and used at a later date.

The Long Term Evolution Experiment observes and quantifies the process of evolution in action by growing twelve populations of E. coli that were subcultured from two almost-identical ancestral strains. These two strains, REL606 and REL607, are each ancestors to six ongoing populations. Every day, each population was propagated by transferring 1% of the previous day’s culture into fresh medium. The glucose medium acts as a limiting nutrient for the strains, and runs out once they have grown 100-fold, and propagation is repeated the next day. 

This project aims to compare the evolutionary divergence over time within each of these twelve E. coli populations throughout 50,000 generations. Using 264 genomes sequenced by Tenaillon et al., we compare each population to its ancestral strain (REL606 or REL607) from 1988. Here, we present a pipeline to quantify and visualize the genome similarities of each strain in relation to its ancestors using metrics of average nucleotide identity (ANI), Mash, and digital DNA-DNA hybridization (dDDH). Previous research from Tenaillon et al. observed genetic changes within each population over time, but did not use these same metrics (ANI, Mash, dDDH) to compare populations to their ancestors.

##### References: 
[LTEE Introduction](https://the-ltee.org/about/)

[Tenaillon et al.](https://www.nature.com/articles/nature18959)

### Context
Due to frequent genome rearrangement and horizontal gene transfer within bacterial evolution, sequence alignment can be prone to issues when assessing similarities between bacterial sequences. By using three different metrics; ANI, Mash, and dDDH; we will be able to better measure sequence similarity without relying on sequence alignment. ANI will be able to compute sequence similarity between homologous regions, Mash will measure the distances between subsequences within the sequence, and dDDH will derive genetic distances between sequences. 

### Goals and Non-Goals
Goals:

* Use metrics of ANI, Mash, and dDDH to compare genetic divergence/similarity of each population over time
* Visualize changes in genetic similarity for each population, comparing populations to their ancestors
* Provide code and documentation of our pipeline
* Effectively incorporate software tools to compute ANI, Mash, and dDDH metrics
  
Non-goals:
* Don’t need to compare each population to other populations

### Proposed Solution
* Don’t need to compare each population to other populations

1. Automatically retrieve the 264 genomes’ raw sequencing reads (from the work of Tenaillon et al.) from NCBI BioProject PRJNA294072 

>>> a. Split genomes into 2 groups for each ancestor. Run pipeline with one group at a time

2. Retrieve ancestor strain genomes

3. QC reads and assemble genomes

>>> a. FastQC used to QC reads from Illumina data to see raw data

>>> b. Trim reads with Trimmomatic 

>>> c. FastQC used to see after trimming

>>> d. SPAdes -> Assemble the genomes

4. Compare genome assemblies from the same population using the 3 metrics listed on the preceding slide

>> a. ANI

>>> [FastANI](https://github.com/ParBLiSS/FastANI) 

>> b. Mash

>>> [MASH](https://github.com/marbl/mash)

>> c. dDDH

>>> [dDDH](https://ggdc.dsmz.de/ggdc.php) 

>>> Or calculate manually: 
>>> “dDDH uses the sequence similarity of conserved regions between two genomes of interest (23) to calculate genome-to-genome distances. These distances are converted to a dDDH value, which is intended to be analogous to DDH values obtained using traditional laboratory methods (23). There are three formulas for calculating dDDH values between two genomes using either (i) the length of all matches divided by the total genome length, (ii) the sum of all identities found in matches divided by the overall match length, and (iii) the sum of all identities found in matches divided by the total genome length, with the second formula being recommended for assigning species designations for draft genomes (24, 25).” https://journals.asm.org/doi/10.1128/msystems.00236-18#:~:text=There%20are%20three%20formulas%20for,divided%20by%20the%20total%20genome 

>> 5. Compare the genome assemblies to the ancestor strains (REL606 or REL607)

>>> a. Same thing as above in (3), but will only compare the strains to the ancestor strain and not to each other.

>> 6. Provide ANI, Mash, and dDDH measures generated for all these comparisons
>>> a. Create a tab-delimited file

>> 7. Visualize the results

>>> a. Possible phylogenetic tree

 >>> (idea from source paper): graph of mutations compared across individual genomes. Each line is from a different population 
![image](https://github.com/user-attachments/assets/ebe6ec55-2288-4cb9-b7d4-781aef95a72a)

