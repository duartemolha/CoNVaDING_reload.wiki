Welcome to the CoNVaDING reload

This is my ongoing improvements to the great work done by the CoNVaDING authors.
There are several improvements that I would want to see on the program going forward so I decided to fork the project and develop them myself.

I have cleaned up a lot of code and added a few features I would want to see on CoNVaDING that where not included in the original program

one such feature is a one-command option where a single command runs a set of bam files against a set of precalculated controls and runs all the way to the final report instead of having to run 3 or 4 sequential commands.

Another is better output files, such as bed files (formated with GFFtags) and additional information about the regions affected on the input bed file (i.e chr1 START END GENE Exon1-Exon2 DEL). 

For the majority of this program, the same usage applies. 
You can read all about it here:

[MolGenis CoNVaDING](https://molgenis.gitbooks.io/convading/)

For now the main additions to the original version are:

1. New run modes:
    - Mode: PipelineFromBams
    - Mode: PipelineFromCounts
    - Mode: addToControls

PipelineFromBams and PipelineFromCounts take in a folder containing bam files or norm-counts files (respectively) to analyze, an output folder for the report and a folder containing preprocessed controls as well as a bed file of the targets to analyze and runs the entire CoNVaDING pipeline. It is equivalent to running the 5 commands in sequence described by the original authors: 
StartWithBam >> StartWithMatchScore > StartWithBestScore > GenerateTargetQcList > CreateFinalList

REQUIRED arguments:

[-inputDir, -outputDir, -bed, -controlsDir]

OPTIONAL arguments:

[-rmDup, -sexChr, controlSamples]

[-regionThreshold, -ratioCutOffLow, -ratioCutOffHigh, -zScoreCutOffLow, -zScoreCutOffHigh, -sampleRatioScore]

[-percentageLessReliableTargets]

addToControls is a simple mode that is equivalent to StartWithBam and the addition of useSampleAsControl parameter. As the wording indicates it adds the normcounts for a set of input bam files to a defined control folder.

REQUIRED arguments:

[-inputDir, -outputDir, -bed]

OverWritten:

[-useSampleAsControl} this is necessarily true on this mode

[-controlsDir] This is set to the same as -outputDir

OPTIONAL arguments:

[-rmDup, ] 
(make sure that all the control files already present in the control folder where all calculated with or without -rmDup. a mix of the 2 in the control folders might bring unexpected results.
In the future, I might make the control files contain an indication of how their where originally calculated and get the software to automatically pick the control that where processed the same way as the input samples


