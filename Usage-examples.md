## K-mer statistics from a sequence file

Command:

`discount.sh -k 35 10M.fasta stats`

Example output:

```
==== Overall statistics ====
Number of buckets                    167,106
Distinct k-mers                  615,449,528
Unique k-mers                    578,469,365
Total abundance                  667,419,413
Mean abundance                         1.084
Max abundance                         16,881
Superkmer count                   53,609,198
Mean superkmer length                 12.450
==== Per bucket (minimizer) statistics ====
                          Mean  Min     Max     Std.dev
k-mers                    3682.989      1       23039   2680.032
abundance                 3993.988      1       24461   2908.654
superkmers                320.810       1       1841    182.905
```

The output can be written to a file in the following way:

`discount.sh -k 35 10M.fasta stats -o 10M_stats.txt`

Additional help:

`discount.sh --help`

`discount.sh stats --help`
