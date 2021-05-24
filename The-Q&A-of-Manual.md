## 5.1 FastQC

**- What is the structure of a FASTQ file?**

The FastQ file contains the sequence information of reads and the corresponding sequencing quality information. Each read contains four lines. The first line is Sequence Identifiers and description text, starting with @. The second line is sequence information, and the third line starts with +. The fourth line corresponds to the quality information of the sequence.


**- How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

We can use FastQC software to evaluate the quality of the sequence. If reads are paired, you can mark **P** in the file name.


**- How is the quality of your data?**

By running the report obtained by FastQC, it can be seen that the quality of all the trimmed sequence files is qualified. The figure below is an example.  
![`V_O$VW6`}JRM DN(YD~`V3](https://user-images.githubusercontent.com/51233265/119379475-d009a300-bcbf-11eb-953e-fb74e873f768.png)

However, the quality of the two raw RNA data without trimming is poor. See below.  
![U$LU9MBKUA_3N5I9CH8I NM](https://user-images.githubusercontent.com/51233265/119380604-3f33c700-bcc1-11eb-8b5c-6246b0c57ea1.png)


**- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

Errors in the sequencing process may result in low-quality reads. If these raw data are used directly, the accuracy of subsequent analysis will be reduced.



## 5.2 Trimmomatic

**- How many reads have been discarded after trimming?**

We can found out the answer in the report from FastQC. Take sel3_SRR1719266.1.fastq.gz as an example.

![OG@70M87HY3T6}YCX}XP{Y2](https://user-images.githubusercontent.com/51233265/119383259-65f2fd00-bcc3-11eb-9cb4-bf3128ac5095.png)
![(6@WXNKJ5D4%VHTHR9%08PB](https://user-images.githubusercontent.com/51233265/119383781-0ea15c80-bcc4-11eb-8048-1b465e6cc4e7.png)
![F`R_~GL4GD9 5 WU4`J}_$M](https://user-images.githubusercontent.com/51233265/119383786-1103b680-bcc4-11eb-9c07-be24ced81315.png)

The first figure is from raw data, the second is paired, and the third is unpaired. The number of reads in the first one is 182848, the second is 165399, the third one is 15151. Therefore, after trimming, the file of paired reads reduces 17449 reads while the other reduces 167697.


**- How can this affect your future analyses and results?**  

The accuracy of subsequent analysis can be improved by removing low-quality sequences.  


**- How is the quality of your data after trimming?**  

According to the FastQC report file, the quality of the paired reads file is higher, while the quality of the unpaired reads file is lower.


**- What do the LEADING, TRAILING and SLIDINGWINDOW options do?**  
 

-LEADING: Remove the bases whose quality value is lower than the set threshold from the beginning of the reads, until there is a base whose quality value reaches the threshold;  
-TRAILING: From the end of the reads, the bases whose quality value is lower than the set threshold are removed until a base quality value reaches the threshold;  
-SLIDINGWINDOW: Statistics the average quality value of all bases in the sliding window, if it is lower than the set threshold, cut off the window;

## 5.3 DNA assembly

**- What information can you get from the plots and reports given by the assembler (if you get any)?**   
 
You can view the result information in the file with the suffix .scafStatistics.  We can see the relevant statistics of scaffolds and contigs, such as the number of scaffolds or contigs of various lengths, CG content, and N50.  

![03(Y{UV`FWD96_3MIVW~YA2](https://user-images.githubusercontent.com/51233265/119385472-735db680-bcc6-11eb-9d02-a5d827031e8f.png)



**- What intermediate steps generate informative output about the assembly?**

**- How many contigs do you expect? How many do you obtain?**  

I got 329727 contigs.

**- What is the difference between a ‘contig’ and a ‘unitig’?**  

Unitig is a special type of contig, which is fully consistent with all the data including reads, overlaps, and mate constraints.

**- What is the difference between a ‘contig’ and a ‘scaffold’?**  

The scaffold is composed of contigs whose sequence is known, that is, the scaffold is a “larger” unit.

**- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**  

A k-mer is a nucleotide sequence of a certain length. Too small k-mers value will lead to many short contigs, whereas longer kmer will result in few long contigs.


**- Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

In the project of paper 2, I also found the letter N, which stands for those bases that cannot be identified during sequencing.  


## 5.4 Assembly evaluation

**- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**  

N50 is the shortest contig length needed to cover 50% of the genome, while N90 is the shortest contig length needed to cover 90% of the genome. The larger the N50, the longer the length of the contig/scaffold, that is, the better the assembly result. These standards are helpful for evaluating the results, but generally, N50 is more used.  


**- How does your assembly compare with the reference assembly? What can have caused the differences?**

In my assembly result, N50 is 1147 and there are 33231 contigs, which are worse than reference assembly. The reason for the poor results may be that the previous evaluation of sequence quality is not strict enough and the parameters are not suitable.  


**- Why do you think your assembly is better/worse than the public one?**  

My data set is only a small part of public data, but the number of contigs is 33231, while the number of contigs of public data is 114632, and the N50 is 29777, which is much higher than my N50 value.  


## 5.5 Mapping
**- What percentage of your reads map back to your contigs? Why do you think that is?**

About 70%. I think 70% is an acceptable result. It should be because of the high quality of the reference genome files provided by TA. The part that fails to be mapped may be a sequencing problem or a problem of quality control of the transcriptome.  

**- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**  

It may be related to the eukaryotes' introns, which are not in prokaryotes.  Another reason is that the length of read is too short, which is a problem shared by eukaryotes and prokaryotes.  

**- What do you interpret from your read coverage differences across the genome?**  

The read coverage means the different number of gene expressions, that is, the more expressed genes, the higher the probability of detecting the corresponding RNA read, and the higher the coverage.  

**- Do you see big differences between replicates?**

No, they look similar.  

## 5.6 Annotation

**- What types of features are detected by the software? Which ones are more reliable a priori?**  

lncRNA, protein_coding, pseudogene

**- Why is it more difficult to do the functional annotation in eukaryotic genomes?**  

There are a large number of non-coding regions and introns in eukaryotes, which will affect annotations.  

**- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**  

9 genes were annotated as ‘hypothetical protein’(pseudogene).  
 
**- How can you evaluate the quality of the obtained functional annotation?**  

We can compare the results of different functional annotation software.  


## 5.7 Read counting
**- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**  

Due to the small number of samples, it is difficult to observe the type of distribution presented by the data, but it is assumed to be a normal distribution. The expression of different genes is quite different, 5 genes are almost not expressed (less than 10)  

## 5.8 Expression analyses
**- If your expression results differ from those in the published article, why could it be?**

Because this project only selected part of the data, it is impossible to get all the results, but in the results that have been obtained, there is a gene that is the same as in the paper, namely PITX1.  


**- How do the different samples and replicates cluster together?**  

The reason can be seen from the PCA chart. Different organizations (forelimb and hindlimb) and different times (cs15, cs16, cs17) make these samples grouped into different categories.  


**- What effect and implications have the p-value selection in the expression results?**  

The p-value represents the credibility of the result, the smaller the p-value, the more reliable the result.  

**- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**  

q-value is p-value after FDR correction. The q-value will result in fewer false positives.  


**- Do you need a normalization step? What would you normalize against? Does DESeq do it?**  

No, we just need to input raw counts. DESeq2 performs an internal normalization where a geometric mean is calculated for each gene across all samples.  


**- What would you do to increase the statistical power of your expression analysis?** 
 
Can delete genes that are under-expressed.   
