### AIM

Try to achieve the procedures and results from the paper named <**Transcriptomic and epigenomic characterization of the developing bat wing**> and use data to characterize the genetic differences that underlie divergence in bat forelimb and hindlimb development.


### STEP WITH SOFTWARES 

deadline | step | software | time | cores | status
-------- | ------- | -------- | -------- | -------- | --------
4-10 | RNA Preprocessing: QC | FastQC | 1~10 min | - | Completed
4-10 | RNA Preprocessing: Trimming | Trimmomatic | ~1-10 min per file | 2 | Completed
4-10 | DNA & RNA Preprocessing: QC | FastQC | 1~10 min | - | Completed
4-14 | DNA Assembly | SOAPdenovo | ~1h | 12 | Completed
4-14 | Assembly quality assessment | MUMmerplot | < 5min | 1 | Completed
4-15 | Assembly quality assessment | Quast | - | - | Incompleted
4-24 | RNA Assembly | Trinity | ~1.5h | 2 | Incompleted
4-24 | Assembly quality assessment | MUMmerplot | < 5min | 1 | Incompleted
4-24 | Assembly quality assessment | Quast | - | - | Incompleted
4-30 | Soft repeatMasKer | repeatmasker | 12h | 2 | Completed
5-1 | Hard repeatMaster | repeatmasker | 12 | 2 | Completed
5-3 | Mapping | STAR | - | - | Incompleted
5-6 | Annotation | BRAKER | - | - | Incompleted
5-8 | Functional Annotation | eggNOGmapper | - | - | Incompleted
5-10 | Differential Expression | Deseq2(R) | - | - | Incompleted
5-12 | GO term analysis(optional) | - | - | - | Incompleted
 

### FLOW CHART

![Flow Chart](https://user-images.githubusercontent.com/51233265/113675996-3c9ef300-96bc-11eb-9194-6a742281586b.png)


