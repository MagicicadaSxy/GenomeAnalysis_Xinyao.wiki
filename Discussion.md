## 4.1 Biological Functional Analysis

The following table shows the biological functions of the part of genes obtained by differential expression analysis (based on NCBI). From the function of these genes, it can be seen that the proteins they are responsible for encoding are quite different, which also explains why these genes are difficult to be enriched in certain pathways. However, it is worth noting that the PITX1 gene is related to the structural development of organisms. In addition, it is difficult to see results that are clearly related to expected results.  


Gene | Description
----- | -----
SMAD5 | Related pathways are Signaling pathways regulating pluripotency of stem cells and Signaling by GPCR. 
FBXL21 | Substrate-recognition component of the SCF(FBXL21) E3 ubiquitin ligase complex involved in circadian rhythm function. 
PITX1 | Sequence-specific transcription factor that binds gene promoters and activates their transcription. May play a role in the development of anterior structures, and in particular, the brain and facies, and in specifying the identity or structure of the hindlimb. 
PCBD2 | Involved in tetrahydrobiopterin biosynthesis.
LOC107525383 | Unknown
SEC24A | Involved in process of mediating protein transport from the endoplasmic reticulum
JADE2 | Histone acetylation
UBE2B | Transcription regulation
PPP2CA | Implicated in the negative control of cell growth and division
FSTL4 | Involved in the development of the embryo, has an inhibitory action on bone morphogenic proteins, calcium ion binding
ZCCHC10 | Zinc ion binding
LOC107525399 | Unknown
LOC107525377 | Unknown
CATSPER3 | Cation channels of sperm
SAR1B | GTP binding and obsolete signal transducer activity
VDAC1 | protein kinase binding and voltage-gated anion channel activity.
AFF4 | Involved in increasing the catalytic rate of RNA polymerase II transcription

## 4.2 Failure step analysis and Improvement

In this study, there are three steps with no results and some parts with unsatisfactory results.

The first step with no results is the assembly of the transcriptome. The error displayed is a memory problem. Due to the limited number of computing nodes allocated by the course, this step is ignored. The second is to run Braker. Other people in the same subject also failed at this step. My mistake should be a file configuration problem, but I tried many methods on Google and still did not solve it. The third is GO and KEGG analysis. The reason is probably that there are too few genes involved in the final analysis, it is difficult to enrich the integrated pathway, and the result itself may not be good enough.

The results of genome assembly are much different from those provided by TA. The possible reason is that the selected parameters are not suitable. In order to optimize this step, you can consider more stringent quality control, or try other K-mer values, or use other software as a comparison.


## 4.3 Special Thanks

I sincerely thank my TA Zeynep and my friend Ziqi for their great help when I encountered difficulties.  






***
### **Hope there be no more bugs in the world.**
***


