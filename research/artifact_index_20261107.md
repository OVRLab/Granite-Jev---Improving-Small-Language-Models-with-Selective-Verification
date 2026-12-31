# Paper artifact index

**Selective Answer Replacement in Frozen Language Models** — Jubba Smail and Massa
Baali, [arXiv:2612.48651](https://arxiv.org/abs/2612.48651).

## Read and reproduce

- [Latest paper on arXiv](https://arxiv.org/pdf/2612.48651)
- [Latest manuscript source on arXiv](https://arxiv.org/src/2612.48651)
- [arXiv v1 extended results](../supplement/extended_results.pdf)
- [arXiv v1 numerical reproduction and manuscript source ZIP](../reproduction/sar-arxiv-v1-reproduction.zip)
- [Reproduction manifest and file hashes](../reproduction/manifest.json)
- [Runnable SAR code and study sources](https://github.com/OVRLab/jev-guided-decoding)
- [Current Hugging Face runner](https://huggingface.co/OVRLab/granite-jev-1b-sampling)
- [Exact Hugging Face revision cited by the paper](https://huggingface.co/OVRLab/granite-jev-1b-sampling/tree/57ff50e231ab83c947aa0e94c73c1a94f990820d)
- [Original Granite 1B weights at the pinned revision](https://huggingface.co/ibm-granite/granite-4.0-1b/tree/6a7381ba1f54d684ff508d991aeb7dc580157103)

The numerical bundle is a fixed arXiv v1 snapshot, containing saved answer-free
outcomes, analyses, tests and the v1 document sources. The unversioned arXiv links
above are the entry points for the latest paper and source; this bundle does not
automatically change when a newer paper version is posted.

`make replay-results` checks the reported results; `make paper-reproduce` also
builds both documents. No inference credential is
needed. Fresh evaluation requires the original datasets and the researcher's own
model/provider access.

## Study source versions

The public repositories use a clean publication history. These archives provide
the scientific files from the original study revisions with their per-file hashes.
They are curated source subsets, not the original Git commits or complete working
repositories. Full original commit IDs and file inventories are in the
[source manifest](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/manifest.json).

| Study | Original source | Public source snapshot |
| --- | --- | --- |
| Primary choice tasks, broader tasks and deployment | `5eeaacd09033362823d014773067dc900a696906` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/primary-and-breadth.zip) |
| Generator-family comparisons | `4db8b59` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/family-transfer.zip) |
| Common mathematics comparison | `f5815391110c9a04e86b667eb581c84f4dfbc7d4` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/mathematics.zip) |
| Candidate construction | `aefa44dffdd2d4ff8b29b8c899bcf71049d18314` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/candidate-construction.zip) |
| Open-verifier construction comparison | `11a1ac9cf1260d978be16a15d9751c58115c347a` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/open-verifier.zip) |
| Decision-verifier comparison | `c366e7dc333d13caa50cdefb82a251d46b715928` | [ZIP](https://github.com/OVRLab/jev-guided-decoding/blob/main/experiments/decision-verifiers.zip) |

The standalone 1B runner retains its original strict 0.05 replacement margin.
Development-selected experimental policies do not change that demonstration.
Restricted benchmark text, credentials and raw private provider journals are not
redistributed. Historical release documentation may contain retired Git-commit
URLs; use this mapping for the corresponding scientific source files.
