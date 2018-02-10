## Condensed list of changes for database structure 

PR2 version | Table | Field | Added/Removed | Comment  
--- | --- | --- | ---  | ---
4.9 | pr2_metadata | reference_sequence | M | designate sequences that can be used as reference e.g. for alignment
4.8 | pr2_main, taxo | xx_date | R | redundant with xx_version fields
  | pr2_sequence | sequence_length |  | Minimum length is now 500 bp.
