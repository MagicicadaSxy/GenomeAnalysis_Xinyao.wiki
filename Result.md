## 3.1  Quality Control

 All QC results are [here](https://github.com/MagicicadaSxy/GenomeAnalysis_Xinyao/tree/main/Results/1_preprocessing), The quality of all trimmed sequence files is qualified. The figure below is an example.  
![`V_O$VW6`}JRM DN(YD~`V3](https://user-images.githubusercontent.com/51233265/119379475-d009a300-bcbf-11eb-953e-fb74e873f768.png)


## 3.2  Assembly Quality

In this project, after using SOAPdenovo to assemble the genome, GapCloser was used to optimize the assembly results, and finally, Quast and Mummerplot were used to evaluate the assembly results obtained by GapCloser.

  ### 3.2.1  Quast

We can get assembly results from Quast.

Assembly     |               closed_gaps
----- | -----
contigs (>= 0 bp)      |   261294     
contigs (>= 1000 bp)   |   9816       
contigs (>= 5000 bp)   |   1175       
contigs (>= 10000 bp)  |   84         
contigs (>= 25000 bp)  |   2          
contigs (>= 50000 bp)  |   0          
Total length (>= 0 bp)   |   82446592   
Total length (>= 1000 bp)|   22595789   
Total length (>= 5000 bp)|   8585585    
Total length (>= 10000 bp)|  1037563    
Total length (>= 25000 bp) | 52347      
Total length (>= 50000 bp) | 0          
contigs               |     33231      
Largest contig         |     27092      
Total length           |      39404370   
GC (%)                |       40.58      
N50                   |       1147       
N75                   |       780        
L50                   |       7109       
L75                   |       17777      
N's per 100 kbp       |     29186.39   


![KAQXLBJL`(AI1VF)@E9}Q@I](https://user-images.githubusercontent.com/51233265/119324284-f1e33580-bc7f-11eb-9ad5-4112ceebc1b0.png)

![4JSB}(Y38)W$@D@L3(@9JSS](https://user-images.githubusercontent.com/51233265/119324396-0e7f6d80-bc80-11eb-9b16-acc78f07e8e7.png)

![)T6QR 14K7SN}_WQYO_`I4E](https://user-images.githubusercontent.com/51233265/119324524-379ffe00-bc80-11eb-83a4-31cc4a4c5c7d.png)

![5DG{967STM} 4HBQRN)ISR8](https://user-images.githubusercontent.com/51233265/119324657-5ef6cb00-bc80-11eb-99a1-b4ec02243f4f.png)


  ### 3.2.2  Mummerplot

![mum](https://user-images.githubusercontent.com/51233265/119324936-a8471a80-bc80-11eb-9db9-13dedd87c16b.png)

It can be seen from the figure that the result is a red line and there are no redundant points, indicating that the assembly result is not bad.


## 3.3  Differential Expression

Based on different tissue and time, the transcription data is merged into 6 files, the grouping situation is as follows:  

time | type
----- | -----
cs15 | forlimb
cs16 | forlimb
cs17 | forlimb
cs15 | hindlimb
cs16 | hindlimb
cs17 | hindlimb

One of the results of read-count is (forlimb_cs15):

gene | count
----- | -----
gene3896 |	1
gene3897 |	1685
gene3898 |	121012
gene3899 |	10599
gene3900 |	57
gene3901 |	7397
gene3902 |	3873
gene3903 |	13
gene3904 |	3369
gene3905 |	10589
gene3906 |	0
gene3907 |	0
gene3908 |	13
gene3909 |	42932
gene3910 |	50
gene3911 |	4816
gene3912 |	6565
gene3913 |	6633
gene3914 |	43566
gene3915 |	44631
gene3917 |	5864
gene3918 |	30845
gene3920 |	4225
gene3921 |	3163
gene3922 |	1548
gene3923 |	28530
gene3924 |	1401
gene3925 |	75509
gene3927 |	22569
gene3928 |	5185
gene3929 |	0
gene3930 |	20760
gene3931 |	70398
gene3932 |	16358
gene3933 |	33950
gene3934 |	7395
gene3938 |	73801
gene3940 |	0
gene3941 |	47
gene3943 |	2016
gene3944 |	771
gene3945 |	2405
gene3946 |	158

In order to perform functional analysis, it is necessary to convert the gene number to the gene name. This step is performed in R using the gene annotation file obtained previously. Click [here](https://github.com/MagicicadaSxy/GenomeAnalysis_Xinyao/blob/main/Results/4_dif_exp/DEseq2/gene%20name.txt) to get more information.

Then, input these 6 files in R to differential expression analysis.

![plotMA_hindlimb vs forlimb](https://user-images.githubusercontent.com/51233265/119333474-3247b100-bc8a-11eb-980d-3f290505a6a3.png)
![plotMA_cs15 vs cs16](https://user-images.githubusercontent.com/51233265/119333488-3673ce80-bc8a-11eb-9919-09d4cafa7fdc.png)
![plotMA_cs15 vs cs17](https://user-images.githubusercontent.com/51233265/119333519-3d9adc80-bc8a-11eb-9b58-96688b69d0f6.png)

These three figures above show the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples. Points will be colored blue if the adjusted p-value is less than 0.1. Points that fall out of the window are plotted as open triangles pointing either up or down. Since this project selected a subset, only 43 genes were obtained in the end. After deleting genes whose expression level is less than 10, there are 38 genes remaining. Therefore, it is difficult to obtain useful information in these three figures.


![plotCounts_type](https://user-images.githubusercontent.com/51233265/119333764-89e61c80-bc8a-11eb-88df-2b0d03673d31.png)
![plotCounts_time](https://user-images.githubusercontent.com/51233265/119333567-4a1f3500-bc8a-11eb-8cc8-b660e229f797.png)  
The above two figures show the expression of genes with adjusted p-values(TGFB1) under different time or type. We can see the more obvious difference from figures

![pheatmap](https://user-images.githubusercontent.com/51233265/119399972-d73daa80-bcd9-11eb-9e25-b1f694544c97.png)   
The expression of all genes in six different samples

![dist_heatmap](https://user-images.githubusercontent.com/51233265/119333634-5f945f00-bc8a-11eb-8303-1623f174e29f.png)  
The heatmap of the distance matrix

![PCA](https://user-images.githubusercontent.com/51233265/119333596-53a89d00-bc8a-11eb-9f54-7fd538c93363.png)  
The result of PCA, which shows that PC1 explains 87% of the data variation, PC2 explains 11% of the variation, PC1 shows the difference in the forelimb, and PC2 shows the difference in the time dimension.

Finally, I got genes between different Control situations. The screening criterion is padj<0.05, and the absolute value of log2FoldChange is greater than 2 or less than 0.5.  
  

Group  | Gene
----- | ----- 
Forelimb vs Hindlimb | SMAD5; FBXL21; PITX1; PCBD2; LOC107525383; SEC24A; JADE2; UBE2B; PPP2CA; FSTL4; ZCCHC10  
cs15 vs cs16 | LOC107525399
cs15 vs cs17 | LOC107525377; CATSPER3; SAR1B; UBE2B; VDAC1; FSTL4; ZCCHC10; AFF4


## 3.4  GO & KEGG

I tried to perform the GO and KEGG analysis on [Dvaid](https://david.ncifcrf.gov/), but these genes cannot be enriched in certain pathways.