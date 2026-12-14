# Data Processing and Harmonization

To ensure data consistency and scientific rigor, all CoMMpass sequencing data were processed through a standardized bioinformatics pipeline developed and maintained by the **Translational Genomics Research Institute (TGen)**.

This system, known as the **Phoenix pipeline**, was designed to generate high-quality, harmonized genomic outputs from raw sequencing data across the study’s many sites and timepoints. The pipeline enabled reproducible analyses and uniform quality control for every sample in the study - ensuring comparability across more than a decade of sequencing.

Because CoMMpass spanned more than a decade, samples were generated across multiple sequencing centers, platforms, and versions of chemistry. Harmonization ensured that every sample - regardless of when or where it was sequenced - was processed in a consistent and comparable way.

Each sample passed through a defined series of quality control steps, including checks on sequencing depth, alignment quality, contamination, and sample identity. Samples failing QC assessments were flagged and excluded from downstream harmonized releases.

The Phoenix framework supports multiple data types, including:

- Whole-exome sequencing (**WES**)
- Whole-genome sequencing (**WGS**)
- RNA-sequencing (**RNA-Seq**)
- Single-cell RNA-sequencing (**scRNA-Seq**)

Through automated data ingestion, alignment, and variant calling, the pipeline produces standardized files ready for downstream analysis and integration with clinical data.

Each file follows a **structured naming convention** that encodes study, participant, sample type, and data modality (e.g., WES, WGS, RNA-Seq), enabling full traceability from sample collection to processed results.

For example:

- `MMRF_1234_BM_CD138_DNA_WES.bam` → Whole exome sequencing BAM file for patient 1234, CD138+ bone marrow sample.
- `MMRF_1234_TP1_RNA_Seq.counts` → RNA-Seq gene expression counts for patient 1234 at timepoint 1.

Within the MMRF Virtual Lab, processed genomic outputs and summary-level files from historic IA releases can be accessed through the Repository.

## Reference Genome

All processed genomic data in the CoMMpass IA24 dataset were generated using the reference genome FASTA file `GRCh38tgen_decoy_alts_hla.fa`.

For downstream analyses that require a reference genome, use this file to maintain consistency with the IA24 processed data. To obtain the file, contact [virtuallab@themmrf.org](mailto:virtuallab@themmrf.org).

---

*© The Multiple Myeloma Research Foundation. All rights reserved.*
