# Selective Answer Replacement in Frozen Language Models

**Jubba Smail and Massa Baali** · [arXiv:2612.48651](https://arxiv.org/abs/2612.48651)

The current paper and LaTeX source are maintained on arXiv. This repository
provides versioned materials for inspecting and reproducing the reported results.

| What you need | Open |
| --- | --- |
| Read the latest paper | [arXiv PDF](https://arxiv.org/pdf/2612.48651) |
| Download the latest manuscript source | [arXiv TeX source](https://arxiv.org/src/2612.48651) |
| Read the arXiv v1 extended results | [v1 supplement PDF](supplement/extended_results.pdf) |
| Reproduce arXiv v1 tables and results | [v1 reproduction ZIP](reproduction/sar-arxiv-v1-reproduction.zip) |
| Run the method or inspect experiment code | [Code repository](https://github.com/OVRLab/jev-guided-decoding) |
| Find models, versions and all artifacts | [Artifact index](research/artifact_index_20261107.md) |

## Reproduce the arXiv v1 results

Download and extract the reproduction ZIP. With Python 3.12 and `uv` installed,
run `make replay-results` inside the extracted folder. To also build the paper and
supplement, install Tectonic and run `make paper-reproduce`.

The bundle includes the published LaTeX sources, figures, tables, scientific tests,
saved numerical outcomes and analysis scripts. It checks the original statistics
and manuscript values without model inference, GPU access or provider credentials.
It does not rerun original generation or independently validate all original grading.

The paper and source links above use arXiv’s unversioned addresses. The
reproduction bundle is a fixed **arXiv v1** snapshot; it is not presented as the
latest manuscript. Later paper versions need separately labelled reproduction
packages when their results or sources change.

The historical [`main.tex` link](main.tex) is retained as a short source-location
notice because the v1 supplement cites that path. The current manuscript source
is on arXiv; the reproduction ZIP includes the complete source needed for v1.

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

This reproduction release corresponds to arXiv v1. Sources and scientific files
inside its ZIP retain their original bytes; checksums identify the curated
distribution. Working drafts, author-review notes and development history are
outside this repository.
The paper is distributed under its existing [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).
External models, datasets and services retain their own licenses and access terms.
