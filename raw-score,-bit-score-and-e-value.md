For every blast hit, blast can report three metric, raw-score (also known as alignment score), bit-score and e-value, which are all calculated from the alignment and scoring matrix.

#### alignment score ####
The raw alignment score ``S`` is the objective function of the dynamic programming-based local sequence alignment in blast. It is calculated as the sum of the substitution scores looked up from the scoring matrix (BLOSUM62 by default) and the gap penalty.

#### bit-score ####
The bit-score ``S'`` is a linear transformation of alignment score. It normalized the alignment score by the following equation so that scores derived from different scoring matrix is comparable:

```
        lambda * S - ln (kappa)
S' = -----------------------
           ln (2)
```

where ``lambda`` and ``kappa`` (also denoted as ``K`` in some literature) are scoring matrix dependent. For BLOSUM62, ``lambda=0.267`` abd ``kappa=0.041``.

#### E-value ####
E-value ``E`` is a non-linear transformation of bit-score:

```
E = m * n * 2^( -S' )
```

where ``m`` and ``n`` are the length of query and database, respectively. 
While it is true that blast hits are ranked in ascending order of e-values, it is equally true that blast hits are ranked in descending order of alignment scores and bit-scores. 

#### Statistics in global sequence alignment ####
The alignment score is also the objective function of global sequence alignment, typically implemented by Needleman-Wunsch alignment. Unfortunately, the random distribution and hence the statistical properties of global alignment score remains poorly understood. Therefore, there is not yet a generalizable, close-form solution to calculate an E-value for global alignment.