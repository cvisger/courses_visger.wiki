BIO 224. Genomics, Proteomics, and Bioinformatics
===


**Class meeting**  M/W 2:00pm - 4:15pm SQU 118

**Instructor**  Dr. Clayton Visger

* **Office:**  SQU 20 / HMB 211A

* **Office hours:**  W/F 9:00am - 10:30am

* **Phone:** TBD

* **Email:** clayton.visger@csus.edu

* **Web:** https://cvisger.github.io/Visger-Lab/



*Prerequisites*: BIO 184, BIO 222, and graduate status or instructor permission.

Examination of current approaches in structural genomics, functional genomics and proteomics, and the bioinformatics tools utilized to understand genome organization, the regulation of gene expression, gene function and the evolutionary relationships within and between genomes. Lecture two hours; laboratory 3 hours.

# Course goals
1. Gain basic computational skills
2. Understand how to perform a wide variety of typical genomic/bioinformatic analyses.
3. Develop the ability and confidence to teach yourself new software/methods/computational skills.
4. Use these new skills to conduct a bioinformatic-based research project using publicly available genomic or proteomic data.


# Software
Lab computers will be made available to you, but you may prefer to use your own machine.  The majority of labs will only require that your local computer can connect to Amazon EC2.  Access to a shell/bash prompt, internet, and a decent text editor will suffice for all but a few labs.

You will need to sign up for an Amazon EC2 educate account (sign up as a student for free credits).  We will cover this on day 1, but it can be done here: https://aws.amazon.com/education/awseducate/

#### Windows
[Bash for windows 10](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide),  [sublime text 2](https://www.sublimetext.com/2), [R](https://cran.r-project.org/),  [Integrated Genome Viewer](http://software.broadinstitute.org/software/igv/download) (1.2gb java ver. and open it and have it download the ~4gb hg19 reference genome), Geneious (in class computers only)
#### OSX
[sublime text 2](https://www.sublimetext.com/2), [R](https://cran.r-project.org/), [Integrated Genome Viewer](http://software.broadinstitute.org/software/igv/download) (1.2gb java ver. and open it and have it download the ~4gb hg19 reference genome), Geneious (in class computers only)
#### Unix/Linux
Dependent on flavor. See/email me.

# Recommended resources

[Biostars](https://www.biostars.org/) (Biostars also sells a compiled handbook of bioinformatic workflows/case studies -- exceptional resource and inexpensive)

[Stack exchange](https://bioinformatics.stackexchange.com/)

When in doubt [google](www.google.com)


[github](https://github.com/) is an amazing resource for finding snippets of code to reuse/repurpose

# Expectations

* **Attendence**: _Please attend regularly and be on time_, frequent absence and/or lateness may be reflected in a decreased participation grade.

* **Respect**: _I respect all of my students and expect the same_, please do not talk while your instructor or others are speaking.

* **Communicate**: _If you are having difficulties with the course, life, whatever_, please come see me sooner rather than later. I am here to help you, but try to get that help before the semester is ending.

* **Cheating**: _Please don't cheat_, I take cheating seriously because it is unfair to other students, disrespectful, and undercuts your own learning. Penalties range from getting a 0 on the assignment to expulsion from the course. I expect you to know what cheating is: http://www.csus.edu/umanual/student/stu-0100.htm

* **Disabilities**: _Please contact me ASAP if you request accommodations for a disability_, and provide disability documentation to SSWD (Lassen Hall 1008, 916-278-6955)

* **Patience**: _Bioinformatics is an inherently finicky endeavor_, and we **WILL** run into technical issues.  Software versions will change, breaking downstream compatibilities, and code will mysteriously stop working, etc. Instead of getting frustrated when problems arise, try to think of them as opportunities to get better at troubleshooting!


# Grading
|Category | points |
|---|---|
|Labs and participation | 60 |
|Homework (non-project) | 20|
|Practicals (2 @ 20) | 40|
|Project research questions/data | 10|
|Project proposal (written)|15|
|Project proposal (5 min presentation)|10|
|Project report (written)|30|
|Project report (presentation)|15|
|Total|200|

**If I believe lecture participation and attention is lackluster, I reserve the right to replace participation points with quiz points**

# Schedule

_All scheduled items subject to change_

| **Week of** | **Lecture 1**                                                    | **Lab 1**                               | **Lecture 2**                                              | **Lab 2**                                | **Misc**                                                                        |
|-------------|------------------------------------------------------------------|-----------------------------------------|------------------------------------------------------------|------------------------------------------|---------------------------------------------------------------------------------|
| Aug 28      | Introduction                                                     | AWS and initial computer setup          | Unix Shell basics                                          | Shell basics                             |                                                                                 |
| Sept 4      | **Labor day**                                                    | **Labor day**                           | Sequencing platforms                                       | Fasta, Fastq, Phred, and quality control | [optional reading](http://www.molecularecologist.com/next-gen-fieldguide-2016/) |
| Sept 11     | Databases and the SRA                                            | Accessing Databases                     | Alignments (classical)                                     | Sequence Alignments                      |                                                                                 |
| Sept 18     | Intro to BLAST                                                   | BLAST                                   | **Practical 1**                                            | **Practical 1**                          |                                                                                 |
| Sept 25     | Phylogenetics, gene trees, species trees                         | TBA/overflow lab                        | Gene families                                              | Homeobox gene family                     |                                                                                 |
| Oct 2       | Pattern searching within genomes                                 | Pattern searching cont.                 | Regular expressions (regex)                                | regex                                    |                                                                                 |
| Oct 9       | Short-read alignment                                             | Visualizing genomic alignment using IGV | Genomic variation, structural variation and more           | Read Mapping                             | Assignment: Project questions and datasets: due Oct 23                          |
| Oct 16      | More info on project assignment                                  | Variant calling                         | Unix part 2 cont.Unix part 2 – scripts, if/then, and loops | Unix part 2 cont.                        |                                                                                 |
| Oct 23      | Paper assembly exercise                                          | Paper assembly exercise                 | Genome assembly                                            | Genome assembly                          | Read Sequence assembly demystified between Oct 23 and 25th lectures             |
| Oct 30      | **Practical 2**                                                  | **Practical 2**                         | Proposal lightning talks                                   | Proposal lightning talks                 | Assignment: Project written proposal due Nov. 6th                               |
| Nov 6       | Naked Mole Rat jigsaw                                            | Naked Mole Rat jigsaw                   | Gene expression – approaches and expr. design              | RNAseq preparation, data wrangling       |                                                                                 |
| Nov 13      | Interpreting RNAseq results/stats/sub- vs. neo-functionalization | Differential expression analysis        | RNAseq biases, standards, and Gene Ontology                | GO enrichment analysis                   |                                                                                 |
| Nov 20      | Metagenomics – Past, present, and future                         | Metagenomics part 1                     | Proteomics                                                 | Metagenomics part 2                      |                                                                                 |
| Nov 27      | Epigenetics or project time                                      | Metagenomics part 3 or Project time     | Project time                                               | Project time                             |                                                                                 |
| Dec 4       | Project time                                                     | Project time                            | Project time                                               | Project time                             |                                                                                 |
| Finals week | Finals period  1: Dec 11 3pm-5pm                                 |  |        Finals period 2: Dec 13 12:45pm-2:45pm                                                     |                                          | Project report and presentations during both lecture and lab finals period      |
## Project
The culminating experience in this course is to develop a genome-related research question and use publicly available data to answer it.

This course is  very broad, with minimal time spent on any given type of analyses, and has very little in the way of take-home assignments and readings. Therefore, my expectation is that you put this unallocated time towards literature review in the area of your research project. I recommend starting with review papers, from places like nature genetics reviews, and working your way through influential papers cited within those reviews (contact me if you have trouble finding a starting place).  A solid understanding of the literature will help to inform your hypothesis generation, methods development, and in writing the introduction and discussion of your final report.  I suggest you look through the schedule and pick an area of interest and begin reading early on in the semester.

*Do not wait until the last minute to start reading!*

###Research questions and datasets
Partway through the semester you will be asked to come up with three potential research questions, and to identify datasets which can be used to answer these questions.  Your questions should be well thought out, reflecting an understanding of the literature, and framed as a testable hypothesis.  

*"I want to see if there is anything interesting in the mouse genome"* is an example of a poor research question.  

*"There have been several rounds of gene duplication in the hd-zip gene family within eudicot plants.  I will compare the transcriptomes of shoots and leaves across multiple species to determine whether the duplicate copies hd-zip3 are pseudogenized, subfunctionalized, or neo-functionalized"* is an example of a research question with a well-defined goal.

The type of dataset you provide with each question will depend on the question. But most questions will likely be answerable with a combination of data from a related paper hosted on the SRA and likely a reference genome or two.  In those cases, provide a like to the paper which generated the data, and the SRA project ID.  We will cover how to acquire these datasets during week two.

If you have difficulty coming up possible projects schedule a meeting with me, and be prepared to discuss research within the area of literature you have been reading. In other words, please show up prepared to discuss your area of interest.


### Research proposal
You proposal will be short, 2-3 pages, and should cover the following (feel free to include preliminary data as well, if you've already started):

* Motivation:
  * Using examples from the literature, describe what motivated you to develop your research question.  What has been done before, and how will what you propose build on it.  

* Approach:
  * Starting with the dataset specifics, outline the methods you will use for answering your research question. Justify your choices throughout the approach section, referencing research that either successfully did something similar, or methods papers showing that method to be superior to alternatives. Where appropriate, cite the methods and programs you intend to use.   

* Interpretation:
  * Be sure to discuss how you will interpret the result of your analyses. Specifically, describe the possible results and what those might mean for your hypothesis.

* References:
  * You are free to use any citation style that includes non-number based in text citations.  Meaning, within the text I should see references similar to: (Visger, 2017).  Whatever citation format you use, please be consistent.

### Proposal presentations

You will present your proposed research to the class in a 5 minute, lightning talk. While you should touch on many of major points in your proposal, your talk does not need to mirror the proposal.  This is a good time to pitch alternative ideas/methods that you may still be considering, or to ask for help on issues you are still working through (e.g., "If anyone knows a method for identifying chromosome inversions catch me after class").  Figures from the literature can be used to illustrate your analyses and expected results. After your talk, the class will have two minutes to ask questions and suggest ideas for improving your project (this will fall under lab participation).


### Research report

Below is a potential framework for your report.  Do not feel mandated to follow it if you feel your project question and methods do not fit.  The length of your report will vary with how heavily you use figures, but I expect at least 5-6 pages of actual text.

* Introduction

  *	Background
    *	What related work have other people done?
	  *	When do previous approaches fail/succeed?
  *	Goal
  	*	What did you try to do?
  	*	Who would benefit?
  *	Approach
	 *	What approach did you try?
	  *	Under what circumstances do you think it should work well?
	  *	Why do you think it should work well under those circumstances?
* Methods
  * What pieces had to be implemented to execute your approach?
  * For each major piece:
    * Were there several possible implementations?
    * If there were several, what were the advantages/disadvantages of each?  (e.g., K-mer size)
    * Which implementation did you do? Why?
    * Provide a detailed description of how you implemented it, including parameters, important code snipets, etc.
* Results
  * Provide results for each piece of your methods, including when available:
    * Summary statistics
    * Figures
* Discussion
  * Overall, was the approach you took successful?
  * What significant results did you find and how do you interpret them.
  * Synthesize your results. Discuss what they mean with respect to your research question/hypothesis. Be sure to use any figures you generated to support your synthesis.
  * Future work -- what follow up work should done to build on this? Assuming you had money to generate sequencing data, what experiment would you design to build on your work.



##Potential bonus material
If the course progresses more quickly than expected, there may be time to include some of the following:
#### Lectures
* ChipSeq
* Cytogenetics
* Polyploidy
* Crispr paper discussion
## Labs
* ChipSeq
* Minion data assembly
* *In silica* Crispr
