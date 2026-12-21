---
pretty_name: "State of AI 2026: Europe Edition — Language and Compute"
tags:
- tokenization
- multilingual
- supercomputing
- europe
configs:
- config_name: alti
  default: true
  data_files:
  - split: test
    path: alti-2026.csv
- config_name: eaci
  data_files:
  - split: test
    path: eaci-2026.csv
---

# State of AI 2026 · Europe Edition

**How much of a context window does a translation use? How concentrated is European supercomputing?**

Two tables by [Michał Piszczek](https://piszczek.pl/) accompany the [full report](https://piszczek.pl/blog/state-of-ai-2026-europe). Version 1.0, 21 December 2026. Each table contains aggregate observations. The split label is a file grouping only.

## AI Language Tax Index (ALTI)

For the same 2,009 sentences, Greek reaches 318.7 and Polish 175.3 on an English baseline of 100. A single tokenizer can give a different answer. Greek requires 5.25 times the English input on Mistral 7B v0.3 and 2.11 times on Mistral NeMo Base 2407.

[Download 24 languages](alti-2026.csv) · [Definition and limitations](https://piszczek.pl/glossary/ai-language-tax-index) · [Report chapter](https://piszczek.pl/blog/state-of-ai-2026-europe#languages)

Each row gives the total input tokens for one language per tokenizer (columns ending in _tokens). Divide each total by the corresponding English total and multiply by 100. Average the two Mistral scores, then take the median of the resulting six family scores. The low and high columns span seven tokenizers. The omit columns show sensitivity to leaving out one family. The split and domain columns give subset scores. The index measures input length. Pricing and response quality require separate evidence.

Source text for the measurements: [NLLB Team, FLORES-200](https://github.com/facebookresearch/flores/tree/main/flores200), dev and devtest, CC BY-SA 4.0. No sentences or model files are included.

## European Accelerator Concentration Index (EACI)

In November 2026, NVIDIA accounted for 72 of 82 accelerated systems in the EU27 sample. Weight those systems by measured performance and its share comes to 63.7%. Counting machines and counting performance answer different questions.

[Download 14 region-years](eaci-2026.csv) · [Definition and limitations](https://piszczek.pl/glossary/european-accelerator-concentration-index) · [Report chapter](https://piszczek.pl/blog/state-of-ai-2026-europe#machines)

Each November from 2020 through 2026 has two overlapping populations, EU27 and EU27 plus the UK and EFTA. Do not add them together. The index is the leading accelerator vendor’s percentage of summed HPL Rmax among accelerated systems in the sample. Vendor columns use TFLOP/s. The sensitivity columns identify the excluded system by rank and show the result without the largest system. This sample cannot measure installed AI capacity across all data centres.

Source: [TOP500](https://www.top500.org/lists/top500/). Each row links to its edition. Only aggregate results are included.

## Citation

Michał Piszczek (2026). [State of AI 2026: Europe Edition](https://piszczek.pl/blog/state-of-ai-2026-europe). ALTI and EACI, version 1.0. Please name the index, population and year when quoting a figure.

[Methods](https://piszczek.pl/blog/state-of-ai-2026-europe#methods) · [Press materials](https://piszczek.pl/blog/state-of-ai-2026-europe/press)

© 2026 Michał Piszczek. No additional reuse licence is granted here. Source materials retain their own terms.
