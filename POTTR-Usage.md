# NAME

pottr - Precision Oncology Therapy and Trial Recommender

# SYNOPSIS

    pottr [options] [catype:``cancer-type''] [molecular_alterations]

For example:

    pottr [options] 'catype:Breast Cancer' 'ESR1:protein_expression' 'TP53:R175H'
    pottr [options] 'catype:Colorectal Cancer' 'BRAF:V600E' 'TP53:R175H'
    pottr [options] 'catype:Non-small cell lung cancer' 'EGFR:L858R' 'EGFR:T790M'
     
    pottr [options]  # Reads cancer type (catype:) and molecular alterations from STDIN

# OPTIONS

Basic Options:

     -?    --help                This help message 
           --man                 Full documentation
     -c    --config-file         Specifiy the configuration file
    

Options for formatting output :                               

    -w    --web-output          Produce HTML outputs, including debugging reports
          --webpage             Produce a HTML web page
          --export-trials-list=<file>   
                                Export clinical trial list to <file>
    -p    --clinical-report     Produce a clinical report based on biomarker/molecular profile
          --title               Title of the report (e.g., patient name)
    -t    --export-tsv          Export recommendations as in Tab-Separated Value (TSV) format 
                                

Options for displaying individual sections:                               

    -C    --interpret-catypes   Generation interpretation of cancer types after ontology expansion
    -V    --interpret-variants  Generation interpretation of gene variants after ontology expansion
    -E    --list-evidence       Generation list of evidence matched to the patient's tumour genomic profile
    -R    --list-therapies      Generation list of therapies matching patient's tumour genomic profile
    -T    --list-trials         Generation list of clinical trials patient's tumour genomic profile

Options for debugging:                              

    -q    --quiet               Quiet output (default)
    -v    --verbose  --debug    List all facts and reasoning iterations for debugging
    -r    --print-rules         List all production rules 
          --modules             Select specific POTTR modules to run (internal use only)
    
                                

# DESCRIPTION

Precision Oncology Treatment and Trial Recommender (POTTR) is a clinical decision support system (CDSS) for recommending cancer treatment based on tumour molecular profiling results.
POTTR produces evidence-linked interpretation to the results of molecular alterions from a patient's next generation sequencing (NGS) panel assays.

POTTR (1) ranks potential therapies based on a selected evidence tiering (level of evidence) system, 
(2) predicts drug sensitivity/resistance, taking into account all available evidence and variant interactions, and 
(3) preferentially selecting and ranks clinical trials based on biomarker-matched evidence for a given tiering system.

As an expert system, POTTR requires a number of ontologies and knowledge bases to operate. 
Prior to use, POTTR should be configured (see CONFIGURATION section).

By default, POTTR does not implement an bioinformatics module for determining pathogenicity of each variant.
For genomic biomarkers, the oncogenicity of variants should be determined prior to clinical interpretation.
At present, POTTR also does not consider other clinical variables apart from limited histology type (full clinical interpretation will be implemented gradually in future versions).

Internally, POTTR is built upon a customised expert system shell to handle precision oncology encoded by production rules.
The core reasoning mechanisms include a inference tracking system, which form the basis of evidence grading assesments.

## INPUT

Data input into POTTR is either be passed through command line argument or via standard input (one line per alteration or attributes, separated by LF).

The format is \`\`catype:cancer\_type'' or \`\`biomarker:alteration''. 
The format of biomarker and molecular alteration are determined by evidence knowledge base. 

Example of inputs that are recognised by POTTR:

- catype:Breast Cancer                - specifies a specific cancer type
- catype:Solid tumour                 - specifies a solid tumour
- EGFR:L858R                          - a simple mutation (p. notation by default)
- BRCA1:oncogenic\_mutation            -- an unspecified oncogenic mutation
- BRCA1:oncogenic\_mutation,germline   -- as above but germline
- FGFR1:amplification                 -- an gene amplification event 
- CDKN2A:deletion                     -- a (homozygous) gene deletion event 
- ROS1:fusion                         -- a unspecified fusion 
- ALK:ALK--EML4 fusion                -- a specific fusion    
- tumuor\_mutational\_burden:high       -- a specific genomic feature as biomarker
- ESR1:protein\_expression             -- a protein expression (ER IHC-positive)
- ERBB2:overexpression                -- a HER2 overexpression (HER2 IHC 3+)
- RB1:loss\_of\_protein\_expression      -- a protein expression (RB1 IHC-negative)

## OUTPUT

- Section: \`\`CANCER TYPES MATCHED'' - reports details of biomarker after ontology expansion.
- Section: \`\`BIOMARKER ALTERATIONS'' - reports details of biomarker after ontology expansion.
- Section: \`\`THERAPY SENSITIVITY/RESISTANCE'' - given a genomic profile and cancer type, summarises the report of sensitivity and resistance to therapy/therapy classes.
- Section: \`\`EVIDENCE OF BIOMARKER-MATCHED THERAPIES'' - list of evidences matched in knowledge base with respect to given biomarker alterations.
- Section: \`\`BIOMARKER-MATCHED CLINICAL TRIALS''
    - Rank 
    - Trial ID - unique identifier of the trial 
    - Drugs - Full title of the trial                                                                                
    - Drugs - list of drugs (and drug combinations) studied in this trial                                  
    - Drug classes  - list of drug classes (and combinations) studied in this trial
    - Transitive class efficacy tier, Transitive efficacy tier, Drug maturity tier, Drug class maturity tier, Combo maturity tier, and Combo class maturity tier - metrics used for ranking preferentially identified trials.
    - Health conditions  - matched cancer types
    - Location / Postcodes                        

# CONFIGURATION

The default configuration file is pottr\_config. The path of configuration file can be change 
by using the \`\`-c'' option via the command line.

An example configuration file is listed in pottr\_config.

## GLOBAL OPTIONS \[REQUIRED\] 

Synopsis:

    data_dir  =  data/
    cache_dir =  data/

Specification of \`\`data'' directories (database files) and \`\`cache'' directories (for storing intermediate files). 
The databases files are relative to these directories specified here.

## DISEASE ONTOLOGY \[REQUIRED\] 

Synopsis:

    disease-ontology-file = doid.obo

Disease ontology file is in the OBO ontology format, and the latest version can be obtained from https://disease-ontology.org/. 
Please follow the licesing requirements for details.

Note future versions will use a dedicated ontology for precision oncology to more closely align with clinical practice.

## VARIANT FEATURE FILE \[OPTIONAL\] 

Synopsis:

    variant-feature-file = feature_lookup.txt

This database is used for annotating gene features clinically relevant to decision making.

File format: tab-separated values (TSV) without header comprising entries:

- gene     - (string) HGNC gene symbol
- feature  - (string) gene feature, e.g., exon or specific protein domains.
- start\_aa - (integer) starting aa number.
- stop\_aa  - (integer) stopping aa number.
- comments - (string) user-specified comments. not processed 

    Example entry:
    ABL1    exon_7  382     443
      

## ONCOGENICITY INFERENCE/ASSERTION FILE \[OPTIONAL\]

Synopsis: 

    oncogenicity-rules-file = AnnotatedVariants.txt 

This optional database contains rules used for optional variant interpretation. This 
step is not essential for decision making if pathogenicity of a variant has been determined 
before POTTR is called. 

The following example demonstrates an excerpt translated from OncoKB pathogenicity database:

    EGFR:L858R => EGFR:oncogenic_mutation [CERTAIN:oncogenicity]
    EGFR:L858R => EGFR:gain-of-function_mutation [CERTAIN:mutation_effect]

## BIOMARKER EVIDENCE FILE \[REQIURED\] 

Synopsis: 

    therapy-evidence-database-name = TOPOGRAPH
    therapy-evidence-database-file = GIMRKB-master.tsv

This section specifies core evidence database. Multiple sections of evidence files are allowed.
However, the tiering system must be identical in all databases. 
Evidence from all knowledge bases will be assimilated and assessed.

FORMAT: tab-separated values (TSV) 

Fields:

- Date        - (String) Date of the particular entry, used for versioning.
- Tier        - (Requied) The tier of a particular evidence entry (See below)
- Biomarker   - Mame of the biomarker, such genes (e.g., EGFR), protein (e.g., 
                 CD274) or special biomarkers (e.g., Microsatellite instability).
                 Multiple alterations are allowed and separated by "+" (WITHOUT 
                 whitespace)
- Alteration  - (String) gene mutation (using HGVS nomenclature, p. notation by 
                 default if not specified), alteration of protein expression (e.g., 
                 ERBB2 overexpression), fusion (e.g., BCR-ABL1 fusion), etc. Multi-
                 ple alterations are allowed and separated by comma or semicolon. 
                 Co-alteration (of the same biomarker/gene) are joint by " and ".
                 Co-alteration (of the different biomarker/gene) are also joint 
                 by " and ", but will preceed with. Negation operators such as 
                 "except" or "not" are also allowed (e.g., "BRAF:alteration and 
                 NOT BRAF:V600")
- Tumour Type - (Also allowed: Cancer type). Specification of cancer type 
                 matching evidence Multiple tumour types allowed, separated by ";"
- Drugs       - List of therapies separated buy ";". Drug combinations should be
                  separated by " + "
- Comments    - (string) Not processed
- Evidence    - (string) List of evidence separated by ", ". Suggested using PMID 
                 and DOI (for publications) or NCT number (for early phase trials)

## EVIDENCE GRADING SECTION \[REQUIRED\]

Defining tiers for ranking treatment and clinical trial. The following section defines an example of configuration using OncoKB-like tiering system (i.e., 1 2 3 4 R1 R2).

    set tiers-list:1 1R 1B 1BR 2 2R 3 3R 3B 3BR 4 4R 4B 4BR R1 R2 R2B # Specification/list of tiers
    set tiers-list-resistance:R1 R2 R2B  # Specification/list of drug resistance tiers

Custom specification of different tier ranking methods: 

    set tier-ranking-mode:pedantic        => tier-rank-order:R1 R2 R2B 1 1R 1B 1BR 2 2R 3 3R 3B 3BR 4 4R 4B 4BR
    set tier-ranking-mode:conservative    => tier-rank-order:R1 1 R2 R2B 1R 1B 1BR 2 2R 3 3R 3B 3BR 4 4R 4B 4BR
    set tier-ranking-mode:liberal         => tier-rank-order:R1 1 1R 1B 1BR 2 2R 3 R2 R2B 3R 3B 3BR 4 4R 4B 4BR

## THERAPY DATABASE \[REQUIRED\] 

Synopsis:

    therapy-database-file = drug_database.txt                   
    

The therapy database consists of a TSV file with two fields:

- drug        - (string) preferred drug name, followed by synonyms, separated by '|'
- drug\_class  - (string) a string showing the immediate (primary) drug class name. 
  Multiple drug classes are allowed, separated by '; '

Example: 

    Afatinib|BIBW 2992|BIBW2992   EGFR_inhibitor,second_generation
    Alectinib|Alecensa|AF-802|AF802|CH5424802|RG7853|RO5424802    ALK_inhibitor,second_generation
    Savolitinib|AZD 6094|AZD6094|HMPL-504|Volitinib       MET_inhibitor,type_1
    Entrectinib|RXDX 101|RXDX-101|RXDX101|Rozlytrek ALK_inhibitor,third_generation; TRK_inhibitor,first_generation; ROS1_inhibitor

## THERAPY HIERARCHY DATABASE \[REQUIRED\] 

Synopsis:

    drug-class-hierarchy-file = drug_class_hierarchy.txt            

A simple, line-based, tab-separated database of taxonomic hierarchy of of therapy classes (is-a relationship). 
This is required for both therapy and trial search/matching.

    For example, the following entry:
    immune_checkpoint_blockade  <TAB>  immune_checkpoint_blockade,PD-1_targeting  <TAB>   anti-PD-1_monoclonal_antibody

indicate

    anti-PD-1_monoclonal_antibody IS-A immune_checkpoint_blockade,PD-1_targeting
    

and 

    immune_checkpoint_blockade,PD-1_targeting IS-A immune_checkpoint_blockade      

respectively

## CLINCAL TRIALS DATABASE \[OPTIONAL\]

Synopsis:

    clinical-trial-database-file = ANZCTR-potential-trial-summary.tsv  

Specify this file (or files) if clinical trial matching is required. 

The database (in TSV format) with title consists of the following fields:

- trial\_id                     -  (string) Unique Clinical trial ID
- trialacronym                 -  (Optional) clinical trial acronym
- phase                        -  (string) Phase of clinical trial
- studytitle                   -  (string) Title of the study
- drug\_list                    -  (strings) List of study drugs for matching, 
                                   separated by semicolon. Drug combinations 
                                   are allowed, separated by ' + ' (NB: spaces 
                                   before and after '+' sign are mandatory)
- drug\_classes                 -  (strings) List of drug classes (of the study 
                                   drugs), separated by semicolon. Drug classes 
                                   are defined in therapy database. Drug class 
                                   combinations are allowed.
=item \* healthcondition (aka catype) -  (strings) List of study drugs for matching, 
                                   separated by semicolon. 
- recruitmentstatus -  (string) Recruitment status
- postcode -  (string) Location/ZIP/Postcode. 
- ext\_weblink -  (string:URL) Link to external website (e.g., 
                                    clinicaltrials.gov or ANZCTR web page)

## TRIAL ELIGIBITIY FILTERING FILE \[OPTIONAL\]

Synopsis: 

    clinical-trial-eligibility-file = ANZCTR-trials-eligibility.tsv

TSV file specifying criteria specifying:

- trial\_id               - (string) Unique Clinical trial ID
- eligibility\_criteria   - trial filtering using POTTR rules

    For example:
    trial_id      eligibility_criteria
    NCT02857270   NRAS:alteration; catype:Melanoma
    NCT02857270   catype:Non-small cell lung cancer; (BRAF:alteration OR KRAS:alteration OR NRAS:alteration)
    NCT02857270   catype:colorectal cancer; BRAF:V600E

## THERAPY MATURITY FILE - \[OPTIONAL\] (EXPERIMENTAL) 

    Synopsis:
    
    therapy-maturity-database-file = drug_trial_phases_CTGOV.txt

Databases used to assess the maturity of therapy/therapy classes with respect to the stage of development.
These databases use TSV format (without title) containing the following fields in order:

- trial\_id  - unique trial identified or e.g., NCT0XXXXXXX or ACTRNXXXXXXXXX
- phase     - Phase of the trial (e.g., Phase 1, Phase 2, Phase 3, Phase 4)
- attribute - one of the following
               "drug" - drug listed in the trial
               "drug\_class" - drug classes of the drug listed in the trial
               "combo" - combination of drugs used in the trial
               "combo\_class" - classes of combination of drugs used in the trial
- therapy   - for drug (or drug class) combinations, separate each ingredient by 
               either " + " or "|"

    Example:
    NCT02151981     Phase 3 drug    Osimertinib
    NCT02151981     Phase 3 drug    Pemetrexed
    NCT02151981     Phase 3 drug_class      EGFR_inhibitor,third_generation
    NCT02151981     Phase 3 drug_class      antimetabolite
    NCT02151981     Phase 3 drug_class      platinum-based_antineoplastic_agent
    NCT02151981     Phase 3 combo   Carboplatin|Cisplatin|Pemetrexed
    NCT02151981     Phase 3 combo   Osimertinib
    NCT02151981     Phase 3 combo_class     antimetabolite|platinum-based_antineoplastic_agent
    NCT02151981     Phase 3 combo_class     EGFR_inhibitor,third_generation

# RETURN VALUE

Returns 0 on success, non-zero if error

# DIAGNOSTICS

For debugging, use \`\`-v'' switch to examine the rules activated and facts at each iteration.

# EXAMPLES

# CITING POTTR

# DISCLAIMER AND WARNINGS

Specialist knowledge in oncology is constantly evolving. Making treatment recommendations  
for cancer patients requires  careful evaluation  of clinical situations in its entirety.  
Results produced by POTTR is  STRICTLY FOR RESEARCH USE ONLY  and  CANNNOT SUBSITUTE  for 
professional oncology advice. Using POTTR is WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND. 
Inappropriate use of this software may lead to harm.

# AUTHOR

For bug fixes, please contact: Dr. Frank Lin, MBChB, PhD, FRACP (f dot lin at garvan dot org 
dot au). Kinghorn Centre for Clinical Genomics, Garvan Institute of Medical Research, 
Sydney, Australia.

# COPYRIGHT AND LICENSE

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

# SEE ALSO
