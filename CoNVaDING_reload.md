Welcome to the CoNVaDING reload

This is my ongoing improvements to the great work done by the CoNVaDING authors.
There are several improvements that I would want to see on the program going forward so I decided to fork the project and develop them myself.

I have cleaned up a lot of code and added a few features I would want to see on CoNVaDING that were not included in the original program

one such feature is a one-command option where a single command runs a set of bam files against a set of precalculated controls and runs all the way to the final report instead of having to run 3 or 4 sequential commands.

Another is better output files, such as bed files (formatted with GFFtags) and additional information about the regions affected on the input bed file (i.e chr1 START END GENE Exon1-Exon2 DEL). 

Also, in addition to calculating coverage from input bam files, CoNVaDING_reload also accepts CRAM files and the default count engine is MOSdepth.

For the majority of this program, the same usage applies. 
You can read all about it here:

[MolGenis CoNVaDING](https://molgenis.gitbooks.io/convading/)

For now the main additions to the original version are:

1. New run modes:
    - Mode: PipelineFromBams
    - Mode: PipelineFromCounts
    - Mode: addToControls

PipelineFromBams and PipelineFromCounts take in a folder containing bam files or counts files (respectively) to analyze, an output folder for the report and a folder containing preprocessed controls as well as a bed file of the targets to analyze and runs the entire CoNVaDING pipeline. It is equivalent to running the 5 commands in sequence described by the original authors:
PipelineFromBams:
1. StartWithBam
2. StartWithAvgCount
3. StartWithMatchScore
4. StartWithBestScore
5. GenerateTargetQcList
6. CreateFinalList

PipelineFromCounts
1. StartWithAvgCount
2. StartWithMatchScore
3. StartWithBestScore
4. GenerateTargetQcList
5. CreateFinalList


REQUIRED arguments:
[-inputDir ( folder of BAM/CRAM files for PipelineFromBams or AverageCounts for PipelineFromCounts ) ]
[-outputDir, -bed, -controlsDir, -fasta (if inputs folder contains CRAM files)]

OPTIONAL arguments:

[-rmDup, -sexChr, -controlSamples]

[-regionThreshold, -ratioCutOffLow, -ratioCutOffHigh, -zScoreCutOffLow, -zScoreCutOffHigh, -sampleRatioScore]

[-percentageLessReliableTargets]

addToControls is a simple mode that is equivalent to StartWithBam and the addition of useSampleAsControl parameter. As the wording indicates it adds the normcounts for a set of input bam files to a defined control folder.

1. StartWithBam --useSampleAsControl
2. StartWithAvgCount
Output is Normalised counts on Control Folder (same as output folder) for all input BAMs/CRAMS files

REQUIRED arguments:

[-inputDir, -outputDir or --controlsDir , -bed, -fasta (if inputs folder contains CRAM files)]]

OverWritten:

[-useSampleAsControl] this is necessarily true on this mode

[-controlsDir] This is set to the same as -outputDir and vice versa

OPTIONAL arguments:

[-rmDup] 
(make sure that all the control files already present in the control folder where all calculated with or without -rmDup. a mix of the 2 in the control folders might bring unexpected results.
In the future, I might make the control files contain an indication of how their where originally calculated and get the software to automatically pick the control that where processed the same way as the input samples


For both the addToControls and PipelineFromBams, from release 1.4, samtools depth is replaced with mosdepth as so there are a few more options:

[-mosdepth-fast-mode or -fastmode] (default) negatable with [-nomosdepth-fast-mode] - the -x argument in mosdepth. You can read more about it in their repo [mosdepth](https://github.com/brentp/mosdepth)
[-samtools-depth] - reverts to original calculation method of samtools depth

2. One of the things that I thought as a bit bad about the input bed file for CoNVaDING was that the name of the bed file needed to be the same for each gene being targeted. This way the output of the found regions would call the intervals but it did not indicated with of the parts of the gene where affected (ie exon1).
chr16 23641109 23641310 PALB2

chr16 23638069 23638129 PALB2

What I have implemented is support for using the 5th column of the input bed file to display the region being affected, for example:

chr16 23641109 23641310 PALB2 exon1 -

chr16 23638069 23638129 PALB2 exon2 -

chr16 23637849 23637952 PALB2 exon3 -

chr16 23634861 23636334 PALB2 exon4 -

this way the output contains both the start and end of the aberration but also the exons affected:

chr16 23641109 23638129 PALB2 exon1-exon2

In addition to the regular text files output, the script now also outputs a bed files for all aberrations included in each file (long, short and final); These bed files use the GFFtag formatting for IGV to allow it to display all metadata associated with the call on hovering (i.e n targets, shappiro passed targets, etc...)

Converted from using hardcoded temporary files and used FILE::Temp perl module instead that deals automatically with temp file cleanup and I cleaned up LOTS AND LOTS OF code and removal of global variables that made the code difficult to understand and run on a pipeline mode as variables would get rewritten in a non-trivial way. 
I understand this probably makes the code a fair amount distinct from the original software so I do not think I will be pulling from it very often (unless the authors implement from really nice new capabilities to the software. 
