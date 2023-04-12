**Project Plan**

**Aim of project**

The goal of this project is to create a draft whole-genome assembly of _Durio zibethinus_ (Durian fruit). I also aim to do a differential expression analysis, comparing different cultivars and tissue types of Durian, to identify which genes are involved in different processes within the fruit.

**Plan for analysis**


<table>
  <tr>
   <td><strong>Action</strong>
   </td>
   <td><strong>Program</strong>
   </td>
   <td><strong>Input</strong>
   </td>
   <td><strong>Output</strong>
   </td>
   <td><strong>Est. running time</strong>
   </td>
  </tr>
  <tr>
   <td colspan="5" ><span style="text-decoration:underline;">Reads preprocessing: trimming + quality check (before and after):</span>
   </td>
  </tr>
  <tr>
   <td>Illumina reads quality control
   </td>
   <td>FastQC
   </td>
   <td>fastq
   </td>
   <td>textfile quality report
   </td>
   <td>a couple of minutes
   </td>
  </tr>
  <tr>
   <td>Illumina preprocessing
   </td>
   <td>Trimmomatic
   </td>
   <td>fastq
   </td>
   <td>fastq
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Illumina reads quality control
   </td>
   <td>FastQC
   </td>
   <td>fastq
   </td>
   <td>textfile quality report
   </td>
   <td>a couple of minutes
   </td>
  </tr>
  <tr>
   <td colspan="5" ><span style="text-decoration:underline;">Genome assembly of PacBio reads:</span>
   </td>
  </tr>
  <tr>
   <td>Read genome assembly
   </td>
   <td>Canu
   </td>
   <td>fastq
   </td>
   <td>fasta
   </td>
   <td>17 h
   </td>
  </tr>
  <tr>
   <td>Map short-reads on assembly
   </td>
   <td>BWA
   </td>
   <td>assembly .fasta + short-read .fastq
   </td>
   <td>SAM
   </td>
   <td>1 h
   </td>
  </tr>
  <tr>
   <td>Convert from sam to bam
   </td>
   <td>SAMtools
   </td>
   <td>SAM
   </td>
   <td>BAM
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Improve draft genome with short-reads
   </td>
   <td>PILON
   </td>
   <td>assembly.fasta + BAM
   </td>
   <td>fasta
   </td>
   <td>30 min
   </td>
  </tr>
  <tr>
   <td>Assembly evaluation
   </td>
   <td>QUAST
   </td>
   <td>fasta
   </td>
   <td>Several evaluation files
   </td>
   <td>15 min
   </td>
  </tr>
  <tr>
   <td colspan="5" ><span style="text-decoration:underline;">RNAseq assembly and mapping:</span>
   </td>
  </tr>
  <tr>
   <td>RNA assembly
   </td>
   <td>Trinity
   </td>
   <td>fastq
   </td>
   <td>fasta
   </td>
   <td>5,5 h
   </td>
  </tr>
  <tr>
   <td>RNA mapping
   </td>
   <td>STAR
   </td>
   <td>assembly .fasta + rna assembly .fasta
   </td>
   <td>SAM
   </td>
   <td>15 min
   </td>
  </tr>
  <tr>
   <td colspan="5" ><span style="text-decoration:underline;">Annotation:</span>
   </td>
  </tr>
  <tr>
   <td>Mask repeats for accurate gene prediction
   </td>
   <td>RepeatMasker
   </td>
   <td>assembly .fasta
   </td>
   <td>fasta
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Structural annotation
   </td>
   <td>BRAKER
   </td>
   <td>assembly .fasta + rna assembly .fasta
   </td>
   <td>gene sequences .fasta
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Functional annotation
   </td>
   <td>EggNOGmapper
   </td>
   <td>genes .fasta
   </td>
   <td>functionally annotated genes
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td colspan="5" ><span style="text-decoration:underline;">Differential expression analysis:</span>
   </td>
  </tr>
  <tr>
   <td>Count reads that map to different genomic features
   </td>
   <td>HTSeq
   </td>
   <td>SAM
   </td>
   <td>count table
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Run differential expression analysis
   </td>
   <td>DESeq2
   </td>
   <td>count table
   </td>
   <td> 
   </td>
   <td> 
   </td>
  </tr>
</table>


Notes: Running Canu and Trinity seem to be the most time consuming steps

**Time frame**


<table>
  <tr>
   <td>Date
   </td>
   <td>Activity/Deadline
   </td>
   <td>Estimated total time
   </td>
  </tr>
  <tr>
   <td>29/3
   </td>
   <td>Project planning
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>12/4
   </td>
   <td><span style="text-decoration:underline;">Project planning + reads preprocessing</span>
<p>
<span style="text-decoration:underline;">Genome assembly</span>
<p>
Canu
   </td>
   <td><span style="text-decoration:underline;">5h</span>
<p>
<span style="text-decoration:underline;">23 h, (4h active time)</span>
<p>
19 h (17h run time)
   </td>
  </tr>
  <tr>
   <td>13/4
   </td>
   <td>BWA
<p>
SAMtools
<p>
PILON
<p>
QUAST
<p>
<span style="text-decoration:underline;">RNA assembly + mapping</span>
<p>
Trinity
   </td>
   <td>1.5h (1h run time)
<p>
30 min
<p>
1h (30 min run time)
<p>
45 min(15 min run time)
<p>
<span style="text-decoration:underline;">7h, (1-2h active time)</span>
<p>
6h (5.5h run time)
   </td>
  </tr>
  <tr>
   <td>14/4 <strong>Compulsory session</strong>
   </td>
   <td>STAR
   </td>
   <td>1h (15 min run time)
   </td>
  </tr>
  <tr>
   <td>18/4
   </td>
   <td><span style="text-decoration:underline;">Annotation</span>
<p>
RepeatMasker
<p>
BRAKER
   </td>
   <td><span style="text-decoration:underline;">6h</span>
   </td>
  </tr>
  <tr>
   <td>19/4
   </td>
   <td>EggNOGmapper
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>25/4
   </td>
   <td><span style="text-decoration:underline;">Differential exp. analysis</span>
<p>
HTSeq
<p>
DESeq2
   </td>
   <td><span style="text-decoration:underline;">4h</span>
   </td>
  </tr>
  <tr>
   <td>26/4
   </td>
   <td>Extra time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2/5 <strong>Compulsory session</strong>
   </td>
   <td>Extra time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>10/5
   </td>
   <td><span style="text-decoration:underline;">Prepare presentation + finish GitHub page</span>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>11/5
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>16/5
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>17/5
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


**The data**

Organism: _Durio zibethinus_


<table>
  <tr>
   <td><strong>Data</strong>
   </td>
   <td><strong>Cultivar</strong>
   </td>
   <td><strong>Tissue</strong>
   </td>
   <td><strong>Tool</strong>
   </td>
  </tr>
  <tr>
   <td>WGS
   </td>
   <td>Musang King
   </td>
   <td>Fruit stalk
   </td>
   <td>PacBio RS II
   </td>
  </tr>
  <tr>
   <td>WGS
   </td>
   <td>Musang King
   </td>
   <td>Fruit stalk
   </td>
   <td>Illumina HiSeq 2500
   </td>
  </tr>
  <tr>
   <td>RNA-seq
   </td>
   <td>Musang King
   </td>
   <td>Aril, leaf, stem, root
   </td>
   <td>Illumina HiSeq 2500
   </td>
  </tr>
  <tr>
   <td>RNA-seq
   </td>
   <td>Monothong, Puang Manee
   </td>
   <td>Aril
   </td>
   <td>Illumina HiSeq 2500
   </td>
  </tr>
</table>


**Data organization**

I have not had time to plan the data organization yet.
