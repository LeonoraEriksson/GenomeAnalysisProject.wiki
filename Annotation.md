Structural annotation:
To set up the environment for running BRAKER
module load bioinfo-tools
module load augustus/3.2.3_Perl5.24.1
module load GeneMark/4.33-es_Perl5.24.1

(whilst in the working directory "structural_annotation" for BRAKER, copied the configuration file for AUGUSTUS)
source $AUGUSTUS_CONFIG_COPY
then, gave AUGUSTUS writing access to the configuration file)
chmod a+w -R /home/leono/GenomeAnalysis_Project/GenomeAnalysisProject/analyses/04_annotation/structural_annotation/augustus_config/species/

then copied GeneMark key to the home directory.
cp -vf /sw/bioinfo/GeneMark/4.33-es/snowy/gm_key $HOME/.gm_key

After the set-up in the working directory was done, I ran BRAKER through sbatch. 