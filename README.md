# Selective Answer Replacement in Frozen Language Models

**Jubba Smail and Massa Baali** · [arXiv:2612.48651](https://arxiv.org/abs/2612.48651)

This repository contains the published paper and the materials needed to inspect
and reproduce its reported results.

| What you need | Open |
| --- | --- |
| Read the paper | [Paper PDF](paper.pdf) |
| Read the extended results | [Supplement PDF](supplement/extended_results.pdf) |
| Reproduce tables and check results | [Reproduction ZIP](reproduction/sar-arxiv-v1-reproduction.zip) |
| Run the method or inspect experiment code | [Code repository](https://github.com/OVRLab/jev-guided-decoding) |
| Find models, versions and all artifacts | [Artifact index](research/artifact_index_20261107.md) |

## Reproduce the results

Download and extract the reproduction ZIP. With Python 3.12 and `uv` installed,
run `make replay-results` inside the extracted folder. To also build the paper and
supplement, install Tectonic and run `make paper-reproduce`.

The bundle includes the published LaTeX sources, figures, tables, scientific tests,
saved numerical outcomes and analysis scripts. It checks the original statistics
and manuscript values without model inference, GPU access or provider credentials.
It does not rerun original generation or independently validate all original grading.

The [main LaTeX source](main.tex) is also available at the path linked from the
supplement. Use the reproduction ZIP for the complete compilable project.

[Archive checksum](reproduction/SHA256SUMS) · [File manifest](reproduction/manifest.json)

## Citation and scope

```bibtex
@misc{smail2026selective,
  title={Selective Answer Replacement in Frozen Language Models},
  author={Jubba Smail and Massa Baali},
  year={2026},
  eprint={2612.48651},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  url={https://arxiv.org/abs/2612.48651}
}
```

This release corresponds to arXiv v1. The published sources and scientific files
retain their original bytes; checksums identify the curated distribution. Working
drafts, author-review notes and development history are outside this repository.
The paper is distributed under its existing [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).
External models, datasets and services retain their own licenses and access terms.
