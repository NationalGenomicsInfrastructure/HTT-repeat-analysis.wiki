Welcome to the HTT-repeat-analysis wiki!

To try the software, download the code and test data:

`git clone https://github.com/NationalGenomicsInfrastructure/HTT-repeat-analysis.git`

Next, make sure the package R package 'seqinr' is installed. If so, launch R and load the source code:

`> source("htt_code.R")`

The file 'htt_code.R' contains all the code needed to execute the analysis of repeat regions in the HTT gene using the amplification-free enrichment protocol for PacBio SMRT seqeuncing. The following command executes all steps of the analysis on four replicate samples (Genscript DNA), where the raw data is present in the 'CCS_reads' folder:

`> extractRepeatsHTTsamples()`

The output files are written to the folder 'analysis_results'. To produce histograms and repeat-content plots for the data, execute the following command once all output files have been created:

`> plotRepeatsInHTTamples()`
