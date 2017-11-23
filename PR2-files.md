## The following flat files are provided for each release

* **pr2_mothur.zip** contains two files for use with Qiime or Mothur.
  + pr2_mothur.fasta contains all sequences in fasta format with the accession in the description line
  + pr2_mothur.tax contains the taxonomy of each sequence separated from the accession number by a tabulation
      + Note :Qiime only use 7 taxonomical levels by default.
* **pr2_UTAX.zip** contains one fasta file with the accession number of the sequence and its full taxonomy on the description line in the UTAX format. It is suitable to use with USEARCH and VSEARCH.
* **pr2_taxo_long.zip** contains one fasta file with the accession number of the sequence, the name of the sequence and its full taxonomy on the description line. It is suitable to build a local database for BLAST search
* **pr2_metadata.zip** contains a tabulation separated file with all the metadata from genbank as well as annotation made to the PR2 database.
* **pr2_merged.zip** contains a tabulation separated file the full PR2 database including sequences, taxonomy and metadata.

* [Link to latest release](https://github.com/vaulot/pr2_database/releases)