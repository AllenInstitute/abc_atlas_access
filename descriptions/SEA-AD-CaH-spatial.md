# SEA-AD - Caudate Nucleus spatial transcriptomes

The SEA-AD - Caudate Nucleus spatial transcriptomics dataset is made up of 963,299
cell bodies derived from 9 donors across 25 blocked Xenium sections spanning
the Alzheimer's disease spectrum. The dataset are mapped onto the [SEA-AD CaH Taxonomy](https://alleninstitute.github.io/abc_atlas_access/notebooks/sea-ad_cach_clustering_analysis_and_annotation.html).


The expression matrices and associated metadata are hosted on AWS S3 bucket as
a AWS Public Dataset:
| Component | Current Version | Size    |
|---|--|---------|
| Expression Matrices | [s3://allen-brain-cell-atlas/expression_matrices/SEA-AD-CaH-Xenium/20260930/](https://allen-brain-cell-atlas.s3.us-west-2.amazonaws.com/index.html#expression_matrices/SEA-AD-CaH-Xenium/20261201/) | 705.3 MB |
| Cell and gene metadata | [s3://allen-brain-cell-atlas/metadata/SEA-AD-CaH-Xenium/20260930/](https://allen-brain-cell-atlas.s3.us-west-2.amazonaws.com/index.html#metadata/SEA-AD-CaH-Xenium/20261201/) | 456.0 MB |


Data is being shared under the CC BY NC 4.0 license.


Related resources:
* Taxonomy derived from from the Caudate Nucleus, reusing Supertypes and Groups
  from the SEA-AD-Multiregion and the HMBA-BG taxonomies
  ([SEA-AD-CaH-taxonomy](SEA-AD-CaH-taxonomy.md))
* Approximately 800 thousand single nuclei from the Human Caudate.
  ([SEA-AD-CaH-10X](SEA-AD-CaH-10X.md))
* Taxonomy derived from from the the SEA-AD Multiregion datasetCaudate Nucleus
  ([SEA-AD-Multiregion-taxonomy](SEA-AD-Multiregion-taxonomy.md))
* Approximately 8 million single nuclei from 84 donors across 10 brain regions.
  ([SEA-AD-Multiregion-10X](SEA-AD-Multiregion-10X.md))


Associated notebooks:
* [**Getting started**](../notebooks/getting_started.ipynb): learn how to use the manifest.json file to
  facilitate data download and usage.
* [**Accessing 10X gene expression data**](../notebooks/general_accessing_10x_snRNASeq_tutorial.ipynb):
  learn how to load individual genes from the 10X expression data.
* [**SEA-AD - Caudate Nucleus Cluster analysis and annotation**](../notebooks/sea-ad_cah_clustering_analysis_and_annotation.ipynb):
  Learn about the SEA-AD - Caudate Nucleus integrated taxonomy derived from 10X
  gene expression.
* [**SEA-AD - Caudate Nucleus gene expression**](../notebooks/sea-ad_cah_10X_RNASeq.ipynb):
  Learn about gene expression across the SEA-AD - Caudate Nucleus data.
* [**SEA-AD - Caudate Nucleus Spatial Transcriptomic Cluster analysis and annotation**](../notebooks/sea-ad_cah_spatial_sections_and_taxonomy.ipynb):
  Learn about the SEA-AD - Caudate Nucleus spatial dataset and how it maps onto the integrated taxonomy derived from the 10X gene expression.
* [**SEA-AD - Caudate Nucleus Spatial Transcriptomic gene expression**](../notebooks/sea-ad_cah_spatial_genes.ipynb):
  Learn about sptial gene expression across the SEA-AD - Caudate Nucleus data.
* [**SEA-AD - Multiregion Cluster analysis and annotation**](../notebooks/sea-ad_multiregion_clustering_analysis_and_annotation.ipynb):
  Learn about the SEA-AD - Multiregion integrated taxonomy derived from 10X
  gene expression.
* [**SEA-AD - Multiregion gene expression**](../notebooks/sea-ad_multiregion_10X_RNASeq.ipynb):
  Learn about gene expression across the SEA-AD - Multiregion data.

