**Section 1, Retrieving data from NCBI with E-Utilities**
```
$ efetch -db nuccore -id NC_001501 -format gb > NC_001501.gb
```

EFetch is one of NCBI's "E-Utilities" that allows access to NCBI databases from the command line. Each utility (EInfo, ESearch, EPost, EFetch, ELink, EGQuery, ESpell, ECitMatch) has required parameters.

Your command line so far...
```
$ efetch
```
A required parameter for EFetch is "db", the database from which to retrieve records. The "nuccore" database is the "nucleotide" database.

Your command line so far...
```
$ efetch -db nuccore
```
