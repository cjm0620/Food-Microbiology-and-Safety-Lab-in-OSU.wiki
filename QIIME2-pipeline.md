1.	Activating QIIME2
source activate qiime2-2019.1

2.	Importing data (Prepare a folder containing all .gz files)
Casava 1.8 paired-end demultiplexed fastq
1.	the sample identifier,
2.	the barcode sequence or a barcode identifier,
3.	the lane number,
4.	the direction of the read (i.e. R1 or R2), and
5.	the set number.
qiime tools import\
  --type 'SampleData[PairedEndSequencesWithQuality]'\
  --input-path Raw\
  --input-format CasavaOneEightSingleLanePerSampleDirFmt\
  --output-path demux.qza

3.	Generate a summary of sequences
qiime demux summarize \
  --i-data demux.qza \
  --o-visualization demux.qzv

4.	Quality control (DADA2)
DADA2 filter phiX reads and chimeric sequences
qiime dada2 denoise-single \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left 0 \
  --p-trunc-len 180 \
  --o-representative-sequences rep-seqs.qza \
  --o-table table.qza \
  --o-denoising-stats stats-dada2.qza
        

qiime deblur denoise-16S \
  --i-demultiplexed-seqs demux-joined-filtered.qza \
  --p-trim-length 337 \
  --o-representative-sequences rep-seqs.qza \
  --o-table table.qza \
  --p-sample-stats \
  --o-stats deblur-stats.qza




4-2. Quality control (DADA2)-Pair_ end
DADA2 filter phiX reads and chimeric sequences

qiime dada2 denoise-paired \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left-f 0 \
  --p-trim-left-r 0 \
  --p-trunc-len-f 220 \
  --p-trunc-len-r 220 \
  --o-table table.qza \
  --o-representative-sequences rep-seqs.qza \
  --o-denoising-stats stats-dada2.qza

qiime dada2 denoise-paired \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left-f 0 \
  --p-trim-left-r 130 \
  --p-trunc-len-f 240 \
  --p-trunc-len-r 220 \
  --o-table table.qza \
  --o-representative-sequences rep-seqs.qza \
  --o-denoising-stats stats-dada2.qza

  qiime metadata tabulate \
    --m-input-file stats-dada2.qza \
    --o-visualization stats-dada2.qzv


Trimming parameter can be adjusted by investigating output from step 3 where quality drops off.


5.	Visualizing step 4 table and data
qiime feature-table summarize \
  --i-table table.qza \
  --o-visualization table.qzv \
  --m-sample-metadata-file editedmeta.tsv

qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv

6.	Generate a tree for alpha and beta diversity analyses
qiime alignment mafft \
  --i-sequences rep-seqs.qza \
  --o-alignment aligned-rep-seqs.qza

qiime alignment mask \
  --i-alignment aligned-rep-seqs.qza \
  --o-masked-alignment masked-aligned-rep-seqs.qza

qiime phylogeny fasttree \
  --i-alignment masked-aligned-rep-seqs.qza \
  --o-tree unrooted-tree.qza

qiime phylogeny midpoint-root \
  --i-tree unrooted-tree.qza \
  --o-rooted-tree rooted-tree.qza

7.	Create core metrics data for alpha and beta diversity analysis
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 3900 \
  --m-metadata-file editedmeta.tsv \
  --output-dir core-metrics-results
Sampling depth parameter can be adjusted by table.qzv from step 5

8.	Alpha diversity analyses (Faith=community richness)
qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
  --m-metadata-file editedmeta.tsv \
  --o-visualization core-metrics-results/faith-pd-group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/evenness_vector.qza \
  --m-metadata-file editedmeta.tsv \
  --o-visualization core-metrics-results/evenness-group-significance.qzv

9.	Beta diversity comparison by column (metadata)
qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file editedmeta.tsv \
  --m-metadata-column Sampling date \
  --o-visualization core-metrics-results/unweighted-unifrac-date-significance.qzv \
  --p-pairwise

10.	Beta diversity PCoA (unweighted and Bray Curtis / Custom axes are optional and must be numeric)
qiime emperor plot \
  --i-pcoa core-metrics-results/unweighted_unifrac_pcoa_results.qza \
  --m-metadata-file editedmeta.tsv \
  --p-custom-axes DaysSinceExperimentStart \
  --o-visualization core-metrics-results/unweighted-unifrac-emperor-DaysSinceExperimentStart.qzv

qiime emperor plot \
  --i-pcoa core-metrics-results/bray_curtis_pcoa_results.qza \
  --m-metadata-file editedmeta.tsv \
  --p-custom-axes DaysSinceExperimentStart \
  --o-visualization core-metrics-results/bray-curtis-emperor-DaysSinceExperimentStart.qzv

11.	Alpha rarefaction plot (Shannon diversity included)
qiime diversity alpha-rarefaction \
  --i-table table.qza \
  --i-phylogeny rooted-tree.qza \
  --p-max-depth 5100 \
  --m-metadata-file editedmeta.tsv \
  --o-visualization alpha-rarefaction.qzv

12.	Taxonomic analysis
Classifier (greengenes, full-length) can be downloaded here
Specific classifier can be generated from above data: here
qiime feature-classifier classify-sklearn \
  --i-classifier gg-13-8-99-nb-classifier.qza \
  --i-reads rep-seqs.qza \
  --o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv

qiime taxa barplot \
  --i-table table.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file editedmeta.tsv \
  --o-visualization taxa-bar-plots.qzv

