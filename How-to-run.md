`newgrp def-ilafores`
`mkdir /home/def-ilafores/analysis/20230216_metagenome_test`
`cd /home/def-ilafores/analysis/20230216_metagenome_test`

`### generate datasets`
`mkdir -p data/testset-projet_PROVID19`
`for fq in /home/def-ilafores/analysis/projet_PROVID19/data/*.fastq.gz`
`do`
  `f=$(basename $fq)`
  `echo "running $f"`
  `zcat $fq | head -n 10000000 | gzip > data/testset-projet_PROVID19/$f`
`done`

`mkdir -p data/testset-projet_PROVID19/saliva_samples`
`for s in GQ1 GQ10 GQ11 GQ12 GQ13 GQ14 GQ15 GQ16 GQ17b GQ18 GQ19 GQ2 GQ20 GQ21 GQ22 GQ23 GQ24 GQ25 GQ26 GQ27 GQ28 GQ29 GQ3 GQ4 GQ5 GQ6 GQ7 GQ8 GQ9`
`do`
    `mv data/testset-projet_PROVID19/*.${s}_*.fastq.gz data/testset-projet_PROVID19/saliva_samples/`
`done`

`mkdir -p data/testset-projet_PROVID19/feces_samples`
`for s in GQ32 GQ33 GQ34 GQ35 GQ36 GQ37 GQ38 GQ39 GQ40 GQ41 GQ42 GQ43 GQ44 GQ45 GQ46 GQ47 GQ48 GQ49 GQ50 GQ52 GQ53 GQ54 GQ55 GQ56`
`do`
    `mv data/testset-projet_PROVID19/*.${s}_*.fastq.gz data/testset-projet_PROVID19/feces_samples/`
`done`

`export ILL_PIPELINES=/net/nfs-ip34/home/def-ilafores/programs/ILL_pipelines`

`#### provid19 saliva`

`# run preprocess on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/preprocess`
`mkdir -p testset-projet_PROVID19-saliva/preprocess`
`bash $ILL_PIPELINES/generateslurm_preprocess.kneaddata.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/saliva_samples/sample_provid19.saliva.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess \`
`--db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/host_genomes/GRCh38_index/grch38_1kgmaj \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--bowtie2_options "--very-sensitive" \`
`--slurm_walltime "6:00:00"`
`sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocess.kneaddata.slurm.sh`

`# run functional profile (humann3) on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/functionnal_profile`
`mkdir -p testset-projet_PROVID19-saliva/functionnal_profile`
`bash $ILL_PIPELINES/generateslurm_functionnal_profile.humann.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/functionnal_profile \`
`--search_mode prot \`
`--prot_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/uniref \`
`--utility_map_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/utility_mapping/ \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--slurm_walltime "6:00:00"`
`sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/functionnal_profile/functionnal_profile.prot.slurm.sh`

`# run kmer based taxonomic abundance (sourmash) on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash`
`mkdir -p testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash`
`bash $ILL_PIPELINES/generateslurm_taxonomic_abundance.sourmash.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash \`
`--SM_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/sourmash_db \`
`--SM_db_prefix genbank-2022.03 \`
`--kmer 51 \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--slurm_walltime "06:00:00"`
`sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash/sourmash.slurm.sh`

`# run marker gene based taxonomic abundance (metaphlan) on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan`
`mkdir -p testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan`
`bash $ILL_PIPELINES/generateslurm_taxonomic_abundance.metaphlan.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan \`
`--db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/metaphlan4_db/mpa_vOct22_CHOCOPhlAnSGB_202212 \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--slurm_walltime "06:00:00"`
`sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan/metaphlan.slurm.sh`

`# run assembly and binning (metawrap) on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/logs`
`rm -fr testset-projet_PROVID19-saliva/assembly`
`rm -fr testset-projet_PROVID19-saliva/binning`
`rm -fr testset-projet_PROVID19-saliva/refinement`
`bash $ILL_PIPELINES/generateslurm_assembly_bin_refinement.metawrap.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--refinement_min_compl 30 --refinement_max_cont 25`
`sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/assembly_bin_refinement.metawrap.slurm.sh`

`# run bin dereplication (dRep) locally`
`rm -fr testset-projet_PROVID19-saliva/drep`
`mkdir -p testset-projet_PROVID19-saliva/drep`
`bash $ILL_PIPELINES/generateslurm_dereplicate_bins.sh \`
`-bin_path_regex "/net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/bin_refinement/GQ*/metawrap_30_25_bins/*.fa" \`
`-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`-a ANImf -comp 30 -con 25`
`bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/submit_dRep.slurm.sh`

`# run bin annotation (metawrap, gtdbtk, microbeannotator) locally`
`rm -fr testset-projet_PROVID19-saliva/annotation`
`mkdir testset-projet_PROVID19-saliva/annotation`
`bash $ILL_PIPELINES/generateslurm_annotate_bins.sh \`
`-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/annotation \`
`-drep /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/dereplicated_genomes \`
`-ma_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/MicrobeAnnotator_DB \`
`-gtdb_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/GTDB/release207_v2 \`
`--slurm_email "jean-francois.lucier@calculs.ca"`
`bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/annotation/submit_annotate.slurm.sh`

`# run bin quantification (salmon, metawrap) locally`
`rm -fr testset-projet_PROVID19-saliva/quantify`
`mkdir -p testset-projet_PROVID19-saliva/quantify`
`bash $ILL_PIPELINES/generateslurm_quantify_bins.sh \`
`-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/quantify \`
`-drep /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/dereplicated_genomes \`
`-sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--slurm_email "jean-francois.lucier@calculs.ca"`
`bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/quantify/submit_quantify.slurm.sh`

`#### optional ####`

`# run taxonomic abundance (kraken) on compute nodes`
`rm -fr testset-projet_PROVID19-saliva/taxonomic_profile`
`mkdir -p testset-projet_PROVID19-saliva/taxonomic_profile`
`bash $ILL_PIPELINES/generateslurm_taxonomic_profile.sample.sh \`
`--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile \`
`--slurm_email "jean-francois.lucier@calculs.ca" \`
`--slurm_walltime "04:00:00"`

`# run bug list (kreports, krakentools) locally`
`rm -fr testset-projet_PROVID19-saliva/taxonomic_profile.all`
`mkdir -p testset-projet_PROVID19-saliva/taxonomic_profile.all`
`bash $ILL_PIPELINES/generateslurm_taxonomic_profile.allsamples.sh \`
`--kreports '/net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile/*/*_bracken/*_bracken_S.kreport' \`
`--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile.all \`
`--bowtie_index_name testset-projet_PROVID19-saliva_idx \`
`--chocophlan_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/chocophlan \`
`--slurm_threads 24 --slurm_mem 30G --slurm_walltime 2:00:00`

