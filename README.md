# Kinship inference from ancient DNA: a benchmarking pipeline

Code from my MSc thesis in Bioinformatics (University of Copenhagen, 2023).

**Question:** how reliably can existing tools tell how two ancient individuals are related, when the DNA is degraded and sequenced at low coverage?

**Approach:** simulate a family with known relationships, turn it into realistic sequencing data at different coverages, with and without ancient DNA damage, run seven kinship tools on it, and score each tool against the known truth. The same tools were then applied to real ancient genomes from the Faroe Islands.

Bash for orchestration, Python for simulation and scoring, R for plots. Runs were launched in parallel on a shared Linux server.

## Pipeline

```mermaid
flowchart LR
    A[Simulate pedigree<br/>and genomes] --> B[Simulate reads<br/>NGSNGS]
    B --> C[Map and call genotypes<br/>bwa, samtools, bcftools]
    C --> D[7 kinship tools<br/>NgsRelate, lcMLkin, READ,<br/>PLINK, KING, KIN, correctKin]
    D --> E[Normalise outputs<br/>to one table]
    E --> F[Score vs. true IBD<br/>and merge runs]
```

<img src="docs/figures/pedigree.png" alt="Simulated pedigree: founders 0 to 5 and descendants A to I" width="480">

*The simulated family. Because it is known, every pair's true relatedness is known too.*

<img src="docs/figures/simulations/PO2.png" alt="Parent-offspring IBD estimates from lcMLkin, NgsRelate and PLINK at 1x, 2x and 10x coverage" width="560">

*Parent-offspring estimates from three tools at 1×, 2× and 10× coverage. J7, J8 and J9 are the probabilities of sharing 2, 1 or 0 gene copies by descent, and the dashed lines are the expected values. More in [docs/figures/simulations](docs/figures/simulations).*

- Each run writes to its own folder (`<sim>/<damage>/cov<depth>/`), so runs are independent and can be repeated one at a time.
- Each tool has its own output format. All of them are converted to one table (pair, IBD estimates, coverage, damage, true relationship, tool) so the tools can be compared in one analysis.

## Layout

```
pipelines/       Entry points: fullSim2.sh (one run), runALL.sh (all runs), fullSim_analysis.sh (merge results)
scripts/         Steps by stage: setup, simulation, mapping, kinship, real_data, evaluation
helper_files/    Python helpers (output parsers, true IBD, RMSE) and small static inputs
results/         Merged result tables across all simulations
docs/figures/    Pedigree diagram and simulation result plots from the thesis
```

`helper_files/SNPbam2vcf.*.py` and `lcmlkinv2.py` are modified versions of scripts distributed with lcMLkin.

## Running it

Scripts were run from the repository root, for example `bash pipelines/fullSim2.sh sim1 deam 2` (pedigree 1, with damage, 2× coverage).

**It will not run as is.** Paths point to the university server where the work was done, and steps were switched on and off by commenting them out. The repository shows how the analysis was built. It is not a packaged tool.

**Not included:** the Faroe Islands BAM files (not mine to share) and the simulated reads and alignments (too large for GitHub).

## What I would change today

- Use a workflow manager (Snakemake or Nextflow) instead of `screen` sessions and commented-out blocks.
- Move paths and settings into one config file, and pin tool versions in a conda environment or container.
- Replace the repeated awk parsing with one tested Python module, and add `set -euo pipefail` so errors stop a run.

## License

MIT. See [LICENSE](LICENSE).
