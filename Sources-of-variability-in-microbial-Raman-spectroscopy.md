# Introduction
This wiki outlines a single-cell Raman workflow to investigate the impact of different handling parameters on microbial Raman spectra. It show the workflow as used in Garcia-Timermans *et al.* (2018)
## Goal
New checks to see Raman Variability

  1) Reproducibility: Ecoli 2092 grown in LB and NB, in biological triplicates, 28°C, 120rmp. After 24h, cells are measured using FCM and fixed with PFA. They are measured that day (day1, all samples). Check biological triplicates grown in LB and NB  
  
  2) Storage effect:
    Ecoli 2092 grown in LB and NB, in biological triplicates, 28°C, 120rmp. After 24h, cells are measured using FCM and fixed with PFA. They are measured that day (day1, all samples) and stored in PBS and measured again on day5(NB rep3, LBrep1) and day12(NB rep3, LBrep1)
      
  3) Dry effect
   Ecoli 2092 grown in LB, 28°C, 120rmp. After 24h, cells are measured using FCM and fixed with PFA. Some drops of 2µ are put in a silica slide. They dry in around 10 minutes. Cells are immediately measured (0h) and then at 3h and 6h
   
  4) Spin effect
  Another sample from 'Dry effect' (same culture) fixed in the same way but resuspended with PBS 6 extra times. To check 1spin-6spin, we will use 2092_0h_1spin


Strain | Replicates/Treatment | User | Growth conditions
-------|------------|------|------------------
E. coli LMG 2092 | 1,2,3 | CGT | NB, 28°C 120rmp
E. coli LMG 2092 | 1,2,3 | CGT | LB, 28°C 120rmp
E. coli LMG 2092 | 1 | CGT | LB, 28°C 120rmp

## Procedure
For each dataset, we will look at the spectra, preprocess. We then will cut the peak at $\sim 1000~\text{cm}^{-1}$ (suspicious). Next, we will make dendrograms and cut at a height that will allow us to see the plots well. Then we will plot the spectra of each cluster.
Finally, we will use random forests (RF) to select the most relevant peaks for classification. We will also use the algorithm VSURF. Here, we will use the code from `RandomForest_RamanVariability`.