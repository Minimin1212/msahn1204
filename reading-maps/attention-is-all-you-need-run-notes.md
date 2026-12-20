# Run notes: Attention Is All You Need (arXiv:1706.03762)

Made on 2026-12-20 with the citation-snowball skill v1.4.0 (`.claude/skills/citation-snowball/`).

## Files

- `attention-is-all-you-need-reading-map.md`: the reading map (31 papers: A1 12, A2 4, B 15, C 0; 9 with code).
- `attention-is-all-you-need-reading-map.bib`: BibTeX for the same 31 papers.

## Environment check (`fbsearch.py doctor`)

- Python 3.13, Git 2.43. The cloud session first blocked Semantic Scholar, arXiv, OpenAlex and Hugging Face; they were allowed in the `msahn1204` environment, then arXiv, OpenAlex, Hugging Face and GitHub answered OK.
- Semantic Scholar had no API key. Its shared keyless pool was busy, so the run retried about 100 times.
- GitHub README and GraphQL calls to other repositories were refused in this session, so code links, stars and README checks are incomplete.

## What I changed by hand (all recorded in the workdir's `diffs.json`)

- Core set: added Multi-task Sequence to Sequence Learning (arXiv:1511.06114, a row of the seed's parsing table) and four related-work papers cited in the seed's attention discussion; dropped an unresolved bibliography entry.
- Dropped five off-topic papers from B (diffusion image synthesis, super-resolution, text-to-image, Kolmogorov-Arnold networks, squeeze-and-excitation blocks); the next five candidates moved up.
- Wrote one sentence per paper and picked eight "read first" papers.

## Known gaps

- The seed has about 211k citers. Semantic Scholar's keyless limit returned only the newest 3,000, of which 3,000 of 3,091 screened papers are from 2026 to 2027. Landmark 2018 to 2022 language-model follow-ups such as BERT, GPT-3 and T5 were not screened, so section B leans toward vision and recent work and section C is empty.
- Raising the OpenAlex budget from the default 40 to 300 calls gave the same selection.
- The PaLM code link is a community reimplementation, not Google's code.
- Citation counts are Semantic Scholar's. Google Scholar is not queried.
