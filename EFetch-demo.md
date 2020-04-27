**Section 1, Retrieving data from NCBI with E-Utilities**
```
$ efetch -db nuccore -id NC_001501 -format gb > NC_001501.gb
```

EFetch is one of NCBI's "[E-Utilities](https://www.ncbi.nlm.nih.gov/books/NBK25499/)" that allows access to NCBI databases from the command line. Each utility (EInfo, ESearch, EPost, EFetch, ELink, EGQuery, ESpell, ECitMatch) has required parameters.

Your command line so far...
```
$ efetch
```
A required parameter for EFetch is "db", the database from which to retrieve records. The "nuccore" database is the "nucleotide" database.

Your command line so far...
```
$ efetch -db nuccore
```
TABLE 1 image 
The second required parameter for EFetch is "UID",  a "unique identifier" for entries in the database. This can be either a single UID or a comma-delimited list of UIDs.
```
-id NC_001501
```
```
-id NC_001501, NC_002549, NC_045512
```
In this example, the UID is "NC_001501", a NCBI RefSeq entry for "Moloney murine leukemia virus, complete genome".

Your command line so far...
```
$ fetch -db nuccore -id NC_001501
```
Sidebar: What is RefSeq?

RefSeq is the NCBI Reference Sequence database, "a comprehensive, integrated, non-redundant, well-annotated set of reference sequences including genomic, transcript, and protein".

[RefSeq FAQ](https://www.ncbi.nlm.nih.gov/books/NBK25499/)

Moving on...what does "-format gb" mean? You can set the format of the returned information. Here, we are interested in GenBank format.

Table 1 from NBK25499, a full list of allowed values for each database

For GenBank format,
```
-format gb
```
Your command line so far...
```
$ fetch -db nuccore -id NC_001501 -format gb
```

And finally...
```
> NC_001501.gb
```
The right-facing caret ">", creates the output file, which is named "NC_001501.gb". You could name this file whatever you want, like this...
```
> file_whatever_you_want
```
But, it's better to choose a useful name that tells you something about the data. In this case, it is RefSeq NC_001501, in GenBank format. This is the only part of this command line where you can type in something other than what the example shows and it would still "work".

Your finished command line.
```
$ efetch -db nuccore -id NC_001501 -format gb > NC_001501.gb
```
Questions
1. How would you modify this command line to retrieve from a different GenBank database (not nucleotide)? Which part of the command line would you change?
2. Do "NC_001501", "NC001501" and "NC_oo15o1" all refer to the same GenBank entry? How would you test this? Why does/doesn't it work?
3. In what other formats can you retrieve data?