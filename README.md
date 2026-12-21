# AraCoNER: Arabic Complex Named Entity Recognition Dataset

<p align="center">
  <img src="araconer_overview.png" alt="AraCoNER entity types" width="500">
</p>

## Overview

- **Gold (human-annotated):** 5,610 sentences, 98,722 tokens, 12,172 entities.
- **Silver (LLM-annotated):** 5,000 sentences, 114,729 tokens, 12,700 entities.
- **Seven entity types:** PER, LOC, GRP, CORP, CW, PROD, MED.

## Files and format

- `GoldData.csv` and `SilverData.csv`, with the columns `sentence_id`, `token_position`, `token`, and `tags` (BIO scheme).

## Sources and composition

- **Wikipedia:** 50.0%
- **News websites and blogs:** 36.5%
- **Reviews (A-MASA and LABR):** 13.5%

News sources: Sabq, Al Jazeera, CNN Arabic, AIT News, ET bil Arabi.
Blogs: Khaer Jalees, Ektichaf.

## Annotation

- BIO tagging scheme, with guidelines adapted from WNUT2017.
- Gold labels: three annotators; inter-annotator agreement is reported in the paper.
- Silver labels: produced with the LLMAAA+ framework.

## License and terms of use

This dataset is free to use under the
[Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) license.
If you use it, please cite our paper (see [Citation](#citation)).
Review subsets remain subject to the terms of A-MASA and LABR.

## Ethics

Reviewed by the Standing Local Committee for Research Ethics, King Saud University;
granted exemption (Ref. No. KSU-HE-25-1223).

## Citation

If you use this dataset, please cite:

Alruwaili, W., Altwaijry, N., & Al-Turaiki, I. (2026). AraCoNER: Arabic Complex NER
with Gold and Silver Labels. *Electronics*, 15(4), 750.
https://doi.org/10.3390/electronics15040750

```bibtex
@article{alruwaili2026araconer,
  title={AraCoNER: Arabic Complex NER with Gold and Silver Labels},
  author={Alruwaili, Wesam and Altwaijry, Najwa and Al-Turaiki, Isra},
  journal={Electronics},
  volume={15},
  number={4},
  pages={750},
  year={2026},
  publisher={MDPI},
  doi={10.3390/electronics15040750}
}
```
