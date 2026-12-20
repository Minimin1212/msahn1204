# Reading map: Attention is All you Need

**Seed:** [Attention is All you Need](https://arxiv.org/abs/1706.03762) · Vaswani et al. · NeurIPS 2017 · 211k citations · method paper  
**31 papers to read**, 9 with code, picked from 3,091 screened · searched 2026-12-20 · citation counts from Semantic Scholar (click a count for Google Scholar's)

| Section | Papers | With code | Published |
|---|---:|---:|---|
| [Read these first](#read-these-first) | 8 | 3 | 1997–2023 |
| [A1. What the seed compares against](#a1-what-the-seed-compares-against) | 12 | 1 | 2006–2017 |
| [A2. What the field builds on](#a2-what-the-field-builds-on) | 4 | 0 | 1997–2015 |
| [B. Influential follow-ups](#b-influential-follow-ups) | 15 | 8 | 2017–2024 |
| [C. Latest models to keep an eye on](#c-latest-models-to-keep-an-eye-on) | 0 | 0 | — |

## Read these first

↩ = what the seed builds on · ↪ = newer work

1. [Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation](https://arxiv.org/abs/1406.1078) · 2014 · 29k citations  
   ↩ Foundation: cited by 10 of 18 (seed + compared works) · 6% of recent area papers. Introduced the RNN encoder-decoder for machine translation, the framework the seed keeps while swapping recurrence for attention.
2. [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) · 1997 · 117k citations  
   ↩ Foundation: cited by 14 of 18 (seed + compared works) · 16% of recent area papers. The recurrent unit with constant error flow that most compared works build on; read it to see what the Transformer replaces.
3. [Convolutional Sequence to Sequence Learning](https://arxiv.org/abs/1705.03122) · 2017 · 3.6k citations  
   ↩ Compared in the seed (baseline). Fully convolutional sequence-to-sequence model that beat deep LSTMs on WMT'14 at higher speed; the convolutional baseline the seed's attention-only model is measured against.
4. [Google's Neural Machine Translation System: Bridging the Gap between Human and Machine Translation](https://arxiv.org/abs/1609.08144) · 2016 · 7.6k citations  
   ↩ Compared in the seed (baseline). Google's deep LSTM translation system, the recurrent baseline in the seed's WMT table; the seed replaces recurrence with attention.
5. [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) · 2020 · 78k citations  
   ↪ Cites the seed · 78k citations. Applies a pure Transformer to image patches and matches convolutional networks with far less training compute; takes the seed's architecture from text to images.
6. [**Swin Transformer**: Hierarchical Vision Transformer using Shifted Windows](https://arxiv.org/abs/2103.14030) · 2021 · 39k citations · [microsoft/Swin-Transformer](https://github.com/microsoft/Swin-Transformer) ★16k  
   ↪ Cites the seed · 39k citations. Hierarchical vision Transformer with shifted windows and linear cost in image size, versus the seed's global attention over a flat sequence.
7. [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223) · 2023 · 5.5k citations · [rucaibox/llmsurvey](https://github.com/rucaibox/llmsurvey) ★12k  
   ↪ Cites the seed · 5.5k citations. Survey of large language models covering techniques, core-ability and reasoning benchmarks, and safety; the map of what Transformer language models became, with a reading-list repo.
8. [**PaLM**: Scaling Language Modeling with Pathways](https://arxiv.org/abs/2204.02311) · 2022 · 8.8k citations · [lucidrains/PaLM-rlhf-pytorch](https://github.com/lucidrains/PaLM-rlhf-pytorch) ★7.9k  
   ↪ Cites the seed · 8.8k citations. 540-billion-parameter dense Transformer language model that beats finetuned state of the art on multi-step reasoning tasks; shows scaling the seed's architecture (listed code is a community reimplementation).

## A. Foundations

Read these to know the ground the seed stands on: what the seed compares against, and what the seed and the works it compares against all build on.

### A1. What the seed compares against

Every paper the seed compares against in its tables, whatever its citation count: compare with these.

**Baselines (12)**

| # | Paper | Year | Cites | Code | Why read it |
|--:|---|--:|--:|---|---|
| 1 | [Google's Neural Machine Translation System: Bridging the Gap between Human and Machine Translation](https://arxiv.org/abs/1609.08144) | 2016 | [7.6k](https://scholar.google.com/scholar?q=allintitle%3A%22Google%27s%20Neural%20Machine%20Translation%20System%3A%20Bridging%20the%20Gap%20between%20Human%20and%20Machine%20Translation%22) | — | Google's deep LSTM translation system, the recurrent baseline in the seed's WMT table; the seed replaces recurrence with attention. |
| 2 | [**Outrageously Large Neural Networks**: The Sparsely-Gated Mixture-of-Experts Layer](https://arxiv.org/abs/1701.06538) | 2017 | [6.8k](https://scholar.google.com/scholar?q=allintitle%3A%22Outrageously%20Large%20Neural%20Networks%3A%20The%20Sparsely-Gated%20Mixture-of-Experts%20Layer%22) | maybe [lucidrains/mixture-of-experts](https://github.com/lucidrains/mixture-of-experts) ★877 (unverified) | Sparsely-gated mixture-of-experts layer with thousands of feed-forward experts, compared in the seed's translation table; scales capacity through sparsity rather than attention. |
| 3 | [Convolutional Sequence to Sequence Learning](https://arxiv.org/abs/1705.03122) | 2017 | [3.6k](https://scholar.google.com/scholar?q=allintitle%3A%22Convolutional%20Sequence%20to%20Sequence%20Learning%22) | — | Fully convolutional sequence-to-sequence model that beat deep LSTMs on WMT'14 at higher speed; the convolutional baseline the seed's attention-only model is measured against. |
| 4 | [Learning Accurate, Compact, and Interpretable Tree Annotation](https://doi.org/10.3115/1220175.1220230) | 2006 | [1.0k](https://scholar.google.com/scholar?q=allintitle%3A%22Learning%20Accurate%2C%20Compact%2C%20and%20Interpretable%20Tree%20Annotation%22) | — | Berkeley parser that splits and merges nonterminal symbols to fit a treebank; the classic non-neural baseline in the seed's constituency-parsing table. |
| 5 | [Grammar as a Foreign Language](https://arxiv.org/abs/1412.7449) | 2014 | [966](https://scholar.google.com/scholar?q=allintitle%3A%22Grammar%20as%20a%20Foreign%20Language%22) | — | Attention-enhanced sequence-to-sequence parser trained on a large synthetic corpus; the RNN parsing baseline the seed's model is compared with on WSJ. |
| 6 | [Multi-task Sequence to Sequence Learning](https://arxiv.org/abs/1511.06114) | 2015 | [848](https://scholar.google.com/scholar?q=allintitle%3A%22Multi-task%20Sequence%20to%20Sequence%20Learning%22) | — | Shows that small parsing and captioning datasets improve English-German translation by up to 1.5 BLEU through multi-task training; a multi-task baseline in the seed's parsing table. |
| 7 | [Effective Self-Training for Parsing](https://doi.org/10.3115/1220835.1220855) | 2006 | [711](https://scholar.google.com/scholar?q=allintitle%3A%22Effective%20Self-Training%20for%20Parsing%22) | — | Self-trains a parser-reranker system on unlabeled data; one of the semi-supervised baselines in the seed's parsing results. |
| 8 | [Neural Machine Translation in Linear Time](https://arxiv.org/abs/1610.10099) | 2016 | [601](https://scholar.google.com/scholar?q=allintitle%3A%22Neural%20Machine%20Translation%20in%20Linear%20Time%22) | — | ByteNet decoder, a convolutional model for translation and character-level language modelling; a convolutional baseline in the seed's translation table. |
| 9 | [Recurrent Neural Network Grammars](https://arxiv.org/abs/1602.07776) | 2016 | [571](https://scholar.google.com/scholar?q=allintitle%3A%22Recurrent%20Neural%20Network%20Grammars%22) | [clab/rnng](https://github.com/clab/rnng) ★189 | Probabilistic sentence models with explicit phrase structure for parsing and language modelling; the generative parsing baseline in the seed's table, with code. |
| 10 | [Deep Recurrent Models with Fast-Forward Connections for Neural Machine Translation](https://arxiv.org/abs/1606.04199) | 2016 | [231](https://scholar.google.com/scholar?q=allintitle%3A%22Deep%20Recurrent%20Models%20with%20Fast-Forward%20Connections%20for%20Neural%20Machine%20Translation%22) | — | Deep LSTM with fast-forward connections and interleaved bi-directional stacking, 0.7 BLEU above the best conventional model; a recurrent translation baseline in the seed's table. |
| 11 | [Fast and Accurate Shift-Reduce Constituent Parsing](https://aclanthology.org/P13-1043) | 2013 | [225](https://scholar.google.com/scholar?q=allintitle%3A%22Fast%20and%20Accurate%20Shift-Reduce%20Constituent%20Parsing%22) | — | Equalizes action-sequence sizes in beam-searched shift-reduce parsing to match chart parsers' accuracy; a transition-based parsing baseline in the seed's table. |
| 12 | [Self-Training PCFG Grammars with Latent Annotations Across Languages](https://doi.org/10.3115/1699571.1699621) | 2009 | [105](https://scholar.google.com/scholar?q=allintitle%3A%22Self-Training%20PCFG%20Grammars%20with%20Latent%20Annotations%20Across%20Languages%22) | — | Shows self-training improves a latent-annotation PCFG parser across languages; a semi-supervised parsing baseline in the seed's results. |

**Closest related work** (discussed, not compared in tables): [Can Active Memory Replace Attention?](https://arxiv.org/abs/1610.08613) (2016) · [A Decomposable Attention Model for Natural…](https://arxiv.org/abs/1606.01933) (2016) · [Neural GPUs Learn Algorithms](https://arxiv.org/abs/1511.08228) (2015) · [Long Short-Term Memory-Networks for Machine…](https://arxiv.org/abs/1601.06733) (2016) · [End-To-End Memory Networks](https://www.semanticscholar.org/paper/4f10b9f47c5bb6b54dd4f5ca8d9fa2c0bbd7ec5e) (2015) · [A Structured Self-attentive Sentence Embedding](https://arxiv.org/abs/1703.03130) (2017) · [A Deep Reinforced Model for Abstractive…](https://arxiv.org/abs/1705.04304) (2017)

### A2. What the field builds on

Papers that the seed and 17 compared works cite again and again, still cited by recent work in the area, plus older papers that at least 25% of recent area papers cite. "6 of 15" = cited by 6 of the seed and its compared works; "27% of recent work" = the share of the area's recent papers citing it. A paper cited everywhere (COCO, CLIP) ranks below an equally co-cited specialist one.

**Models and methods (4)**

| # | Paper | Year | Cites | Code | Cited by | Why read it |
|--:|---|--:|--:|---|---|---|
| 1 | [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) | 1997 | [117k](https://scholar.google.com/scholar?q=allintitle%3A%22Long%20Short-Term%20Memory%22) | — | 14 of 18<br>16% of recent work | The recurrent unit with constant error flow that most compared works build on; read it to see what the Transformer replaces. |
| 2 | [Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation](https://arxiv.org/abs/1406.1078) | 2014 | [29k](https://scholar.google.com/scholar?q=allintitle%3A%22Learning%20Phrase%20Representations%20using%20RNN%20Encoder%E2%80%93Decoder%20for%20Statistical%20Machine%20Translation%22) | — | 10 of 18<br>6% of recent work | Introduced the RNN encoder-decoder for machine translation, the framework the seed keeps while swapping recurrence for attention. |
| 3 | [**Adam**: A Method for Stochastic Optimization](https://arxiv.org/abs/1412.6980) | 2014 | [178k](https://scholar.google.com/scholar?q=allintitle%3A%22Adam%3A%20A%20Method%20for%20Stochastic%20Optimization%22) | — | 9 of 18<br>6% of recent work | The adaptive first-order optimizer cited by half of the seed and compared works; read it for the training recipe, not the architecture. |
| 4 | [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) | 2015 | [253k](https://scholar.google.com/scholar?q=allintitle%3A%22Deep%20Residual%20Learning%20for%20Image%20Recognition%22) | — | 7 of 18<br>10% of recent work | Residual learning that makes very deep networks trainable; cited by the seed and compared works as the basis for deep stacked layers. |

## B. Influential follow-ups

Papers citing the seed, kept for enough citations for their age or a popular, well-documented repo, and for citing what the seed builds on (the same-area check; bars in the footnote). Ranked by a SOTA score: citations and GitHub stars per month, with a bonus for the last 12 months.

| # | Paper | Year | Cites | Code | Kept because | Why read it |
|--:|---|--:|--:|---|---|---|
| 1 | [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) | 2020 | [78k](https://scholar.google.com/scholar?q=allintitle%3A%22An%20Image%20is%20Worth%2016x16%20Words%3A%20Transformers%20for%20Image%20Recognition%20at%20Scale%22) | — | cites the seed<br>_78k citations_ | Applies a pure Transformer to image patches and matches convolutional networks with far less training compute; takes the seed's architecture from text to images. |
| 2 | [Highly accurate protein structure prediction with AlphaFold](https://doi.org/10.1038/s41586-021-03819-2) | 2021 | [43k](https://scholar.google.com/scholar?q=allintitle%3A%22Highly%20accurate%20protein%20structure%20prediction%20with%20AlphaFold%22) | — | cites the seed<br>_43k citations_ | Neural model with accuracy competitive with experimental protein structures at CASP14; a landmark application outside language that cites the seed. |
| 3 | [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223) | 2023 | [5.5k](https://scholar.google.com/scholar?q=allintitle%3A%22A%20Survey%20of%20Large%20Language%20Models%22) | [rucaibox/llmsurvey](https://github.com/rucaibox/llmsurvey) ★12k | cites the seed<br>_5.5k citations_ | Survey of large language models covering techniques, core-ability and reasoning benchmarks, and safety; the map of what Transformer language models became, with a reading-list repo. |
| 4 | [**Swin Transformer**: Hierarchical Vision Transformer using Shifted Windows](https://arxiv.org/abs/2103.14030) | 2021 | [39k](https://scholar.google.com/scholar?q=allintitle%3A%22Swin%20Transformer%3A%20Hierarchical%20Vision%20Transformer%20using%20Shifted%20Windows%22) | [microsoft/Swin-Transformer](https://github.com/microsoft/Swin-Transformer) ★16k<br>🤗 [microsoft/swin-tiny-patch4-window7-224](https://huggingface.co/microsoft/swin-tiny-patch4-window7-224) ♥53 | cites the seed<br>_39k citations_ | Hierarchical vision Transformer with shifted windows and linear cost in image size, versus the seed's global attention over a flat sequence. |
| 5 | [Competition-level code generation with AlphaCode](https://arxiv.org/abs/2203.07814) | 2022 | [2.8k](https://scholar.google.com/scholar?q=allintitle%3A%22Competition-level%20code%20generation%20with%20AlphaCode%22) | [google-deepmind/code_contests](https://github.com/google-deepmind/code_contests) ★2.2k | cites the seed<br>_2.8k citations_ | Code-generation system that ranked in the top 54.3% in simulated Codeforces contests; shows the approach on programming tasks rather than translation. |
| 6 | [Graph Attention Networks](https://arxiv.org/abs/1710.10903) | 2017 | [31k](https://scholar.google.com/scholar?q=allintitle%3A%22Graph%20Attention%20Networks%22) | — | cites the seed<br>_31k citations_ | Applies masked self-attention to graph-structured data so each node attends over its neighbours; carries the seed's attention idea from sequences to graphs. |
| 7 | [End-to-End Object Detection with Transformers](https://arxiv.org/abs/2005.12872) | 2020 | [22k](https://scholar.google.com/scholar?q=allintitle%3A%22End-to-End%20Object%20Detection%20with%20Transformers%22) | [facebookresearch/detr](https://github.com/facebookresearch/detr) ★15k | cites the seed<br>_22k citations_ | Frames object detection as direct set prediction with a Transformer and matches a tuned Faster R-CNN on COCO; code released. |
| 8 | [Rethinking Semantic Segmentation from a Sequence-to-Sequence Perspective with Transformers](https://arxiv.org/abs/2012.15840) | 2020 | [4.0k](https://scholar.google.com/scholar?q=allintitle%3A%22Rethinking%20Semantic%20Segmentation%20from%20a%20Sequence-to-Sequence%20Perspective%20with%20Transformers%22) | [fudan-zvg/SETR](https://github.com/fudan-zvg/SETR) ★1.1k | cites the seed<br>_4.0k citations_ | Encodes an image as a patch sequence with a pure Transformer for semantic segmentation, reaching state of the art on ADE20K and Pascal Context. |
| 9 | [Scalable Diffusion Models with Transformers](https://arxiv.org/abs/2212.09748) | 2022 | [9.0k](https://scholar.google.com/scholar?q=allintitle%3A%22Scalable%20Diffusion%20Models%20with%20Transformers%22) | [facebookresearch/DiT](https://github.com/facebookresearch/DiT) ★8.7k | cites the seed<br>_9.0k citations_ | Replaces the U-Net backbone of diffusion models with a Transformer over latent patches and beats prior diffusion models on class-conditional ImageNet. |
| 10 | [A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545) | 2022 | [11k](https://scholar.google.com/scholar?q=allintitle%3A%22A%20ConvNet%20for%20the%202020s%22) | — | cites the seed<br>_11k citations_ | Modernizes a ResNet toward vision-Transformer design to produce the ConvNeXt family of pure ConvNets; a counterpoint on which Transformer ideas carry over. |
| 11 | [Emerging Properties in Self-Supervised Vision Transformers](https://arxiv.org/abs/2104.14294) | 2021 | [12k](https://scholar.google.com/scholar?q=allintitle%3A%22Emerging%20Properties%20in%20Self-Supervised%20Vision%20Transformers%22) | maybe [facebookresearch/dino](https://github.com/facebookresearch/dino) ★7.6k (unverified) | cites the seed<br>_12k citations_ | Asks what self-supervision adds to Vision Transformers and introduces DINO, label-free self-distillation, to show properties that convolutional networks lack. |
| 12 | [**PaLM**: Scaling Language Modeling with Pathways](https://arxiv.org/abs/2204.02311) | 2022 | [8.8k](https://scholar.google.com/scholar?q=allintitle%3A%22PaLM%3A%20Scaling%20Language%20Modeling%20with%20Pathways%22) | [lucidrains/PaLM-rlhf-pytorch](https://github.com/lucidrains/PaLM-rlhf-pytorch) ★7.9k | cites the seed<br>_8.8k citations_ | 540-billion-parameter dense Transformer language model that beats finetuned state of the art on multi-step reasoning tasks; shows scaling the seed's architecture (listed code is a community reimplementation). |
| 13 | [**CCNet**: Criss-Cross Attention for Semantic Segmentation](https://arxiv.org/abs/1811.11721) | 2018 | [3.2k](https://scholar.google.com/scholar?q=allintitle%3A%22CCNet%3A%20Criss-Cross%20Attention%20for%20Semantic%20Segmentation%22) | [speedinghzl/CCNet](https://github.com/speedinghzl/CCNet) ★1.5k | cites the seed<br>_3.2k citations_ | Criss-cross attention lets each pixel gather context along its row and column and, with a second pass, from the full image; a cheaper attention variant for segmentation, with code. |
| 14 | [**wav2vec 2.0**: A Framework for Self-Supervised Learning of Speech Representations](https://arxiv.org/abs/2006.11477) | 2020 | [10k](https://scholar.google.com/scholar?q=allintitle%3A%22wav2vec%202.0%3A%20A%20Framework%20for%20Self-Supervised%20Learning%20of%20Speech%20Representations%22) | — | cites the seed<br>_10k citations_ | Learns speech representations from raw audio alone, then fine-tunes on transcribed speech to beat semi-supervised methods; takes the Transformer idea to speech with self-supervision. |
| 15 | [**Gemini 1.5**: Unlocking multimodal understanding across millions of tokens of context](https://arxiv.org/abs/2403.05530) | 2024 | [4.3k](https://scholar.google.com/scholar?q=allintitle%3A%22Gemini%201.5%3A%20Unlocking%20multimodal%20understanding%20across%20millions%20of%20tokens%20of%20context%22) | — | cites the seed<br>_4.3k citations_ | Multimodal long-context model with near-perfect recall across millions of tokens and gains on long-document and long-video question answering; shows how far context length has grown past the seed. |

## C. Latest models to keep an eye on

Papers from the last 30 months that many of the area's newest papers build on: each is cited by at least 15% of the area papers published after it. They are found from the citing side, so they show up even when Semantic Scholar has no reference list for them (as for SAM 3 and Qwen2.5-VL).

_None: too few recent papers in the area to tell (83 with reference lists)._

<details><summary>Also qualified, beyond the size caps (20, not reviewed)</summary>

- [Instant neural graphics primitives with a multiresolution hash encoding](https://arxiv.org/abs/2201.05989) (2022) · 6.9k citations · cites the seed
- [Measuring Mathematical Problem Solving With the MATH Dataset](https://arxiv.org/abs/2103.03874) (2021) · 7.8k citations · cites the seed
- [Zero-Shot Text-to-Image Generation](https://arxiv.org/abs/2102.12092) (2021) · 7.1k citations · cites the seed
- [**Gemma 2**: Improving Open Language Models at a Practical Size](https://arxiv.org/abs/2408.00118) (2024) · 2.9k citations · cites the seed
- [Non-local Neural Networks](https://arxiv.org/abs/1711.07971) (2017) · 11k citations · cites the seed
- [Improved Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2102.09672) (2021) · 6.4k citations · cites the seed
- [**BioBERT**: a pre-trained biomedical language representation model for biomedical text mining](https://arxiv.org/abs/1901.08746) (2019) · 8.7k citations · cites the seed
- [Masked-attention Mask Transformer for Universal Image Segmentation](https://arxiv.org/abs/2112.01527) (2021) · 5.3k citations · cites the seed
- [Parameter-Efficient Transfer Learning for NLP](https://arxiv.org/abs/1902.00751) (2019) · 8.3k citations · cites the seed
- [**Pyramid Vision Transformer**: A Versatile Backbone for Dense Prediction without Convolutions](https://arxiv.org/abs/2102.12122) (2021) · 5.5k citations · cites the seed
- [Learning to Prompt for Vision-Language Models](https://arxiv.org/abs/2109.01134) (2021) · 5.0k citations · cites the seed
- [**UniRM**: A Universal Large Model for Multiband 3D Radio Map Construction](https://arxiv.org/abs/2612.21531) (2026) · 24 citations in 1 months · cites the seed
- [**ZeRO**: Memory optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054) (2019) · 2.4k citations · cites the seed
- [**FEDformer**: Frequency Enhanced Decomposed Transformer for Long-term Series Forecasting](https://arxiv.org/abs/2201.12740) (2022) · 4.3k citations · cites the seed
- [Taming Transformers for High-Resolution Image Synthesis](https://arxiv.org/abs/2012.09841) (2020) · 5.0k citations · cites the seed
- [Learning nonlinear operators via DeepONet based on the universal approximation theorem of operators](https://arxiv.org/abs/1910.03193) (2019) · 5.6k citations · cites the seed
- [**Conformer**: Convolution-augmented Transformer for Speech Recognition](https://arxiv.org/abs/2005.08100) (2020) · 4.7k citations · cites the seed
- [An Evolutionary Framework for Multiobjective Neural Architecture Search](https://doi.org/10.1109/TEVC.2025.3624059) (2026) · 18 citations in 1 months · cites the seed
- [Holistic Evaluation of Language Models](https://doi.org/10.1111/nyas.15007) (2023) · 2.4k citations · cites the seed
- [**Swin Transformer V2**: Scaling Up Capacity and Resolution](https://arxiv.org/abs/2111.09883) (2021) · 3.4k citations · cites the seed

</details>

---

**How this map was made.**

- **A1** comes from the seed's own results and comparison tables (read from the arXiv HTML) and was reviewed by the agent; no citation bar.
- **A2** = papers cited by at least 4 of the 18 reference lists of the seed and its compared works and by at least 5% (and 3) of recent area papers, or older papers cited by at least 25% of recent area papers; all with at least 100 citations, ranked by (backward share + forward share) x log(corpus size / citations). Recent area = papers from the last 30 months that cite the seed, or cite a compared work and match the topic (keywords: transformer, self-attention, multi-head attention, attention mechanism, transformer architecture, sequence transduction, neural machine translation, encoder-decoder, positional encoding, efficient transformer, sequence-to-sequence); 83 had reference lists.
- **B** = papers citing the seed. Kept with ≥50 citations or ★≥1000 at any age; ≥10 citations or ★≥100 within 12 months; ≥25 citations or ★≥250 within 24 months. Stars count only for a verified repo whose README covers at least 4 of: setup, usage, training, evaluation, released weights (twice the stars if the README could not be read). Each must also cite one of the 30 strongest co-citations of the seed and its compared works; a paper whose reference list is not available passes on its citation of the seed. When fewer than 8 pass, B adds papers that cite a compared work and match the topic, with ≥20 citations or ★≥150 within 12 months or ≥40 citations or ★≥250 within 24 months (older papers are left out); citers of hubs (≥5.0k citations, e.g. SAM or CLIP) are not searched; not needed this time: not needed: 64 influential papers cite the seed.
- **C** = papers from the last 30 months cited by at least 15% (and 4) of the recent area papers published after them, out of at least 10 such papers.
- Screened 3,091 papers (3,000 citing the seed); 91 reference lists checked. Sources: Semantic Scholar (citations, references, counts, BibTeX), arXiv, Hugging Face and GitHub (code, stars, READMEs), OpenAlex. Google Scholar is never queried. Generated by citation-snowball 1.4.0 on 2026-12-20.
