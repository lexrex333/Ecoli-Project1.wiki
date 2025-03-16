Welcome to the Ecoli-Project1 wiki!
# Ecoli-Project1
## Design Doc
### Overview
_Escherichia coli_ is a major component that surrounds life on Earth, varying from causing disease to providing benefits within human microbiomes. In just the human colon alone, there are around a billion _E. coli_ cells (LTEE Introduction)! Research of _E. coli_ has allowed for significant discoveries in the dynamics and attributes of microbial life. _E. coli_ plays a pivotal role in this research as it can proliferate rapidly. The bacteria only take a few hours to grow 100-fold from its initial population size, representing 6 and ⅔ generations. Because of this rapid duplication that occurs in bacteria, horizontal gene transfer and genome rearrangement occur at a significantly greater rate than in other types of populations. The variation between different generations of bacteria can develop quickly as the proliferation time is minimal. As a result, the documentation of each generation can provide insight into the development of variation. The Long Term Evolution Experiment is a great example of the documentation of E. coli, especially since _E. coli_ can be preserved and used at a later date.

The Long Term Evolution Experiment observes and quantifies the process of evolution in action by growing twelve populations of _E. coli_ that were subcultured from two almost-identical ancestral strains. These two strains, REL606 and REL607, are each ancestors to six ongoing populations. Every day, each population was propagated by transferring 1% of the previous day’s culture into fresh medium. The glucose medium acts as a limiting nutrient for the strains, and runs out once they have grown 100-fold, and propagation is repeated the next day. 

This project aims to compare the evolutionary divergence over time within each of these twelve _E. coli_ populations throughout 50,000 generations. Using 264 genomes sequenced by Tenaillon et al., we compare each population to the ancestral strain (REL606) from 1988. Here, we present a pipeline to quantify and visualize the genome similarities of each strain in relation to its ancestors using metrics of average nucleotide identity (ANI), Mash, and digital DNA-DNA hybridization (dDDH). Previous research from Tenaillon et al. observed genetic changes within each population over time, but did not use these same metrics (ANI, Mash, dDDH) to compare populations to their ancestors.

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
* Don’t need to align sequences to each other

### Proposed Solution

![Ecoli Comp Bio Flow Chart (2)](https://github.com/user-attachments/assets/c3018550-42c4-42f0-b4aa-e13bd5ca684c)

1. Automatically retrieve the 264 genomes’ raw sequencing reads (from the work of Tenaillon et al.) from NCBI SRA (accession numbers in supplementary data)

2. Retrieve ancestor strain REL606 genome from NCBI Nucleotide: We were initially going to separate the 2 groups of 12 populations because 6 came from each ancestor strain. Still, there was no way to find the REL607 strain because the LTE website didn't supply that information, and other papers only used the REL606 strain for comparisons. They only differ by 8 point mutations, which are fairly similar strains. 

3. QC reads and assemble genomes

> a. FastQC used to QC reads from Illumina data to see raw data

> b. Trim reads with Trimmomatic 

> c. FastQC used again after trimming

> d. SPAdes used to assemble the genomes

4. Compare genome assemblies from the same population using ANI, Mash, and dDDH

> a. ANI:

>> [FastANI](https://github.com/ParBLiSS/FastANI) 

> b. Mash:

>> [MASH](https://github.com/marbl/mash)

> c. dDDH:

>> Calculate manually

5. Compare the genome assemblies to the ancestor strain (REL606)

> a. Same thing as above in (3), but will only compare the strains to the ancestor strain and not to each other.

6. Provide ANI, Mash, and dDDH measures generated for all these comparisons
> a. Create a tab-delimited file

7. Visualize the results

> a. (idea from source paper): graph of mutations compared across individual genomes. Each line is from a different population. Use NumPy
>>![image](https://github.com/user-attachments/assets/ebe6ec55-2288-4cb9-b7d4-781aef95a72a)
>>> image from Tenaillon _et al._

### Milestones
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5cd3958f-7fff-9ea8-5120-f63d44b9d300"><div dir="ltr" style="margin-left:0pt;" align="left">
  | Responsibilities to be done by date listed: |  
-- | -- | --
Week | Due on Monday | Lexi | Michaela | John | Olive | Overall Goals
March 11-17 | Design doc + initial presentation | Design Doc (All), PPT (Implementation Plan + Flow Chart) | Design Doc (overview); Powerpoint (Introduction) | Powerpoint (Introduction)Design Doc | Design doc (everything); PPT (implementation plan) | Complete Design Document and Initial Presentation
March 18-24 | Repo check 1 @ 5:30pm | Install softwares; Data acquisitiondDDH | Install softwares formatting repo (tbd)Figure out dDDh | Install softwaresData AcquisitionFormat Data | Install softwareLook into how to calculate dDDHWork on GitHub | Have all software tools downloaded; figure out how to calculate dDDH; Code for downloading genomes
March 25-31 | 5-min progress presentation | FastQC- before Trimmomatic and after in pipelineFunction to compare genomes - dict of pop genome vs pop genome and pop genome vs ancestor genome | Run Trimmomatic after FastQCStart function to compare genomes. | Work on presentationUpdate Git HubOutline Draft Application Note | Work on presentationCode for SPAdes assembly + test code with fastQC and Trimmomatic | Code for our section of fastQC, Trimmomatic, and SPAdes; create a function to compare genomes
April 1-7 | Repo check 2 @ 5:30pm | FastANI Rough Draft NoteProgress Presentation | Work on progress presentation Work on visuals for comparisons Start rough draft for application note | Complete MASH analysisDraft Application Note | Code to calculate dDDH for genome comparisonsWork on rough draft app note | Code for ANI, MASH, and dDDH comparisons
April 8-14 | 5-min progress presentation @ 2:30 + rough draft app note @ 10pm | Debug just in casePresentationRough Draft Note | Work on visuals if any problemsRough draft note | Finish Rough Draft App NoteBegin final draft presentation | Work on presentationWork on rough draft app noteCreate output file with ANI/Mash/dDDH | Create output file + 1-2 graphs with results; Make our rough draft app note
April 15-21 | Repo check 3 @ 5:30pm | DebugFinal PresentationFinal app note | Work on final presentation + final app note Debug | DebugFinal Presentation | DebugWork on repoWork on app note + final presentation | Code corrections + Start Final Presentation
April 22 - May 2 (Friday) | Final presentation, final project code, + final app note @ 4pm | Finish everythingPractice presenting | Finish Practice presenting | Present Final Code/Presentation | Work on final presentation + app notePractice presenting | Finish Presentation, practice presenting, and finish app note

</div></b><!--EndFragment-->
</body>
</html>
