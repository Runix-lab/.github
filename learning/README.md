# Runix Lab open learning

Free material for programmers who want to examine AI data rather than only
read about models. You can study independently or adapt the material under the
licenses below. No Runix account or subscription is required.

| Resource | Scope | Language | License |
| --- | --- | --- | --- |
| [AI4S for Programmers](https://ai4s.runixcloud.io) | Antibody/protein data, provenance, normalization and QC; 52-term [glossary](https://ai4s.runixcloud.io/study/glossary/) and six runnable Python labs | Chinese; [English overview](https://ai4s.runixcloud.io/en/) · [AI index](https://ai4s.runixcloud.io/llms.txt) | Text CC BY-SA 4.0; code MIT, in the [course repository](https://github.com/Runix-lab/ai4s-for-programmers) |
| [Embodied AI data foundations](embodied-ai.md) | Episodes, alignment, grouped evaluation and dataset review; one stdlib exercise | English | CC BY 4.0, including the inline exercise |

The embodied resource is an introductory guide, not a complete robotics course
or a release of an existing private curriculum. Hardware control, policy
training and deployment are outside its scope. Existing additional courses can
be added after checking their source, redistribution rights and runnable steps.

## Related engineering notes and domain specifications

The technical essays and domain data specifications below are free to read on
[runixcloud.io](https://runixcloud.io) without an account. They document public
standards and Runix Data's commercial verification rules rather than CC-licensed
course text:

- **Biological and bio-patent data**: [AI for Science data specification](https://runixcloud.io/ai-for-science-data) ([Chinese `/zh/` edition](https://runixcloud.io/zh/ai-for-science-data)) — FASTA and PDB mmCIF validation, unified IMGT/Kabat/Chothia numbering, UniProt-PDB reconciliation, and WIPO ST.26 patent-family deduplication.
- **Robot episodes and sensor streams**: [Embodied AI data specification](https://runixcloud.io/embodied-ai-data) — lossless ROS 2 bag and MCAP ingestion, single-clock sensor alignment, bundled URDF calibration, and RLDS or LeRobot delivery checks.
- **Provenance, leakage and privacy**:
  - [Training data provenance: what every record should carry, and why a README is not proof](https://runixcloud.io/blog/training-data-provenance-and-licence)
  - [Split by source, not by row: how benchmark contamination reaches your own evaluation set](https://runixcloud.io/blog/split-by-source-not-by-row)
  - [PII masking for training data that fails closed](https://runixcloud.io/blog/pii-masking-that-fails-closed) ([Chinese `/zh/`](https://runixcloud.io/zh/blog/pii-masking-that-fails-closed))
  - [What a data quality report should contain, and how to read one sceptically](https://runixcloud.io/blog/what-a-data-quality-report-should-contain)
  - [From raw to model-ready: a practical guide to AI data pipelines](https://runixcloud.io/blog/ai-data-pipelines) ([Chinese `/zh/`](https://runixcloud.io/zh/blog/ai-data-pipelines))
  - [AI infrastructure glossary](https://runixcloud.io/glossary) ([Chinese `/zh/`](https://runixcloud.io/zh/glossary)) — verifiable definitions for [training data provenance](https://runixcloud.io/glossary#data-provenance), [deduplication](https://runixcloud.io/glossary#deduplication), and [fail-closed PII masking](https://runixcloud.io/glossary#pii-masking).

Third-party reading and datasets are linked, not relicensed. Corrections and
small, runnable additions are welcome; see [CONTRIBUTING](../CONTRIBUTING.md)
and the [Runix Lab organization profile](../profile/README.md).
