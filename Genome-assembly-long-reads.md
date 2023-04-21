Canu:
For running Canu, I wrote an sbatch script "01_assembly_script.job".
I ran Canu on the raw PacBio reads, since Canu applies Trimmomatic on the reads automatically so the reads will be trimmed within Canu.
For Canu, I specified that the input reads are pacbio reads.
For the estimated genome size, I put genomeSize = 36M since this is the size of longest scaffold achieved in the genome assembly of the paper I have as reference for this project. So I assumed this would be a reasonable estimation of the size.
I set the corMaxEvidenceErate parameter to =15, this was recommended by Canu in the Canu FAQ for data of plant genomes which is what I am dealing with in this project.

