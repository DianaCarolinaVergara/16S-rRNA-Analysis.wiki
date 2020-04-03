## Feature Table

With this new version of Qiime, the call this an feature table (OTUs table with Qiime1).


Code:

```
qiime feature-table summarize \
  --i-table table-dada2.qza \
  --m-sample-metadata-file sample_metadata.txt \
  --o-visualization full-table.qzv
```

```
qiime feature-table tabulate-seqs \
  --i-data rep-seqs-dada2.qza \
  --o-visualization rep-seqs.qzv
```

```
qiime fragment-insertion sepp \
  --i-representative-sequences rep-seqs-dada2.qza \
  --p-threads 4 \
  --o-tree insertion-tree.qza \
  --o-placements insertion-placements.qza
```
 
```
qiime feature-table summarize \
  --i-table table-dada2.qza \
  --m-sample-metadata-file sample_metadata.txt \
  --o-visualization table.qzv
```

```
qiime feature-table summarize \
  --i-table table-dada2.qza \
  --m-sample-metadata-file sample_metadata.txt \
  --o-visualization removed-table.qzv
```