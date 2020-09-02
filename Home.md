Precision Oncology Treatment and Trial Recommender (POTTR) is a Perl-based clinical decision-support system (CDSS) for recommending cancer treatment based on tumour molecular profiling results.  POTTR produces evidence-based recommendations based on results of molecular alterations from genomic panel testing.

POTTR (1) ranks potential therapies based on a selected evidence tiering (level of evidence) system, (2) predicts drug sensitivity/resistance, taking into account all available evidence and variant interactions, and (3) preferentially selects and ranks therapies and selects clinical trials based on biomarker-matched evidence for a given tiering system.

As an expert system, POTTR needs a number of ontologies and knowledge bases to operate. Prior to use, POTTR should be configured (see CONFIGURATION section of [POTTR Usage]).

By default, POTTR does not implement a bioinformatics module for determining pathogenicity of individual variants. The oncogenicity of variants should be determined prior to using this CDSS tool. In addition, POTTR is yet capable of handling clinical variables, apart from limited histology type determination (full clinical interpretation will be implemented in future versions).

Internally, POTTR is built upon a simple, customised expert-system shell to handle precision oncology encoded by production rules. The core reasoning mechanisms include an inference tracking engine, forming the basis of how clinical evidence are assessed.

See also:
* [[POTTR Usage]]

