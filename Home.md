# What is POTTR?

_Precision Oncology Treatment and Trial Recommender_ (POTTR) is an open-source, Perl-based **clinical decision support system** (CDSS) for recommending treatment for patients with advanced cancers, based on the results of tumour molecular profiling.  It is intended to produce outputs that can be used by oncology physicians to aggregate available evidence about potential treatment options.


# What does POTTR do?

POTTR integrates patient's genomic testing results to produce evidence-based recommendations. Based on molecular alterations, this tool:
1. Ranks potential therapies based on a selected evidence tiering (level of evidence) system;
2. Predicts drug sensitivity/resistance, taking into account all available evidence and variant interactions, and;
3. Preferentially selects and ranks therapies and selects clinical trials based on biomarker-matched evidence for a given tiering system.


# What is required to run POTTR?

POTTR runs on an UNIX-like system where Perl5 is installed.

As an expert system, POTTR requires a number of ontologies and knowledge bases to operate.
Before use, POTTR needs to be properly be configured (see CONFIGURATION section of [[POTTR Usage]]).

Note, POTTR does not implement a bioinformatics module to determine pathogenicity of individual variants by default.
The oncogenicity of each variant should be determined separately before calling POTTR.
In addition, POTTR is yet capable of handling complex clinical variables, apart from limited histology type determination. Full interpretation of clinical data is planned in future versions.


# How to use POTTR?

Please see [[POTTR Usage]] for details.


# How does POTTR make treatment recommendations?

Internally, POTTR is built on a purpose-built expert-system shell, using production rules to make inference on genomic alteration, clinical characteristics, and clinical evidence. The core reasoning mechanism behind POTTR is an inference tracking engine that forms the basis of evidence assessment.


# What is the current version of POTTR?

Version 0.92 - 3 September 2020

# Who wrote POTTR?

For bug fixes please contact [[me|https://www.garvan.org.au/people/fralin]].



# Disclaimer 

Specialist knowledge in oncology is constantly evolving. Making treatment recommendations
for cancer patients requires careful evaluation of clinical situations in its entirety.
Results produced by POTTR are STRICTLY FOR RESEARCH USE ONLY and CANNNOT SUBSITUTE for professional oncology advice. Using POTTR is WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND. Inappropriate use of this software may lead to harm.


