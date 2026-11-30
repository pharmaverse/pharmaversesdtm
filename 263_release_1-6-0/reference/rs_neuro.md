# Disease Response and Clinical Classification Dataset-neuro

A SDTM RS dataset containing item-level Clinical Dementia Rating (CDR)
box scores for Alzheimer's Disease studies

## Usage

``` r
rs_neuro
```

## Format

A data frame with 18 columns:

- STUDYID:

  Study Identifier

- DOMAIN:

  Domain Abbreviation

- USUBJID:

  Unique Subject Identifier

- RSSEQ:

  Sequence Number

- RSTESTCD:

  Assessment Short Name

- RSTEST:

  Assessment Name

- RSCAT:

  Category for Assessment

- RSORRES:

  Result or Finding in Original Units

- RSSTRESC:

  Character Result/Finding in Std Format

- RSSTRESN:

  Numeric Result/Finding in Standard Units

- RSSTAT:

  Completion Status

- RSREASND:

  Reason Not Done

- RSLOBXFL:

  Last Observation Before Exposure Flag

- VISITNUM:

  Visit Number

- VISIT:

  Visit Name

- VISITDY:

  Planned Study Day of Visit

- RSDTC:

  Date/Time of Assessment

- RSDY:

  Study Day of Assessment

## Source

Constructed by admiralneuro developers

## Details

Disease Response and Clinical Classification Dataset-neuro

A SDTM RS dataset containing item-level Clinical Dementia Rating (CDR)
box scores for Alzheimer's Disease studies

Contains a set of 7 unique Test Short Names and Test Names:

|              |                                    |
|--------------|------------------------------------|
| **RSTESTCD** | **RSTEST**                         |
| CDR0101      | CDR01-Memory                       |
| CDR0102      | CDR01-Orientation                  |
| CDR0103      | CDR01-Judgment and Problem Solving |
| CDR0104      | CDR01-Community Affairs            |
| CDR0105      | CDR01-Home and Hobbies             |
| CDR0106      | CDR01-Personal Care                |
| RSALL        | Clinical Classification            |
