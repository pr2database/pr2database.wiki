Aim
===

The PR2 database is now provided as a R package

Installation
============

Install from the GitHub web site using the devtools package

``` r
install.packages(devtools)
devtools::install_github("vaulot/pr2database")
```

    * installing *source* package 'pr2database' ...
    ** R
    ** data
    *** moving datasets to lazyload DB
    ** byte-compile and prepare package for lazy loading
    ** help
    *** installing help indices
      converting help for package 'pr2database'
        finding HTML links ... fini
        pr2                                     html  
    ** building package indices
    ** testing if installed package can be loaded
    *** arch - i386
    *** arch - x64
    * DONE (pr2database)
    In R CMD INSTALL

Loading the database
====================

The PR2 database is provided as a data frame (or a tibble). This is a join between the following tables: \* pr2\_main \* pr2\_taxonomy \* pr2\_sequence \* pr2\_metadata

``` r
library("pr2database")

pr2
#> # A tibble: 176,818 x 77
#>    pr2_main_id pr2_accession genbank_accessi~ start   end label species
#>          <int> <chr>         <chr>            <dbl> <dbl> <chr> <chr>  
#>  1           6 AB353770.1.1~ AB353770             1  1740 U     Unruhd~
#>  2           7 KC672520.1.1~ KC672520             1  1801 U     Leotio~
#>  3           9 AB284159.1.1~ AB284159             1  1765 U     Protop~
#>  4          11 AY123745.1.9~ AY123745             1   924 UC    Sordar~
#>  5          12 FJ355953.1.1~ FJ355953             1  1907 U     Knufia~
#>  6          14 U20610.1.104~ U20610               1  1040 U     Sticti~
#>  7          15 EU174976.1.8~ EU174976             1   853 U     Sordar~
#>  8          16 AJ875130.1.1~ AJ875130             1  1731 U     Enople~
#>  9          17 AM235536.1.1~ AM235536             1  1627 U     Uromyr~
#> 10          18 EU163792.1.1~ EU163792             1  1363 U     Tricho~
#> # ... with 176,808 more rows, and 70 more variables: chimera <int>,
#> #   chimera_remark <chr>, reference_sequence <int>, added_version <chr>,
#> #   removed_version <chr>, edited_version <chr>, edited_by <chr>,
#> #   edited_remark <chr>, remark <chr>, taxo_id <int>, kingdom <chr>,
#> #   supergroup <chr>, division <chr>, class <chr>, order <chr>,
#> #   family <chr>, genus <chr>, taxo_edited_version <chr>,
#> #   taxo_edited_by <chr>, taxo_removed_version <chr>, taxo_remark <chr>,
#> #   reference <chr>, seq_id <int>, sequence <chr>, sequence_length <int>,
#> #   ambiguities <int>, pr2_metadata_id <int>, gb_date <chr>,
#> #   gb_locus <chr>, gb_definition <chr>, gb_organism <chr>,
#> #   gb_taxonomy <chr>, gb_strain <chr>, gb_culture_collection <chr>,
#> #   gb_clone <chr>, gb_isolate <chr>, gb_isolation_source <chr>,
#> #   gb_specimen_voucher <chr>, gb_host <chr>, gb_collection_date <chr>,
#> #   gb_environmental_sample <chr>, gb_country <chr>, gb_lat_lon <chr>,
#> #   gb_collected_by <chr>, gb_note <chr>, pubmed_id <int>,
#> #   gb_publication <chr>, gb_authors <chr>, gb_journal <chr>,
#> #   eukref_publication <chr>, eukref_authors <chr>, eukref_journal <chr>,
#> #   eukref_name <chr>, eukref_source <chr>, eukref_env_material <chr>,
#> #   eukref_env_biome <chr>, eukref_biotic_relationship <chr>,
#> #   eukref_specific_host <chr>, eukref_geo_loc_name <chr>,
#> #   eukref_notes <chr>, pr2_sample_type <chr>, pr2_sample_method <chr>,
#> #   pr2_ocean <chr>, pr2_latitude <dbl>, pr2_longitude <dbl>,
#> #   pr2_sequence_origin <chr>, pr2_size_fraction <chr>,
#> #   pr2_size_fraction_min <dbl>, pr2_size_fraction_max <dbl>,
#> #   metadata_remark <chr>
data("pr2")

print ("List of the different columns available - see the help of the package for information on each field")
#> [1] "List of the different columns available - see the help of the package for information on each field"
colnames(pr2)
#>  [1] "pr2_main_id"                "pr2_accession"             
#>  [3] "genbank_accession"          "start"                     
#>  [5] "end"                        "label"                     
#>  [7] "species"                    "chimera"                   
#>  [9] "chimera_remark"             "reference_sequence"        
#> [11] "added_version"              "removed_version"           
#> [13] "edited_version"             "edited_by"                 
#> [15] "edited_remark"              "remark"                    
#> [17] "taxo_id"                    "kingdom"                   
#> [19] "supergroup"                 "division"                  
#> [21] "class"                      "order"                     
#> [23] "family"                     "genus"                     
#> [25] "taxo_edited_version"        "taxo_edited_by"            
#> [27] "taxo_removed_version"       "taxo_remark"               
#> [29] "reference"                  "seq_id"                    
#> [31] "sequence"                   "sequence_length"           
#> [33] "ambiguities"                "pr2_metadata_id"           
#> [35] "gb_date"                    "gb_locus"                  
#> [37] "gb_definition"              "gb_organism"               
#> [39] "gb_taxonomy"                "gb_strain"                 
#> [41] "gb_culture_collection"      "gb_clone"                  
#> [43] "gb_isolate"                 "gb_isolation_source"       
#> [45] "gb_specimen_voucher"        "gb_host"                   
#> [47] "gb_collection_date"         "gb_environmental_sample"   
#> [49] "gb_country"                 "gb_lat_lon"                
#> [51] "gb_collected_by"            "gb_note"                   
#> [53] "pubmed_id"                  "gb_publication"            
#> [55] "gb_authors"                 "gb_journal"                
#> [57] "eukref_publication"         "eukref_authors"            
#> [59] "eukref_journal"             "eukref_name"               
#> [61] "eukref_source"              "eukref_env_material"       
#> [63] "eukref_env_biome"           "eukref_biotic_relationship"
#> [65] "eukref_specific_host"       "eukref_geo_loc_name"       
#> [67] "eukref_notes"               "pr2_sample_type"           
#> [69] "pr2_sample_method"          "pr2_ocean"                 
#> [71] "pr2_latitude"               "pr2_longitude"             
#> [73] "pr2_sequence_origin"        "pr2_size_fraction"         
#> [75] "pr2_size_fraction_min"      "pr2_size_fraction_max"     
#> [77] "metadata_remark"
```

Working the database
====================

The following examples makes use of the following libraries that need to installed

``` r
install.packages("dplyr")
install.package("ggplot2")
```

Selecting sequences from a specific taxon
-----------------------------------------

We want to have all the available sequences for the Mamiellophyceae *Ostreococcus*

``` r
  library(dplyr)
#> Warning: package 'dplyr' was built under R version 3.5.1
#> 
#> Attaching package: 'dplyr'
#> The following objects are masked from 'package:stats':
#> 
#>     filter, lag
#> The following objects are masked from 'package:base':
#> 
#>     intersect, setdiff, setequal, union

  # Filter only the sequences for which the column genus contains Ostreococcus
  pr2_ostreo <- pr2 %>% filter(genus == "Ostreococcus")

  # Select only the columns of interest
  pr2_ostreo <- pr2_ostreo %>% select(genbank_accession, species, pr2_sample_type, 
                                      pr2_latitude, pr2_longitude, sequence_length, sequence  )
  
  pr2_ostreo
#> # A tibble: 293 x 7
#>    genbank_accessi~ species pr2_sample_type pr2_latitude pr2_longitude
#>    <chr>            <chr>   <chr>                  <dbl>         <dbl>
#>  1 AF525872         Ostreo~ environmental           NA           NA   
#>  2 EU562149         Ostreo~ environmental           NA           NA   
#>  3 AY425309         Ostreo~ environmental           NA           NA   
#>  4 GQ426346         Ostreo~ culture                 NA           NA   
#>  5 KC583118         Ostreo~ environmental           NA           NA   
#>  6 JN862906         Ostreo~ culture                 NA           NA   
#>  7 JQ692065         Ostreo~ environmental          -43.3        -65.0 
#>  8 FR874749         Ostreo~ environmental           60.3          5.22
#>  9 FJ431431         Ostreo~ environmental           NA           NA   
#> 10 EU561670         Ostreo~ environmental          -35.0         23.7 
#> # ... with 283 more rows, and 2 more variables: sequence_length <int>,
#> #   sequence <chr>
```
