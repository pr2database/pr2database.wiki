
A compilation of 18S rRNA primer sets for metabarcoding compiled from
the literature, mapped onto the reference SSU sequence for
*[Saccharomyces
cerevisiae](http://apollo.chemistry.gatech.edu/RibosomeGallery/S%20cerevisiae/SSU/3D%20structure%20based/index.html#S_cerevisiae.png)*
([FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071), 1799
nucleotides, first nucleotide marked as 1) .

Columns are as follows

| column            | definition                                                                                               |
| :---------------- | :------------------------------------------------------------------------------------------------------- |
| name              | original name of the primer                                                                              |
| region            | gene region targetted. Universal corresponds to primer sets that amplify both prokaryotes and eukaryotes |
| specificity       | is the primer specific of a group                                                                        |
| primer\_set\_name |                                                                                                          |
| fwd\_name         | forward primer name                                                                                      |
| fwd\_seq          | forward primer sequence                                                                                  |
| fwd\_start        | start of forward primer relative to [FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071)            |
| fwd\_end          | end of forward primer relative to [FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071)              |
| rev\_name         | reverse primer name                                                                                      |
| rev\_seq          | reverse primer sequence                                                                                  |
| rev\_start        | start of reverse primer relative to [FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071)            |
| rev\_end          | end of reverse primer relative to [FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071)              |
| length            | length of amplified sequence relative to [FU970071](https://www.ncbi.nlm.nih.gov/nuccore/FU970071)       |
| reference         | original reference where primer set was first defined                                                    |
| doi               | link to original paper                                                                                   |

Please report errors or primer sets not listed here in the [Issues page
of the PR2 database](https://github.com/vaulot/pr2_database/issues).

#### Contributors

Stefan Geisen: <S.Geisen@nioo.knaw.nl>  
Fréderic Mahé: <frederic.mahe@cirad.fr>  
Daniel Vaulot: <vaulot@gmail.com>

| region      | specificity | primer\_set\_name | fwd\_name           | fwd\_seq               | fwd\_start | fwd\_end | rev\_name           | rev\_seq                    | rev\_start | rev\_end | length | reference                            | doi                                                  |
| :---------- | :---------- | :---------------- | :------------------ | :--------------------- | ---------: | -------: | :------------------ | :-------------------------- | ---------: | -------: | -----: | :----------------------------------- | :--------------------------------------------------- |
| V4          |             | Zhan              | Uni18SF             | AGGGCAAKYCTGGTGCCAGC   |        549 |      568 | Uni18SR             | GRCGGTATCTRATCGYCTT         |        991 |     1009 |    461 | Zhan et al. 2013                     | <https://doi.org/10.1111/2041-210X.12037>            |
| V4          |             | Geisen            | 3NDF                | GGCAAGTCTGGTGCCAG      |        551 |      567 | 1132r               | CCGTCAATTHCTTYAART          |       1132 |     1149 |    599 | Geisen et al Meth Ecol Evol in press |                                                      |
| V4          |             | Brate1            | 3NDF                | GGCAAGTCTGGTGCCAG      |        551 |      567 | V4\_euk\_R1         | GACTACGACGGTATCTRATCRTCTTCG |        989 |     1015 |    465 | Brate et al. (2010)                  | <https://doi.org/10.1038/ismej.2010.39>              |
| V4          |             | Brate2            | 3NDF                | GGCAAGTCTGGTGCCAG      |        551 |      567 | V4\_euk\_R2         | ACGGTATCTRATCRTCTTCG        |        989 |     1008 |    458 | Brate et al. (2010)                  | <https://doi.org/10.1038/ismej.2010.39>              |
| V4          |             | Parfrey           | 515f                | GTGCCAGCMGCCGCGGTAA    |        561 |      579 | 1119r               | GGTGCCCTTCCGTCA             |       1144 |     1158 |    598 | Parfrey et al. 2014                  | <https://doi.org/10.3389/fmicb.2014.00298>           |
| V4          |             | Lambert           | 515F Univ short     | GTGYCAGCMGCCGCGGTA     |        561 |      578 | NSR951              | TTGGYRAATGCTTTCGC           |        935 |      951 |    391 | Lambert et al. ISME 2019             | <https://doi.org/10.1038/s41396-018-0281-z>          |
| V4-specific | non-metazoa | Bower             | UNonMetF            | GTGCCAGCAGCCGCG        |        561 |      575 | UNonMetR            | TTTAAGTTTCAGCCTTGCG         |       1120 |     1138 |    578 | Bower et al. 2004                    | <https://doi.org/10.1111/j.1550-7408.2004.tb00574.x> |
| Universal   |             | Needham           | 515f Univ           | GTGYCAGCMGCCGCGGTAA    |        561 |      579 | 926R                | CCGYCAATTYMTTTRAGTTT        |       1130 |     1149 |    589 | Needham & Fuhrman 2016               | <https://doi.org/10.1038/nmicrobiol.2016.5>          |
| V4          |             | Hugerth2          | 563f                | GCCAGCAVCYGCGGTAAY     |        563 |      580 | 1132r               | CCGTCAATTHCTTYAART          |       1132 |     1149 |    587 | Hugerth et al. (2014)                | <https://doi.org/10.1371/journal.pone.0095567>       |
| V4          |             | Bass              | V4\_1f              | CCAGCASCYGCGGTAATWCC   |        564 |      583 | TAReukREV3          | ACTTTCGTTCTTGATYRA          |        963 |      980 |    417 | Bass et al. (2016)                   | <https://doi.org/10.1111/1462-2920.13235>            |
| V4          |             | StoeckV4          | TAReuk454FWD1Â      | CCAGCASCYGCGGTAATTCC   |        564 |      583 | TAReukREV3          | ACTTTCGTTCTTGATYRA          |        963 |      980 |    417 | Stoeck et al (2010)                  | <https://doi.org/10.1111/j.1365-294X.2009.04480.x>   |
| V4          |             | StoeckV4          | TAReuk454FWD1Â      | CCAGCASCYGCGGTAATTCC   |        564 |      583 | V4RB                | ACTTTCGTTCTTGATYRR          |        963 |      980 |    417 | Balzano & Leterme 2015               | <https://doi.org/10.3354/ame01740>                   |
| V4          |             | PireddaV4         | TAReuk454FWD1Â      | CCAGCASCYGCGGTAATTCC   |        564 |      583 | V4 18S Next.Rev     | ACTTTCGTTCTTGATYRATGA       |        960 |      980 |    417 | Piredda et al. (2017)                | <https://doi.org/10.1093/femsec/fiw200>              |
| V4-specific | ciliates    | Vannini           | Claudia Vannini (F) | CCAGCASCCGCGGTAATWCC   |        564 |      583 | Claudia Vannini (R) | TCTGRTYGTCTTTGATCCCYTA      |        981 |     1002 |    439 | Boscaro et al. 2017                  | <https://doi.org/10.1007/s00248-016-0912-8>          |
| V4          |             | Hadziavdic1       | F-566               | CAGCAGCCGCGGTAATTCC    |        565 |      583 | R-1200              | CCCGTGTTGAGTCAAATTAAGC      |       1178 |     1199 |    635 | Hadziavdic et al. (2014)             | <https://doi.org/10.1371/journal.pone.0087624>       |
| V4          |             | Moreno            | EUKAF               | GCCGCGGTAATTCCAGCTC    |        570 |      588 | EUKAR               | CYTTCGYYCTTGATTRA           |        963 |      979 |    410 | Moreno et al. (2018)                 | <https://doi.org/10.1016/j.ijheh.2017.10.008>        |
| V4          |             | Comeau            | E572F               | CYGCGGTAATTCCAGCTC     |        571 |      588 | E1009R              | AYGGTATCTRATCRTCTTYG        |        989 |     1008 |    438 | Comeau et al. (2011)                 | <https://doi.org/10.1371/journal.pone.0027492>       |
| V4          |             | Kim               | Nex\_18S\_0587\_F   | CCGCGGTAATTCCAGCTC     |        571 |      588 | Nex\_18S\_0964\_R   | GATCCCYYAACTTTCGTTCTTGA     |        967 |      989 |    419 | Kim et al. 2016                      |                                                      |
| V4          |             | Pawlowski         | Nex\_18S\_0587\_F   | CCGCGGTAATTCCAGCTC     |        571 |      588 | S12.2R              | GACTACGACGGTATCTRATC        |        996 |     1015 |    445 | Pawlowski and Smirnov unpublished    |                                                      |
| V4          |             | Mangot            | NSF563              | CGCGGTAATTCCAGCTCCA    |        572 |      590 | NSR951              | TTGGYRAATGCTTTCGC           |        935 |      951 |    380 | Mangot at al. (2013)                 | <https://doi.org/10.1111/1462-2920.12065>            |
| V4          |             | Hadziavdic2       | A-528F              | GCGGTAATTCCAGCTCCAA    |        573 |      591 | R-952               | TTGGCAAATGCTTTCGC           |        935 |      951 |    379 | Hadziavdic et al. (2014)             | <https://doi.org/10.1371/journal.pone.0087624>       |
| V4-specific | haptophyta  | Egge              | A-528F              | GCGGTAATTCCAGCTCCAA    |        573 |      591 | PRYM01+7            | GATCAGTGAAAACATCCCTGG       |        948 |      968 |    396 | Egge, E., et al. (2013)              | <https://doi.org/10.1371/journal.pone.0074371>       |
| V4          |             | Hugerth1          | 574\*f              | CGGTAAYTCCAGCTCYV      |        574 |      590 | 1132r               | CCGTCAATTHCTTYAART          |       1132 |     1149 |    576 | Hugerth et al. (2014)                | <https://doi.org/10.1371/journal.pone.0095567>       |
| V4          |             | Venter            | 590F                | CGGTAATTCCAGCTCCAATAGC |        574 |      595 | 1300R               | CACCAACTAAGAACGGCCATGC      |       1272 |     1293 |    720 | Venter et al 2017                    | <https://doi.org/10.1016/j.protis.2017.03.005>       |
| V4-specific | diatoms     | Zimmerman         | D512for             | ATTCCAGCTCCAATAGCG     |        579 |      596 | D978rev             | GACTACGATGGTATCTAATC        |        996 |     1015 |    437 | Zimmermann et al. 2011               | <https://doi.org/10.1007/s13127-011-0050-6>          |
| V4-specific | cercozoa    | Harder            | Cerc479F            | TGTTGCAGTTAAAAAGCTCGT  |        608 |      628 | Cerc750R            | TGAATACTAGCACCCCCAAC        |        871 |      890 |    283 | Harder et al. (2016)                 | <https://doi.org/10.1038/ismej.2016.31>              |
| V4          |             | Simon             | EK-565F-NGS         | GCAGTTAAAAAGCTCGTAGT   |        612 |      631 | UNonMetR            | TTTAAGTTTCAGCCTTGCG         |       1120 |     1138 |    527 | Simon et al. 2015 EMI (and ISME)     |                                                      |
| V4          |             | Hugerth3          | 616f                | TTAAAAVGYTCGTAGTYG     |        616 |      633 | 1132r               | CCGTCAATTHCTTYAART          |       1132 |     1149 |    534 | Hugerth et al. (2014)                | <https://doi.org/10.1371/journal.pone.0095567>       |
| V4          |             | Hugerth4          | 616\*f              | TTAAARVGYTCGTAGTYG     |        616 |      633 | 1132r               | CCGTCAATTHCTTYAART          |       1132 |     1149 |    534 | Hugerth et al. (2014)                | <https://doi.org/10.1371/journal.pone.0095567>       |
| V4-specific | chlorophyta | Moro              | ChloroF             | TGGCCTATCTTGTTGGTCTGT  |        822 |      842 | ChloroR             | GAATCAACCTGACAAGGCAAC       |       1295 |     1315 |    494 | Valiente Moro et al. (2009)          | <https://doi.org/10.1128/AEM.00509-09>               |
| V4-specific | diplonemids | Cannon            | DimA                | RGGGACRGGTGAAATAGGATG  |        893 |      913 | DimB                | CAAATTGAGCCGCAGACTCC        |       1168 |     1187 |    295 | Cannon, M.V. et al. (2018)           | <https://doi.org/10.1186/s40168-018-0581-6>          |
| Universal   |             | Wilkins           | 926wF               | AAACTYAAAKGAATTGRCGG   |       1130 |     1149 | 1392-R              | ACGGGCGGTGTGTRC             |       1628 |     1642 |    513 | Wilkins et al. 2013                  | <https://doi.org/10.1038/ncomms3457>                 |
| V9          |             | Amaral1           | 1380F               | CCCTGCCHTTTGTACACAC    |       1617 |     1635 | 1510R               | CCTTCYGCAGGTTCACCTAC        |       1773 |     1792 |    176 | Amaral Zettler et al (2009)          | <https://doi.org/10.1371/journal.pone.0006372>       |
| V9          |             | Amaral2           | 1389F               | TTGTACACACCGCCC        |       1626 |     1640 | 1510R               | CCTTCYGCAGGTTCACCTAC        |       1773 |     1792 |    167 | Amaral Zettler et al (2009)          | <https://doi.org/10.1371/journal.pone.0006372>       |
| V9          |             | PireddaV9         | 1388F               | TTGTACACACCGCCCGTCGC   |       1626 |     1645 | 1510R               | CCTTCYGCAGGTTCACCTAC        |       1773 |     1792 |    167 | Piredda et al. (2017)                | <https://doi.org/10.1093/femsec/fiw200>              |
| V9          |             | StoeckV9          | 1391F               | GTACACACCGCCCGTC       |       1628 |     1643 | EukB                | TGATCCTTCTGCAGGTTCACCTAC    |       1773 |     1796 |    169 | Stoeck et al (2010)                  | <https://doi.org/10.1111/j.1365-294X.2009.04480.x>   |
