1. Create working directory and initialise environment:
```
newgrp def-ilafores
mkdir /net/nfs-ip34//home/def-ilafores/analysis/20230216_metagenome_test
cd /net/nfs-ip34//home/def-ilafores/analysis/20230216_metagenome_test
export ILL_PIPELINES=/net/nfs-ip34/home/def-ilafores/programs/ILL_pipelines

```

2. Uploads your fastq to your working directory
```
mkdir -p data/testset-projet_PROVID19
cp /path/to/your/fastq /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/
```

3. Create a samplesheet detailling your samples. A samplesheet is a tab seperated files with 3 columns:

|           |                               |                               |
|-----------|-------------------------------|-------------------------------|
| sample1 	| /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/sample1.R1.fastq 	| /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/sample1.R2.fastq 	|
| sample2 	| /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/sample2.R1.fastq 	| /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/sample2.R2.fastq 	|
| etc...  	| etc...                    	| etc...                    	|

**Important note: TSV files must not have header line.**

4. Run preprocess on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/preprocess
mkdir -p testset-projet_PROVID19-saliva/preprocess
bash $ILL_PIPELINES/generateslurm_preprocess.kneaddata.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/data/testset-projet_PROVID19/saliva_samples/sample_provid19.saliva.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess \
--db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/host_genomes/GRCh38_index/grch38_1kgmaj \
--slurm_email "jean-francois.lucier@calculs.ca" \
--bowtie2_options "--very-sensitive" \
--slurm_walltime "6:00:00"
sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocess.kneaddata.slurm.sh
```

5. Run functional profile (humann3) on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/functionnal_profile
mkdir -p testset-projet_PROVID19-saliva/functionnal_profile
bash $ILL_PIPELINES/generateslurm_functionnal_profile.humann.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/functionnal_profile \
--search_mode prot \
--prot_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/uniref \
--utility_map_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/utility_mapping/ \
--slurm_email "jean-francois.lucier@calculs.ca" \
--slurm_walltime "6:00:00"
sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/functionnal_profile/functionnal_profile.prot.slurm.sh
```

6. Run kmer based taxonomic abundance (sourmash) on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash
mkdir -p testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash
bash $ILL_PIPELINES/generateslurm_taxonomic_abundance.sourmash.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash \
--SM_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/sourmash_db \
--SM_db_prefix genbank-2022.03 \
--kmer 51 \
--slurm_email "jean-francois.lucier@calculs.ca" \
--slurm_walltime "06:00:00"
sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/sourmash/sourmash.slurm.sh
```

7. Run marker gene based taxonomic abundance (metaphlan) on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan
mkdir -p testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan
bash $ILL_PIPELINES/generateslurm_taxonomic_abundance.metaphlan.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan \
--db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/metaphlan4_db/mpa_vOct22_CHOCOPhlAnSGB_202212 \
--slurm_email "jean-francois.lucier@calculs.ca" \
--slurm_walltime "06:00:00"
sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_abundance/metaphlan/metaphlan.slurm.sh
```

8. Run assembly and binning (metawrap) on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/logs
rm -fr testset-projet_PROVID19-saliva/assembly
rm -fr testset-projet_PROVID19-saliva/binning
rm -fr testset-projet_PROVID19-saliva/refinement
bash $ILL_PIPELINES/generateslurm_assembly_bin_refinement.metawrap.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva \
--slurm_email "jean-francois.lucier@calculs.ca" \
--refinement_min_compl 30 --refinement_max_cont 25
sbatch --array=1-29 /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/assembly_bin_refinement.metawrap.slurm.sh
```

9. Run bin dereplication (dRep) locally
```
rm -fr testset-projet_PROVID19-saliva/drep
mkdir -p testset-projet_PROVID19-saliva/drep
bash $ILL_PIPELINES/generateslurm_dereplicate_bins.sh \
-bin_path_regex "/net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/bin_refinement/GQ*/metawrap_30_25_bins/*.fa" \
-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep \
--slurm_email "jean-francois.lucier@calculs.ca" \
-a ANImf -comp 30 -con 25
bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/submit_dRep.slurm.sh
```

10. Run bin annotation (metawrap, gtdbtk, microbeannotator) locally
```
rm -fr testset-projet_PROVID19-saliva/annotation
mkdir testset-projet_PROVID19-saliva/annotation
bash $ILL_PIPELINES/generateslurm_annotate_bins.sh \
-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/annotation \
-drep /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/dereplicated_genomes \
-ma_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/MicrobeAnnotator_DB \
-gtdb_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/GTDB/release207_v2 \
--slurm_email "jean-francois.lucier@calculs.ca"
bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/annotation/submit_annotate.slurm.sh
```

11. Run bin quantification (salmon, metawrap) locally
```
rm -fr testset-projet_PROVID19-saliva/quantify
mkdir -p testset-projet_PROVID19-saliva/quantify
bash $ILL_PIPELINES/generateslurm_quantify_bins.sh \
-o /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/quantify \
-drep /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/drep/dereplicated_genomes \
-sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--slurm_email "jean-francois.lucier@calculs.ca"
bash /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/quantify/submit_quantify.slurm.sh
```

**Optionnal steps:**

12. Run taxonomic abundance (kraken) on compute nodes
```
rm -fr testset-projet_PROVID19-saliva/taxonomic_profile
mkdir -p testset-projet_PROVID19-saliva/taxonomic_profile
bash $ILL_PIPELINES/generateslurm_taxonomic_profile.sample.sh \
--sample_tsv /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/preprocess/preprocessed_reads.sample.tsv \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile \
--slurm_email "jean-francois.lucier@calculs.ca" \
--slurm_walltime "04:00:00"
```

13. Run bug list (kreports, krakentools) locally
```
rm -fr testset-projet_PROVID19-saliva/taxonomic_profile.all
mkdir -p testset-projet_PROVID19-saliva/taxonomic_profile.all
bash $ILL_PIPELINES/generateslurm_taxonomic_profile.allsamples.sh \
--kreports '/net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile/*/*_bracken/*_bracken_S.kreport' \
--out /net/nfs-ip34/home/def-ilafores/analysis/20230216_metagenome_test/testset-projet_PROVID19-saliva/taxonomic_profile.all \
--bowtie_index_name testset-projet_PROVID19-saliva_idx \
--chocophlan_db /cvmfs/datahub.genap.ca/vhost34/def-ilafores/humann_dbs/chocophlan \
--slurm_threads 24 --slurm_mem 30G --slurm_walltime 2:00:00
```
