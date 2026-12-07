# awesome-japanese-nlp-resources

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/taishi-i/awesome-japanese-nlp-resources)
[![RRs](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/taishi-i/awesome-japanese-nlp-resources/pulls)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![CC0](http://i.creativecommons.org/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)

<a href="https://trendshift.io/repositories/112745?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-112745" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/112745/weekly" alt="taishi-i%2Fawesome-japanese-nlp-resources | Trendshift" width="250" height="55"/></a>

专门收录日语NLP相关的Python库、LLM、词典和语料库资源的精选列表。
本页面列出了Hugging Face上可用的日语NLP专用模型和数据集。目前包含349个模型和262个数据集。

_更新于2026年12月7日_

[English](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/huggingface.en.md) | [日本語 (Japanese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/huggingface.ja.md) | [繁體中文 (Chinese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/huggingface.zh-hant.md) | [简体中文 (Chinese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/huggingface.zh-hans.md)

## Contents
 * [Ranking](#Ranking)
   * [Models](#models-ranking)
   * [Datasets](#datasets-ranking)
 * [Models](#Models)
   * [text-generation](#text-generation)
   * [automatic-speech-recognition](#automatic-speech-recognition)
   * [fill-mask](#fill-mask)
   * [translation](#translation)
   * [feature-extraction](#feature-extraction)
   * [sentence-similarity](#sentence-similarity)
   * [text-ranking](#text-ranking)
   * [text-to-speech](#text-to-speech)
   * [image-text-to-text](#image-text-to-text)
   * [image-to-text](#image-to-text)
   * [text-classification](#text-classification)
   * [token-classification](#token-classification)
   * [audio-to-audio](#audio-to-audio)
   * [any-to-any](#any-to-any)
   * [image-segmentation](#image-segmentation)
   * [voice-activity-detection](#voice-activity-detection)
   * [zero-shot-classification](#zero-shot-classification)
   * [others](#others)
 * [Datasets](#Datasets)

## Ranking

### Models-ranking

| # | 模型名称 | Downloads | Likes | 类别 |
|---|-------|-----------|-------|----------|
| 1 | [wav2vec2-large-xlsr-53-japanese](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-japanese) | 📥 16M | ⭐ 66 | automatic-speech-recognition |
| 2 | [Spark-X2.5-4B-Heretic-jp-gguf](https://huggingface.co/soyaakinohara/Spark-X2.5-4B-Heretic-jp-gguf) | 📥 674k | ⭐ 23 | text-generation |
| 3 | [japanese-gpt-neox-small](https://huggingface.co/rinna/japanese-gpt-neox-small) | 📥 621k | ⭐ 15 | text-generation |
| 4 | [plamo-embedding-1b](https://huggingface.co/pfnet/plamo-embedding-1b) | 📥 569k | ⭐ 48 | sentence-similarity |
| 5 | [LFM2.5-Audio-1.5B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-Audio-1.5B-JP-GGUF) | 📥 497k | ⭐ 39 | audio-to-audio |
| 6 | [bert-base-japanese-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-whole-word-masking) | 📥 423k | ⭐ 76 | fill-mask |
| 7 | [ruri-v3-310m](https://huggingface.co/cl-nagoya/ruri-v3-310m) | 📥 394k | ⭐ 86 | sentence-similarity |
| 8 | [llm-jp-4-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking-gguf) | 📥 296k | ⭐ 11 | text-generation |
| 9 | [manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) | 📥 239k | ⭐ 187 | image-to-text |
| 10 | [wav2vec2-large-xlsr-japanese-hiragana](https://huggingface.co/vumichien/wav2vec2-large-xlsr-japanese-hiragana) | 📥 173k | ⭐ 11 | automatic-speech-recognition |
| 11 | [bert-finetuned-japanese-sentiment](https://huggingface.co/christian-phu/bert-finetuned-japanese-sentiment) | 📥 147k | ⭐ 16 | text-classification |
| 12 | [ruri-v3-30m](https://huggingface.co/cl-nagoya/ruri-v3-30m) | 📥 143k | ⭐ 12 | sentence-similarity |
| 13 | [llm-jp-4.1-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking) | 📥 140k | ⭐ 19 | text-generation |
| 14 | [bert-base-japanese-char-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v3) | 📥 140k | ⭐ 11 | others |
| 15 | [plamo-3-translate-0.8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-0.8b-GGUF) | 📥 114k | ⭐ 52 | translation |
| 16 | [Drama-3-Japanese-speech-cpp-gguf](https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf) | 📥 101k | ⭐ 85 | text-to-speech |
| 17 | [llm-jp-4-8b-instruct](https://huggingface.co/llm-jp/llm-jp-4-8b-instruct) | 📥 93k | ⭐ 16 | text-generation |
| 18 | [plamo-3-translate-2b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-2b-GGUF) | 📥 92k | ⭐ 35 | translation |
| 19 | [llm-jp-3-150m](https://huggingface.co/llm-jp/llm-jp-3-150m) | 📥 81k | ⭐ 10 | text-generation |
| 20 | [ruri-v3-130m](https://huggingface.co/cl-nagoya/ruri-v3-130m) | 📥 80k | ⭐ 9 | sentence-similarity |

### Datasets-ranking

| # | 数据集名称 | Downloads | Likes |
|---|---------|-----------|-------|
| 1 | [KakologArchives](https://huggingface.co/datasets/KakologArchives/KakologArchives) | 📥 366k | ⭐ 37 |
| 2 | [llm-course-final-2026](https://huggingface.co/datasets/bumbuboon/llm-course-final-2026) | 📥 23k | ⭐ 83 |
| 3 | [ClimbLab-Ja](https://huggingface.co/datasets/KantaHayashiAI/ClimbLab-Ja) | 📥 17k | ⭐ 131 |
| 4 | [Cauldron-JA](https://huggingface.co/datasets/turing-motors/Cauldron-JA) | 📥 16k | ⭐ 9 |
| 5 | [emilia-yodas](https://huggingface.co/datasets/TTS-AGI/emilia-yodas) | 📥 14k | ⭐ 8 |
| 6 | [fgo_voices_jp](https://huggingface.co/datasets/deepghs/fgo_voices_jp) | 📥 13k | ⭐ 17 |
| 7 | [fineweb-2-edu-japanese](https://huggingface.co/datasets/hotchpotch/fineweb-2-edu-japanese) | 📥 10k | ⭐ 39 |
| 8 | [financial-lakehouse](https://huggingface.co/datasets/Yoshi-Dai/financial-lakehouse) | 📥 10k | ⭐ 0 |
| 9 | [Nemotron-Personas-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Japan) | 📥 6k | ⭐ 137 |
| 10 | [Nemotron-Personas-Finance-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Finance-Japan) | 📥 5k | ⭐ 24 |
| 11 | [JMMMU](https://huggingface.co/datasets/JMMMU/JMMMU) | 📥 4k | ⭐ 20 |
| 12 | [python-code-instructions-japanese](https://huggingface.co/datasets/ronantakizawa/python-code-instructions-japanese) | 📥 4k | ⭐ 2 |
| 13 | [reazon-speech-v2-clone](https://huggingface.co/datasets/litagin/reazon-speech-v2-clone) | 📥 4k | ⭐ 12 |
| 14 | [japanese-anime-speech-v2](https://huggingface.co/datasets/joujiboi/japanese-anime-speech-v2) | 📥 3k | ⭐ 195 |
| 15 | [Galgame-VisualNovel-Reupload](https://huggingface.co/datasets/joujiboi/Galgame-VisualNovel-Reupload) | 📥 3k | ⭐ 46 |
| 16 | [emb](https://huggingface.co/datasets/hpprc/emb) | 📥 3k | ⭐ 16 |
| 17 | [qg_jaquad](https://huggingface.co/datasets/lmqg/qg_jaquad) | 📥 3k | ⭐ 5 |
| 18 | [JMedBench](https://huggingface.co/datasets/Coldog2333/JMedBench) | 📥 3k | ⭐ 8 |
| 19 | [ELYZA-tasks-100](https://huggingface.co/datasets/elyza/ELYZA-tasks-100) | 📥 3k | ⭐ 103 |
| 20 | [JMedQA](https://huggingface.co/datasets/SIP-med-LLM/JMedQA) | 📥 2k | ⭐ 2 |

## Models
### text-generation
 * [Spark-X2.5-4B-Heretic-jp-gguf](https://huggingface.co/soyaakinohara/Spark-X2.5-4B-Heretic-jp-gguf) - 📥 674k / ⭐ 23 / 日语适配版 Spark‑X2.5‑4B 模型（Heretic JP），具备拒绝衰减、预训练、指令调优和工具调用修复功能，可在 BF16 至 Q4_K_M 的 GGUF 量化版本中使用，约 2.5 GiB，支持 llama.cpp 的 1,048,576‑token 上下文。
 * [japanese-gpt-neox-small](https://huggingface.co/rinna/japanese-gpt-neox-small) - 📥 621k / ⭐ 15 / 一个 12 层、768 隐藏层的日语 GPT‑NeoX 模型，训练数据为 CC‑100、C4 以及 Wikipedia，兼容 Huggingface，并配备可选的玩具前缀调优权重，能强制每个句子末尾以笑脸表情符号结束。
 * [llm-jp-4-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking-gguf) - 📥 296k / ⭐ 11 / LLM‑jp‑4‑33b‑thinking‑gguf 是日本国立信息学研究所的 33 B 日语语言模型，已使用 SFT 和 DPO（无 RL）预训练，可通过 LLM‑jp fork 在 llama.cpp 上使用，并在其 cookbook 中提供详细使用说明。
 * [llm-jp-4.1-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking) - 📥 140k / ⭐ 19 / LLM‑jp‑4.1‑8b‑thinking 是日本国立信息学研究所（NII）LLM 研发中心的一个 33 B Transformer 语言模型，采用中途预训练方式，并通过 SFT/DPO 对齐（无 RL），旨在用于日语 NLP 任务，并已在菜谱和技术博客中进行记录。
 * [llm-jp-4-8b-instruct](https://huggingface.co/llm-jp/llm-jp-4-8b-instruct) - 📥 93k / ⭐ 16 / llm‑jp‑4‑8b‑instruct 是 NII 的 LLM‑jp‑4 系列 4.1 B 参数的日语 LLM，先在大型语料库上预训练，随后仅使用监督指令数据进行微调（不使用 DPO/REINFORCE），并附带类似食谱的使用指南和 byte‑fallback unigram tokenizer。
 * [llm-jp-3-150m](https://huggingface.co/llm-jp/llm-jp-3-150m) - 📥 81k / ⭐ 10 / LLM‑jp‑3‑150m——来自国立信息学研究所LLM研发中心的150 M参数日语语言模型——以 Hugging Face Transformers 格式发布，需要 torch ≥ 2.3.0、transformers ≥ 4.40.1、accelerate ≥ 0.29.3、flash‑attn ≥ 2.5.8，并且在日本维基百科、Common Crawl、WARP/PDF、WARP/HTML 和 Kaken 数据上使用 unigram byte‑fallback tokenizer 进行预训练。
 * [llm-jp-4.1-33b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-33b-thinking) - 📥 43k / ⭐ 18 / 大型语言模型 llm-jp‑4.1‑33b‑thinking 来自日本信息学研究所，提供一个 33 B 参数的 Transformer 模型，该模型通过预训练/中期训练进行训练，并通过 SFT/DPO 对齐，其详细信息在其食谱和技术博客中说明。
 * [llm-jp-4.1-32b-a3b-thinking-uncensored-heretic-GGUF](https://huggingface.co/OS-Software/llm-jp-4.1-32b-a3b-thinking-uncensored-heretic-GGUF) - 📥 22k / ⭐ 1 / 一个已去除审查、降低安全性的 llm-jp/llm‑jp‑4.1‑32b‑a3b‑thinking 版本，使用自定义的 Heretic Abliteration 参数（目标层 11、13–18、20–23 并采用不同的层权重，steer_bad_behavior_weight 0.03 等），其 MMLU 和 HumanEval 分数与原始模型相匹配，但存在更高的有害内容风险，仅用于研究或安全测试。
 * [Llama-3-ELYZA-JP-8B](https://huggingface.co/elyza/Llama-3-ELYZA-JP-8B) - 📥 12k / ⭐ 150 / Llama‑3‑ELYZA‑JP‑8B 是由 ELYZA 开发的、经过日语增强的 80 亿参数 Llama 3 模型，在 Meta‑Llama‑3‑8B‑Instruct 上针对日语微调。
 * [sarashina2.2-3b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-3b-instruct-v0.1) - 📥 12k / ⭐ 40 / 提供了一款来自 SB Intuitions 的自回归式日语语言模型 (sarashina2.2‑3B‑instruct‑v0.1)，已与其他模型进行基准测试，并附示例使用脚本，且安全训练有限。
 * [LFM2.5-1.2B-JP-202606-GGUF](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606-GGUF) - 📥 11k / ⭐ 32 / 液体AI的混合 LFM2 模型，例如 1.2 B 日语 GGUF 版本，提供高质量、快速且内存高效的边缘 AI，用于设备端部署，并可通过 Hugging Face 仓库使用 llama.cpp 本地运行。
 * [LFM2.5-1.2B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-GGUF) - 📥 11k / ⭐ 36 / LFM2.5‑1.2B‑JP 是一个 1.2 B 参数的日语文本生成模型，基于 LFM2.5 混合架构构建，优化用于生成和完成任务，托管在 Hugging Face 上，并可通过 llama.cpp 运行。
 * [llm-jp-4.1-8b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking-gguf) - 📥 10k / ⭐ 20 / LLM‑jp‑4.1‑8b‑thinking 是日本信息学研究所的 33 B transformer 语言模型，未使用强化学习进行预训练和中期训练，通过 SFT 和 DPO 对齐，可在 llama.cpp（需要 fork）上使用，并已在提供的菜谱中详细说明。
 * [Llama-3-70B-japanese-suzume-vector-v0.1](https://huggingface.co/mmnga/Llama-3-70B-japanese-suzume-vector-v0.1) - 📥 10k / ⭐ 4 / 实验性日语模型通过使用聊天向量方法提取 lightblue/suzume‑llama‑3‑8B‑japanese 与 Meta‑Llama‑3‑8B‑Instruct 之间的差异创建，然后上采样并应用于 Meta‑Llama‑3‑70B‑Instruct，显示出变化不大，并计划未来扩大规模。
 * [Llama-3-Swallow-8B-Instruct-v0.1](https://huggingface.co/tokyotech-llm/Llama-3-Swallow-8B-Instruct-v0.1) - 📥 10k / ⭐ 21 / Llama3 Swallow 是 Meta Llama 3 系列的日语增强版本，于 2024 年 7 月 1 日发布，提供 8B 与 70B 版本的 Instruct 与 chat 模式，已在 Megatron‑LM 上使用 SFT 与 Chat Vector 进行微调，并在关键的日语 NLP 任务上进行了基准测试。
 * [Inkling-2-Mini-Abliterated-JP-GGUF](https://huggingface.co/Aikimi/Inkling-2-Mini-Abliterated-JP-GGUF) - 📥 9k / ⭐ 4 / 一款日语调校的测试版 Inkling-2-Mini-abliterated（GGUF），提供 17 和 BF16 定量化模型用于文本生成，附带安全警告，可选尺寸（UD-Q4_K_XL ≈17.6 GB，UD-Q3_K_XL ≈13.6 GB），并采用 Apache 2.0 许可证。
 * [Wanabi-Gemma4-31B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Gemma4-31B-GGUF) - 📥 8k / ⭐ 11 / 一款针对Project Wannabe结构化提示格式和日语创意写作优化的 Google Gemma 4 31B 的精调 GGUF 版本，同时保留通用对话与推理能力，适用于多种聊天 UI。
 * [llm-jp-4-8b-base](https://huggingface.co/llm-jp/llm-jp-4-8b-base) - 📥 8k / ⭐ 8 / 一个存储库，托管来自国立信息研究所LLM研发中心的8.6 B参数llm‑jp‑4‑8b‑base transformer，采用预训练和中间训练，随后进行监督微调和直接偏好优化（不使用强化学习），并提供PyTorch‑transformers使用指南。
 * [Llama-3.1-Swallow-8B-Instruct-v0.5](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-Instruct-v0.5) - 📥 7k / ⭐ 20 / Llama 3.1 Swallow 是一组 8‑B 和 70‑B 模型，它们继续对 Meta 的 Llama 3.1 进行预训练，以提升日语语言性能，然后在合成日语数据上进行指令微调，提供多种已发布的变体，其对话行为已改进，与 gemma‑3‑27b‑it 相当。
 * [llm-jp-4.1-32b-a3b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-32b-a3b-thinking-gguf) - 📥 7k / ⭐ 11 / LLM‑jp‑4.1‑32b‑a3b‑thinking 是日本国立信息学研究所（NII）大型语言模型研发中心发布的 33 B 参数日语 transformer，采用预训练/中间训练后进行监督微调和 DPO（无 RL），可通过 llama.cpp 的自定义分支使用。
 * [japanese-stablelm-instruct-gamma-7B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-gamma-7B-GGUF) - 📥 7k / ⭐ 10 / 仓库提供 GGUF 格式、量化的模型文件，适用于 Stability AI 的日本版 StableLM Instruct Gamma 7B，由 Massed Compute 硬件创建，并且是 TheBloke 的 a16z‑资助 LLM 工作的一部分。
 * [Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF](https://huggingface.co/mattyatea/Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF) - 📥 6k / ⭐ 15 / 一个以日语/英语/代码为重点的 Qwen4‑35B 模型（UD‑IQ4_XS），直接将 28,428 个 output.weight 条目置零，以消除简体中文和韩文泄漏，作为 32 GB GGUF 提供，无运行时开销或外部依赖。
 * [Gemma-2-Llama-Swallow-9b-pt-v0.1](https://huggingface.co/tokyotech-llm/Gemma-2-Llama-Swallow-9b-pt-v0.1) - 📥 6k / ⭐ 1 / 日本增强版 Gemma-2 Llama 模型（Swallow）为英语和日语提供持续预训练和指令微调版本，已在 HuggingFace 上以 2B/9B/27B 尺寸发布，并在多语言基准测试中表现优异。
 * [japanese-gpt2-medium](https://huggingface.co/rinna/japanese-gpt2-medium) - 📥 5k / ⭐ 85 / Rinna 的 24 层、1024 隐藏单元的日语 GPT‑2‑medium 模型，基于 CC‑100 和维基百科训练，采用 SentencePiece 分词，已在 rinna/japanese‑pretrained‑models 仓库公开（MIT 许可证，2021 年 4 月 7 日发布，2021 年 8 月 25 日更新）。
 * [LFM2.5-1.2B-JP-202606-ONNX](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606-ONNX) - 📥 5k / ⭐ 7 / 将日本 LFM2.5‑1.2B 模型导出为 ONNX，以便在跨平台推理中使用 ONNX Runtime、Transformers.js 和 WebGPU，提供多种精度变体（FP32、FP16、INT4/FP16 混合）以及推荐的 WebGPU 友好 INT4+FP16 格式。
 * [llm-jp-3-980m](https://huggingface.co/llm-jp/llm-jp-3-980m) - 📥 4k / ⭐ 4 / 仓库托管了由NII发布的980 M‑parameter LLM‑jp‑3模型，预训练于日本维基百科、Common Crawl、WARP和Kaken，提供为Hugging‑Face检查点，需满足torch ≥ 2.3.0、transformers ≥ 4.40.1、accelerate ≥ 0.29.3和flash‑attn ≥ 2.5.8。
 * [Llama-3.1-Swallow-8B-Instruct-v0.3](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-Instruct-v0.3) - 📥 4k / ⭐ 24 / Llama 3.1 Swallow 是一系列日语增强的 8B/70B Llama 3.1 模型，通过持续预训练和日语特定指令微调训练，最新的 8B‑Instruct‑v0.3 在日语 MT‑Bench 上取得了最先进的结果。
 * [Inkling-2-Mini-JP-GGUF](https://huggingface.co/Aikimi/Inkling-2-Mini-JP-GGUF) - 📥 4k / ⭐ 7 / 一款针对日语调优的 GGUF 版本 Inkling 2 Mini，提升了日语指令和对话词预测（≈5% 更佳 PPL），提供 16GB/24GB 模型尺寸，在常识与语法测试上保持原始准确性，并以 Apache 2.0 许可发布，源数据来自 Aya、OASST1、JaQuAD、JGLUE 和 JBLiMP。
 * [japanese-gpt2-small](https://huggingface.co/rinna/japanese-gpt2-small) - 📥 4k / ⭐ 29 / rinna 的日语 GPT‑2 small 是一个 12 层、768 维隐藏层的 Transformer，训练于日语 CC‑100 和 Wikipedia，使用 SentencePiece 进行分词，发布于 2021 年 8 月 25 日，遵循 MIT 协议（Hugging Face: rinna/japanese‑gpt2‑small，参见 https://arxiv.org/abs/2404.01657）。
 * [llm-jp-4.1-32b-a3b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-32b-a3b-thinking) - 📥 4k / ⭐ 26 / 来自日本信息学研究所的大型语言模型 **llm-jp-4.1‑32b‑a3b‑thinking**：一个33 B参数的 transformer（512层，128头路由器），使用预训练/中期训练并通过 SFT/DPO 微调，可下载、提供使用指南和评估细节。
 * [LFM2.5-1.2B-JP-202606](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606) - 📥 4k / ⭐ 82 / LFM 2.5-1.2B-JP-202606 是一款高性能、通用的日语聊天模型，在知识、指令遵循、数学、代码和工具使用方面优于同类不到 2 B 的模型，使其成为开发者构建具有文化细腻度的日语应用程序的理想选择。
 * [japanese-stablelm-instruct-beta-7B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-beta-7B-GGUF) - 📥 4k / ⭐ 1 / Repo托管 GGUF 格式的 7B 日语 StableLM Instruct Beta 模型，采用 Massed Compute 硬件进行量化，已可用于 llama.cpp 和流行 AI UI 框架。
 * [Wanabi-Novelist-24B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Novelist-24B-GGUF) - 📥 4k / ⭐ 2 / 一款面向日语的精调 24B 语言模型，适用于小说创作，可与 Project Wannabe 和 koboldcpp 配合使用，提供生成、续写和点子创作功能，并提供 GGUF 量化版本（可选 imatrix），但需要更新 Wannabe 才能兼容。
 * [TinySwallow-1.5B-Instruct-GGUF](https://huggingface.co/SakanaAI/TinySwallow-1.5B-Instruct-GGUF) - 📥 4k / ⭐ 31 / TinySwallow‑1.5B‑Instruct‑GGUF 是一款经过指令微调、支持日语的自回归语言模型，使用 TAID 从 Qwen2.5‑32B‑Instruct 蒸馏而来，可在 iPhone 和其他平台上用于研究。
 * [japanese-gpt2-xsmall](https://huggingface.co/rinna/japanese-gpt2-xsmall) - 📥 3k / ⭐ 16 / 一个6层、512隐藏单元的Transformer，称为Japanese GPT‑2 xSmall，在Japanese CC‑100和Wikipedia上使用SentencePiece分词训练，于2021年8月25日以MIT许可发布，并托管在Hugging Face（rinna/japanese‑gpt2‑xsmall）上，在arXiv 2404.01657中被引用。
 * [Qwen3-Swallow-8B-RL-v0.2](https://huggingface.co/tokyotech-llm/Qwen3-Swallow-8B-RL-v0.2) - 📥 3k / ⭐ 14 / Qwen3‑Swallow v0.2 提供了通过 CPT、SFT 和 RLVR 训练的日英 LLM（30B‑A3B 和 32B），保持了强大的数学、编码和推理能力，已发布九个模型以及 AWQ 量化版本。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese](https://huggingface.co/nvidia/NVIDIA-Nemotron-Nano-9B-v2-Japanese) - 📥 3k / ⭐ 142 / 9亿参数的日语优化LLM，NVIDIA Nemotron‑Nano‑9B‑v2‑Japanese，训练数据截至2024年9月，采用混合 Mamba‑2/MLP/4‑层注意力架构，已在 Nemotron‑Personas‑Japan 工具调用数据集上微调，可选地在生成最终答案前生成可控的推理轨迹，且可商用。
 * [Mistral-Nemo-Japanese-Instruct-2408-GGUF](https://huggingface.co/QuantFactory/Mistral-Nemo-Japanese-Instruct-2408-GGUF) - 📥 3k / ⭐ 19 / 一个量化的日本指令调优 Mistral 模型（Mistral‑Nemo‑Japanese‑Instruct‑2408），使用 llama.cpp 构建，许可协议为 Apache‑2.0，由 Ryosuke Ishigami 编写。
 * [ELYZA-Thinking-1.0-llm-jp-4-33b-gguf](https://huggingface.co/mmnga-o/ELYZA-Thinking-1.0-llm-jp-4-33b-gguf) - 📥 3k / ⭐ 1 / 一个 GGUF‑量化版本的 ELYZA Thinking 1.0 日语 LLM（4‑33B），使用 imatrix 数据，提供从 Q3_K_S 到 Q8_0 的多种量化级别，并附带补丁、示例提示和构建说明。
 * [gpt-neox-japanese-2.7b](https://huggingface.co/abeja/gpt-neox-japanese-2.7b) - 📥 3k / ⭐ 59 / 一款由 ABEJA Inc. 使用日语 CC‑100 和 OSCAR 训练的 2.7B 参数日语 GPT‑NeoX 模型，可通过 Hugging Face Transformers 管道或 PyTorch 使用，按 MIT 许可证发布。
 * [japanese-stablelm-instruct-beta-70B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-beta-70B-GGUF) - 📥 3k / ⭐ 12 / 提供了用于Stability AI的70亿参数日语StableLM Instruct Beta的GGUF格式、硬件量化模型文件，已准备好与LLaMA‑cpp基于工具一起使用。
 * [LFM2.5-1.2B-JP](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP) - 📥 3k / ⭐ 145 / LFM2.5‑1.2B‑JP 是一款针对日语优化的聊天模型，在日语知识与指令遵循方面优于 LFM2，支持使用 LoRA 进行微调，支持通过 Transformers、vLLM 和 llama.cpp 进行推理，取得 50.7 JMMLU、58.1 M‑IFEval 与 56.0 GSM8K 分数。
 * [llm-jp-4.1-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-33b-thinking-gguf) - 📥 3k / ⭐ 6 / LLM‑jp‑4.1‑33b‑thinking 是日本信息学研究所 LLM‑R&D Center 的 33 B 转换器语言模型，使用中训练预训练，仅在后期通过监督微调和直接偏好优化进行后训练，可通过 llama.cpp（使用分支）使用，并在仓库的食谱中有详细说明。
 * [Qwen4-35B-A3B-JP-GGUF](https://huggingface.co/Aikimi/Qwen4-35B-A3B-JP-GGUF) - 📥 3k / ⭐ 4 / 一款针对日语优化、量化的 GGUF 版本 Qwen 4‑35B‑A3B，提供多种 GPU 大小构建，并附有通过 llama.cpp 或 Hugging Face CLI 启动的说明，包括 Engram 表和可选图像支持。
 * [sarashina2.2-1b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-1b-instruct-v0.1) - 📥 3k / ⭐ 17 / 本仓库托管了 SB Intuitions 的 1 B‑parameter 自回归日语指令模型 sarashina2.2‑1b‑instruct‑v0.1，已在日语和英语 MT 与指令任务上与其他 Japanese‑BERTs 进行基准测试，附带 torch-transformer 使用代码片段和有限安全训练的警告。
 * [Kyalulu-E2B-JP-Rolepaly-beta-GGUF](https://huggingface.co/Naotaka0127/Kyalulu-E2B-JP-Rolepaly-beta-GGUF) - 📥 3k / ⭐ 3 / 提供多种文件大小的日语角色扮演 Gemma‑4 检查点（已量化为 GGUF），并推荐 LM Studio/llama.cpp 设置以实现最佳性能。
 * [LFM2-350M-PII-Extract-JP](https://huggingface.co/LiquidAI/LFM2-350M-PII-Extract-JP) - 📥 3k / ⭐ 62 / 轻量级日语个人身份信息提取模型（LFM2-350M-PII-Extract-JP）仅包含3.5亿参数，匹配GPT‑5性能，可在设备上对文档和邮件中的敏感数据进行屏蔽。
 * [llm-jp-4-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4-8b-thinking) - 📥 2k / ⭐ 52 / 提供来自 NII 的 8 B 参数 LLM‑jp‑4‑8b‑thinking 日语语言模型，使用 pre‑/mid‑training 训练并通过 SFT/DPO 对齐，已准备好与 torch‑transformers 一起使用，并附有详细的教程说明。
 * [ELYZA-japanese-Llama-2-7b-instruct](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-7b-instruct) - 📥 2k / ⭐ 75 / ELYZA‑japanese‑Llama‑2‑7b 是 Meta 的 Llama‑2 模型的 6.27 B 参数扩展版，已在包含 instruct 和 fast 变体的日语数据上预训练，可通过 Hugging Face Transformers 使用。
 * [Wanabi-Novelist-12B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Novelist-12B-GGUF) - 📥 2k / ⭐ 2 / 一款日语小说创作LLM，Wanabi‑Novelist‑12B，从 Mistral‑Nemo‑Base‑2407 微调而来，并为 Project Wannabe 优化，提供生成、续写和点子生成任务，可通过 GUI 访问，支持 GGUF 定量（包括实验性的 imatrix），但需要更新的 Wannabe 软件并仔细校准以避免性能下降。
 * [sarashina2.2-0.5b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-0.5b-instruct-v0.1) - 📥 2k / ⭐ 16 / SB Intuitions的 Sarashina2.2‑0.5B instruct v0.1 是一个拥有5亿参数的日语自回归模型，在日语和英语 MT 基准上表现良好，并已准备好通过 torch‑transformers 加载。
 * [nova-uncensored-qwen3-swallow-8b-gguf](https://huggingface.co/nukonukomain/nova-uncensored-qwen3-swallow-8b-gguf) - 📥 2k / ⭐ 1 / NOVA Uncensored 是一个实验性的日语聚焦 Qwen3 Swallow 8B 衍生模型，采用 QLoRA+LoRA SFT 技术以减少过度拒绝，同时保持安全性，以 GGUF 格式发布，并遵循 Apache 2.0 许可。
 * [llm-jp-3.1-1.8b](https://huggingface.co/llm-jp/llm-jp-3.1-1.8b) - 📥 2k / ⭐ 14 / llm-jp-3.1-1.8b 是来自 NII 的 Large Language Models R&D Center 的 1.8 b‑parameter 日本 LLM，以 Hugging Face checkpoint 的形式分发（torch ≥ 2.3, transformers ≥ 4.40, accelerate ≥ 0.29, flash‑attn ≥ 2.5），仓库中包含完整的 model specs、tokenizer 和 pre‑training details。
 * [japanese-stablelm-base-beta-70B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-base-beta-70B-GGUF) - 📥 2k / ⭐ 2 / 提供由 Stability AI（使用 Massed Compute 硬件生成）的 GGUF 量化 70 B 日语 StableLM Base Beta 模型文件，以及 a16z 捐赠、TheBloke 的 Discord、Patreon 和兼容的 UI 与库链接，例如 text-generation-webui、KoboldCpp、LM Studio、LoLLMS、Faraday.dev、ctransformers 和 llama‑cpp‑python。
 * [gemma-2-2b-jpn-it-GGUF](https://huggingface.co/bartowski/gemma-2-2b-jpn-it-GGUF) - 📥 2k / ⭐ 2 / 基于 Llama.cpp 的 imatrix‑quantized 权重，用于 gemma‑2‑2b‑jpn‑it 模型（f16、Q8_0、Q6_K、Q5_K、Q4_K、Q3_K、Q4_0 变体），使用 release b3972 编译，针对低内存 ARM 推理（SVE/i8mm）进行优化，并可在 LM Studio 中使用特定提示格式。
 * [llm-jp-4-32b-a3b-thinking](https://huggingface.co/llm-jp/llm-jp-4-32b-a3b-thinking) - 📥 2k / ⭐ 40 / 32亿参数的日语 Transformer LLM（llm‑jp‑4‑32b‑a3b‑thinking）来自国立信息学研究所，预训练和校准通过有监督微调和直接偏好优化完成——不使用强化学习——使用unigram byte‑fallback tokenizer。
 * [llm-jp-3.1-1.8b-instruct4](https://huggingface.co/llm-jp/llm-jp-3.1-1.8b-instruct4) - 📥 2k / ⭐ 23 / 提供 1.8 B 参数 llm‑jp‑3.1‑1.8b‑instruct4 日本指令微调模型，来自 NII，兼容 Hugging Face Transformers 和 Torch ≥ 2.3.0，包括预训练和微调检查点以及使用示例.
 * [llm-jp-3-1.8b](https://huggingface.co/llm-jp/llm-jp-3-1.8b) - 📥 2k / ⭐ 17 / 来自 NII 研发中心的日本大型语言模型集合（1.8 b 至 172 b beta1，含 instruct 版本），以 Hugging Face Transformers 格式打包，并在混合日语、英语与网络语料库（总计>1万亿个标记）上预训练。需要 torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29 以及 flash‑attn ≥ 2.5。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-gguf](https://huggingface.co/mmnga-o/NVIDIA-Nemotron-Nano-9B-v2-Japanese-gguf) - 📥 2k / ⭐ 54 / GGUF‑formatted NVIDIA‑Nemotron‑Nano‑9B‑v2‑Japanese，已从 imatrix 数据集重建，并准备好在 CUDA 上使用 llama.cpp 运行。
 * [Llama-3-ELYZA-JP-8B-GGUF](https://huggingface.co/QuantFactory/Llama-3-ELYZA-JP-8B-GGUF) - 📥 2k / ⭐ 4 / Quantized Llama‑3‑ELYZA‑JP‑8B（GGUF）是基于 Meta 的 Llama‑3 派生的日本增强版 80 亿参数语言模型，使用 llama.cpp 优化以实现高效推理，并在 Meta Llama 3 Community License 下发布。
 * [llm-jp-3-440m](https://huggingface.co/llm-jp/llm-jp-3-440m) - 📥 2k / ⭐ 2 / LLM‑jp‑3‑440m 是一个兼容 Hugging Face 的日语 Transformer 模型（44 亿参数），来自 NII 的 LLM‑jp‑3 系列，预训练于约 1 万亿个 token，并且需要 torch ≥2.3.0、transformers ≥4.40.1、accelerate ≥0.29.3 和 flash‑attn ≥2.5.8。
 * [Qwen3-Swallow-8B-CPT-v0.2](https://huggingface.co/tokyotech-llm/Qwen3-Swallow-8B-CPT-v0.2) - 📥 2k / ⭐ 2 / 双语 30 B‑和 32 B‑参数 LLMs，Qwen3‑Swallow v0.2，采用 CPT、SFT 和 RLVR 构建，擅长日语、日英翻译、数学和编码，匹配或超越 Qwen3，并以 AWQ‑量化形式在 Hugging Face 上发布。
 * [TinySwallow-1.5B-Instruct](https://huggingface.co/SakanaAI/TinySwallow-1.5B-Instruct) - 📥 2k / ⭐ 62 / TinySwallow‑1.5B‑Instruct 是一个 1.5 B 的日语指令调优自回归语言模型，使用 TAID 从 Qwen2.5‑32B‑Instruct 进行蒸馏，供研究用途。
 * [sarashina2-7b](https://huggingface.co/sbintuitions/sarashina2-7b) - 📥 2k / ⭐ 29 / Sarashina2‑7B 是一个 7 B-参数 Llama‑2 模型，训练数据包括约 1 T 的日语 Common Crawl 令牌和 SlimPajama 英语数据，采用 RoPE‑based 架构，但它仍未进行指令微调，可能生成有偏见或不准确的输出。
 * [zenz-v2.5-small](https://huggingface.co/Miwa-Keita/zenz-v2.5-small) - 📥 2k / ⭐ 1 / 基于 GPT-2 的条件语言模型（zenz-v2.5），针对假名-汉字转换进行了优化，提供三种尺寸（310 M、91 M、26 M），构建于 CC-BY-SA 日语基础之上，并供 Zenzai 转换器使用。
 * [Qwen4-35B-A3B-Uncensored-ja-GGUF](https://huggingface.co/carbonblack/Qwen4-35B-A3B-Uncensored-ja-GGUF) - 📥 2k / ⭐ 3 / 提供多种 GGUF 量化（Q4_K_M、Q3_K_M、IQ3_XXS）构建版本的日语 Qwen 4‑35B A3B 无审查模型，适用于 llama.cpp，包括文件大小、SHA‑256 校验和、测试状态以及 Strata 运行时基准示例。
 * [gpt2-small-japanese-char](https://huggingface.co/ku-nlp/gpt2-small-japanese-char) - 📥 2k / ⭐ 3 / 日语字符级 GPT-2 Small（90 M 参数），预训练于约 171 GB 日语维基百科、CC‑100 和 OSCAR，使用 AdamW 优化器和线性学习率调度，在单个 NVIDIA A100 上训练约 3 个月，可通过 Hugging Face pipelines 获取文本生成或特征提取。
 * [LFM2.5-1.2B-JP](https://huggingface.co/litert-community/LFM2.5-1.2B-JP) - 📥 2k / ⭐ 1 / 全设备 1.2B 日语聊天模型 LFM2.5‑1.2B‑JP，已转换为 LiteRT‑LM .litertlm 格式，并更新了 ExecutorMetadata 以兼容 litert‑lm ≥ 0.15，可在无网络访问的笔记本电脑或智能手机上使用 CPU 和 GPU 推理（int8/int4），速度约为每秒 100 个 token。
 * [ELYZA-japanese-Llama-2-13b-fast-instruct-GGUF](https://huggingface.co/second-state/ELYZA-japanese-Llama-2-13b-fast-instruct-GGUF) - 📥 2k / ⭐ 1 / 量化的日本 LLaMA‑2‑13B 快速指令模型（多种 GGUF 格式），供 LlamaEdge v0.2.8+ 使用，提供不同大小–质量权衡以及命令行或 wasm API 示例。
 * [llm-jp-3-7.2b-instruct3](https://huggingface.co/llm-jp/llm-jp-3-7.2b-instruct3) - 📥 2k / ⭐ 4 / 托管 LLM‑jp‑3‑7.2b‑instruct3 7.2 B 参数的日语语言模型，来自信息学研究所，预训练于日语维基百科和 Common Crawl，并以 Hugging Face Transformers 格式提供，要求 torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29 以及 flash‑attn ≥ 2.5。
 * [llm-jp-3-1.8b-instruct](https://huggingface.co/llm-jp/llm-jp-3-1.8b-instruct) - 📥 2k / ⭐ 25 / 与 Hugging Face 兼容的日语中心 transformer 模型（llm‑jp‑3‑1.8b、1.8b‑instruct、3.7b、3.7b‑instruct、13b、13b‑instruct、17.2b‑beta1、17.2b‑beta1‑instruct）来自国立信息学研究所，在包含 Wikipedia、Common Crawl、WARP、Kaken、Dolma 在内的多种日语和英语语料库上预训练，并要求 torch ≥ 2.3、transformers ≥ 4.40、accelerate 与 flash‑attn。
 * [gpt2-large-japanese](https://huggingface.co/abeja/gpt2-large-japanese) - 📥 1k / ⭐ 18 / 由 ABEJA, Inc. 在 Japanese CC‑100、Wikipedia 与 OSCAR 上训练的大型日语 GPT‑2 模型，使用 sentencepiece 进行分词，可通过 Hugging Face transformers 在 PyTorch 或 TensorFlow 上使用，依据 MIT license。
 * [gemma-2-baku-2b-it-GGUF](https://huggingface.co/MCZK/gemma-2-baku-2b-it-GGUF) - 📥 1k / ⭐ 2 / 已将 rinna/gemma‑2‑baku‑2b‑it 模型转换为 GGUF 格式，并应用了来自 TFMC 的 c4_en_ja_imatrix.txt 的 K‑quantized iMatrix。
 * [llm-jp-3-13b-instruct](https://huggingface.co/llm-jp/llm-jp-3-13b-instruct) - 📥 1k / ⭐ 30 / 来自日本国立信息学研究所LLM研发中心的日语大型Transformer模型（llm‑jp‑3‑13b‑instruct），基于Hugging Face Transformers构建，并在混合日英语料库上预训练，拥有2.1 T参数，并支持torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29和flash‑attn ≥ 2.5.8。
 * [llm-jp-3.1-13b-instruct4](https://huggingface.co/llm-jp/llm-jp-3.1-13b-instruct4) - 📥 1k / ⭐ 19 / LLM‑jp‑3.1‑13b‑instruct4 是一个 13‑B 的、基于指令预训练的日语语言模型，由 NII 的研发中心开发，并以 Hugging‑Face Transformers 检查点的形式发布，使用 UNIGRAM‑byte‑fallback 分词器。
 * [jinen-v2-xsmall.gguf](https://huggingface.co/togatogah/jinen-v2-xsmall.gguf) - 📥 1k / ⭐ 1 / 一款 GGUF 格式的日语假名-汉字转换模型（jinen-v2-xsmall，35.7 M），需要 NFKC 规范化提示词，在 AJIMEE‑Bench 上以各种量化方式实现约 73–74% 的准确率，可通过 llama‑server 使用特殊 Unicode 标记，并采用 CC BY‑SA 4.0 许可证。
 * [japanese-gpt-1b](https://huggingface.co/rinna/japanese-gpt-1b) - 📥 1k / ⭐ 108 / 一款 1.3‑B‑parameter、24‑layer transformer GPT‑1B，使用 Japanese C4、CC‑100 和 Wikipedia 进行训练，于 2022 年 1 月 26 日由 rinna Co. 发布，并在 MIT license 下公开。
 * [gpt2-small-japanese](https://huggingface.co/nlp-waseda/gpt2-small-japanese) - 📥 1k / ⭐ 1 / 基于日语 GPT‑2，预训练于 Wikipedia 和 CC‑100，可使用词分割文本（Juman++）进行微调，并能通过 Hugging Face transformers 进行生成或下游任务。
 * [plamo-3-0.8b-fin-instruct](https://huggingface.co/pfnet/plamo-3-0.8b-fin-instruct) - 📥 1k / ⭐ 6 / PLaMo‑3‑0.8B‑Fin‑Instruct 是一个小型的日本因果解码器 LLM（262k‑token 上下文，BF16），在金融数据上进行指令调优和偏好优化后微调。它遵循 PLaMo 社区许可发布，并需要 Python ≥ 3.10、NumPy ≥ 1.26.4、Numba ≥ 0.60.0、Torch 2.6–2.9、Transformers 5+ 和 Accelerate。
 * [gpt2-small-ja](https://huggingface.co/colorfulscoop/gpt2-small-ja) - 📥 1k / ⭐ 4 / 日语 GPT‑2‑small（32k 词表）在约540M个来自日本维基百科（2021年8月）的标记上训练，使用 Adam 和线性学习率预热，在30个 epoch 内达到29.13的困惑度，可通过 Hugging Face pipeline 用于文本生成。
 * [open-calm-small](https://huggingface.co/cyberagent/open-calm-small) - 📥 1k / ⭐ 21 / OpenCALM 是 CyberAgent 开发的日本解码器（decoder‑only）Transformers 语言模型系列（160 M–6.8 B 参数），基于日本维基百科和 Common Crawl 训练，并以 CC BY‑SA 4.0 许可证发布。
 * [child-gemma4-e2b-v5-gguf](https://huggingface.co/mie-edu/child-gemma4-e2b-v5-gguf) - 📥 1k / ⭐ 1 / 一款使用仅适用于指定小学年级的汉字重写文本的日语语言模型，基于 Gemma 4 E2B‑it 构建，已转换为 GGUF 格式，可在智能手机上离线使用（≈3.8 GB），并包含可选视觉支持以及 3–6 年级的语法文件。
 * [gpt2-small-japanese-wikipedia](https://huggingface.co/nlp-waseda/gpt2-small-japanese-wikipedia) - 📥 1k / ⭐ 3 / Japanese GPT‑2 “gpt2-small-japanese-wikipedia” 是一个预训练的语言模型，在日语维基百科上进行了微调，使用时需要 Juman++ 进行分词和 SentencePiece 进行标记化，以用于文本生成或下游任务。
 * [Mistral-Nemo-Japanese-Instruct-2408](https://huggingface.co/cyberagent/Mistral-Nemo-Japanese-Instruct-2408) - 📥 1k / ⭐ 49 / 一款日本持续预训练的 Mistral‑Nemo 模型（Mistral‑Nemo‑Japanese‑Instruct‑2408），基于 mistralai/Mistral‑Nemo‑Instruct‑2407 构建，可通过 transformers 使用设备映射和 ChatML 提示进行使用，已由 Ryosuke Ishigami 以 Apache‑2.0 许可证发布。
 * [ELYZA-Thinking-1.0-llm-jp-4-32b-a3b-gguf](https://huggingface.co/mmnga-o/ELYZA-Thinking-1.0-llm-jp-4-32b-a3b-gguf) - 📥 1k / ⭐ 1 / 使用 imatrix 数据构建的 32 亿参数的 ELYZA‑Thinking‑1.0 日语 LLM 的量化 GGUF 模型（Q3–Q8）包含补丁文件、捆绑的 imatrix.gguf，以及通过 llama-completion 运行 Q4_K_M 的示例提示。
 * [plamo-3-8b-fin-instruct](https://huggingface.co/pfnet/plamo-3-8b-fin-instruct) - 📥 1k / ⭐ 10 / Instruction‑tuned PLaMo‑3‑8B‑Fin‑Instruct 是一个用于金融的日语推理聊天模型，训练于金融语料库，支持函数调用，并使用指定的 Python/torch 依赖构建。
 * [gpt2-japanese-lyric-small](https://huggingface.co/skytnt/gpt2-japanese-lyric-small) - 📥 1k / ⭐ 3 / 使用 143,587 条从 uta‑net 收集的日语歌词生成日语歌曲的 Japanese GPT‑2 歌词模型，可在 https://lyric.fab.moe/ 上试用，推理通过 Hugging Face 的 T5Tokenizer 和 GPT2LMHeadModel 完成。
 * [jinen-v1.1-beta.gguf](https://huggingface.co/togatogah/jinen-v1.1-beta.gguf) - 📥 1k / ⭐ 1 / 基于 GGUF 的日语假名-汉字转换原型（jinen‑v1.1‑beta），针对 NFKC 正规化进行优化，在 AJIMEE‑Bench 上评估，使用 200 道题目，并在多种量化方式（Q8_0、Q5_K_M、Q4_K_M）下实现约 80 % 的 Accuracy@1。
 * [Gemma-2-Llama-Swallow-9b-it-v0.1](https://huggingface.co/tokyotech-llm/Gemma-2-Llama-Swallow-9b-it-v0.1) - 📥 1k / ⭐ 4 / Gemma‑2‑Llama‑Swallow 是一系列日语增强、支持英语的 LLM，采用在 Gemma‑2 上持续预训练和指令微调构建，发布了 2b/9b/27b 变体，包括预训练模型和指令微调模型。
 * [syki-ghost](https://huggingface.co/youshinh/syki-ghost) - 📥 1k / ⭐ 2 / 超快、轻量级的日语内联自动补全（Ghost Text）适用于离线PC CPU——syki-ghost v4.7 在没有 GPU 的情况下提供约 11 字符、60 毫秒的建议，理想用于商务和工程报告。
 * [llm-jp-3-3.7b](https://huggingface.co/llm-jp/llm-jp-3-3.7b) - 📥 1k / ⭐ 11 / 来自日本国立信息学研究所（NII）的日语Transformer LLMs（llm-jp-3-1.8b、3-3.7b、3-13b、beta 1-72b），兼容 Hugging Face 的检查点，预训练于日语维基百科、Common Crawl、WARP、Kaken、Dolma 等数据集，需要 torch ≥ 2.3、transformers ≥ 4.40，以及 accelerate 和 flash‑attn。
 * [llm-jp-3-7.2b-instruct](https://huggingface.co/llm-jp/llm-jp-3-7.2b-instruct) - 📥 1k / ⭐ 1 / 来自信息学研究所的 Large language models (LLM‑jp‑3 系列)，参数量从 1.8 b 到 172 b，已在 Hugging Face 上发布，并预训练于日语和英语语料库。使用时需要 torch≥2.3.0、transformers≥4.40.1、accelerate≥0.29.3 和 flash‑attn≥2.5.8。
 * [gpt2-base-japanese-v2](https://huggingface.co/ClassCat/gpt2-base-japanese-v2) - 📥 1k / ⭐ 1 / 一款基于 GPT‑2 base（v2）的日语模型，在 CC‑100/ja 子集上训练，使用 60,000 词元 BPE 分词器，并可通过 Hugging Face transformers pipeline 使用。
 * [llm-jp-4-33b-thinking](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking) - 📥 1k / ⭐ 45 / 仓库托管了来自 NII 的 LLM 研究中心的 llm‑jp‑4‑33b‑thinking 33 B 参数 Transformer 模型，经过监督和偏好优化微调，并附有实用使用指南。
 * [gpt2-xl-japanese](https://huggingface.co/nlp-waseda/gpt2-xl-japanese) - 📥 1k / ⭐ 13 / 日语 GPT-2 XL（≈1.5 B 参数）在日语维基百科和 CC-100 上预训练，采用 Radford+2019 架构，可用于文本生成或使用 Juman++ 词分割与 neologdn 正规化进行微调。
 * [llm-jp-4-33b-base](https://huggingface.co/llm-jp/llm-jp-4-33b-base) - 📥 1k / ⭐ 8 / 33 B 参数的日本 LLM‑jp-4 系列基础模型，来自 NII 研发中心，仅使用预训练和中期训练（无 RL），可通过 SFT/DPO 进行微调，仓库食谱中提供详细使用指南。
 * [japanese-large-lm-1.7b](https://huggingface.co/line-corporation/japanese-large-lm-1.7b) - 📥 1k / ⭐ 27 / 1.7 B-参数的日本语言模型，由LINE开发，基于GPT‑2/GPTNeoX架构，在约650 GB的日语C4/CC‑100/Oscar和内部网络文本上训练，达到8.57困惑度，并以Apache 2.0许可证发布。
 * [ABEJA-Qwen2.5-32b-Japanese-v1.0](https://huggingface.co/abeja/ABEJA-Qwen2.5-32b-Japanese-v1.0) - 📥 1k / ⭐ 6 / 面向日语的 Qwen2.5-32B 延续版，加入了额外的 SFT 和 DPO 微调，由 Abeja 开发者发布为 ABEJA-Qwen2.5-32b-Japanese-v1.0。
 * [llm-jp-3-7.2b](https://huggingface.co/llm-jp/llm-jp-3-7.2b) - 📥 1k / ⭐ 1 / 来自 NII 研发中心的 Large‑language models (LLM‑jp‑3) 提供了 37 亿参数、基于 transformer 的日语 LLM，预训练数据包括 Wikipedia、Common Crawl 和 WARP/PDF，可通过 Hugging Face 获取，并需要 torch≥2.3.0、transformers≥4.40.1、accelerate≥0.29.3、flash‑attn≥2.5.8 以及自定义的 Unigram tokenizer。
 * [cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-GGUF](https://huggingface.co/aplulu/cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-GGUF) - 📥 1k / ⭐ 1 / 量化的 GGUF 版本，来自 CyberAgent 的 DeepSeek‑R1‑Distill‑Qwen‑14B‑Japanese 模型，可作为 IQ3_XS、IQ4_XS、Q4_K_M 和 Q6_K 文件在 MIT 许可证下提供。
 * [gpt-neox-japanese-1.4b](https://huggingface.co/stockmark/gpt-neox-japanese-1.4b) - 📥 1k / ⭐ 26 / 一款由Stockmark Inc. 构建的1.4 亿参数 GPT-NeoX 模型，预训练于约20 B日语标记，在8块A100 GPU上使用HuggingFace Trainer/DeepSpeed ZeRO‑2进行训练，并以MIT许可证发布。
 * [japanese-gpt-neox-3.6b-instruction-sft-v2](https://huggingface.co/rinna/japanese-gpt-neox-3.6b-instruction-sft-v2) - 📥 998 / ⭐ 26 / Japanese 3.6 B‑parameter GPT‑NeoX 模型细调以适应指令遵循（SFT‑v2），对比之前的 SFT 与 ChatGPT 在 100 条提示上进行评估，发布于 2023 年 3 月 31 日。
 * [llm-jp-3-3.7b-instruct](https://huggingface.co/llm-jp/llm-jp-3-3.7b-instruct) - 📥 988 / ⭐ 13 / 日语和多语言语言模型（1.8 十亿到 13 十亿参数，base 与 instruct 变体）由国立信息研究所（NII）的 Large Language Models R&D Center 发行，已封装为 Hugging Face Transformers 并在日语维基百科、Common Crawl、WARP/PDF/HTML、Kaken、英文维基百科以及 Dolma 数据集上进行预训练。
 * [llm-jp-1.3b-v1.0](https://huggingface.co/llm-jp/llm-jp-1.3b-v1.0) - 📥 969 / ⭐ 15 / 来自 LLM‑jp 合作项目的大型语言模型——包括 1.3 B 和 13 B 指令微调、LoRA 与预训练检查点——以 Hugging Face Transformers 格式提供，需使用 torch≥2.0.0、transformers≥4.34.0、accelerate 0.23.0，并在混合日语/英语/源代码数据上使用 Megatron‑DeepSpeed 训练。
 * [gpt2-medium-japanese-char](https://huggingface.co/ku-nlp/gpt2-medium-japanese-char) - 📥 968 / ⭐ 3 / 日本字符级 GPT‑2 Medium（310 M 参数），在约 171 GB 的日语维基百科、CC‑100 和 OSCAR 数据上训练，可通过 Hugging Face pipelines 用于文本生成或特征提取。
 * [open-calm-7b](https://huggingface.co/cyberagent/open-calm-7b) - 📥 928 / ⭐ 205 / OpenCALM 是 CyberAgent, Inc. 开发的日语仅解码器 Transformer 语言模型套件，包含 160 M 至 6.8 B 参数的版本，预训练于 Wikipedia 和 Common Crawl， 可通过 Transformers 库以 CC BY‑SA 4.0 许可证获取。
 * [gpt2-large-japanese-char](https://huggingface.co/ku-nlp/gpt2-large-japanese-char) - 📥 864 / ⭐ 5 / 日语字符级 GPT-2 Large（717 M 参数），在 171 GB 的日语维基百科、CC‑100 和 OSCAR 数据上预训练，使用 AdamW 并采用线性学习率调度，在单个 NVIDIA A100 GPU 上训练约 8 个月。
 * [ELYZA-japanese-Llama-2-7b-fast](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-7b-fast) - 📥 848 / ⭐ 22 / ELYZA‑japanese‑Llama‑2‑7b 是 Meta 的 Llama‑2‑7B 的 6.27‑B‑parameter Japanese extension，进一步预训练以适用于日语语言任务，并提供 base、instruct、fast 和 fast‑instruct 变体，由 ELYZA team 在 Llama 2 Community License 下维护。
 * [aibuncho-japanese-novel-gpt-j-6b-gguf](https://huggingface.co/mmnga/aibuncho-japanese-novel-gpt-j-6b-gguf) - 📥 824 / ⭐ 4 / 将日语小说 GPT‑J‑6B 转换为 GGUF 以供 llama.cpp（分支 mmnga‑dev）使用，已提供使用示例，但请注意，当 llama.cpp 引入本地 gptneox 或 gpt2 支持时，它可能会变得不兼容。
 * [japanese-large-lm-3.6b-instruction-sft](https://huggingface.co/line-corporation/japanese-large-lm-3.6b-instruction-sft) - 📥 819 / ⭐ 27 / 由LINE公司微调的36亿参数日语语言模型，提升对话性能，采用Apache 2.0许可证发布。
 * [ELYZA-japanese-Llama-2-7b-fast-instruct-GPTQ](https://huggingface.co/dahara1/ELYZA-japanese-Llama-2-7b-fast-instruct-GPTQ) - 📥 775 / ⭐ 3 / 一种 4‑bit 量化的、4.11 GB 日语指令调优版本，基于 Meta 的 Llama 2‑7B（原始尺寸为 13.69 GB），需要 GPU 和 autoGPTQ 才能运行。它提供更快的推理速度，但与完整模型相比，指令遵循性能有所下降；同时还可使用 AWQ、llama.cpp、gguf 等变体作为替代方案。
 * [ELYZA-japanese-Llama-2-13b-fast-instruct](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-13b-fast-instruct) - 📥 770 / ⭐ 24 / 一款日语增强版 13B Llama‑2 模型（ELYZA‑japanese‑Llama‑2‑13b），配有 fast‑instruct 变体，基于 Llama 2 并通过额外预训练提升日语能力，并根据 Meta 的 LLAMA 2 Community License 发布。
 * [Swallow-7b-instruct-hf](https://huggingface.co/tokyotech-llm/Swallow-7b-instruct-hf) - 📥 758 / ⭐ 44 / TokyoTech‑LLM 提供 Swallow Llama 2 系列——日语增强、超级监督微调和无词表扩展变体，适用于 7 B、13 B 和 70 B 模型，近期发布包括 Swallow‑7b‑instruct‑v0.1 和 Swallow‑70b‑NVE‑hf。
 * [ELYZA-Thinking-1.0-llm-jp-4-32b-a3b](https://huggingface.co/elyza/ELYZA-Thinking-1.0-llm-jp-4-32b-a3b) - 📥 749 / ⭐ 9 / 一款以日语为中心的推理模型（ELYZA‑Thinking 1.0‑llm‑jp‑4‑32b‑a3b），基于 llm‑jp/llm‑jp‑4‑32b‑a3b‑base 构建，经过中期和后期训练，使用本地化的数学、编码、STEM 和指令跟随数据，以在各种基准测试套件中表现出色的日语知识回忆与推理能力。

### automatic-speech-recognition
 * [wav2vec2-large-xlsr-53-japanese](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-japanese) - 📥 16M / ⭐ 66 / Japanese wav2vec‑2 XLSR‑53 在 Common Voice 6.1、CSS10 与 JSUT 上微调，需 16 kHz 音频，并可通过 HuggingSound 或 HuggingFace 管道使用。
 * [wav2vec2-large-xlsr-japanese-hiragana](https://huggingface.co/vumichien/wav2vec2-large-xlsr-japanese-hiragana) - 📥 173k / ⭐ 11 / 一个由 facebook/wav2vec2‑large‑xlsr‑53 在 Common Voice 和 JSUT corpus 上微调的日本语音识别模型，针对 16 kHz 音频输入进行了优化。
 * [kotoba-whisper-v2.0](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.0) - 📥 38k / ⭐ 105 / Kotoba‑Whisper v2.0 是从 OpenAI Whisper large‑v3 蒸馏出的日语 ASR 模型，训练于 720 万个 ReazonSpeech 剪辑，推理速度快 6.3 倍，同时在同域测试中匹配教师模型的 CER/WER，并提供 stable‑ts/标点支持以及完整的训练代码在 GitHub 上。
 * [anime-whisper](https://huggingface.co/litagin/anime-whisper) - 📥 28k / ⭐ 167 / Anime Whisper 是一款轻量级的日语 ASR 模型，在约 5,300 小时的动漫风格对话上进行微调，能够提供低幻觉、节奏对齐标点，以及准确转录非言语声音和 NSFW 内容，并且需要在没有初始提示的情况下运行。
 * [kotoba-whisper-v2.0-faster](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.0-faster) - 📥 17k / ⭐ 29 / Kotoba Whisper v2.0 被转换为 CTranslate2 格式，以便与 CTranslate2 和 faster-whisper 一起使用，提供安装、推理示例、Apple M2 基准测试和转换说明。
 * [kotoba-whisper-v2.2](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.2) - 📥 16k / ⭐ 136 / Kotoba‑Whisper‑v2.2 是一个日语 ASR 模型，扩展了 kotoba‑whisper‑v2.0，集成了说话人划分和自动标点功能，通过 HuggingFace‑Transformers pipeline，并与 Asahi Ushio 与 Kotoba Technologies 合作开发。
 * [japanese-hubert-base-phoneme-ctc-v4](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v4) - 📥 13k / ⭐ 5 / 微调日语 Hubert‑Base 用于 CTC 音素识别（v4）并更新句子过滤规则、发音调整以及将 GPU 切换到 A6000，训练在 110k 步时停止。
 * [japanese-wav2vec2-large-rs35kh](https://huggingface.co/reazon-research/japanese-wav2vec2-large-rs35kh) - 📥 12k / ⭐ 4 / 日语 wav2vec 2.0 Large (319 M parameters) 微调于 ReazonSpeech v2.0，在日语 ASR 上提供平均 16.25 % CER，优于其他 wav2vec 2.0 系列。
 * [Qwen3-ASR-1.7B-JA](https://huggingface.co/neosophie/Qwen3-ASR-1.7B-JA) - 📥 12k / ⭐ 18 / 针对日语 ASR 对 Qwen3-ASR-1.7B 进行微调，优化其准确转写专有名词、机构和产品名称，以及以汉字为主或混合日英的技术术语。
 * [japanese-hubert-base-phoneme-ctc-v2](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v2) - 📥 11k / ⭐ 4 / 基于 rinna/japanese-hubert-base 的细调日语音素 CTC 模型，以更高精度的 v2 形式发布，排除包含“日本/方/明日”的句子，移除 pyopenjtalk-plus 发音中包含“ジュッ”的 “十/0/０” 的句子，并将 “言う” 的发音从 “イウ” 改为 “ユー”。
 * [parakeet-tdt_ctc-0.6b-ja](https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja) - 📥 8k / ⭐ 71 / NVIDIA NeMo 的 0.6 B 参数 Hybrid FastConformer‑TDT‑CTC ASR 模型可转写带标点的日语语音，并可在 NeMo 框架内用于推理或微调。
 * [japanese-wav2vec2-base-rs35kh](https://huggingface.co/reazon-research/japanese-wav2vec2-base-rs35kh) - 📥 7k / ⭐ 3 / Japanese‑wav2vec2‑base‑rs35kh 是一个 96.7 M 参数的 wav2vec 2.0 Base 模型，经过在 ReazonSpeech v2.0 日语 ASR 语料库上微调，达到 13.22 % 的 CER，可与 Hugging Face transformers 一同部署，并在 Apache 2.0 许可证下发布。
 * [Haas-ja-v1.0-GGUF](https://huggingface.co/sakasegawa/Haas-ja-v1.0-GGUF) - 📥 6k / ⭐ 9 / Haas‑ja‑v1.0 是一个适用于 speech.cpp 0.9.4+ 的 GGUF 模型，实现了带 Kimi Delta Attention 的 FastConformer 日语识别器，支持 Metal、Vulkan 和 CPU 推理，并提供 ASR、VAD、时间戳、自定义词表和服务器部署的命令行工具。
 * [qwen3-asr-1.7b-ja-anime-GGUF](https://huggingface.co/cstr/qwen3-asr-1.7b-ja-anime-GGUF) - 📥 4k / ⭐ 4 / GGUF‑quantized Qwen3‑ASR‑1.7B fine‑tuned for Japanese anime/galgame speech, supporting 30+ languages and CrispASR with two sizes (~1.3 GB Q4_K and ~2.5 GB Q8_0) under an Apache 2.0 license.
 * [kotoba-whisper-bilingual-v1.0](https://huggingface.co/kotoba-tech/kotoba-whisper-bilingual-v1.0) - 📥 4k / ⭐ 19 / Kotoba‑Whisper‑Bilingual v1.0 提供了快 6.3 倍的蒸馏 Whisper 模型，用于日语和英语 ASR，并实现双向语音转文本翻译，这些模型是基于 OpenAI 的 Whisper large‑v3 通过知识蒸馏、交叉熵和 KL‑divergence 损失构建。
 * [Haas-ja-v1.0](https://huggingface.co/third-intelligence/Haas-ja-v1.0) - 📥 4k / ⭐ 85 / Haas‑ja‑v1.0 是一个快速、准确的日语语音识别模型，采用 NVIDIA 的 Parakeet‑TDT 架构，配备 FastConformer 编码器和 Kimi Delta Attention 预测网络，实现了严格的 6.12 % CER，并以更低成本超过商业 API。
 * [Qwen3-ASR-1.7B-JA-Anime-Galgame](https://huggingface.co/jaykwok/Qwen3-ASR-1.7B-JA-Anime-Galgame) - 📥 4k / ⭐ 5 / 一份完全微调的 1.7B Qwen3-ASR 检查点，适用于日语 galgame、视觉小说和动漫风格语音识别，使用 Galgame_Speech_ASR 数据集训练，并提供推理权重及训练恢复文件，用于域适配和字幕生成工作流程。
 * [parakeet-tdt-0.6b-ja-GGUF](https://huggingface.co/cstr/parakeet-tdt-0.6b-ja-GGUF) - 📥 3k / ⭐ 1 / A GGUF‑converted 0.6 B Japanese Parakeet TDT‑CTC model，能够与 CrispASR 的 CLI 一起用于 TDT 解码（CTC 回退），在 JSUT 上实现 6.4 % CER，并提供词级时间戳，可获得完整的 1.24 GB 精确构建版本以及约 470 MB Q4_K 量化变体（该变体在 ~8 个 token 后性能下降，建议使用 F16）。
 * [reazonspeech-nemo-v2](https://huggingface.co/reazon-research/reazonspeech-nemo-v2) - 📥 3k / ⭐ 41 / reazonspeech-nemo-v2 是一个 619‑M‑参数的日语长文本 ASR 模型，基于改进版 Fast‑Conformer 及 Linearly Scalable Attention，在 ReazonSpeech v2.0 语料库上训练，支持通过 subword RNN‑T decoder（3000‑token SentencePiece）进行多小时推理，并以 Apache 2.0 许可分发。
 * [japanese-hubert-base-phoneme-ctc](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc) - 📥 2k / ⭐ 5 / 基于 rinna/japanese‑hubert‑base 的微调日语音素 CTC 模型，使用 ReazonSpeech v2 数据和 pyopenjtalk‑plus 标签进行训练，在新版 v2 发布（prj-beatrice/japanese-hubert-base-phoneme-ctc-v2）中实现了更高的准确率。
 * [parakeet-tdt_ctc-0.6b-ja-dialogue](https://huggingface.co/dena-ai/parakeet-tdt_ctc-0.6b-ja-dialogue) - 📥 2k / ⭐ 4 / 一款日语精细调优的 ASR 模型（Parakeet TDT-CTC 0.6B‑ja），能够在噪声环境中准确转录语音，避免对仅含噪声的音频产生幻觉，并保持原始速度，同时在多组测试集上提升字符错误率。
 * [Qwen3-ASR-1.7B-JA-Anime-Galgame-hf](https://huggingface.co/jaykwok/Qwen3-ASR-1.7B-JA-Anime-Galgame-hf) - 📥 2k / ⭐ 10 / 兼容 Hugging Face 的 Qwen3‑ASR‑1.7B‑JA‑Anime‑Galgame 检查点转换，保留微调权重，同时调整其布局以适配本地 Transformers 加载，并支持日语动漫/galgame 语音生成。
 * [mms-300m-ForcedAligner-karaoke-ja-Latn](https://huggingface.co/NextFire/mms-300m-ForcedAligner-karaoke-ja-Latn) - 📥 2k / ⭐ 4 / 一个经过微调的日语罗马音卡拉OK歌词强制对齐模型（MMS-300M），附带笔记本和TrackIO工具。
 * [anime-whisper-ct2-int8](https://huggingface.co/quantumcookie/anime-whisper-ct2-int8) - 📥 2k / ⭐ 1 / CTranslate2实现的Anime Whisper（INT8量化版），用于快速、准确地转录日本动漫对白。
 * [reazonspeech-nemo-v2-GGUF](https://huggingface.co/cstr/reazonspeech-nemo-v2-GGUF) - 📥 2k / ⭐ 1 / 日语 ASR “ReazonSpeech NeMo v2” 模型（FastConformer‑RNNT）已转换为 GGUF/ggml 版本，供 CrispASR CLI 使用。可在 Apache‑2.0 许可证下获得 F16、Q8_0（推荐）和 Q4_K 量化模型，并提供快速入门构建与转录说明。
 * [whisper-ja-1.5B-ct2](https://huggingface.co/TransWithAI/whisper-ja-1.5B-ct2) - 📥 1k / ⭐ 12 / 已将 Whisper‑large‑v3 日语微调模型（whisper‑ja‑1.5B）转换为 CTranslate2 格式，使用 bfloat16 权重以支持 faster-whisper，并在 OOPPEENN、Reazon、小虫哥_、Common Voice 20 上保持竞争性 SOTA CER，在 KitsuneX07、TEDxJP、kotoba‑tech、Saruwatari‑lab、grider‑withourai 进行测试。
 * [moonshine-tiny-ja](https://huggingface.co/moonshine-ai/moonshine-tiny-ja) - 📥 1k / ⭐ 12 / Moonshine 提供紧凑型 ASR 模型，可在边缘设备上实时转录日语语音，提供预训练权重、使用代码和模型细节，以便与 transformer pipeline 集成。
 * [parakeet-tdt_ctc-0.6b-ja-GGUF](https://huggingface.co/sakasegawa/parakeet-tdt_ctc-0.6b-ja-GGUF) - 📥 1k / ⭐ 1 / NVIDIA 的 FastConformer 日语 ASR 模型 “parakeet‑tdt_ctc‑0.6b‑ja” 打包为 speech.cpp 相关的 GGUF 文件（F16、Q8_0、Q6_K、Q5_K、Q4_K），供与 speech.cpp 0.7+ 及更新版本一起使用，可通过 speech.cpp 的 API 实现命令行或服务器推理。
 * [Haas-ja-v1.0-dialogue](https://huggingface.co/dena-ai/Haas-ja-v1.0-dialogue) - 📥 1k / ⭐ 6 / Fine‑tuned ASR模型（Haas‑ja‑v1.0）能够准确转录日语口语对话，区分后续反馈和数字，噪音仅有时抑制输出，保持原始速度，并相较于基线模型显示更低的CER和幻觉率。
 * [japanese-hubert-base-phoneme-ctc-v3](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v3) - 📥 1k / ⭐ 5 / 为CTC音素识别微调的日本HuBERT-base（v3），加入了MeCab N‑best与pyopenjtalk‑plus后处理、结合CTC和MeCab成本的加权损失、更新排除规则，以及新增“ty”音素。
 * [kotoba-whisper-v2.1](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.1) - 📥 1k / ⭐ 18 / Kotoba‑Whisper‑v2.1 是一种日语 ASR 模型，扩展了 kotoba‑whisper‑v2.0，集成了标点后处理管道，保持可比的 CER 性能，同时实现无缝、标点感知的转录。
 * [kotoba-whisper-v1.1](https://huggingface.co/kotoba-tech/kotoba-whisper-v1.1) - 📥 1k / ⭐ 34 / Kotoba‑Whisper v1.1 是一个日语 ASR 模型，继承自 kotoba‑whisper‑v1.0，通过集成标点符号添加后处理管道来提升转录准确率（CER），并在 50 分钟的日语音频上降低推理延迟。

### fill-mask
 * [bert-base-japanese-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-whole-word-masking) - 📥 423k / ⭐ 76 / Japanese BERT‑base 在 2019 年日本维基百科上预训练，使用 IPA‑dictionary 与全词掩码，12 层 768 维，32,000 词表，512 标记序列，1 M 步骤，可在 cl‑tohoku/bert‑japanese 获取，遵循 CC‑BY‑SA 许可。
 * [deberta-v2-large-japanese-char-wwm](https://huggingface.co/ku-nlp/deberta-v2-large-japanese-char-wwm) - 📥 78k / ⭐ 10 / 日语 DeBERTa V2 大型模型，已在 171 GB 的日语 Wikipedia、CC‑100 与 OSCAR 上训练，使用字符级 SentencePiece 分词和全词掩码，已准备好通过 Hugging Face Transformers 进行下游微调。
 * [bert-base-japanese-char-v2](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v2) - 📥 59k / ⭐ 6 / 一个 BERT‑base 日语模型（12 层，768-维隐藏状态，12 头），在 3000 万条维基百科句子（约 4 GB）上训练，使用 Unidic 2.1.2 词级分词，随后进行字符级分词和全词掩码，使用 512 令牌序列，256 批次，以及 1 M 训练步骤。
 * [modernbert-ja-310m](https://huggingface.co/sbintuitions/modernbert-ja-310m) - 📥 35k / ⭐ 33 / ModernBERT‑Ja‑310M 是一种日语 BERT 变体，融合了局部-全局注意力和 RoPE，训练于 4.09 T 日语/英语文本，支持 102 400 词汇量、8 192 令牌序列，并针对 Flash Attention 2 进行了优化。
 * [deberta-v2-base-japanese-char-wwm](https://huggingface.co/ku-nlp/deberta-v2-base-japanese-char-wwm) - 📥 23k / ⭐ 1 / 一款日本DeBERTa‑V2基础模型，已在171 GB的日本维基百科、CC‑100和OSCAR文本上预训练，使用字符级分词、全词掩码，训练耗时20天，使用8块A100 GPU，并已准备好进行下游微调。
 * [deberta-v2-base-japanese](https://huggingface.co/ku-nlp/deberta-v2-base-japanese) - 📥 23k / ⭐ 30 / Japanese DeBERTa V2 基础模型已在 171 GB 的日语维基百科、CC‑100 和 OSCAR 数据上预训练，使用 Juman++ 分词和 SentencePiece 标记化，经过三周在八块 NVIDIA A100 GPU 上训练，现已准备好用于微调。
 * [modernbert-ja-130m](https://huggingface.co/sbintuitions/modernbert-ja-130m) - 📥 17k / ⭐ 51 / 这是一款 1.32 亿参数的日语 ModernBERT 模型，融合了 local‑global 与 RoPE 注意力机制，训练于 4.39 T 词条（日语/英语），词表大小 102k，最大序列长度 8,192，针对 Flash Attention 2 做了优化。
 * [bert-base-japanese-char](https://huggingface.co/tohoku-nlp/bert-base-japanese-char) - 📥 13k / ⭐ 8 / 一个 BERT‑base 日语模型（12 层，768 维隐藏，12 头），使用 MeCab IPA 词级分词后再进行字符级分词生成 4000 词的词表，在约 1700 万句来自日语维基百科（2.6 GB）的句子上预训练，训练代码位于 cl‑tohoku/bert‑japanese，采用 CC BY‑SA 3.0 许可证发布。
 * [line-distilbert-base-japanese](https://huggingface.co/line-corporation/line-distilbert-base-japanese) - 📥 11k / ⭐ 51 / LINE DistilBERT Japanese 是一个 6600 万参数的 DistilBERT 模型，已在 131 GB 的日语网页文本上使用内部 BERT‑base 教师进行预训练，评估基准为 JGLUE，采用 MeCab Unidic 与 SentencePiece 进行分词，并以 Apache 2.0 许可证发布。
 * [bert-base-japanese](https://huggingface.co/tohoku-nlp/bert-base-japanese) - 📥 11k / ⭐ 41 / 一个预训练于约 17 M 条日语维基百科句子（2.6 GB）的 BERT base 模型，使用 IPA 字典和 WordPiece 进行分词，拥有 12 层 / 768‑维隐藏状态 / 12 头，32 000‑token 词汇表，已在 Cloud TPUs 上训练了 1 M 步，并以 CC‑BY‑SA 3.0 许可发布。
 * [deberta-v2-tiny-japanese](https://huggingface.co/ku-nlp/deberta-v2-tiny-japanese) - 📥 7k / ⭐ 5 / Japanese DeBERTa V2 tiny，在约171 GB的日本维基百科、CC‑100 与 OSCAR 语料库上预训练，需使用 Juman++ 词分割，训练耗时 33 小时，使用8块 NVIDIA A100 GPU，并可用于下游任务的微调。
 * [japanese-roberta-base](https://huggingface.co/rinna/japanese-roberta-base) - 📥 7k / ⭐ 40 / Japanese‑Roberta‑Base 是来自 rinna Co., Ltd. 的预训练掩码语言模型，提供了正确加载、token 预处理、position‑id 处理的准则，以及强调需要前置 [CLS] token 和一致 tokenization 的使用示例。
 * [bert-base-japanese-v2](https://huggingface.co/tohoku-nlp/bert-base-japanese-v2) - 📥 6k / ⭐ 26 / Japanese BERT‑base（12 层，768 隐藏，12 头）在 4 GB 的日语维基百科（≈30 M 句）上预训练，使用 Unidic 2.1.2 词级分词、WordPiece 子词分词和全词遮蔽。
 * [deberta-v2-base-japanese](https://huggingface.co/izumi-lab/deberta-v2-base-japanese) - 📥 3k / ⭐ 5 / DeBERTaV2 base 在日本语语料库（CC‑100、mC4、OSCAR2301、Wikipedia、Wikinews）上训练，并使用 FP‑16 微调进行 NLU 任务（JSTS、JNLI、JCommonsenseQA），以 CC BY‑SA 4.0 许可发布，并由日本研究资助。
 * [roberta-base-japanese](https://huggingface.co/nlp-waseda/roberta-base-japanese) - 📥 3k / ⭐ 31 / Japanese RoBERTa‑base 在日本 Wikipedia 与日本 CC‑100 上预训练，采用 Juman++ 词分割与 SentencePiece 分词，使用 Adam（lr = 1e‑4，native AMP）在 8 台 NVIDIA A100 GPU 上训练了一周，可微调，并在 JGLUE 上报告了结果。
 * [modernbert-ja-30m](https://huggingface.co/sbintuitions/modernbert-ja-30m) - 📥 3k / ⭐ 9 / ModernBERT‑Ja‑30M 是一种日语 BERT 变体，融合了本地和全局注意力与 RoPE，训练于 4.39 TB 日英文本，支持 8,192 令牌序列，参数规模从 30 M 到 130 M，最佳搭配 Flash Attention 2。
 * [bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese) - 📥 3k / ⭐ 5 / Japanese BigBird‑Base 模型在日语维基百科、CC‑100 和 OSCAR 上预训练，通过 Juman++ 和 SentencePiece 进行分词，可针对下游任务进行微调，并在 JGLUE 基准上报告性能。
 * [modernbert-ja-70m](https://huggingface.co/sbintuitions/modernbert-ja-70m) - 📥 2k / ⭐ 9 / ModernBERT‑Ja‑70M 是一种轻量级的日语 BERT 变体，结合本地和全局注意力与 RoPE，在 4.39 T 的混合语言词元（词表 102 400，最大 8 192 个词元）上训练，支持 Flash Attention 2，并提供 30 M 到 310 M 参数的多种尺寸。
 * [roberta-base-japanese-char-wwm](https://huggingface.co/ku-nlp/roberta-base-japanese-char-wwm) - 📥 2k / ⭐ 4 / 日语 RoBERTa base 模型，使用日语维基百科和 CC-100 训练，采用字符级分词和全词掩码，18,377 个标记词表，在 8 台 A100 GPU 上训练两周（总批量大小约为3,968）。
 * [bert-base-japanese-char-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-whole-word-masking) - 📥 2k / ⭐ 4 / 12 层，768 维度的 BERT‑Base 日语模型，在 2.6 GB Wikipedia（≈17 M 句子）上训练，使用 IPA‑dictionary 字符分词与 whole‑word masking，并在 CC‑BY‑SA 3.0 许可下发布。
 * [roberta-base-japanese-with-auto-jumanpp](https://huggingface.co/nlp-waseda/roberta-base-japanese-with-auto-jumanpp) - 📥 1k / ⭐ 8 / 一款基于 Wikipedia 和 CC‑100 预训练的日语 RoBERTa 基础模型，可通过 Hugging Face 微调，使用 BertJapaneseTokenizer，并可选择 Juman++ 分词，在八块 A100 GPU 上训练超过 70 万步。
 * [roberta-large-japanese-seq512](https://huggingface.co/nlp-waseda/roberta-large-japanese-seq512) - 📥 1k / ⭐ 3 / 一款在 Wikipedia 和 CC-100 上预训练的日本 RoBERTa‑large 模型，最大序列长度为 512，可通过 Hugging Face 微调，使用 Juman++/SentencePiece 进行分词，并在 8 台 A100 GPU 上训练约 670k 步。
 * [jmedroberta-base-sentencepiece-vocab50000](https://huggingface.co/alabnii/jmedroberta-base-sentencepiece-vocab50000) - 📥 895 / ⭐ 1 / 日本RoBERTa基础模型，预训练于约1千万篇医学文章摘要（JST），使用50k SentencePiece 词表，以CC-BY-4.0发布，可通过Hugging Face transformers进行微调。

### translation
 * [plamo-3-translate-0.8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-0.8b-GGUF) - 📥 114k / ⭐ 52 / PLaMo 3 Translate 0.8B GGUF 是一个量化的、兼容 llama.cpp 的版本，基于 PLaMo 3 NICT 模型，在数十亿翻译令牌上进行微调，支持 53 种语言的上下文和术语表处理、日本礼貌/普通风格、最长可达 32,768 个 token 序列，并以免费个人使用的 PLaMo Community License 授权。
 * [plamo-3-translate-2b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-2b-GGUF) - 📥 92k / ⭐ 35 / PLaMo 3 Translate 2B GGUF 是一款已进行 GGUF 量化、可用于 llama.cpp 的 PFN/NICT PLaMo 3 NICT 翻译模型的版本，训练数据包含数十亿个 token，支持 53 种语言，并具备上下文和词汇表功能、日语礼貌/普通风格、多段落处理（最多 32,768 个 token），并以社区许可免费用于非商业用途。
 * [plamo-3-translate-8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-8b-GGUF) - 📥 74k / ⭐ 28 / PLaMo 3 Translate 8B GGUF 是一个兼容 llama.cpp 的量化版本，基于已在数十亿翻译令牌上微调的 PLaMo 3 NICT 模型，支持 53 种语言，并提供上下文、术语表和风格选项，可在免费 PLaMo Community License 下进行长段落翻译，最长可达 32,768 个标记。
 * [opus-mt-ja-en](https://huggingface.co/Helsinki-NLP/opus-mt-ja-en) - 📥 55k / ⭐ 77 / 来自 Opus 语料库的日语‑英语 Transformer‑Align 机器翻译模型，使用归一化和 SentencePiece 预处理，在 Tatoeba 测试集上达到了 41.7 BLEU 和 0.589 chr‑F。
 * [plamo-3-translate-31b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-31b-GGUF) - 📥 19k / ⭐ 16 / PLaMo 3 Translate 31B GGUF 是一个310亿参数的量化翻译模型，支持53种语言，包括日语的高级上下文、术语表和风格选项。该模型基于 PLaMo 3 NICT 开发，并在免费 PLaMo Community License 下授权。
 * [plamo-2-translate-base](https://huggingface.co/pfnet/plamo-2-translate-base) - 📥 17k / ⭐ 2 / Preferred Networks 的 PLaMo 翻译模型是一种专门用于翻译任务的大规模语言模型，采用 PLaMo 社区许可证发布，并提供预训练基础版和评估版本。
 * [vntl-llama3-8b-v2-gguf](https://huggingface.co/lmg-anon/vntl-llama3-8b-v2-gguf) - 📥 14k / ⭐ 17 / 一个基于新 VNTL 数据集构建的 LLaMA 3 Youko qlora 微调模型，优化用于准确、逐字翻译日本视觉小说为英文，不使用聊天模式，采用默认 LLaMA 3 提示，并推荐中性采样（温度 0，无重复惩罚）。
 * [Sugoi-14B-Ultra-GGUF](https://huggingface.co/sugoitoolkit/Sugoi-14B-Ultra-GGUF) - 📥 8k / ⭐ 19 / Sugoi LLM 14B Ultra (GGUF) 是一个日语到英语的翻译模型，BLEU 分数为 21.38，几乎是其之前的 13.67 的两倍，在 RPG‑Maker 括号文本、提示遵循强度以及为交互式聊天 UI 的 JSON 输出方面表现出色。
 * [plamo-3-translate-2b](https://huggingface.co/pfnet/plamo-3-translate-2b) - 📥 5k / ⭐ 19 / PLaMo 3 Translate 2B 是一个基于 PLaMo 3 NICT 的大规模日语中心化翻译模型，经过数十亿双语标记的微调，支持 53 种语言、上下文、术语表和风格选择，并在社区许可下提供最长 32,768 个 token 的长序列翻译。
 * [plamo-3-translate-0.8b](https://huggingface.co/pfnet/plamo-3-translate-0.8b) - 📥 4k / ⭐ 55 / PLaMo 3 Translate 0.8B 是一个以日语为中心的翻译模型，基于 PFN/NICT 的 PLaMo 3 构建，拥有 8 亿参数。它在数十亿个翻译标记上训练，可支持 53 种语言，并提供上下文、术语表和风格选项，同时根据 PLaMo Community License 免费授权个人或学术使用。
 * [LFM2-350M-ENJP-MT-GGUF](https://huggingface.co/LiquidAI/LFM2-350M-ENJP-MT-GGUF) - 📥 4k / ⭐ 45 / 已微调、GGUF-量化的 LFM2-350M checkpoint，用于近实时双向日英短至中等文本翻译，可通过 llama.cpp 使用。
 * [fugumt-ja-en](https://huggingface.co/staka/fugumt-ja-en) - 📥 4k / ⭐ 33 / FuguMT 是一个从日语到英语的 Marian‑NMT 翻译模型，使用 transformers 和 SentencePiece 构建，在 Tatoeba 上得分 39.1 BLEU。
 * [ja-ko-vn-12b-v2-gguf](https://huggingface.co/hell0ks/ja-ko-vn-12b-v2-gguf) - 📥 3k / ⭐ 2 / ja‑ko‑vn‑12b V2 是一个 GGUF 模型，可将日语视觉小说和游戏文本翻译成韩语，使用 CPT、SFT 和 DPO 训练，以 Gemma‑3‑12B 为基础，优化为直译模式，并支持单回合推理，推荐设置。
 * [fugumt-en-ja](https://huggingface.co/staka/fugumt-en-ja) - 📥 3k / ⭐ 54 / FuguMT 是一个基于 Marian‑NMT 的英日翻译模型，使用 Hugging Face Transformers 和 SentencePiece 构建，并在 Tatoeba 上获得了 32.7 的 BLEU 分数。
 * [Hy-MT2-1.8B-JP-Manga-Finetune-chinese-zh-Hans-v1-GGUF](https://huggingface.co/fumetodev/Hy-MT2-1.8B-JP-Manga-Finetune-chinese-zh-Hans-v1-GGUF) - 📥 3k / ⭐ 1 / 日本语到简体中文漫画对话微调模型（Hy‑MT2‑1.8B‑JP‑Manga‑Finetune‑chinese‑zh‑Hans‑v1）提供 Q4_K_M GGUF 和 bf16 权重，针对 Android FumetoReaderPlus 进行了优化，在质量上优于 v3‑multilingual，并详细处理姓名、成语、标点和短句。
 * [plamo-3-translate-8b](https://huggingface.co/pfnet/plamo-3-translate-8b) - 📥 2k / ⭐ 27 / PLaMo 3 Translate 8B 是一个大规模的日语中心翻译模型，训练数据量达数十亿个 token，支持 53 种语言，具备上下文和词汇表感知翻译、日语风格选择、最长可处理 32,768 tokens 的长篇文本，并在 PLaMo Community License 下提供强大的多语言基准。
 * [plamo-2-translate](https://huggingface.co/pfnet/plamo-2-translate) - 📥 1k / ⭐ 130 / PLaMo Translation Model 是由 Preferred Networks 创建的大规模语言模型，专用于翻译任务，提供基础版、后训练版和评估版，在 PLaMo community license 下发布，并未针对聊天或其他下游用途进行 instruction‑tuned。
 * [sugoi-v4-ja-en-ctranslate2](https://huggingface.co/entai2965/sugoi-v4-ja-en-ctranslate2) - 📥 1k / ⭐ 4 / Sugoi v4 是由 MingShiba 开发的日语对英语 NMT 模型，可从 Hugging Face 下载，并使用 CTranslate2 进行批量翻译。
 * [rikai-jp-eng-Bench-265-1.4B](https://huggingface.co/rikai-translate/rikai-jp-eng-Bench-265-1.4B) - 📥 1k / ⭐ 1 / Bench 265 提供小型但强大的双向日英翻译模型（1.4B 和 0.8B），在自动评测指标上优于更大基线模型，同时解码速度快达 2.4 倍，支持 safetensors、MLX 和 GGUF 格式。
 * [Hy-MT2-1.8B-JP-Manga-Finetune-v5-GGUF](https://huggingface.co/fumetodev/Hy-MT2-1.8B-JP-Manga-Finetune-v5-GGUF) - 📥 921 / ⭐ 9 / 一款微调的 1.8B Hy‑MT2 日语→英语漫画翻译模型（v5），提供 Q4_K_M GGUF 和 bf16 权重，训练于清理过的漫画语料库，以实现工具如 FumetoReaderPlus 中对话转换的准确性。其优势在于短名称/词汇，但在真实世界专有名词和专业术语方面表现较弱。
 * [plamo-3-translate-31b](https://huggingface.co/pfnet/plamo-3-translate-31b) - 📥 921 / ⭐ 33 / PLaMo 3 Translate 31B 是一款获得 PFN 授权的 310 亿参数翻译模型，在数十亿双语标记上进行微调，支持 53 种语言，并提供上下文、术语表和风格选项（总 token 数可达 32,768），免费用于非商业用途。
 * [LFM2-350M-ENJP-MT](https://huggingface.co/LiquidAI/LFM2-350M-ENJP-MT) - 📥 657 / ⭐ 99 / LFM2‑350M‑ENJP‑MT 是一个精细调优的 LFM2‑350M 检查点，能够在近实时的双向日英翻译中处理短至中等长度的输入，其质量可与大十倍模型相媲美，已在日常、技术、商业和新闻等领域得到演示，并强调协同人机使用。

### feature-extraction
 * [japanese-hubert-base](https://huggingface.co/yky-h/japanese-hubert-base) - 📥 45k / ⭐ 6 / 日语HuBERT Base，12层 Transformer 与 rinna 原版相同，使用约19,000小时的 ReazonSpeech v1 日语语音训练，并以 Apache 2.0 许可证发布。
 * [japanese-clip-vit-b-16](https://huggingface.co/rinna/japanese-clip-vit-b-16) - 📥 38k / ⭐ 25 / rinna/japanese-clip‑vit‑b‑16 是一个 Apache‑2.0 许可的日语 CLIP 模型，基于 ViT‑B/16，训练于 CC12M captions 翻译成日语，并于 2022 年 5 月 12 日发布。
 * [clip-japanese-base](https://huggingface.co/line-corporation/clip-japanese-base) - 📥 35k / ⭐ 30 / LY Corporation的clip‑japanese‑base 是一个日语 CLIP 模型，在约10亿对图像‑文本对上训练，使用 Eva02‑B transformer 图像编码器和 12 层 BERT 文本编码器，在 STAIR 上实现 R@1 0.30，在 Recruit 上得到 0.89 的准确率，在 ImageNet‑1K 上得到 0.58 的准确率，并支持 zero‑shot 图像分类和检索。
 * [sentence-bert-base-ja-mean-tokens-v2](https://huggingface.co/sonoisa/sentence-bert-base-ja-mean-tokens-v2) - 📥 31k / ⭐ 51 / 一款在 cl‑tohoku/bert‑base‑japanese‑whole‑word‑masking 上使用 MultipleNegativesRankingLoss 细调的 Japanese Sentence‑BERT v2，较 v1 提升了约 1.5–2 %的准确率，并以 sonoisa/sentence‑bert‑base‑ja‑mean‑tokens‑v2 发布。
 * [transformers-ud-japanese-electra-base-ginza-510](https://huggingface.co/megagonlabs/transformers-ud-japanese-electra-base-ginza-510) - 📥 10k / ⭐ 2 / ja_ginza_electra 是一个 spaCy v3 Python 包，提供一个在 mC4 和 UD_Japanese_BCCWJ r2.8（基于 megagonlabs/transformers‑ud‑japanese‑electra‑base‑discrimininator）上微调的日语 ELECTRA 模型，并配有自定义 bunsetu‑phrase 检测功能，按 MIT license 分发。
 * [sentence-bert-base-ja-mean-tokens](https://huggingface.co/sonoisa/sentence-bert-base-ja-mean-tokens) - 📥 10k / ⭐ 11 / 用于生成句子嵌入的 Japanese Sentence‑BERT (v1) 模型，已提供改进版 v2，并通过 Hugging Face Transformers 以及自定义的 `SentenceBertJapanese` 类进行示例使用。
 * [sentence-luke-japanese-base-lite](https://huggingface.co/sonoisa/sentence-luke-japanese-base-lite) - 📥 7k / ⭐ 14 / Japanese Sentence‑LUKE 模型在与 Sentence‑BERT 同一数据集上训练，表现超过或匹配其性能，基于 studio‑ousia/luke‑japanese‑base‑lite 构建，并通过 Hugging Face Transformers 的 MLukeTokenizer 与 LukeModel 进行使用。
 * [clip-japanese-base-v2](https://huggingface.co/line-corporation/clip-japanese-base-v2) - 📥 2k / ⭐ 18 / 日本CLIP模型 clip‑japanese‑base‑v2，升级后约20亿图像‑文本对并采用蒸馏，配合 Eva02‑B 图像编码器和 12 层 BERT 文本编码器，将 ImageNet‑1k 准确率提升至 0.708，超过前代模型。
 * [japanese-hubert-large](https://huggingface.co/yky-h/japanese-hubert-large) - 📥 2k / ⭐ 2 / Japanese HuBERT Large，24 层 transformer 模型，16 个注意力头，在 rinna Co., Ltd 的 ReazonSpeech v1（约 19,000 小时）上训练，采用 Apache 2.0 许可证，并可通过 Hugging Face 获取（发布于 2024 年 3 月 7 日）。
 * [sarashina-embedding-v2-1b](https://huggingface.co/sbintuitions/sarashina-embedding-v2-1b) - 📥 2k / ⭐ 28 / Sarashina‑Embedding‑v2‑1B 是一个 1,792 维的日语句子变换器，使用多阶段对比学习训练，获得了前沿的 JMTEB 分数，可通过 Sentence‑Transformers 并搭配可选指令前缀，用于语义相似度、搜索、改写挖掘、分类和聚类。
 * [japanese-hubert-base-k2](https://huggingface.co/reazon-research/japanese-hubert-base-k2) - 📥 2k / ⭐ 2 / 一款日语的 Hubert‑Base 模型，已在使用 k2 的 ReazonSpeech v2.0 语料库上预训练，可提供多种变体，采用 Apache 2.0 许可，并可通过 librosa、PyTorch 和 Hugging Face Transformers 调用。
 * [t5-base-japanese](https://huggingface.co/sonoisa/t5-base-japanese) - 📥 2k / ⭐ 57 / 一个Japanese‑language T5 model，在约100 GB的Wikipedia和OSCAR数据上使用SentencePiece tokenization进行预训练，超越了Google’s multilingual T5在news‑classification benchmark上的表现，但需要fine‑tuning，并可能产生biased outputs.
 * [japanese-clip-vit-b-32-roberta-base](https://huggingface.co/recruit-jp/japanese-clip-vit-b-32-roberta-base) - 📥 695 / ⭐ 9 / 一款日语 CLIP 模型，将 Laion ViT‑B‑32 图像编码器与 rinna/japanese‑roberta‑base 结合，在 LAION2B‑multi 的日语子集上训练，用于零样本分类、检索和特征提取，遵循 CC‑BY‑4.0 许可。

### sentence-similarity
 * [plamo-embedding-1b](https://huggingface.co/pfnet/plamo-embedding-1b) - 📥 569k / ⭐ 48 / PLaMo‑Embedding‑1B 是 Preferred Networks 的一款日语文本嵌入模型，它将日语文本转换为向量，用于信息检索、分类和聚类，在 JMTEB 基准上表现出强大性能，并且在 Apache v2.0 许可证下可免费使用。
 * [ruri-v3-310m](https://huggingface.co/cl-nagoya/ruri-v3-310m) - 📥 394k / ⭐ 86 / Ruri v3 是基于 ModernBERT‑Ja 的先进日语文本嵌入模型，支持多达 8,192 词元输入，100K 词元词汇表，FlashAttention 加速推理，并提供多种尺寸变体，便于快速使用 sentence‑transformer。
 * [ruri-v3-30m](https://huggingface.co/cl-nagoya/ruri-v3-30m) - 📥 143k / ⭐ 12 / Ruri v3是一个最先进的日语文本嵌入模型，基于ModernBERT‑Ja构建，支持最多8,192个标记，拥有100 k词汇量，支持FlashAttention加速，并提供多种规模，从37 M到315 M参数。
 * [ruri-v3-130m](https://huggingface.co/cl-nagoya/ruri-v3-130m) - 📥 80k / ⭐ 9 / Ruri v3 是基于 ModernBERT‑Ja 的前沿日语文本嵌入模型，支持最多 8192 token 序列、100K token 词汇量、FlashAttention，并以 30 M 至 310 M 参数规模发布，供 sentence‑transformers 使用。
 * [GLuCoSE-base-ja](https://huggingface.co/pkshatech/GLuCoSE-base-ja) - 📥 37k / ⭐ 34 / GLuCoSE 是一个基于 LUKE 的日语句子嵌入模型，输出 768 维均值池化向量（最多 512 个标记），在 Web 和 NLI/搜索数据上训练，在相似性基准测试中达到了 0.864 的 Spearman 相关系数和 0.818 的 Pearson 相关系数。
 * [ruri-v3-70m](https://huggingface.co/cl-nagoya/ruri-v3-70m) - 📥 14k / ⭐ 5 / Ruri v3 提供高性能的日语文本嵌入，支持至 8192 个 token，拥有 100k 个 token 的词汇表，支持 FlashAttention，并提供多种模型规模（30 m–310 m），以实现高效推理和通过 sentence‑transformers 进行微调。
 * [ruri-base](https://huggingface.co/cl-nagoya/ruri-base) - 📥 9k / ⭐ 13 / 日语通用文本嵌入模型（Ruri‑v3，30‑310 M 参数，8192‑token 最大，JMTEB 分数高）与 Sentence‑Transformers 使用示例以及与其他日语嵌入模型的基准对比一起提供。
 * [ruri-large](https://huggingface.co/cl-nagoya/ruri-large) - 📥 7k / ⭐ 47 / 一组已准备好发布的 Ruri v3 日语文本嵌入模型（30m–310m），完整附带 SentenceTransformer 使用技巧、查询/段落前缀，以及 JMTEB 基准结果，展示它们与其他日语和多语言嵌入模型的比较。
 * [GLuCoSE-base-ja-v2](https://huggingface.co/pkshatech/GLuCoSE-base-ja-v2) - 📥 7k / ⭐ 24 / GLuCoSE v2 是一款 CPU 友好的日语文本嵌入模型，通过蒸馏和多阶段对比学习进行微调，提供卓越的语义相似性和检索性能——在 MIRACL 及相关基准上优于同等规模的模型。
 * [ruri-base-v2](https://huggingface.co/cl-nagoya/ruri-base-v2) - 📥 1k / ⭐ 5 / 仓库提供新的日语文本嵌入 v3 模型（30M‑310M 参数，8 k‑token 最大，JMTEB 74‑77），可使用 sentence_transformers（使用 query/passage 前缀）加载，并包含与监督/无监督 SimCSE、LaBSE、E5 以及其他模型的基准比较。
 * [sbert-jsnli-luke-japanese-base-lite](https://huggingface.co/oshizo/sbert-jsnli-luke-japanese-base-lite) - 📥 1k / ⭐ 36 / sbert-jsnli‑luke‑japanese‑base‑lite 是一个 768 维的句子变换器，基于 studio‑ousia/luke‑japanese‑base‑lite 构建，训练了一个 epoch 的 shunk031/jsnli，并包含用于聚类、语义搜索以及同时兼容 Sentence‑Transformers 和 HuggingFace 的示例。

### text-ranking
 * [ruri-v3-reranker-310m](https://huggingface.co/cl-nagoya/ruri-v3-reranker-310m) - 📥 56k / ⭐ 18 / Ruri‑v3 Reranker 是一个基于 ModernBERT‑Ja 构建的稳健日语文本重排器，支持最高 8,192‑token 序列、100k‑token 词汇表、FlashAttention 以及 SentencePiece 分词器，并可通过 sentence‑transformers 使用。
 * [japanese-reranker-xsmall-v2](https://huggingface.co/hotchpotch/japanese-reranker-xsmall-v2) - 📥 46k / ⭐ 7 / 快、轻量级的日语 Reranker v2 模型（tiny、xsmall、small、base），带有基准测试分数和 GPU 速度，可通过 sentence_transformers CrossEncoder 与 transformers ≥ v4.48 使用（可选闪存加速 flash‑attn），并且在 ONNX/量化形式下可用于 CPU/ARM。
 * [japanese-reranker-cross-encoder-xsmall-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-xsmall-v1) - 📥 34k / ⭐ 7 / 日语 CrossEncoder 再排序模型，覆盖 xsmall 到 large（含 BGE），在 JQaRA、JaCWIR、MIRACL 与 JSQuAD 上进行评估，并为 sentence_transformers 与 HuggingFace 提供即用的集成示例。
 * [japanese-reranker-cross-encoder-small-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-small-v1) - 📥 4k / ⭐ 5 / 日本训练的 CrossEncoder 重新排序器，尺寸从 xsmall（384）到 large（1024），以及 BGE‑v2‑m3‑v1 模型，提供微调、推理和 JQaRA、JaCWIR、MIRACL、JSQuAD 上的基准分数示例代码。
 * [japanese-reranker-small-v2](https://huggingface.co/hotchpotch/japanese-reranker-small-v2) - 📥 3k / ⭐ 4 / Japanese‑reranker‑small‑v2 是一系列轻量级、快速的日语重排序模型（v2），提供从极小到基础的变体，最高可达 0.89 的平均分，GPU 推理时间为 2–15 秒，支持交叉编码器选项，并需要 Hugging Face Transformers v4.48+，可选 Flash Attention 2 进行加速。
 * [ruri-reranker-small](https://huggingface.co/cl-nagoya/ruri-reranker-small) - 📥 2k / ⭐ 2 / 使用 Sentence Transformers（交叉编码器）构建的日语重排序模型，可通过 `trust_remote_code` 加载，在 JQaRA、JaCWIR 和 MIRACL 数据集上进行基准测试，并由 hotchpotch 组织提供从小到大尺寸版本。
 * [japanese-reranker-base-v2](https://huggingface.co/hotchpotch/japanese-reranker-base-v2) - 📥 2k / ⭐ 8 / 一个日本 Reranker v2 套件，发布 CrossEncoder 和 base 模型，覆盖从 tiny 到 large，每个都有基准得分和 GPU 推理时间，并要求 HuggingFace Transformers ≥ 4.48（可选 flash‑attn 用于更快推理）。
 * [japanese-reranker-cross-encoder-large-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-large-v1) - 📥 1k / ⭐ 16 / 日语 CrossEncoder 重排序模型——从xsmall到large——在日语文本上训练，通过sentence_transformers公开，评估在JQaRA、JaCWIR、MIRACL和JSQuAD上。
 * [japanese-reranker-tiny-v2](https://huggingface.co/hotchpotch/japanese-reranker-tiny-v2) - 📥 1k / ⭐ 6 / 紧凑、高速的日语重排序库（v2）提供 tiny‑through‑base 和 cross‑encoder 模型，并给出详细的延迟与准确率统计，要求 Transformers ≥ 4.48（可选 Flash‑Attention 2），支持 ONNX/量化，适用于 CPU/ARM 部署。
 * [japanese-reranker-cross-encoder-base-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-base-v1) - 📥 1k / ⭐ 2 / Japanese CrossEncoder Reranker 模型（xsmall、small、base、large、BGE‑v2 m3）隐藏尺寸为 384–1024，示例推理通过 sentence_transformers 和 Hugging Face， 在 JQaRA、JaCWIR、MIRACL 和 JSQuAD 上得分 0.71–0.97+。
 * [ruri-reranker-large](https://huggingface.co/cl-nagoya/ruri-reranker-large) - 📥 900 / ⭐ 12 / 一种可加载并进行推理的日语交叉编码器重排序器，适用于句子变换器，并提供跨小到大模型（例如61–71％准确率，90–94％F1）的基准测试。

### text-to-speech
 * [Drama-3-Japanese-speech-cpp-gguf](https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf) - 📥 101k / ⭐ 85 / 一款日语语音合成模型（Drama-3-Japanese），已在 speech.cpp 上发布多种 GGUF 量化版本，提供 35B 大小变体，具有快速运行时间和低 VRAM 占用，同时附带音频样本和快速入门指南。
 * [Irodori-TTS-v4.1-Small-MF-ONNX-int8](https://huggingface.co/Ryoppi/Irodori-TTS-v4.1-Small-MF-ONNX-int8) - 📥 8k / ⭐ 1 / ONNX‑runtime Int8 版本的 Irodori‑TTS v4.1‑Small，用于在 Android CPU 上进行本地日语语音合成，提供更小的文件大小和更快的推理速度，同时保持 decoder float32 以保证质量，被 UltraAlarm 用作唤醒提示。
 * [Irodori-TTS-v4.1-Small-GGUF](https://huggingface.co/sakasegawa/Irodori-TTS-v4.1-Small-GGUF) - 📥 7k / ⭐ 2 / 仅使用 speech.cpp 的 GGUF 模型，用于日语 TTS，可在参考声音或描述/自动选择的声音中提供单句音频，采用 Euler 采样（默认 40 步），并支持自定义引导、调度和说话人缩放。
 * [piper-plus-tsukuyomi-chan](https://huggingface.co/ayousanz/piper-plus-tsukuyomi-chan) - 📥 5k / ⭐ 12 / 一款名为 **tsukuyomi‑wavlm** 的日本文本转语音模型——在 tsukuyomi corpus 的 100 条语句上经过 300 个周期的微调，使用 WavLM 判别器和 A1/A2/A3 声韵特征，基于 VITS 架构，导出为 61 MB 的 ONNX 文件，用以生成 22.05 kHz 的合成语音。
 * [Irodori-TTS-v4.1-Small-MF-CoreML](https://huggingface.co/AILogDev/Irodori-TTS-v4.1-Small-MF-CoreML) - 📥 2k / ⭐ 1 / 一个用于 iPhone/Apple‑Silicon Mac 的 Core ML 模型和 Swift SDK，支持日语 TTS，可使用全尺寸版本和轻量化 INT8 版本，实现声音克隆、文本驱动的说话风格，并可离线合成到 48 kHz 单声道 PCM16 WAV，同时提供简易下载、验证和示例项目。
 * [Drama-3-Japanese](https://huggingface.co/Aratako/Drama-3-Japanese) - 📥 2k / ⭐ 78 / 日本细调的 Fish Audio Drama 3 模型，支持单说话人文本转语音，可选参考音频、描述性字幕以及内联情感标签，实现富有表现力的交付。
 * [irodori-tts-GGUF](https://huggingface.co/cstr/irodori-tts-GGUF) - 📥 1k / ⭐ 0 / Irodori‑TTS‑500M‑v3 是一款 500 M 参数的 Rectified Flow Diffusion Transformer，支持日语/混合文本。它以 GGUF/ggml 量化模型形式发布（F16 ≈1.9 GB, Q4_K ≈852 MB, Q8_0 ≈896 MB），可选配参考潜在编码器和语义 DAC‑VAE 解码器，采用 MIT 许可证。
 * [sarashina2.2-tts](https://huggingface.co/sbintuitions/sarashina2.2-tts) - 📥 1k / ⭐ 76 / 一款以日语为中心的双语文本转语音系统，基于大型语言模型，提供高度准确、自然且稳定的发音，支持日语和英语（包括混合代码切换），并通过负责任获取的数据实现跨多种说话风格的零样本声音克隆。
 * [japanese_speecht5_tts](https://huggingface.co/esnya/japanese_speecht5_tts) - 📥 1k / ⭐ 21 / 在 100 位说话者的 JVS 数据集上微调的 Japanese SpeechT5，生成用于性别无关 TTS 的 16 维说话人嵌入，基于 microsoft/speecht5_tts 和 Open Jtalk 构建，代码采用 MIT 许可证，并在句子拼接时出现明显静默问题。

### image-text-to-text
 * [Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF](https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF) - 📥 59k / ⭐ 70 / A llama.cpp‑ready GGUF 导出，适用于日语输出、工具调用的 Qwen4‑35B‑A3B‑Uncensored 模型，使用 SFT‑FIX 训练和混合精度量化（MXFP4/BF16/Q8_0），总大小为 33 GB，其中包含一个 902 MB 的视觉投影器检查点。
 * [gemma-4-31B-it-uncensored-heretic-Japanese-to-English-Translator-GGUF](https://huggingface.co/llmfan46/gemma-4-31B-it-uncensored-heretic-Japanese-to-English-Translator-GGUF) - 📥 10k / ⭐ 1 / 一位在 Hugging‑Face 上托管 70+ 个免费模型（包括一个针对日语到英语微调的 Gemma‑4‑31B）的贡献者，在达到平台免费额度后请求通过 Ko-fi 捐赠来支付存储费用，并对每一次捐赠表示感谢并提供潜在的工作流程改进。
 * [plamo-2.1-2b-vl](https://huggingface.co/pfnet/plamo-2.1-2b-vl) - 📥 7k / ⭐ 5 / PLaMo 2.1‑2B‑VL 是 Preferred Networks 推出的轻量级、指令调优的视觉语言模型，能够高效运行在无人机和机器人等边缘设备上，支持英文和日文 VQA、视觉定位（包括指代表达理解）以及使用 LLaVA 风格架构结合 Samba‑based PLaMo 2 和 SigLIP2 的工厂任务分析。
 * [Qwen3.8-27B-Ultra-Uncensored-Heretic-Japanese-to-English-Translator-GGUF](https://huggingface.co/llmfan46/Qwen3.8-27B-Ultra-Uncensored-Heretic-Japanese-to-English-Translator-GGUF) - 📥 5k / ⭐ 1 / 一个免费托管的仓库，提供70多个无审查语言模型，包括一个日语到英语微调的 Qwen3.8‑27B，该项目依赖 Ko-fi 捐赠来支付 Hugging Face 存储费用并减少内容拒绝。
 * [aoi-gemma-4-E4B-it-GGUF](https://huggingface.co/haruuuuu-1256/aoi-gemma-4-E4B-it-GGUF) - 📥 3k / ⭐ 2 / 一个 GGUF‑量化的 4 B Gemma 4 模型，用于 “aoi-gemma-4-E4B-it”（Q4_K_M 5.34 GB，BF16 15.05 GB），可选图像输入 mmproj（0.99 GB），兼容 llama.cpp（commit c746810）并采用 Apache‑2.0 许可证。
 * [llm-jp-4-vl-9b](https://huggingface.co/llm-jp/llm-jp-4-vl-9b) - 📥 2k / ⭐ 19 / LLM‑jp‑4‑VL 9B 是 LLM‑jp 推出的视觉语言模型，基于 llm‑jp‑4‑8b‑thinking 和 SigLIP 2‑SO400m 进行构建，使用面向商业友好的数据训练，在答案前添加推理轨迹，并在 CharXiv、HakushoBench 等文本和图表基准测试中优于其 beta 版本。
 * [PaddleOCR-VL-For-Manga](https://huggingface.co/jzhang533/PaddleOCR-VL-For-Manga) - 📥 2k / ⭐ 91 / 从 PaddleOCR‑VL 微调得到的 PaddleOCR‑VL‑For‑Manga 在 Manga109 的对话框裁剪图像上实现了70%完整句子准确率—是27%基线的三倍以上—并使用多语言数据集，包含训练代码和开发者指南。
 * [llm-jp-4-vl-9b-GGUF-v0.1](https://huggingface.co/tokinasin/llm-jp-4-vl-9b-GGUF-v0.1) - 📥 1k / ⭐ 2 / 将日本的 4‑VL‑9B LLM 转换为使用非官方补丁的 GGUF 模型，适用于 llama.cpp，需要使用已打补丁的构建，并提供使用说明和许可细节。
 * [plamo-2.1-8b-vl](https://huggingface.co/pfnet/plamo-2.1-8b-vl) - 📥 484 / ⭐ 11 / Preferred Networks的轻量级指令调优视觉语言模型——PLaMo 2.1‑8B‑VL，支持英语和日语VQA以及在边缘设备上的视觉定位。该模型采用LLaVA风格架构，使用Samba基础的PLaMo 2作为LLM，并用SigLIP2进行图像编码，遵循PLaMo社区许可证发布。

### image-to-text
 * [manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) - 📥 239k / ⭐ 187 / Manga OCR 是一款 Vision Encoder‑Decoder OCR 工具，可读取纵向和横向的日语漫画文本，包括 furigana，适用于多种字体和低质量图像，并且源代码可免费获取。
 * [meiki.txt.recognition.v0](https://huggingface.co/rtr46/meiki.txt.recognition.v0) - 📥 58k / ⭐ 7 / Meikiocr的 `meiki.text.recognition.v0`——基于 D‑FINE 的 MobileNetV4 模型，在日本视频游戏文本上微调——为水平文本提供最先进的准确率和延迟，能够从 960×32 的输入中检测多达 48 个字符，并输出每个字符的边界框和置信度分数。
 * [meiki.text.detect.v0](https://huggingface.co/rtr46/meiki.text.detect.v0) - 📥 31k / ⭐ 4 / meikiocr 提供一个基于 D‑FINE、开源权重的视频游戏文本检测模型（v0.1，使用 MobileNet‑v4 骨干网络，提供两种分辨率变体和 64‑box 限制），以及实验性的低延迟 tiny 与 small 变体，训练材料来自日本视频游戏和漫画。
 * [manga-ocr-2025-onnx](https://huggingface.co/l0wgear/manga-ocr-2025-onnx) - 📥 10k / ⭐ 10 / 基于 kha‑white 的 manga‑ocr 和 jzhang533 的 2025 baseline 构建的 ONNX Vision‑Encoder‑Decoder Manga OCR 模型，支持竖排/横排日语文本、假名注音、叠加文字和低质量图像，训练数据包括 manga109‑s 与合成数据，可通过 Hugging Face Optimum 使用 TrOCRProcessor 和 ORTModelForVision2Seq 部署。
 * [sarashina2.2-ocr](https://huggingface.co/sbintuitions/sarashina2.2-ocr) - 📥 2k / ⭐ 34 / Sarashina2.2‑OCR 是一个 3‑B 参数的端到端 OCR 模型，经过人工偏好优化后，能够将日文和英文文档解析为 Markdown，同时将表格转换为 HTML，数学公式转换为 LaTeX，图形转换为边界框注释，其实现方式是将 SigLIP2‑基础的视觉编码器与 Sarashina2.2‑3B‑Instruct LLM 集成，从而实现高分辨率视觉‑语言理解。
 * [sarashina2.2-vision-3b](https://huggingface.co/sbintuitions/sarashina2.2-vision-3b) - 📥 1k / ⭐ 20 / Sarashina2.2‑Vision‑3B 是一款日本大型视觉语言模型（30亿参数），基于 Sarashina2.2‑3B‑Instruct 和 SigLIP 的图像编码器构建，在日本 VQA 基准如 BussinessSlide、Heron‑Bench、JDocQA 与 JMMMU 上取得竞争性分数，同时在英文任务如 DocVQA、InfoVQA 与 RealworldQA 也表现良好。
 * [manga-ocr](https://huggingface.co/mayocream/manga-ocr) - 📥 1k / ⭐ 4 / Manga OCR 是一种 Vision Encoder‑Decoder 系统，可在各种字体和低质量图像中提供高质量的日语漫画 OCR——包括带有假名覆盖的纵向和横向文本——并且也可用于一般印刷日语 OCR。
 * [manga-ocr-charspot-small](https://huggingface.co/muscgab/manga-ocr-charspot-small) - 📥 1k / ⭐ 3 / 一种轻量级的1100万参数OCR模型，针对日语漫画文本，可在裁剪框中检测、分类并排序每个字符，无需解码，在JMangaBench_Read v1.3上实现高精度，并提供详细性能指标。

### text-classification
 * [bert-finetuned-japanese-sentiment](https://huggingface.co/christian-phu/bert-finetuned-japanese-sentiment) - 📥 147k / ⭐ 16 / 在亚马逊产品评论上对日语 BERT (cl‑tohoku/bert‑base‑japanese‑v2) 进行微调，用于情感分类，经过6个周期，学习率为2 × 10⁻⁵，达到约81 %准确率和0.73 F1。
 * [japanese-sentiment-analysis](https://huggingface.co/jarvisx17/japanese-sentiment-analysis) - 📥 3k / ⭐ 15 / 训练于 chABSA 数据集的日语情感分析模型，获得 loss 0.0001、accuracy 1.0、F1 1.0，由 Transformers 4.24.0 和 PyTorch 1.12.1+cu113 构建，使用 Adam（learning rate 2e‑05、10 epochs、batch size 16）优化，并通过 `model(**inputs)` 进行评估。
 * [bert-base-japanese-v2-wrime-fine-tune](https://huggingface.co/patrickramos/bert-base-japanese-v2-wrime-fine-tune) - 📥 2k / ⭐ 6 / 一款在 WRIME 数据集上微调的日语 BERT BASE 可为作家和读者预测八种情绪（喜悦、悲伤、期待、惊讶、愤怒、恐惧、厌恶、信任）的 0‑4 强度得分，代码已公开，在 K80 上训练耗时 3 小时，作家的均方误差约为 0.6，读者约为 0.2。
 * [saihai-v1-8b-gguf](https://huggingface.co/hotchpotch/saihai-v1-8b-gguf) - 📥 1k / ⭐ 1 / 一款日本决策模型“saihai”，输出是/否概率、候选选择和评分标准分数，已以 GGUF 格式发布，支持质量保留的 Q8_0 或节省内存的 Q4_K_M 变体，用于 llama.cpp。
 * [gpr-1-nasubi-massive](https://huggingface.co/openif/gpr-1-nasubi-massive) - 📥 0 / ⭐ 0 / 一个轻量级、仅 CPU 的日本意图分类模型（GPR‑1 Nasubi）来自 OpenIF，使用基于规则的特征和线性头，在 MASSIVE 测试集上实现 85.34% 准确率，大小为 15.98 MiB。

### token-classification
 * [bert-base-japanese-v3-ner-wikipedia-dataset](https://huggingface.co/llm-book/bert-base-japanese-v3-ner-wikipedia-dataset) - 📥 5k / ⭐ 11 / Fine‑tuned Japanese BERT‑Base适用于在维基百科数据集上的命名实体识别，该模型在《*Large Language Model Introduction*》一书第六章中呈现，并可通过Hugging Face transformers pipeline进行部署（Apache 2.0 许可）。
 * [xlm-roberta-ner-japanese](https://huggingface.co/tsmatz/xlm-roberta-ner-japanese) - 📥 5k / ⭐ 28 / 在日语 NER 语料库上对 XLM‑RoBERTa‑base 进行微调（标签 PER, ORG, LOC, INS, PRD, EVT），使用 5‑epoch Adam（lr 5e‑5，batch 12），达到 0.0173 的验证损失，已发布在 Transformers 4.23.1 和 PyTorch 1.12.1。
 * [bert-ner-japanese](https://huggingface.co/jurabi/bert-ner-japanese) - 📥 4k / ⭐ 11 / 使用 cl‑tohoku/bert‑base‑japanese‑v2 的日语 NER，能够提取八种实体类型（公司、政治/其他组织、设施、产品、事件），通过 `BertForTokenClassification` 实现，训练数据来自 Stockmark Wikipedia dataset，并可通过安装 `transformers`、`unidic_lite` 和 `fugashi` 使用，遵循 CC BY‑SA 3.0 许可。
 * [sumi-ja-pii](https://huggingface.co/NagaYu/sumi-ja-pii) - 📥 1k / ⭐ 1 / 一款完整功能的日语PII检测器（“Sumi”），基于合成数据构建，可对10种个人数据类型中的21个BIO标签进行分类，旨在降低暴露敏感文本的风险，同时承认它并非合规工具，需要用户自行验证其在各自文件上的效果。
 * [yomi-linter-modernbert-ja-130m](https://huggingface.co/ayousanz/yomi-linter-modernbert-ja-130m) - 📥 1k / ⭐ 3 / 一个经过微调的 ModernBERT‑Ja 模型，能够检测文本中日语 TTS 误读风险，并返回可能被 G2P/词典系统（如 OpenJTalk、piper‑plus 或 VOICEVOX）错误发音的专有名词和未知词汇片段。

### audio-to-audio
 * [LFM2.5-Audio-1.5B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-Audio-1.5B-JP-GGUF) - 📥 497k / ⭐ 39 / LiquidAI 的 LFM 2.5‑Audio 1.5B JP 模型的量化 GGUF 版本，包括语言、音频编码器和声码器权重（F32/F16/Q8_0/Q4_0），以及使用 llama.cpp 的 ASR 和 TTS CLI/Server 运行器。
 * [Anime-XCodec2-44.1kHz-v2](https://huggingface.co/NandemoGHS/Anime-XCodec2-44.1kHz-v2) - 📥 733 / ⭐ 14 / Anime-XCodec2-44.1kHz-v2 是 Anime‑XCodec2 的仅解码器微调版本，它将 16 kHz 日语语音上采样到高保真度的 44.1 kHz 音频，使用上采样层和 RMS 损失，同时保持编码器、码本和语音标记与原始模型相同。

### any-to-any
 * [gemma-4-12B-it-qat-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-12B-it-qat-UD-japanese-imatrix) - 📥 12k / ⭐ 16 / 一个 1/4 大小、CPU‑friendly 的日语优化量化 Gemma 4 模型（Apache 2.0），可全程在本地运行，提供可选的开发者支持与稳健的基准测试。

### image-segmentation
 * [koharu-layout-highres](https://huggingface.co/mayocream/koharu-layout-highres) - 📥 10k / ⭐ 11 / Koharu Layout HighRes An RF-DETR Seg 2XL 是一种漫画页面布局模型，能够预测文本、对白、标题、音效泡泡、说话气泡、面板等的边界框和实例掩码，在 Manga109 数据集上实现了高 COCO AP 分数，而不具备 OCR 或阅读顺序功能。

### voice-activity-detection
 * [Namo-Turn-Detector-v1-Japanese](https://huggingface.co/videosdk-live/Namo-Turn-Detector-v1-Japanese) - 📥 2k / ⭐ 2 / 基于 DistilBERT 的量化 ONNX 模型，能够以 93.5 % 的准确率检测日语发言转折，并且延迟低于 14 ms，已准备好供 Python、ONNX Runtime 或 VideoSDK 集成使用。

### zero-shot-classification
 * [bert-base-japanese-v3_nli-jsnli-jnli-jsick](https://huggingface.co/akiFQC/bert-base-japanese-v3_nli-jsnli-jnli-jsick) - 📥 1k / ⭐ 5 / 一个基于`tohoku-nlp/bert-base-japanese-v3`的日本NLI Cross‑Encoder，训练于JSNLI、JNLI和JSICK数据集，在JGLUE‑JNLI验证集上输出蕴含/中立/矛盾分数，准确率约为91.4%。

### others
 * [bert-base-japanese-char-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v3) - 📥 140k / ⭐ 11 / 日本语言 BERT‑Base（12 层，768 维，12 头）使用 Unidic 基于词级加字符级分词和全词掩码在 CC‑100 及 2023 Wikipedia 上进行预训练，产生 7,027 名词表。
 * [bert-large-japanese-v2](https://huggingface.co/tohoku-nlp/bert-large-japanese-v2) - 📥 65k / ⭐ 14 / Japanese‑BERT‑Large 在 CC‑100 和 Wikipedia 上训练，使用 Unidic‑lite 单词级标记化配合 WordPiece 子词和全词掩码（24 层，1024 维隐藏层，16 头，32k 词表），预训练代码在 cl‑tohoku/bert‑japanese。
 * [kana-whisper](https://huggingface.co/sbintuitions/kana-whisper) - 📥 35k / ⭐ 22 / 一个经过微调的 Whisper large‑v3‑turbo 模型，用于将日语语音转录为片假名，作为 Sarashina2.2‑TTS 项目中 Joyo Kanji Yomi Benchmark 的 ASR 组件，并驱动 Kana CER Usage With Transformers 管道。
 * [bert-base-japanese-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-v3) - 📥 33k / ⭐ 65 / Japanese BERT‑base（12层，768维隐藏层，12头，32 k词汇表）在 CC‑100 和 2023‑Jan Wikipedia 上使用全词遮蔽预训练，采用 Unidic 2.1.2 词级分词加 WordPiece，训练 200 万步。
 * [t5-base-japanese-v1.1](https://huggingface.co/sonoisa/t5-base-japanese-v1.1) - 📥 17k / ⭐ 11 / 一个预训练在≈100 GB的维基百科和 OS CC‑100 数据（SentencePiece 采用 10:1 混合且带 byte‑fallback）的日文 T5‑v1.1 模型，需要微调以适用于下游任务，包含迁移学习示例代码，指出输出中的潜在偏差，并遵循 CC‑BY‑SA 4.0 许可。
 * [memt-Qwen4-35b-a3b](https://huggingface.co/kabe0515/memt-Qwen4-35b-a3b) - 📥 17k / ⭐ 5 / 为 Qwen4-35B-A3B 模型添加了内存感知功能，支持本地 WebUI 代理，可跟踪并回忆对话历史，同时兼容非商业和 Apache-2.0 授权发布。
 * [Moonlight-16B-A3B-Instruct-gguf](https://huggingface.co/mmnga/Moonlight-16B-A3B-Instruct-gguf) - 📥 11k / ⭐ 14 / 提供了 gguf 格式的 moonshotai 的 Moonlight‑16B‑A3B‑Instruct，已在 TFMC 的 imatrix 日语数据集上训练，准备好与 llama.cpp（CUDA‑enabled）一起使用，并通过执行 recipe‑request 提示来演示。
 * [deberta-v3-base-japanese](https://huggingface.co/ku-nlp/deberta-v3-base-japanese) - 📥 11k / ⭐ 21 / Japanese DeBERTa V3 base 在 LLM‑jp v1.0 的 540 B tokens 上预训练，使用经过修改的 DeBERTa V3 设置训练，采用 unigram byte‑fallback tokenizer（不使用形态学分析器），并针对 JGLUE NLU 任务进行微调。
 * [Llama-3.1-Swallow-8B-Instruct-v0.5-gguf](https://huggingface.co/mmnga/Llama-3.1-Swallow-8B-Instruct-v0.5-gguf) - 📥 8k / ⭐ 3 / 由 tokyotech‑llm 完成的 Llama‑3.1‑Swallow‑8B‑Instruct‑v0.5 的 GGUF 转换，结合 TFMC/imatrix‑dataset‑for‑japanese‑LLM，附带用于 llama.cpp 的 Build/Run 指令。
 * [Drama-3-Japanese-GGUF](https://huggingface.co/mradermacher/Drama-3-Japanese-GGUF) - 📥 6k / ⭐ 2 / 提供了“Drama‑3‑Japanese”模型的多种质量级别（Q2_K 至 Q8_0）的静态 GGUF 量化版本，并包含下载链接、大小信息以及使用和拼接多部分文件的指导，更多量化选项可通过社区讨论获得。
 * [Llama-3-ELYZA-JP-8B-gguf](https://huggingface.co/mmnga/Llama-3-ELYZA-JP-8B-gguf) - 📥 6k / ⭐ 4 / 由 elyza 制作的 GGUF 转换版 Llama‑3‑ELYZA‑JP‑8B，使用 TFMC/imatrix‑dataset‑for‑japanese‑LLM 构建，已准备好与 llama.cpp 一起使用。
 * [llm-jp-4-8b-instruct-gguf](https://huggingface.co/mmnga-o/llm-jp-4-8b-instruct-gguf) - 📥 6k / ⭐ 5 / 用于 llm‑jp‑4‑8b‑instruct gguf 格式转换的容器，基于 imatrix 数据构建，包含 LMStudio 设置和 llama.cpp CUDA 命令示例。
 * [sarashina2.2-3b-instruct-v0.1-gguf](https://huggingface.co/mmnga/sarashina2.2-3b-instruct-v0.1-gguf) - 📥 5k / ⭐ 10 / 一个 GGUF 格式的 sbintuitions 的 sarashina2.2-3b-instruct-v0.1 模型转换，使用 TFMC/imatrix-dataset-for-japanese-llm 构建，准备通过 llama.cpp 进行 CUDA 启用推理。
 * [llm-jp-3.1-1.8b-instruct4-gguf](https://huggingface.co/mmnga/llm-jp-3.1-1.8b-instruct4-gguf) - 📥 5k / ⭐ 3 / 一个 GGUF 格式的 llm‑jp‑3.1‑1.8b‑instruct4 版本，基于 TFMC/imatrix‑dataset‑for‑japanese‑llm 构建，可与 llama.cpp 的 CUDA build 一起用于日语 LLM 推理。
 * [gemma-4-E2B-it-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-E2B-it-UD-japanese-imatrix) - 📥 4k / ⭐ 3 / 经过 GGUF 转换的 Gemma‑4‑E2B‑it 模型，已细调以提升日语水平；使用 Unsloth® Dynamic Quantization 2.0 构建，已包含社区 Bug 修复和日文校准数据；可在 CPU 上运行（≥8 GB RAM，≥4 GB 磁盘），通过 llama.cpp。
 * [transformers-ud-japanese-bert-large-ginza](https://huggingface.co/megagonlabs/transformers-ud-japanese-bert-large-ginza) - 📥 3k / ⭐ 1 / 一个 spaCy‑v3 日语 BERT‑large 模型，在 UD_Japanese_BCCWJ 上微调，基于 tohoku‑nlp/bert‑large‑japanese‑v2 并使用 fugashi 和 unidic‑lite 进行分词，作为 MIT 许可的 ja_ginza_bert_large GiNZA v5 包发布，用于 bunsetu‑phrase 句法分析。
 * [llm-jp-3-3.7b-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-3.7b-instruct3-gguf) - 📥 3k / ⭐ 1 / 一款已转换为 GGUF 格式的日语 LLM（llm-jp-3-3.7b-instruct3），由 imatrix 数据构建，可使用 llama.cpp 在 CUDA 上进行推理，并兼容列出的 3 个模型变体。
 * [gemma-4-E4B-it-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-E4B-it-UD-japanese-imatrix) - 📥 3k / ⭐ 1 / 一个高度优化的 GGUF 版本的 google/gemma‑4‑E4B‑it，使用 Unsloth Dynamic Quantization 2.0 并进行广泛的错误修复，专为日语语言能力调优，可在 llama.cpp 上运行，至少需要 16 GB 内存和 6 GB 磁盘（GPU 可选）。
 * [Qwen3.5-9B-UD-japanese-imatrix](https://huggingface.co/dahara1/Qwen3.5-9B-UD-japanese-imatrix) - 📥 3k / ⭐ 9 / 一个针对日语微调的 Qwen 3.5‑9B GGUF 模型，使用 Unsloth Dynamic Quantization 2.0、广泛的错误修复、大规模日语校准，并可通过 llama.cpp 在 CPU 上使用 16 GB RAM 和 6 GB 磁盘运行。
 * [Qwen3-8B-JP-Uncensored-GGUF](https://huggingface.co/ryo559/Qwen3-8B-JP-Uncensored-GGUF) - 📥 2k / ⭐ 4 / 一个 GGUF‑量化的 Qwen3‑8B 日语无审查模型（Q4_K_M 大约 5 GB，Q8_0 大约 8.5 GB），可通过 Ollama 或 llama.cpp 本地运行，并已发布用于研究，使用者需对生成内容承担责任。
 * [RakutenAI-2.0-mini-instruct-gguf](https://huggingface.co/mmnga/RakutenAI-2.0-mini-instruct-gguf) - 📥 2k / ⭐ 8 / 一份采用 GGUF 格式的 RakutenAI‑2.0‑mini‑instruct，基于 TFMC 的 imatrix 数据集构建，可在 llama.cpp 中用于日语 LLM 任务。
 * [llm-jp-3.1-13b-instruct4-gguf](https://huggingface.co/mmnga/llm-jp-3.1-13b-instruct4-gguf) - 📥 2k / ⭐ 6 / 一个 GGUF 格式的 llm-jp-3.1-13b-instruct4 版本，使用 TFMC/imatrix-dataset-for-japanese-llm 的 imatrix 数据构建，可通过 llama.cpp 在 CUDA 上用于日语语言任务。
 * [Qwen3.5-4B-UD-japanese-imatrix](https://huggingface.co/dahara1/Qwen3.5-4B-UD-japanese-imatrix) - 📥 2k / ⭐ 7 / Qwen3.5-4B‑UD‑japanese‑imatrix by dahara1 是一个顶尖的、面向日语的 GGUF 模型，使用 Unsloth Dynamic Quantization 2.0，配有广泛的日语校准和社区修复的错误，能够在 llama.cpp 上运行，即使没有 GPU，也只需至少 8 GB RAM 和 3 GB disk。
 * [jasmine-yomi-2b-GGUF](https://huggingface.co/mradermacher/jasmine-yomi-2b-GGUF) - 📥 2k / ⭐ 1 / 提供多种 GGUF‑量化版本的 “jasmine‑yomi‑2b” 模型（Q2_K–Q8_0, f16）以及大小与质量注释，并附有下载链接和使用指导。
 * [Llama-3.1-Swallow-8B-v0.5](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-v0.5) - 📥 2k / ⭐ 9 / Llama 3.1 Swallow v0.5 是一个拥有80亿参数的 LLM，通过在合成日语数据上持续预训练和指令微调，提升了 Meta 的 Llama 3.1 在日语语言与代码/数学推理上的表现，同时保持了英语流畅性。
 * [GPT-OSS-Swallow-20B-RL-v0.1-gguf](https://huggingface.co/mmnga-o/GPT-OSS-Swallow-20B-RL-v0.1-gguf) - 📥 2k / ⭐ 5 / 由 tokyotech-llm 发布的 GPT-OSS-Swallow-20B-RL-v0.1 的 gguf 格式版本，基于 TFMC/imatrix-dataset-for-japanese-LLM 构建，可通过带 CUDA 支持的 llama.cpp 运行。
 * [ELYZA-Thinking-1.0-Qwen-32B-gguf](https://huggingface.co/mmnga/ELYZA-Thinking-1.0-Qwen-32B-gguf) - 📥 2k / ⭐ 1 / 一份 GGUF 格式的 ELYZA “ELYZA‑Thinking‑1.0‑Qwen‑32B” 模型转换，基于 TFMC/imatrix 数据集构建，可通过支持 CUDA 的 llama.cpp 使用。
 * [sarashina2.2-0.5b-instruct-v0.1-gguf](https://huggingface.co/mmnga/sarashina2.2-0.5b-instruct-v0.1-gguf) - 📥 2k / ⭐ 2 / 一个 GGUF 格式的 “sarashina2.2-0.5b-instruct-v0.1” 模型，由 sbintuitions 转换并在 TFMC/imatrix-dataset-for-japanese-llm 上训练，已准备好通过提供的 clone-build-run 命令与 llama.cpp（CUDA 启用）一起使用。
 * [cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-gguf](https://huggingface.co/mmnga/cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-gguf) - 📥 2k / ⭐ 55 / Cyberagent’s gguf‑converted DeepSeek‑R1‑Distill‑Qwen‑14B‑Japanese model（基于 TFMC imatrix 数据集构建）在 mmnga 下可用，并可使用 llama.cpp 进行 CUDA 支持的运行。
 * [bert-large-japanese-char-v2](https://huggingface.co/tohoku-nlp/bert-large-japanese-char-v2) - 📥 2k / ⭐ 2 / 一款日语 BERT 大模型（24 层，隐藏尺寸 1024，16 个注意力头），在 CC‑100 和 Wikipedia 上使用 Unidic 2.1.2 的词级分词后再进行字符拆分训练，并采用全词掩码进行 MLM，可通过 cl-tohoku/bert-japanese 获取。
 * [llm-jp-3-980m-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-980m-instruct3-gguf) - 📥 2k / ⭐ 1 / 一款 GGUF 格式的日语 LLM，llm‑jp‑3‑980m‑instruct3‑gguf，从 llm‑jp‑3‑980m‑instruct3 通过 TFMC/imatrix‑dataset-for-japanese‑llm 转换而来，可在支持 CUDA 的 llama.cpp 上使用自定义聊天提示。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-i1-GGUF](https://huggingface.co/mradermacher/NVIDIA-Nemotron-Nano-9B-v2-Japanese-i1-GGUF) - 📥 2k / ⭐ 1 / NVIDIA Nemotron Nano 9B 日语加权与 imatrix GGUF 量化变体目录，包括下载链接、静态量化页面、GGUF 文件使用指南，以及用于选择最佳折衷的量化类型和大小表。
 * [Qwen2.5-3B-Instruct-gguf-japanese-imatrix-128K](https://huggingface.co/dahara1/Qwen2.5-3B-Instruct-gguf-japanese-imatrix-128K) - 📥 2k / ⭐ 9 / 使用富含日语的iMatrix进行量化 gguf 的 Qwen2.5‑3B‑Instruct 版本，能够准确总结超过32 K tokens 的文本，并支持最高128 K上下文窗口，可为 Ollama 等工具调整设置。
 * [gemma-2-2b-jpn-it-translate-gguf](https://huggingface.co/webbigdata/gemma-2-2b-jpn-it-translate-gguf) - 📥 2k / ⭐ 13 / 一个 20 亿参数的小型语言模型（≈2 GB），提供接近更大 70 亿参数模型的日语↔英语翻译质量，优化为逐句输入，适合快速本地或客户端/服务器使用。
 * [Llama-3-ELYZA-JP-8B-GGUF](https://huggingface.co/elyza/Llama-3-ELYZA-JP-8B-GGUF) - 📥 2k / ⭐ 77 / Llama‑3‑ELYZA‑JP‑8B 是一款经过日本增强的 8‑B Llama 3 模型，采用 GGUF (Q4_K_M) 和 AWQ 量化，支持通过 llama.cpp、LM Studio 或 OpenAI‑compatible API 运行。
 * [cyberagent-DeepSeek-R1-Distill-Qwen-32B-Japanese-gguf](https://huggingface.co/mmnga/cyberagent-DeepSeek-R1-Distill-Qwen-32B-Japanese-gguf) - 📥 2k / ⭐ 39 / 一个基于 gguf 格式的 DeepSeek‑R1‑Distill‑Qwen‑32B 日语版本，使用 TFMC/imatrix 数据集构建，可与 llama.cpp 的 CUDA 启用二进制一起使用。
 * [Sync-shared-native-gguf-abliterated-huihui](https://huggingface.co/hisaki-13/Sync-shared-native-gguf-abliterated-huihui) - 📥 2k / ⭐ 1 / 一个可直接替换Sync-Strata共享Qwen3.8-Flash-Next GGUF模型的替代品，已使用huihui-ai的v2 abliteration进行补丁，以减少拒绝并削弱安全过滤，仅适用于研究或受控使用。
 * [DeepSeek-R1-Distill-Llama-8B-gguf](https://huggingface.co/mmnga/DeepSeek-R1-Distill-Llama-8B-gguf) - 📥 2k / ⭐ 1 / 一个 gguf 格式的 DeepSeek‑R1‑Distill‑Llama‑8B 版本，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 的 imatrix 数据构建，可通过 llama.cpp 的 CUDA‑enabled CLI 在日语 LLM 推理中使用。
 * [sarashina2.2-3b](https://huggingface.co/sbintuitions/sarashina2.2-3b) - 📥 2k / ⭐ 22 / 一款3 十亿参数、面向日语的LLM，Sarashina2.2‑3B，在三个阶段训练（包括合成数学/编码数据和在小型应用数据上的微调）后，在日语问答、数学与编码基准上优于更大模型，但缺乏指令调优，并可能产生偏见或无意义的输出。
 * [CAT-Translate-1.4b-gguf](https://huggingface.co/mmnga-o/CAT-Translate-1.4b-gguf) - 📥 2k / ⭐ 3 / 一个 GGUF 格式化版本的 cyberagent 的 CAT-Translate-1.4b 模型，使用 TFMC/imatrix 数据进行日语到英语翻译训练，可通过 llama.cpp 在 GPU 上使用。
 * [llama-3-youko-8b-instruct-i1-GGUF](https://huggingface.co/mradermacher/llama-3-youko-8b-instruct-i1-GGUF) - 📥 2k / ⭐ 1 / rinna/llama‑3‑youko‑8b‑instruct 的 GGUF 量化版本集合，列出它们的尺寸/质量权衡，并提供使用指导、对比图表以及 FAQ/模型请求链接。
 * [cyberagent-Mistral-Nemo-Japanese-Instruct-2408-gguf](https://huggingface.co/mmnga/cyberagent-Mistral-Nemo-Japanese-Instruct-2408-gguf) - 📥 2k / ⭐ 4 / 一个 GGUF 格式的 Mistral‑Nemo 日语指令模型（cyberagent‑Mistral‑Nemo‑Japanese‑Instruct‑2408），基于 TFMC/imatrix 数据集构建，可与 llama.cpp 的 CUDA 版本一起用于推理。
 * [tokyotech-llm-Llama-3.3-Swallow-70B-Instruct-v0.4-gguf](https://huggingface.co/mmnga/tokyotech-llm-Llama-3.3-Swallow-70B-Instruct-v0.4-gguf) - 📥 2k / ⭐ 1 / 一个以 GGUF 格式的 tokyotech‑llm 的 Llama 3.3 Swallow 70B Instruct v0.4 版本，使用 imatrix 数据集构建，可通过 CUDA 上的 llama.cpp 用于日语 LLM 任务。
 * [Llama-3-ELYZA-JP-8B-Heretic-i1-GGUF](https://huggingface.co/mradermacher/Llama-3-ELYZA-JP-8B-Heretic-i1-GGUF) - 📥 2k / ⭐ 1 / Llama-3‑ELYZA‑JP‑8B‑Heretic模型的加权和imatrix GGUF量化列表，文件大小从0.1 GB imatrix 文件到 6.7 GB Q6_K 变体，下载链接及使用指南可在 Hugging Face 获取。
 * [Holy-fox-Qwen3.5-0.8B-JP-gguf](https://huggingface.co/mmnga-o/Holy-fox-Qwen3.5-0.8B-JP-gguf) - 📥 2k / ⭐ 1 / 由 Holy-fox 转换的 gguf 格式 Qwen3.5‑0.8B‑JP 模型，使用 llama.cpp（CUDA 启用）构建，在 TFMC/imatrix-dataset-for-japanese-llm 上训练，可通过 `llama-cli` 进行日语 LLM 任务。
 * [tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.1-gguf](https://huggingface.co/mmnga/tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.1-gguf) - 📥 2k / ⭐ 2 / 一个 GGUF 转换后的 Llama 3.1 “Swallow‑8B‑Instruct” 模型来自 tokyotech‑llm，使用 imatrix 数据构建，可通过 llama.cpp 在日语推理中使用。
 * [llm-jp-3-7.2b-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-7.2b-instruct3-gguf) - 📥 2k / ⭐ 5 / 已将 llm-jp-3-7.2b-instruct3 转换为 GGUF 版本，供 llama.cpp 使用（基于 TFMC/imatrix-dataset 构建）。请注意不支持自定义聊天模板，并附有相关模型发布链接和示例运行命令。
 * [llm-jp-moshi-v1](https://huggingface.co/llm-jp/llm-jp-moshi-v1) - 📥 2k / ⭐ 50 / LLM‑jp‑Moshi‑v1 是一个实验性的日语全双工语音聊天模型，基于 7‑B 参数的 Moshi 架构构建，并使用 J‑CHAT 和 Zoom 对话数据进行微调，已在 Apache 2.0 许可证下为 Linux GPU 系统发布了 web‑UI 演示。
 * [tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.3-gguf](https://huggingface.co/mmnga/tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.3-gguf) - 📥 2k / ⭐ 4 / 由tokyotech‑llm发布的 gguf 转换版 Llama 3.1 Swallow 8B Instruct v0.3 模型，训练数据来自 TFMC/imatrix‑dataset-for-japanese‑llm，可在 llama.cpp 中用于日语指令任务。
 * [haqishen-Llama-3-8B-Japanese-Instruct-gguf](https://huggingface.co/mmnga/haqishen-Llama-3-8B-Japanese-Instruct-gguf) - 📥 2k / ⭐ 4 / gguf 格式化转换 Llama‑3‑8B Japanese Instruct，基于 imatrix dataset 构建，已准备好使用 llama.cpp 进行推理。
 * [plamo-2-translate-gguf](https://huggingface.co/mmnga/plamo-2-translate-gguf) - 📥 1k / ⭐ 22 / 由 imatrix 数据构建的 pfnet 的 plamo‑2‑translate 的 GGUF‑格式发布，基于 TFMC/imatrix‑dataset‑for‑japanese‑LLM，附带通过 llama.cpp 在启用 CUDA 的硬件上编译和运行的说明。
 * [t5-small-short](https://huggingface.co/retrieva-jp/t5-small-short) - 📥 1k / ⭐ 3 / T5 v1.1 日语模型，预训练于 mC4/ja 和 Wikipedia，采用 GEGLU 激活函数，预训练期间无 dropout，使用独立的嵌入/分类器层，并且 d_model 较大但头数更少。商业用途许可为 CC‑BY‑SA 4.0。
 * [sarashina2.2-0.5b](https://huggingface.co/sbintuitions/sarashina2.2-0.5b) - 📥 1k / ⭐ 17 / Sarashina2.2 提供 0.5‑B、1‑B 和 3‑B 语言模型， 这些模型由 SB Intuitions 通过三阶段流水线和合成数据训练，达到了日本 QA、数学和编码的顶级成绩，同时提供的预训练权重未进行指令微调，可能产生偏见输出。
 * [Qwen3-8B-JP-Uncensored-GGUF](https://huggingface.co/mradermacher/Qwen3-8B-JP-Uncensored-GGUF) - 📥 1k / ⭐ 1 / 提供了Qwen3-8B-JP-Uncensored模型的静态量化版本（GGUF），从低质量 Q2_K（3.4 GB）到高质量 Q8_0（8.8 GB）的不同等级，并在 Hugging Face 和 TheBloke 的 READMEs 上提供下载链接和使用说明。
 * [ELYZA-japanese-Llama-2-7b-fast-instruct-gguf](https://huggingface.co/mmnga/ELYZA-japanese-Llama-2-7b-fast-instruct-gguf) - 📥 1k / ⭐ 45 / 已将 ELYZA 的 7b 日语 Llama‑2 指导模型转换为 GGUF，添加日语词汇以实现 1.8 倍加速，并可在 Llama 2 许可证下使用 llama.cpp 运行。
 * [bert-base-japanese-fin-additional](https://huggingface.co/izumi-lab/bert-base-japanese-fin-additional) - 📥 1k / ⭐ 4 / A BERT‑small 日语金融模型，预训练于2700万句子，上层基于 cl‑tohoku/bert‑base‑japanese，可用于掩码语言建模，支持 transformers，并采用 CC‑BY‑SA 4.0 许可。
 * [c4ai-command-r-plus-gguf](https://huggingface.co/mmnga/c4ai-command-r-plus-gguf) - 📥 1k / ⭐ 4 / 一个 gguf 格式的、由日本训练的 CohereForAI 的 c4ai-command-r-plus 模型版本，基于 TFMC/imatrix-dataset 构建，需要为分割的 q6_k/q8_0 文件进行连接，并可通过 llama.cpp 使用 `./main -m` 命令。
 * [t5-base-long](https://huggingface.co/retrieva-jp/t5-base-long) - 📥 1k / ⭐ 2 / A T5 v1.1 日语编码器-解码器模型，预训练于 mC4/ja 和日语维基百科，使用 GEGLU 激活函数，预训练期间无 dropout，更大的 d_model 与更小的 heads，按 CC-BY-SA 4.0 发行，并可在事先联系后用于商业用途。
 * [GPT-OSS-Swallow-20B-RL-v0.1-MXFP4](https://huggingface.co/dahara1/GPT-OSS-Swallow-20B-RL-v0.1-MXFP4) - 📥 1k / ⭐ 3 / 免费、GPU无关的 GPT‑OSS‑Swallow 20B‑RL（MXFP4 gguf）在日语指令性能方面表现稳健，已通过社区错误修复和优化基准测试发布，可用于个人家庭电脑。
 * [Llama-3.1-Swallow-JP-EN-Translator-v1-8B-i1-GGUF](https://huggingface.co/mradermacher/Llama-3.1-Swallow-JP-EN-Translator-v1-8B-i1-GGUF) - 📥 1k / ⭐ 1 / Weighted/imatrix 量化模型可用于 Llama-3.1 Swallow JP-EN Translator，已以 GGUF 格式提供，包含多种 IQ 等级（从 i1-IQ1_S 到 i1-Q6_K），每个版本均标注大小和质量说明，可在 Hugging Face 下载或通过 TheBloke 的 READMEs 进行多部分拼接使用。
 * [japanese-splade-v2](https://huggingface.co/hotchpotch/japanese-splade-v2) - 📥 1k / ⭐ 17 / 高性能的日本 SPLADE v2 通过 WebUI demo 实现稀疏向量转换和推理，使用 YAST 进行训练，提供 YASEM 嵌入，并报告 JMTEB benchmark 结果。
 * [Llama-3.1-70B-Japanese-Instruct-2407-gguf](https://huggingface.co/mmnga/Llama-3.1-70B-Japanese-Instruct-2407-gguf) - 📥 1k / ⭐ 8 / 一个使用 gguf 格式的 cyberagent 的 Llama‑3.1‑70B‑Japanese‑Instruct‑2407 版本，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 数据构建，并通过 llama.cpp 的 CLI 运行。
 * [gemma-2-baku-2b-GGUF](https://huggingface.co/mradermacher/gemma-2-baku-2b-GGUF) - 📥 1k / ⭐ 1 / Gemma-2-Baku-2B 模型的静态 2-bit–8-bit GGUF 定量化，提供多种质量等级（Q2_K 至 Q8_0），可在 Hugging Face 上获取，包括下载链接、使用说明和低质量选项的图表。
 * [japanese-stablelm-2-instruct-1_6b-gguf](https://huggingface.co/mmnga/japanese-stablelm-2-instruct-1_6b-gguf) - 📥 1k / ⭐ 3 / GGUF‑formatted version of stabilityai’s japanese‑stablelm‑2‑instruct‑1_6b built with TFMC’s imatrix‑dataset, requiring license agreement (commercial use needs a membership), and conversion scripts using llama.cpp.
 * [sarashina2.2-1b](https://huggingface.co/sbintuitions/sarashina2.2-1b) - 📥 1k / ⭐ 14 / 一个拥有10亿参数的日语语言模型，在三阶段训练（合成数据用于数学/编码以及在应用任务上的微调）后，已在 NIILC、JMMLU、MGSM‑ja 和 JHumanEval 基准上优于更大的前代模型，但仍未针对指令跟随进行微调。
 * [rinna-llama-3-youko-70b-instruct-gguf](https://huggingface.co/mmnga/rinna-llama-3-youko-70b-instruct-gguf) - 📥 930 / ⭐ 1 / 一个 GGUF 格式的 rinna 的 Llama 3 Youko 70B Instruct 模型转换，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 数据构建，可通过 llama.cpp 使用（例如 `./llama-cli -m rinna-…-Q4_0.gguf`）。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-GGUF](https://huggingface.co/mradermacher/NVIDIA-Nemotron-Nano-9B-v2-Japanese-GGUF) - 📥 839 / ⭐ 1 / NVIDIA‑Nemotron‑Nano‑9B‑v2 日语模型的量化 GGUF 文件可用（Q2_K–Q8_0，f16），大小从 5.1 GB 到 17.9 GB；请参阅 Hugging Face 获取下载和使用指南。
 * [llm-jp-4-8b-thinking-gguf](https://huggingface.co/mmnga-o/llm-jp-4-8b-thinking-gguf) - 📥 807 / ⭐ 12 / 一个采用 GGUF 格式的 llm‑jp‑4‑8b‑thinking 版本，使用 TFMC/imatrix 数据构建，并为 llama.cpp 用户提供自定义聊天模板。
 * [Vecteus-v1-gguf](https://huggingface.co/mmnga/Vecteus-v1-gguf) - 📥 801 / ⭐ 7 / 来自 Local‑Novel‑LLM 的 Vecteus‑v1 的 gguf‑格式转换，使用 imatrix 数据集构建，可通过 `Vecteus‑v1‑Q4_0.gguf` 在 llama.cpp 中运行，并列出其他相关模型。
 * [Fugaku-LLM-13B-instruct-gguf](https://huggingface.co/mmnga/Fugaku-LLM-13B-instruct-gguf) - 📥 692 / ⭐ 8 / Fugaku‑LLM‑13B‑instruct‑gguf 是 Fugaku‑LLM‑13B‑instruct 的 gguf 格式转换，使用 TFMC/imatrix-dataset-for-japanese-llm 中的 imatrix 数据构建，并要求用户同意其使用条款。
 * [umiyuki-Umievo-itr012-Gleipnir-7B-gguf](https://huggingface.co/mmnga/umiyuki-Umievo-itr012-Gleipnir-7B-gguf) - 📥 678 / ⭐ 9 / Umievo‑itr012‑Gleipnir‑7B（已在 TFMC/imatrix‑dataset‑for‑japanese‑llm 上训练）的 gguf‑格式版本，已就绪可在 llama.cpp 上运行。
 * [tokyotech-llm-Swallow-13b-instruct-v0.1-gguf](https://huggingface.co/mmnga/tokyotech-llm-Swallow-13b-instruct-v0.1-gguf) - 📥 641 / ⭐ 1 / 来自TokyoTech-LLM的 GGUF 格式 13B 指令模型，已在 TFMC 的日语数据集上进行微调，可与 llama.cpp 一起使用处理日语提示。
 * [ELYZA-japanese-Llama-2-7b-instruct-gguf](https://huggingface.co/mmnga/ELYZA-japanese-Llama-2-7b-instruct-gguf) - 📥 577 / ⭐ 24 / GGUF 格式的 ELYZA 日语 Llama-2 7b-instruct 模型，包括 fast、CodeLlama 和 GPTQ 变体，已准备好与 llama.cpp 一起运行。
 * [DataPilot-ArrowPro-7B-KUJIRA-gguf](https://huggingface.co/mmnga/DataPilot-ArrowPro-7B-KUJIRA-gguf) - 📥 480 / ⭐ 10 / ArrowPro‑7B‑KUJIRA 在 GGUF 格式中发布，由 DataPilot 发布，并基于 TFMC/imatrix-dataset-for-japanese-LLM 构建，可与 llama.cpp 一起用于日语 LLM 推理。
 * [umiyuki-Japanese-Chat-Umievo-itr001-7b-gguf](https://huggingface.co/mmnga/umiyuki-Japanese-Chat-Umievo-itr001-7b-gguf) - 📥 479 / ⭐ 3 / 一个从 TFMC/imatrix 数据集构建的 GGUF‑converted 日语聊天模型 “Japanese‑Chat‑Umievo‑itr001‑7b”，可通过单文件命令行在 llama.cpp 中使用。
 * [Tanuki-8B-dpo-v1.0-GGUF](https://huggingface.co/team-hatakeyama-phase2/Tanuki-8B-dpo-v1.0-GGUF) - 📥 476 / ⭐ 5 / Tanuki‑8B‑dpo‑v1.0‑GGUF 是 GENIAC 的 Tanuki 项目中使用 GGUF 量化的 LLM，基于 weblab‑GENIAC/Tanuki‑8B‑dpo‑v1.0 并使用 Wikitext‑JA 进行矩阵计算，建议用户使用其他量化格式，如 AWQ 4bit、GPTQ 4/8bit，或参考原始模型获取详细信息。
 * [Qwen3-Swallow-8B-SFT-v0.2-gguf](https://huggingface.co/mmnga-o/Qwen3-Swallow-8B-SFT-v0.2-gguf) - 📥 465 / ⭐ 1 / 一个基于 gguf 格式的 Qwen3‑Swallow‑8B‑SFT‑v0.2 版本，使用 imatrix 日语 LLM 数据构建，可通过 llama.cpp（启用 CUDA）进行提示式推理。
 * [llama-3-youko-8b-GGUF](https://huggingface.co/mradermacher/llama-3-youko-8b-GGUF) - 📥 440 / ⭐ 2 / 本仓库托管了 8 B “rinna/llama‑3‑youko” 模型的 GGUF‑量化静态权重集合（例如 Q2_K 3.3 GB 到 f16 16.2 GB），并提供使用说明、质量指导以及请求额外量化或讨论可用性的链接。
 * [DeepSeek-R1-Distill-Qwen-7B-Japanese-GGUF](https://huggingface.co/mradermacher/DeepSeek-R1-Distill-Qwen-7B-Japanese-GGUF) - 📥 422 / ⭐ 8 / 本仓库托管了多种 GGUF 量化版本的 DeepSeek‑R1‑Distill‑Qwen‑7B 日语模型，列出了文件大小和质量等级，并提供使用说明、对比图以及请求额外量化或支持的链接。
 * [mame-singer-oss](https://huggingface.co/kizuna-intelligence/mame-singer-oss) - 📥 287 / ⭐ 4 / 一个非商业神经网络歌唱声音合成器，将短语音片段转换为歌曲乐谱，推理代码托管在 GitHub 上，网页演示位于 Hugging Face，使用多种开源模型（vocoder、F0、辅音时长、声学模型）构建，均采用 MIT/CC‑BY 许可证。
 * [ABEJA-Qwen3-14B-Agentic-256k-v0.1-gguf](https://huggingface.co/mmnga-o/ABEJA-Qwen3-14B-Agentic-256k-v0.1-gguf) - 📥 225 / ⭐ 2 / 一个转换后的 GGUF 版本的 ABEJA‑Qwen3‑14B‑Agentic‑256k‑v0.1，基于 TFMC/imatrix 数据集为日语 LLM 构建，可通过 CUDA 支持的 llama.cpp 进行推理。

## Datasets
 * [KakologArchives](https://huggingface.co/datasets/KakologArchives/KakologArchives) - 📥 366k / ⭐ 37 / 聚合了2009年至2024年NicoNico Live的评论日志，总计超过150 GB，包括转移前、转移后以及实时NX‑Jikkyo捕获，提供了一个API，便于检索历史电视广播讨论。
 * [llm-course-final-2026](https://huggingface.co/datasets/bumbuboon/llm-course-final-2026) - 📥 23k / ⭐ 83 / 基于日语维基百科的LLM课程期末竞赛RAG数据集，包含约100万文本块和搜索索引。
 * [ClimbLab-Ja](https://huggingface.co/datasets/KantaHayashiAI/ClimbLab-Ja) - 📥 17k / ⭐ 131 / ClimbLab‑Ja 是一个300 亿标记的日语语料库，从 LLM‑jp Corpus v4 过滤而来，分为20个簇用于预训练语言模型，以 ODC‑BY 许可证发布，保留原始来源许可，并以 parquet 格式存储。
 * [Cauldron-JA](https://huggingface.co/datasets/turing-motors/Cauldron-JA) - 📥 16k / ⭐ 9 / Cauldron‑JA 是一个日语视觉‑语言数据集，包含 44 个子数据集，使用 DeepL API 从 The Cauldron 翻译而来，可通过 HuggingFace’s datasets library 获取，并与原始数据集使用相同的许可证，prompts 在 CC‑BY‑4.0 下发布。
 * [emilia-yodas](https://huggingface.co/datasets/TTS-AGI/emilia-yodas) - 📥 14k / ⭐ 8 / 来自 Fate/Stay Night 的角色 “Emilia” 的对话和背景故事数据集，格式化用于训练和评估会话语言模型。
 * [fgo_voices_jp](https://huggingface.co/datasets/deepghs/fgo_voices_jp) - 📥 13k / ⭐ 17 / FGO Waifus的JP Voice‑Text 数据集：一个包含30,800条记录、66.4小时日本音频的集合，收录单一配音演员角色台词（每句约7.76秒），适用于ASR/ASV微调与评估。
 * [fineweb-2-edu-japanese](https://huggingface.co/datasets/hotchpotch/fineweb-2-edu-japanese) - 📥 10k / ⭐ 39 / FineWeb2 Edu Japanese 提供约120 million高质量教育日语文本（≈89.3 billion tokens）来自 FineWeb2，经过 DeepSeek‑API classifier（score ≥ 2.5）过滤，通过 ModernBERT‑Ja‑130M tokenized，并包含一个小-token子集（≤512 tokens）。
 * [financial-lakehouse](https://huggingface.co/datasets/Yoshi-Dai/financial-lakehouse) - 📥 10k / ⭐ 0 / 一个受限、非商业派生数据集，基于 EDINET XBRL 财务数据，禁止再分发、AI 训练和商业用途，请求访问需人工批准。
 * [Nemotron-Personas-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Japan) - 📥 6k / ⭐ 137 / Nemotron‑Personas‑Japan 是一个开放源代码、CC BY 4.0 许可证的高质量、合成生成的日本人物资料数据集—包含姓名、性别、年龄、背景、婚姻状况、教育、职业和地点—基于真实世界的人口统计、地理和人格分布，并采用概率图模型和 GPT‑OSS‑120B 进行工程设计，以提升多样性、降低偏见、防止模型崩溃、支持主权 AI 发展，并支持商业使用。
 * [Nemotron-Personas-Finance-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Finance-Japan) - 📥 5k / ⭐ 24 / 基于真实人口统计、地理和人格数据构建的合成日语金融角色数据集，扩展了 Nemotron‑Personas‑Japan，包括家庭收入、资产、家庭结构和健康特征，以支持 AI 开发、用户模拟以及在金融情境中的偏见缓解。
 * [JMMMU](https://huggingface.co/datasets/JMMMU/JMMMU) - 📥 4k / ⭐ 20 / JMMMU 是一个日语多模态基准，已扩大十倍至 1,320 个具有文化多样性的问题（720 个与文化无关，600 个与文化相关），由母语专家翻译，现在设有公开排行榜。
 * [python-code-instructions-japanese](https://huggingface.co/datasets/ronantakizawa/python-code-instructions-japanese) - 📥 4k / ⭐ 2 / 18,612 个日语翻译的 Python 指令–响应对——使用 GPT‑4o‑mini 生成，保留原始英文提示、代码和示例——为训练、微调、聊天机器人、研究和教育提供多样化的编码任务，全部遵循 MIT 许可证发布。
 * [reazon-speech-v2-clone](https://huggingface.co/datasets/litagin/reazon-speech-v2-clone) - 📥 4k / ⭐ 12 / Reazon Speech v2 Japanese dataset 在 Hugging Face 上的镜像，分发依据 CDLA-Sharing-1.0，使用受限于日本著作权法第30‑4条，包含 4,096 个 16 kHz FLAC 音频文件及对应的 TSV/CSV 格式转录文本。
 * [japanese-anime-speech-v2](https://huggingface.co/datasets/joujiboi/japanese-anime-speech-v2) - 📥 3k / ⭐ 195 / Japanese Anime Speech Dataset V2 提供 292,637 条已清洗的音频-文本对——约 397.5 小时的 SFW 内容和 52.4 小时的 NSFW 内容——以 128‑kbps MP3 文件形式按安全级别划分，专为训练自动语音识别模型而设计。
 * [Galgame-VisualNovel-Reupload](https://huggingface.co/datasets/joujiboi/Galgame-VisualNovel-Reupload) - 📥 3k / ⭐ 46 / 为高效加载 Hugging Face datasets，重新结构化并重新上传 Galgame VisualNovel 数据集（OOPPEENN/5669737465666C656E63655F44617461337072657330），保留所有原始 audio/text，并提供带多种 game-subset 选项的 extraction script。
 * [emb](https://huggingface.co/datasets/hpprc/emb) - 📥 3k / ⭐ 16 / 一份日语和多语种 QA、NLI 与同义句重述数据集的目录，详细说明每个数据集的检索或问答任务及其许可（Apache 2.0、CC‑BY‑SA/CC‑BY、MIT 等）。
 * [qg_jaquad](https://huggingface.co/datasets/lmqg/qg_jaquad) - 📥 3k / ⭐ 5 / Japanese JaQuAD，QG‑Bench 的一个子集，提供句子级和段落级的数据，包含高亮的答案词元，用于训练日语问句生成模型，并通过 BLEU4、METEOR、ROUGE‑L、BERTScore 和 MoverScore 进行评估。
 * [JMedBench](https://huggingface.co/datasets/Coldog2333/JMedBench) - 📥 3k / ⭐ 8 / JMedBench 是一个日语生物医学 LLM 基准，涵盖 20 个数据集，覆盖五个任务（MCQA、NER、STS 等），来源于 MedMCQA、PubMedQA、MMLU 等，每个都有自己的许可，并包含一条说明：翻译可能包含偏差，需要人工审核。
 * [ELYZA-tasks-100](https://huggingface.co/datasets/elyza/ELYZA-tasks-100) - 📥 3k / ⭐ 103 / 一个包含100个样本的日语指令微调评估数据集，包含已注释的任务——从摘要校正、数学推理到翻译、创意生成和用户意图理解——旨在对微调模型进行手动或自动的5分制评分。
 * [JMedQA](https://huggingface.co/datasets/SIP-med-LLM/JMedQA) - 📥 2k / ⭐ 2 / JMedQA 是一套日本医学执照考试基准，提供 3,581 道结构化多项选择题，包括元数据和裁剪后的图像，用于评估文本仅限 LLM 和视觉语言模型在需要视觉、仅图像以及多模态设置下的表现。
 * [RyokoAI_Syosetu711K](https://huggingface.co/datasets/botp/RyokoAI_Syosetu711K) - 📥 2k / ⭐ 36 / Syosetu711K 是一个约 711,700 本小说的日本数据集，采自 2023 年 3 月 26‑27 日从 小説家になろう 抓取，提供全文及元数据（标题、作者、NCode、简介等），用于无监督文本生成和分类任务。
 * [aozorabunko-clean](https://huggingface.co/datasets/globis-university/aozorabunko-clean) - 📥 2k / ⭐ 49 / 一个用户友好、去重的 CSV 数据集，包含 Aozora Bunko 的公有域日语文本，使用 globis‑org/aozorabunko‑extractor 处理，并已清理以适用于现代日语机器学习。
 * [mc4-ja](https://huggingface.co/datasets/izumi-lab/mc4-ja) - 📥 2k / ⭐ 7 / 日本 MC4 数据集卡 (mc4-ja)
 * [JMTEB](https://huggingface.co/datasets/sbintuitions/JMTEB) - 📥 2k / ⭐ 20 / JMTEB 是一个日本文本嵌入基准，包含 5 个任务（聚类、分类、STS、检索、再排序）和 28 个数据集，提供一行评估脚本，并邀请社区贡献。
 * [JCommonsenseQA](https://huggingface.co/datasets/sbintuitions/JCommonsenseQA) - 📥 2k / ⭐ 4 / JCommonsenseQA 是一份日语的多项选择常识推理数据集——CommonsenseQA 的改编版本——其授权为 CC BY‑SA 4.0，并以 doi:10.5715/jnlp.30.63 引用。
 * [JGLUE](https://huggingface.co/datasets/shunk031/JGLUE) - 📥 2k / ⭐ 48 / 更新了 JGLUE 数据集卡与加载脚本，适用于由 Yahoo Japan 与早稻田大学创建的日语 NLP 基准，涵盖文本分类（MARC‑ja、JCoLA）、句对分类（JNLI）以及问答（JSQuAD、JCommonsenseQA），发行链接保存在 GitHub 与 Hugging Face 上。
 * [JamC-QA](https://huggingface.co/datasets/sbintuitions/JamC-QA) - 📥 2k / ⭐ 6 / JamC‑QA 是一个双语基准，涵盖八个日本文化与知识类别的多项选择题，排行榜指标用于比较最先进模型。
 * [Japanese-Creative-Writing-39.6k](https://huggingface.co/datasets/Aratako/Japanese-Creative-Writing-39.6k) - 📥 2k / ⭐ 10 / 一份由 deepseek-ai/DeepSeek-V3-0324 生成的39,600样本日语小说写作任务数据集，包含两轮 OpenAI 风格对话（包括可选的 NSFW 内容），并以 MIT 许可证发布。
 * [STAIR-Captions](https://huggingface.co/datasets/shunk031/STAIR-Captions) - 📥 2k / ⭐ 7 / STAIR‑Captions，发布于2017年，提供820,310条日语字幕，用于字幕生成、多模态检索和图像生成，并配有详细注释、元数据以及Creative Commons BY‑4.0 license。
 * [JFinBench](https://huggingface.co/datasets/SakanaAI/JFinBench) - 📥 2k / ⭐ 3 / JFinBench 是一个评估基准，要求用户在模型训练时避免使用或重新分发其数据，同时按照数据集卡的规定对考试题目发布者进行署名。
 * [AnswerCarefully](https://huggingface.co/datasets/llm-jp/AnswerCarefully) - 📥 2k / ⭐ 193 / AnswerCarefully Dataset提供日语和多语种数据，用于商业或非商业LLM安全增强，禁止任何其他用途——包括安全规避——允许带署名的衍生作品，并声明不承担因伤害或服务变更导致的责任。
 * [JMMLU](https://huggingface.co/datasets/nlp-waseda/JMMLU) - 📥 2k / ⭐ 14 / JMMLU 是一个日语大型多任务语言理解基准（Benchmark），包括 7,536 道教师精心制作的问题，覆盖 56 个学科，包括专业医学、心理学、会计、哲学以及各种高中学科。
 * [oscar_2023_filtered](https://huggingface.co/datasets/if001/oscar_2023_filtered) - 📥 2k / ⭐ 3 / 从 Hugging Face (if001/oscar_2023_filtered) 加载 312,396 行过滤后的 Oscar 2023 数据集，并在 if001/HojiChar_OSCAR_sample GitHub 仓库中提供示例代码。
 * [voicevox-voice-corpus](https://huggingface.co/datasets/ayousanz/voicevox-voice-corpus) - 📥 2k / ⭐ 7 / VOICEVOX‑generated synthetic voice dataset comprising 445,793 .wav files (totaling 577 h 51 m 23 s) built from the ITA, つくよみちゃん, and ROHAN corpora.
 * [databricks-dolly-15k-ja](https://huggingface.co/datasets/kunishou/databricks-dolly-15k-ja) - 📥 2k / ⭐ 89 / 一个自动翻译的日语版本的databricks‑dolly‑15k数据集，许可为CC‑BY‑SA‑3.0，最后更新于2023‑05‑11。
 * [Japanese-Eroge-Voice-V2](https://huggingface.co/datasets/NandemoGHS/Japanese-Eroge-Voice-V2) - 📥 1k / ⭐ 64 / Japanese‑Eroge‑Voice‑V2 提供 2,657 小时匿名 1,033,142 对 eroge 音频-转录配对（主要为女性，含 NSFW），MIT 许可用于学术研究。
 * [llm-japanese-dataset](https://huggingface.co/datasets/izumi-lab/llm-japanese-dataset) - 📥 1k / ⭐ 149 / 用于微调 LLMs（如 LoRA）的日语指令聊天数据集，包含 9 M+ 样本，最近已更新，删除授权的 Alpaca 数据，并清理了 Wikipedia 和 ALT 输出，采用 CC‑BY‑SA 4.0 许可证发布。
 * [auto-wiki-qa](https://huggingface.co/datasets/cl-nagoya/auto-wiki-qa) - 📥 1k / ⭐ 24 / AutoWikiQA 是最大的免费日语问答数据集，提供超过 230 万个手工过滤的问答对，这些对是使用 Swallow‑MX 和 LLMs（不使用基于规则的模板）从维基百科自动生成的，用于支持知识教学和检索增强生成应用。
 * [japanese-themed-dialogue](https://huggingface.co/datasets/IngCrowd/japanese-themed-dialogue) - 📥 1k / ⭐ 2 / 一套长达121分钟的十段自然两人日语对话，主题预先设定，以混合和分离说话者的WAV音频形式提供，并配有手工逐字转录及ELAN时间同步注释。
 * [Lux-Japanese-Speech-Corpus](https://huggingface.co/datasets/Lami/Lux-Japanese-Speech-Corpus) - 📥 1k / ⭐ 5 / Lux日语语音语料库是一个 CC‑BY‑4.0 数据集，包含角色 Lux 的 96 kHz/16‑bit WAV 音频录制，提供原始和清洗后的音频文件，并在 `metadata.csv` 中附有转写，可用于 TTS 研究与训练。
 * [ogiri-bokete](https://huggingface.co/datasets/YANS-official/ogiri-bokete) - 📥 1k / ⭐ 4 / 来自Bokete众包笑话网站的仅日语数据集，分为三项任务——文本到文本、图像到文本以及文本在图像中的完成，每项分别有500个图像提示（对应2355个答案）和各100个其他两项（≈900个答案），通过OCR处理并过滤不当内容。
 * [Nemotron-PII-Japan](https://huggingface.co/datasets/nvidia/Nemotron-PII-Japan) - 📥 1k / ⭐ 14 / 使用 NVIDIA NeMo Data Designer 生成的合成日语 PII 数据集，基于 Nemotron‑Personas‑Japan 人设，涵盖姓名、地址、标识符、财务、组织和业务文件上下文，用于训练检测、提取和脱敏模型，而不使用真实机密记录。
 * [Japanese-Novels-23M](https://huggingface.co/datasets/OmniAICreator/Japanese-Novels-23M) - 📥 1k / ⭐ 33 / 仅供合法机器学习研究使用的私有日语网络小说记录集，包含 23 百万条记录（约 80.8 十亿字符），需要详细的访问申请。
 * [sayoko-tts-corpus](https://huggingface.co/datasets/bandad/sayoko-tts-corpus) - 📥 1k / ⭐ 5 / 可通过Google Drive下载的81岁日本女性语音语料库（Fusic Saoyoshi），包含原始噪声录音和已清理的wav文件，并配有音素、假名和韵律标签，供学术或商业免费使用，但需署名。
 * [reazon-speech-v2-denoised](https://huggingface.co/datasets/litagin/reazon-speech-v2-denoised) - 📥 1k / ⭐ 17 / Reazon Speech v2 数据集的镜像，提供 3,674/4,096 个去噪音频文件，通过 UVR 去除背景音乐，在八块 A800 GPU 上处理约 10 天，并以 CDLA-Sharing-1.0 发布，仅供日本版权第30‑4条使用。
 * [azurlane_voices_jp](https://huggingface.co/datasets/deepghs/azurlane_voices_jp) - 📥 1k / ⭐ 11 / 一个日语语音文本数据集，包含 30 160 条录音（≈75.8 小时），来自单个角色的声音，可用于微调或评估 ASR/ASV 模型。
 * [JaQuAD](https://huggingface.co/datasets/SkelterLabsInc/JaQuAD) - 📥 1k / ⭐ 12 / JaQuAD 是 2022 年的日语 QA 数据集，包含 39,696 对 SQuAD‑style 的抽取式问题‑答案对，取自 Wikipedia，文件总大小 73.2 MB。使用 BERT‑Japanese 微调时，获得 78.92 % F1（63.38 % EM）。
 * [JMMMU-Pro](https://huggingface.co/datasets/JMMMU/JMMMU-Pro) - 📥 1k / ⭐ 9 / JMMMU‑Pro 是一个基于图像的日语多模态基准，通过使用真实模型生成视觉问题并进行人工验证创建，揭示当前开源 LMM 在其上的表现不佳，并提供了一种成本效益高的未来 VQA 基准开发方法。
 * [honkoku-lines](https://huggingface.co/datasets/yuta1984/honkoku-lines) - 📥 1k / ⭐ 2 / 一份公民科学数据集，包含 1,169,304 条已转录的日语历史行，来源于 79,086 张 IIIF 页面图像，以约 1 GB 的 WebDataset 分片形式提供，每个分片含有高度为 256 像素的 JPEG 行裁剪以及相应元数据，适用于训练/验证/测试划分。
 * [SS-JDSC](https://huggingface.co/datasets/JDSC-Project/SS-JDSC) - 📥 1k / ⭐ 3 / 一份15小时的单说话人日语失语症语音语料库，包含平行、音位难度高和日常使用句子，用于ASR研究，以44.1 kHz RIFF WAV格式提供。
 * [joyo-kanji-yomi-benchmark-parakeet](https://huggingface.co/datasets/Parakeet-Inc/joyo-kanji-yomi-benchmark-parakeet) - 📥 1k / ⭐ 7 / 一套基准数据集和评估工具包，用于衡量日语G2P、形态分析器以及TTS系统在从文化厅的常用汉字表中朗读汉字时的准确性，包含4,512个汉字-发音对，每个对都有三个标注示例句子，并为多种读法提供详细注释。
 * [jhumaneval](https://huggingface.co/datasets/kogi-jwu/jhumaneval) - 📥 990 / ⭐ 7 / JHumanEval 是 HumanEval 基准的人工翻译日语版本，提供 164 个 Python 编程问题，配有并行的英文和日文注释，用于评估日语 LLM 的代码生成，同时保留原始英文错误。
 * [JQaRA](https://huggingface.co/datasets/hotchpotch/JQaRA) - 📥 981 / ⭐ 21 / 一个用于评估 Retrieval‑Augmented Generation（RAG）的日语 QA 数据集，由 JAQKET 问题和 Wikipedia 段落以及金标准检索相关性标签构建，并在 HuggingFace 和 GitHub 上发布，主要依据 nDCG@10 评分。
 * [jaCappella](https://huggingface.co/datasets/jaCappella/jaCappella) - 📥 945 / ⭐ 11 / 一份日本无伴奏合唱语料库，包含六声部（主旋律、女高音、女低音、中音、低音、嗓音打击乐），涵盖70多首跨流派的歌曲——爵士、朋克摇滚、波萨诺瓦、流行、雷鬼、恩卡、中性、抒情歌、EDM、灵魂/放克，并提供乐谱和可通过 Hugging Face 下载的独立音频。
 * [japanese-anime-speech](https://huggingface.co/datasets/joujiboi/japanese-anime-speech) - 📥 944 / ⭐ 163 / 日本动漫语音数据集提供73,004对音频-文本（总计110小时，已从V1升级至V5），用于提升ASR模型，例如OpenAI的Whisper，按开放许可证提供给所有使用，欢迎署名。
 * [reazonspeech](https://huggingface.co/datasets/reazon-research/reazonspeech) - 📥 920 / ⭐ 142 / ReazonSpeech 是一个免费、FLAC 编码的日语语音语料库，附带转录，提供五种规模，从 8.5 h 到 35,000 h，可通过 Hugging Face 下载，遵循 CDLA‑Sharing‑1.0 许可证，且使用受到《日本著作权法》第30‑4条的限制。
 * [EDINET-Bench](https://huggingface.co/datasets/SakanaAI/EDINET-Bench) - 📥 870 / ⭐ 16 / EDINET‑Bench 是一个日本金融基准，用来评估 LLMs 在诸如会计欺诈检测、盈利预测和行业预测等任务，使用十年的 EDINET‑API 披露报告，提供构建和评估代码，并将数据集重新许可为 PDL 1.0。
 * [Japanese_Documents_Dataset_PDF](https://huggingface.co/datasets/HumynLabs/Japanese_Documents_Dataset_PDF) - 📥 862 / ⭐ 2 / 一套精选的日语PDF集合——包括教科书、研究论文、新闻、公共领域图书和政府文件，旨在用于OCR、文档理解与多语言NLP基准测试，涵盖纵向及混合脚本布局、类型分类，并偏重正式教育和官方材料。
 * [AzurLane-Irodori-TTS-Dataset](https://huggingface.co/datasets/Myduso/AzurLane-Irodori-TTS-Dataset) - 📥 834 / ⭐ 3 / 五位《碧蓝航线》角色的日语游戏内配音台词及官方字幕（约250 MB 的 32 kHz 单声道 16‑bit WAV），附带用于非商业 TTS 训练和 LoRA 微调的元数据。
 * [anime-with-caption-cc0](https://huggingface.co/datasets/alfredplpl/anime-with-caption-cc0) - 📥 823 / ⭐ 25 / AI生成的动漫插图，使用英文提示，并基于Phi‑3 Vision的字幕（英文和日文），已发布到公共领域，供免费使用。
 * [zenz-v2.5-dataset](https://huggingface.co/datasets/Miwa-Keita/zenz-v2.5-dataset) - 📥 821 / ⭐ 21 / 一个190 M对的JSONL数据集，用于日语假名到汉字转换，包含“左上下文–输入–输出”三元组，并预训练模型（medium、small、xsmall）以及AJIMEE-Bench基准测试。该数据集以CC BY‑SA 4.0授权发布，子集来源于Wikipedia和Common Crawl。
 * [JA_Emilia_Yodas_266h](https://huggingface.co/datasets/MrDragonFox/JA_Emilia_Yodas_266h) - 📥 802 / ⭐ 4 / 一份 266 小时的日语音频数据集，由 Scribe v1 和 Facebook Audio Aesthetics 对预过滤进行分类，可在 Hugging Face（https://huggingface.co/datasets/MrDragonFox/JN_Emilia_Yodas_266h_raw_timestamps）获取，并通过 Discord 邀请合作。
 * [nri-fin-reasoning](https://huggingface.co/datasets/nri-ai/nri-fin-reasoning) - 📥 799 / ⭐ 3 / 日语指令数据集，具有 632,636 条多轮样本（约 6.35 B 个 token），并包含 GPT‑OSS‑120b 的推理轨迹，用于跨 135 个金融主题和 20 个通用主题的开放式、数学、写作和 MCQA 任务，旨在微调 LLM 在金融领域的推理能力。
 * [oasst2-33k-ja](https://huggingface.co/datasets/llm-jp/oasst2-33k-ja) - 📥 775 / ⭐ 13 / LLM‑jp 提供了一个日语指令调优数据集，该数据集是 DeepL 翻译自 oasst2 的英文子集（来自 kunishou/oasst2‑135k‑ja），并由 Kiyomaru 和 Kodama 编译。
 * [mc4-ja-filter-ja-normal](https://huggingface.co/datasets/izumi-lab/mc4-ja-filter-ja-normal) - 📥 766 / ⭐ 5 / 数据集卡片详细说明了日语变体 “mc4‑ja‑filter‑ja‑normal”，后续信息正在待补充。
 * [JA-VG-VQA-500](https://huggingface.co/datasets/SakanaAI/JA-VG-VQA-500) - 📥 750 / ⭐ 17 / JA‑VG‑VQA‑500 是日本 Visual Genome VQA 数据集的 500 份样本子集，采用 CC BY 4.0 许可，用于基准测试 EvoVLM‑JP‑v1‑7B。
 * [JaMARD](https://huggingface.co/datasets/elyza/JaMARD) - 📥 735 / ⭐ 11 / JaMARD 是一个高质量的日语数学问题数据集，具有已验证的链式思考推理，由使用 Qwen2-7B-Instruct 将英文来源（PRM800K、GSM8K）翻译并筛选出正确答案后创建。
 * [ABEJA-CC-JA](https://huggingface.co/datasets/kajuma/ABEJA-CC-JA) - 📥 730 / ⭐ 3 / Hugging Face 镜像的 ABEJA‑CC‑JA 数据集，托管在 OpenData AWS 注册表上，并链接到 Abeja 的技术博客。
 * [Wikipedia-Vision-JA](https://huggingface.co/datasets/turing-motors/Wikipedia-Vision-JA) - 📥 715 / ⭐ 15 / 一个包含维基百科日语文章的JSONL数据集，每条记录通过URL和哈希链接到最近的图片，并提供标题、文章文本以及CC‑BY‑SA 4.0许可。
 * [Hadou-Voice-Dataset](https://huggingface.co/datasets/hadou1225/Hadou-Voice-Dataset) - 📥 685 / ⭐ 2 / 由哈多制作的日语语音数据集，包含966段“Calm Voice”片段（约114分钟）和424段“ITA Corpus”片段（约39分钟），可用于 AI 训练、TTS、声音转换、LoRA 创建或直接在任何项目中使用，并可选择性署名。
 * [japanese-casual-conversational-speech-golden-dataset-preview](https://huggingface.co/datasets/HTH-inc/japanese-casual-conversational-speech-golden-dataset-preview) - 📥 677 / ⭐ 2 / 60小时的商业授权日语口语数据集，包含真实非剧本对话，通道分离立体声用于说话人识别，预先划分并人工核实的发言及 JSONL 转录，价格亲民。
 * [Wiki-JA-Pair](https://huggingface.co/datasets/llm-jp/Wiki-JA-Pair) - 📥 675 / ⭐ 2 / 由 jawiki-20250501 文章构建的日本维基百科图像说明数据集，包含1,054,434个唯一（图片，说明）对和1,047,565张已下载图片，附有尺寸、哈希值、页面信息等元数据，并且下载成功率为99.35%。
 * [AnimuSubtitle-JP](https://huggingface.co/datasets/KaraKaraWitch/AnimuSubtitle-JP) - 📥 670 / ⭐ 5 / 一份采用 Advanced SubStation Alpha（SSA/ASS）格式的日本动漫字幕数据集，可通过 `ass` Python 库或像 Aegisub 这样的字幕编辑器使用，按 ODC‑BY 许可协议发布。
 * [japanese-corpus-categorized](https://huggingface.co/datasets/kanhatakeyama/japanese-corpus-categorized) - 📥 659 / ⭐ 3 / 一个清理过的日语网络语料库（例如 mc4‑ja），通过无监督学习聚成大约10,000组，可用于合法分析，只在“out”文件夹中列出一些 Parquet 格式的文件，并可通过 Git LFS 下载。
 * [makise-kurisu-vn-voicelines](https://huggingface.co/datasets/zhonglongbao/makise-kurisu-vn-voicelines) - 📥 658 / ⭐ 7 / 使用 Whisper Large‑V2 对视频中的 Makise Kurisu VN 对话进行转录，并用 pydub 将文本拆分为片段；未清理的文本用于 TTS 模型训练，且不属于作者。
 * [KokushiMD-10](https://huggingface.co/datasets/humanalysis-square/KokushiMD-10) - 📥 643 / ⭐ 8 / KokushiMD-10 是一个多语言基准，面向十种日本医疗专业，提供文本和图像的单选、多选、计算以及填空题，并附有思路链解释，可分为独立的日语、英语或混合拆分。
 * [japanese-singing-voice](https://huggingface.co/datasets/tts-dataset/japanese-singing-voice) - 📥 641 / ⭐ 2 / 一个 1,000 小时的日本歌唱声音数据集（约 73 GB），采用 WebDataset 格式用于训练 SVC 模型，包含 15,311 个 MP3 文件，并附有丰富的 YouTube 元数据和质量评分。
 * [Galgame_Speech_ASR_16kHz](https://huggingface.co/datasets/litagin/Galgame_Speech_ASR_16kHz) - 📥 632 / ⭐ 50 / Galgame_Speech_ASR_16kHz 是一个 16 kHz 的 ASR 数据集，包含 3.75 百万对（≈5,354 小时），源自 Galgame_Dataset，遵循 GPL v3.0，禁止商业使用，并要求任何训练的模型必须开源（可选引证）。
 * [cc100-ja](https://huggingface.co/datasets/range3/cc100-ja) - 📥 629 / ⭐ 24 / cc100-ja 是 cc100 数据集日语部分的集合，提供为分片的 Parquet 文件。
 * [mbpp-ja](https://huggingface.co/datasets/llm-jp/mbpp-ja) - 📥 617 / ⭐ 3 / 一个使用 DeepL 和原始 mbpp 数据集（在 HuggingFace 与 GitHub 上的链接）的日语合作项目 “mbpp‑ja LLM‑jp”，作者包括 Namgi Han、Masatoshi Otake、Shintaro Ozaki、Yusuke Miyao，联系方式 llm-jp(at)nii.ac.jp。
 * [wikipedia-passages-jawiki-embeddings](https://huggingface.co/datasets/hotchpotch/wikipedia-passages-jawiki-embeddings) - 📥 606 / ⭐ 3 / 日语维基百科句子被转换为各种嵌入和 FAISS 索引，提供 Hugging Face Space 演示、转换脚本，以及对搜索、问答和 OpenAI text-embedding-3-small 在 RAG 中的评估；嵌入模型为 OpenAI‑licensed，其他为 CC‑BY‑SA‑4.0。
 * [EliteVoiceProject](https://huggingface.co/datasets/Elite35P-Server/EliteVoiceProject) - 📥 605 / ⭐ 13 / 非官方的Hololive VTuber樱井美子（Sakura Miko）语音数据集，用于语音识别研究，按来源平台组织并分为训练/测试文件夹，使用受 Hololive 粉丝创作指南约束，版权归 Cover Corp 所有。
 * [2ch.sc](https://huggingface.co/datasets/DSULT-Core/2ch.sc) - 📥 582 / ⭐ 3 / 大规模日本匿名论坛语料库，从 2ch.sc/2ch.net 抓取，存为压缩的 JSONL 文件，每条线程记录包含 ID、标题、地区、板块名称、回复数，以及一个帖子数组，数组中每个帖子包含用户、邮件、日期、正文和可选的帖子标题。
 * [rakuda-questions](https://huggingface.co/datasets/yuzuai/rakuda-questions) - 📥 577 / ⭐ 8 / Rakuda 提供 40 道日语问题——开放式的历史、社会与政府问题，以及针对地理的特定问题——用于对日本 AI 助手进行基准测试，类似于 vicuna‑eval，并且可以使用 `datasets.load_dataset` 加载。
 * [JGLUE](https://huggingface.co/datasets/llm-book/JGLUE) - 📥 569 / ⭐ 16 / 用于《大型语言模型简介》一书的 JGLUE 数据集数据卡，来源于原始仓库，代码采用 CC BY‑SA 4.0 许可证，数据按发行者的许可协议，引用 Kurihara & Kawahara（日本语），并基于 Shunsuke Kitada 的仓库构建。
 * [arknights_voices_jp](https://huggingface.co/datasets/deepghs/arknights_voices_jp) - 📥 558 / ⭐ 5 / Arknights Waifus的JP Voice‑Text数据集：10,905条日语配音片段（总计26.3小时，平均8.7秒），来自单一角色，可用于微调或评估ASR/ASV模型。
 * [cv-corpus-17.0-ja-client_id-grouped](https://huggingface.co/datasets/masuidrive/cv-corpus-17.0-ja-client_id-grouped) - 📥 554 / ⭐ 2 / Japanese Common Voice 17.0 子集已过滤为 649 个客户端 ID，每个拥有 30–300 个样本，按 8:2 分为训练/验证集，批量为 1,000‑样本 Parquet 文件，总计 45,668 个样本（CC0 许可）。
 * [vntl-leaderboard](https://huggingface.co/datasets/lmg-anon/vntl-leaderboard) - 📥 552 / ⭐ 44 / 一个排行榜，按语义准确度对大型语言模型进行排名，用于将日文视觉小说翻译成英文。该排行榜使用256个样本的余弦相似度，并报告 chrF 分数，以与 Sugoi Translator、Google Translate、Naver Papago 和 Alibaba Translate 等工具进行比较。
 * [Japanese-Heron-Bench](https://huggingface.co/datasets/turing-motors/Japanese-Heron-Bench) - 📥 546 / ⭐ 11 / Japanese‑Heron‑Bench 是一个日语 VLM 基准测试，由七个子类别的21张图片组成，每张图片配有三类问题（Conversation、Detail、Complex），共计102个查询，全部采用 CC BY 许可证。
 * [Qiita-1.07M](https://huggingface.co/datasets/OmniAICreator/Qiita-1.07M) - 📥 542 / ⭐ 3 / 包含1,074,174篇Qiita文章的数据集。
 * [JaGovFaqs-22k](https://huggingface.co/datasets/matsuxr/JaGovFaqs-22k) - 📥 540 / ⭐ 30 / 由手工从政府网站提取的日本 FAQ 数据集，采用 CC-BY-4.0 许可，旨在用于大型语言模型的指令调优和 RAG 测试，提供高质量问答对及来源 URL。
 * [reranker-scores](https://huggingface.co/datasets/hpprc/reranker-scores) - 📥 516 / ⭐ 4 / 提供了一个日语搜索/问答数据集，其中包含按查询计算的分数，这些分数是由五个多语言/日语重排序器（例如 BAAI/bge‑reranker‑v2‑m3、Alibaba‑NLP/gte‑multilingual‑reranker‑base）计算的，数据集包括每个查询约200个正例和负例文档的平均分数。
 * [JFWIR](https://huggingface.co/datasets/hotchpotch/JFWIR) - 📥 512 / ⭐ 4 / JFWIR 是一个大规模的日语信息检索数据集，包含超过6400万份文档-查询对——来自高质量教育网页内容生成，具有七种查询类型和难负样本，以提升对比学习并在 JQaRA、MIRACL(ja)、jsquad 和 JaCWIR 等任务上进行基准测试。
 * [sentence_transformer_japanese](https://huggingface.co/datasets/hotchpotch/sentence_transformer_japanese) - 📥 511 / ⭐ 7 / 将日语数据集重新格式化为适合 SentenceTransformers 的列和结构，并根据 RelRank 分数从多个 HuggingFace 来源过滤成正样本（≥0.7）和负样本（≤0.3）的对，用于对比学习。
 * [japanese2010](https://huggingface.co/datasets/hatakeyama-llm-team/japanese2010) - 📥 509 / ⭐ 4 / A 2010 Japanese Web Corpus, uploaded to HuggingFace and licensed for research per the 2009 copyright reform, 包含来自基于形态学的解析和转换脚本的自动标点化文本。
 * [Hachi-Alpaca](https://huggingface.co/datasets/HachiML/Hachi-Alpaca) - 📥 486 / ⭐ 16 / 一份日语 Alpaca 风格的合成数据集，使用 mistralai/Mixtral‑8x22B‑Instruct‑v0.1 创建，并通过 Deepinfra 进行细化，其中“_cleaned”条目已在 Apache 2.0 许可证下验证了指令清晰度、语言一致性和相关性。
 * [databricks-dolly-15k-ja](https://huggingface.co/datasets/llm-jp/databricks-dolly-15k-ja) - 📥 477 / ⭐ 18 / Databricks‑dolly‑15k‑ja 数据集是 DeepL 翻译的日本语版 databricks‑dolly‑15k，用于指令调优，由日本 LLM‑jp 项目创建，并由 Hirokazu Kiyomaru、Hiroshi Matsuda、Jun Suzuki、Namgi Han、Saku Sugawara、Shota Sasaki、Shuhei Kurita、Taishi Nakamura、Takashi Kodama 和 Takumi Okamoto 撰写。
 * [oscar2301-ja-filter-ja-normal](https://huggingface.co/datasets/izumi-lab/oscar2301-ja-filter-ja-normal) - 📥 476 / ⭐ 6 / 数据集简介：“oscar2301‑ja‑filter‑ja‑normal”，是 Oscar 语料库的日语过滤版和普通子集。
 * [scaling-data-constrained-llms](https://huggingface.co/datasets/llm-jp/scaling-data-constrained-llms) - 📥 473 / ⭐ 5 / 包含日语和英语网络语料库的集合——包括一个 9 B‑token 日语集（JA‑WEB‑9B）、63 B‑token 英语和日语集（EN‑WEB‑63B、JA‑WEB‑63B）以及合成版本，如改写版 JA‑PARAPHRASE‑63B、指令式 JA‑INSTRUCT‑63B 和翻译版 JA‑TRANSLATE‑63B——用于在数据受限环境下研究日语 LLM 预训练的数据增强。
 * [awesome-japanese-corpus](https://huggingface.co/datasets/nakasyou/awesome-japanese-corpus) - 📥 466 / ⭐ 1 / 一份日本文本的 Parquet 语料库，将四个数据源规范化为三列（text、from_license 等），采样自 FineWeb 和预先下载的公共数据集（hotchpotch/fineweb-2‑edu‑japanese，ruggsea/infini-news-corpus，turing-motors/MOMIJI，AhmedSSabir/Japanese-wiki-dump-sentence-dataset）并包含许可元数据，排除空字符串和图像二进制。
 * [JAMMEval](https://huggingface.co/datasets/llm-jp/JAMMEval) - 📥 464 / ⭐ 5 / JAMMEval 是七个日本 VQA 数据集的精炼基准，经过两轮人工注释以消除歧义和非视觉问题，能够为多模态日本任务提供对视觉‑语言模型的可靠评估。
 * [sumi-ja-pii-corpus](https://huggingface.co/datasets/NagaYu/sumi-ja-pii-corpus) - 📥 460 / ⭐ 2 / 一个维护的合成日语个人身份信息（PII）语料库，使用种子随机数生成器产生逼真的姓名、地址、电话号码、电子邮件、出生日期、银行账户、会员编号和类似 My‑Number 的字符串，并故意无效化卡号和 My‑Number 校验，以测试 Sumi PII 检测器。该语料库包含常见的混淆案例，例如名词形式的姓氏或看起来像地址的地名。
 * [JEMHopQA](https://huggingface.co/datasets/sbintuitions/JEMHopQA) - 📥 455 / ⭐ 4 / 日语多跳问答数据集（JEMHopQA），提供问题、答案和连接两篇维基百科文章的半结构化推导步骤，更新了推导格式，并在多个版本发布中扩展了答案集合。
 * [llm-jp-eval](https://huggingface.co/datasets/llm-book/llm-jp-eval) - 📥 450 / ⭐ 3 / 本数据集说明书用于本书《Introduction to Large‑Scale LLM II》中的 ja‑vicuna‑qa‑benchmark，并由 llm‑jp‑eval 创建，供跨数据集日语 LLM 评估使用（Apache 2.0）。
 * [oscor-2301-ja-text-content](https://huggingface.co/datasets/ayousanz/oscor-2301-ja-text-content) - 📥 446 / ⭐ 2 / 从 OSCOR-2301-ja JSON 文档的 “content” 字段中提取的文本文件，由一个 Python 脚本生成，该脚本解析每一行 JSON 并将 content 值写入输出文件。
 * [cc100-ja-documents](https://huggingface.co/datasets/hotchpotch/cc100-ja-documents) - 📥 442 / ⭐ 4 / cc100 数据集的日语文档级版本，来自 HuggingFace 的行分割数据合并，并按原始 cc100 条款授权。
 * [Japanese-Eroge-Voice](https://huggingface.co/datasets/NandemoGHS/Japanese-Eroge-Voice) - 📥 439 / ⭐ 38 / 一个时长为409小时的日本 eroge 语音数据集，使用 2-pass loudnorm（‑23 LUFS，‑1 dB 峰值，11 LRA）处理，已由 litagin/anime-whisper 转录、匿名化，存储为 WebDataset（FLAC、JSON、TXT），主要包含女性声音，可能存在 AI 转录错误，并采用 MIT 许可证用于学术研究。
 * [spoken-magpie-ja](https://huggingface.co/datasets/Atotti/spoken-magpie-ja) - 📥 437 / ⭐ 3 / 用于 Spoken‑magpie LLM 的日语指令调优数据集，使用 CosyVoice2 TTS 在10台 NVIDIA H200 GPU 上构建，包含多样的说话人声音和针对 500 字符以内提示的音频响应，共有 50 条示例条目向公众公开。
 * [japanese-math-synthetic-108k](https://huggingface.co/datasets/yamaTK/japanese-math-synthetic-108k) - 📥 435 / ⭐ 2 / 一个干净、去重的日本中学到高中IIIC数学题目数据集，由GPT-OSS 120B生成并验证，包含108,710道题目及其主题/关键词元数据、规划提示、逐步推理、求解器解答和模型生成答案。
 * [kaken-trans-ja-en](https://huggingface.co/datasets/hpprc/kaken-trans-ja-en) - 📥 413 / ⭐ 11 / 来自 llm-jp-corpus-v3 的 kaken 子集的日文文本，使用 Qwen/Qwen2.5‑32B‑Instruct 翻译成英文，并以 CC‑BY 4.0 许可发布为开放的日英平行语料库，该许可继承了原始数据集的条款。
 * [SyntheticText](https://huggingface.co/datasets/kanhatakeyama/SyntheticText) - 📥 411 / ⭐ 2 / 来自 Wikibooks、Wikipedia、Cosmopedia、判例数据以及大型 parquet 文件（数十 GB）的文本摘录的随机集合，这些文件已使用 phi3 重新生成，需要 git‑lfs 完整下载，并部分使用 TSUBAME4.0 超算进行某些计算。
 * [CAT-Thinking-Dataset](https://huggingface.co/datasets/cyberagent/CAT-Thinking-Dataset) - 📥 402 / ⭐ 4 / 用于训练日语推理模型 CAT-Thinking 的数据集，包含多个精心策划的 RL 和指令遵循子集（例如 Swallow-Nemotron、Big-Math-RL、DAPO-Math、rStar-Coder、AReaL-boba-2-RL-Code、xlam-function-calling、extraction-wiki-ja、magpie），配有轨迹提示和完成，全部采用 CC BY 4.0 许可。
 * [MOMIJI](https://huggingface.co/datasets/turing-motors/MOMIJI) - 📥 401 / ⭐ 21 / 一个名为MOMIJI的日语网页文档和图像数据集（≈5600万页，1100亿字符，2.49亿张图片），旨在训练视觉语言模型，并配有交互式可视化工具和用于生成文本字段的实用脚本。
 * [Japanese_Spontaneous_Conversation_Training_Dataset](https://huggingface.co/datasets/MagicHub/Japanese_Spontaneous_Conversation_Training_Dataset) - 📥 400 / ⭐ 2 / 一份在移动设备上录制的10小时日语口语对话数据集，用于非商业学术用途，强调真实对话，并要求引用北京魔法数据技术发布的《Japanese Duplex Conversation Training Dataset》（2025）。
 * [llm-jp-chatbot-arena-conversations](https://huggingface.co/datasets/llm-jp/llm-jp-chatbot-arena-conversations) - 📥 396 / ⭐ 10 / 包含模型 ID、对话记录、评审员 ID、语言标签、OpenAI 审查输出、时间戳以及无个人身份信息（PII）的内容，用于安全研究的 2,541 条日语 LLM 聊天机器人对话数据集，附有成对的人类偏好投票。
 * [Creative-Writing-Dataset](https://huggingface.co/datasets/DataPilot/Creative-Writing-Dataset) - 📥 393 / ⭐ 2 / 合成日语创作数据集，源自 Aratako/Japanese-Creative-Writing-39.6k，由 Kimi K2.5（高推理力度）通过 SDG‑LOOM 重新生成，包含 1–2 回 JSONL 对话，内容受 R15 限制，附有详细推理轨迹和质量指南，按 ODC‑BY 发布。
 * [DEJIMA-dataset](https://huggingface.co/datasets/MIL-UT/DEJIMA-dataset) - 📥 387 / ⭐ 6 / DEJIMA 是一个大规模的日语图像数据集，包含 388 万个图像-标题对和 388 万个图像-问题-答案对，通过严格过滤、去重、检测驱动证据提取以及基于 LLM 的在 grounding 约束下生成标题/视觉问答，并为每项任务提供多种精心策划的变体。
 * [oasst1-21k-ja](https://huggingface.co/datasets/llm-jp/oasst1-21k-ja) - 📥 385 / ⭐ 17 / oasst1‑21k‑ja 是由 DeepL 从英文 OASST1 子集派生的日语指令调优数据集，透过日本 LLM‑jp 合作项目创建；请联系 llm‑jp@nii.ac.jp，作者包括 Kiyomaru、Matsuda、Suzuki、Han、Sugawara、Sasaki、Kurita、Nakamura、Kodama 和 Okamoto。
 * [wikipedia-ja-20230720](https://huggingface.co/datasets/izumi-lab/wikipedia-ja-20230720) - 📥 384 / ⭐ 15 / ‘wikipedia-ja-20230720’ 日本维基百科快照的数据集卡。
 * [Japanese-Creative-Writing-GLM4.5](https://huggingface.co/datasets/Aratako/Japanese-Creative-Writing-GLM4.5) - 📥 384 / ⭐ 5 / 一个约8,000条项目的日语创意写作提示和GLM‑4.5回应的数据集，提取自Aratako/Japanese-Creative-Writing-39.6k，包括OpenAI风格消息、指令、输出、随机系统提示，一些NSFW内容，以MIT许可发布。
 * [CABankSakuraCHJP](https://huggingface.co/datasets/Fhrozen/CABankSakuraCHJP) - 📥 383 / ⭐ 2 / 日语电话语音语料库（CallHome），包含美国120名参与者的200个录音通话，已转写并分为80个训练集、20个开发测试集和100个评估测试集，可通过 DOI 10.21415/T5H59V 获取。
 * [JAQKET](https://huggingface.co/datasets/kumapo/JAQKET) - 📥 383 / ⭐ 5 / 一份日语开放域问答数据集JAQKET，提供了多项选择题风格的问答（v1.0）和自由文本答案生成（v2.0），v1.0包含13 061个训练样本和271个验证样本，v2.0包含2 154个训练样本和1 164个验证样本。
 * [jawiki](https://huggingface.co/datasets/hpprc/jawiki) - 📥 383 / ⭐ 18 / 一份 NLP‑ready dataset，包含从 2024 年 1 月的 HTML dump 中提取的 Wikipedia articles，保留段落结构、元数据（如 disambiguation、sexual、violent flags、templates、timestamps）以及托管在 GitHub 上的 extraction scripts。
 * [nagatoro-sound](https://huggingface.co/datasets/ezfiez/nagatoro-sound) - 📥 382 / ⭐ 2 / 一套140条片段的日语声音数据集，来自《直角小妹》中的菜鸟宫谷久美，为RVC、So-VITS-SVC、TTS微调和音频自编码器进行AI训练。
 * [manga109-segmentation](https://huggingface.co/datasets/mayocream/manga109-segmentation) - 📥 382 / ⭐ 6 / Manga109 Segmentation 是一个 v2.0.0 仅注释的数据集，提供漫画文字、拟声词气泡、面板、包含关系和日语转录的 COCO RLE 掩码，并更新了监督文本掩码、清理过的正样本以及书籍无关划分；图像需单独从 Manga109 集合中获取。
 * [girlsfrontline_voices_jp](https://huggingface.co/datasets/deepghs/girlsfrontline_voices_jp) - 📥 377 / ⭐ 10 / 日本语音文本语料库，包含12,508条录音（总计约20.9小时），来自《少女前线》中的“waifus”，每个文件仅包含一位配音演员，用于微调和评估ASR/ASV模型。
 * [japanese_alpaca_data](https://huggingface.co/datasets/fn-aka-mur/japanese_alpaca_data) - 📥 376 / ⭐ 16 / 数据集“japanese_alpaca_data”基于masa3141的Japanese‑Alpaca‑LORA工作，提供了一个精心策划的日语 Alpaca 数据集，用于研究和应用。
 * [JParaCrawl-Filtered-English-Japanese-Parallel-Corpus](https://huggingface.co/datasets/Verah/JParaCrawl-Filtered-English-Japanese-Parallel-Corpus) - 📥 366 / ⭐ 3 / 一份经过精心挑选的日语到英语语料库，从 JParaCrawl 中清理而来，由合并后的 Mistral‑Instruct/StableLM 模型评估，该模型仅接受高质量翻译，拒绝任何不完整或不准确的翻译。
 * [Umamusume-voice-transcription](https://huggingface.co/datasets/TLME/Umamusume-voice-transcription) - 📥 354 / ⭐ 9 / 一份用于《偶像大师 灰姑娘女孩》的转录数据集，包含77个角色的语音与对应的音频片段，总时长约为12,000秒，共计50匹命名马。
 * [steinsgate-voice](https://huggingface.co/datasets/ntaquan0125/steinsgate-voice) - 📥 354 / ⭐ 4 / 一个精心策划的 STEINS;GATE 语音数据集，包含从 .mpk 文件中提取的对话配对、自动文本-音频映射（不完整且未经验证）、使用说明以及版权责任免责声明。
 * [llm-jp-instructions](https://huggingface.co/datasets/llm-jp/llm-jp-instructions) - 📥 353 / ⭐ 10 / llm‑jp‑instructions 是一个手工整理的日语指令数据集（v1.0），提供训练、验证和测试拆分，可通过 load_dataset 访问。
 * [JetCopper-10B](https://huggingface.co/datasets/sudy-super/JetCopper-10B) - 📥 349 / ⭐ 6 / JetCopper‑10B 是一个日本文本语料库，约 4.7 十亿个标记（再加上 0.9 十亿英文代码），来源于 CC‑100、OSCAR‑2301、HPLT v1.2 和 wiki40b‑ja，在清洗和去重后用于预训练 Contrail‑200m‑64k，以供 LOCAL AI HACKATHON #000 calm2‑chat 使用，虽然它缺少句子边界和困惑度过滤。
 * [Synthetic-JP-Preference-Dataset-Qwen2.5_72B-191k](https://huggingface.co/datasets/Aratako/Synthetic-JP-Preference-Dataset-Qwen2.5_72B-191k) - 📥 348 / ⭐ 6 / 一份由五个公开模型和 Qwen/Qwen2.5‑72B‑Instruct‑GPTQ‑Int8 构建的 190,854 项日语合成偏好数据集，使用两种顺序的配对判断仅挑选一致的配对，并主要采用 Apache 2.0 许可证，但受 Qwen 许可约束用于模型训练。
 * [swallow-magpie-ultra-v0.1](https://huggingface.co/datasets/tokyotech-llm/swallow-magpie-ultra-v0.1) - 📥 343 / ⭐ 5 / 一套日英指令调优数据集（每类 42k 对），作为 Swallow‑Magpie‑Ultra‑v0.1 的一部分发布，用于训练 tokyotech‑llm 模型，来源于 magpie‑ultra‑v0.1，并具有平均良好的质量。
 * [voicebench-ja](https://huggingface.co/datasets/sbintuitions/voicebench-ja) - 📥 337 / ⭐ 9 / 一份数据集通过对三个基准（Elyza‑tasks‑100、M‑IFEval、JamC‑QA）的样本应用 TTS，定量比较语音输入和文本输入在语音语言模型中的智能与推理差异。该数据集生成四个子集——Elyza、Spoken‑Elyza、M‑IFEval 和 JamC‑QA，共包含 1,452 个可用的音频示例，采用 CC BY‑SA 4.0 许可证供非商业使用。
 * [asr-ja-bench](https://huggingface.co/datasets/third-intelligence/asr-ja-bench) - 📥 335 / ⭐ 3 / 本仓库记录了日本 ASR 基准 “asr‑ja‑bench” 的校正转录集，详细说明了从 JSUT、JVNV、TEDxJP‑10K、FLEURS 和 SpeechBSD 中包含的样本、所应用的标签修复、哈希检查以及版本化结果（Haas‑ja‑v1.0），并指出由于许可限制，不会重新分发音频或转录文本。
 * [alpaca_jp_python](https://huggingface.co/datasets/HachiML/alpaca_jp_python) - 📥 332 / ⭐ 8 / 由 mistralai/Mixtral-8x22B-Instruct-v0.1 创建的日本 Alpaca 风格合成数据集，并通过 Deepinfra 进行细化，其中 “_cleaned” 版本已经过语言一致性和相关性的审核。
 * [snow_simplified_japanese_corpus](https://huggingface.co/datasets/SNOW-NLP/snow_simplified_japanese_corpus) - 📥 325 / ⭐ 21 / 用于日英文本简化和翻译的 SNOW T15/T23 日语简化语料库数据卡，包含 50 k 条手工对齐的原文、简化日语（≤2 k‑词汇量）和英语翻译记录，以及 35 k 条扩展集。
 * [wrime](https://huggingface.co/datasets/shunk031/wrime) - 📥 324 / ⭐ 27 / WRIME 数据集是一个包含 42,200 条帖子的日本语集合，帖子已为作者、三位读者及其平均值标注了 Plutchik 的八种情感，结构为 40k 训练集、1.2k 验证集和 2k 测试集，用于情感分析任务。
 * [oasst1-89k-ja](https://huggingface.co/datasets/kunishou/oasst1-89k-ja) - 📥 315 / ⭐ 26 / 此仓库托管了 OpenAssistant/oasst1 数据集的日语翻译，包括带有错误标记的自动翻译条目，大约 2,000 条人工修正，一个基于聊天格式的子集，以及将数据转换为用于微调的指令-输出对的脚本。
 * [jsick](https://huggingface.co/datasets/hpprc/jsick) - 📥 313 / ⭐ 9 / JSICK 是一个日英 NLI 和 STS 数据集，基于翻译 SICK 语料库创建，包含一个压力测试集合，用以检验词序和格助词处理，共有 1,666、797 与 1,006 对句子用于不同的语法关系。
 * [Galgame_Speech_SER_16kHz](https://huggingface.co/datasets/litagin/Galgame_Speech_SER_16kHz) - 📥 310 / ⭐ 21 / 104 GB、370 万文件的 Galgame 语音数据集，采样率 16 kHz，带情感标签（由 LLM 自动标注，准确性未保证），需要符合 GNU GPL v3 协议，禁止商业使用，并要求基于该数据集训练的模型必须开源。
 * [LLaVA-Instruct-150K-JA](https://huggingface.co/datasets/turing-motors/LLaVA-Instruct-150K-JA) - 📥 305 / ⭐ 18 / Japanese LLaVA Instruct 150K 是原始 LLaVA Visual Instruct 150K 数据集的 DeepL 翻译版本，授权为 CC BY‑NC‑4.0，旨在用于日语多模态模型和聊天机器人的研究。
 * [danbooru-ja-tag-pair-20241015](https://huggingface.co/datasets/p1atdev/danbooru-ja-tag-pair-20241015) - 📥 300 / ⭐ 10 / 一个包含150K条目的Danbooru标签与日语翻译配对的数据集（截至2024年10月15日更新），基于扩展的wiki源构建，使用FastText过滤以移除非日语标签，并通过少量示例Calam Chat翻译完成缺失条目。
 * [WAON](https://huggingface.co/datasets/speed/WAON) - 📥 299 / ⭐ 2 / WAON 是一个大型、高质量的日语图文配对数据集，采用尺寸、SigLIP‑score 过滤和去重（按 URL、标题和 pHash）构建，并在 HuggingFace 上以 Apache 2.0 许可证公开，用于信息分析。
 * [liz-nojaloli-ja-ds](https://huggingface.co/datasets/ebisuke/liz-nojaloli-ja-ds) - 📥 296 / ⭐ 3 / 用于训练 ebisuke/liz-nojaloli-ja 的手工整理日语文本数据集，旨在为 RLHF 准备数据，并在 Qiita 上的相关 Python 代码中引用。
 * [OpenSakura-DS-260220-LN-ja-zh-COT-Lilith](https://huggingface.co/datasets/OpenSakura/OpenSakura-DS-260220-LN-ja-zh-COT-Lilith) - 📥 291 / ⭐ 2 / 包含 692,587 行的轻小说数据集（日语 → 中文），附带 COT 推理内容，按 train/arena/reserve/validation/test (70%/5%/5%/10%/10%) 分割，并存储在约 8 GB 的 parquet 文件中。
 * [JA-Multi-Image-VQA](https://huggingface.co/datasets/SakanaAI/JA-Multi-Image-VQA) - 📥 286 / ⭐ 10 / JA‑Multi‑Image‑VQA 是一个包含 39 张图像和 55 对日语问答的多图像 VQA 数据集，采用 Apache 2.0 许可（图像除外）。
 * [Japanese-Medical-VQA-12m](https://huggingface.co/datasets/MIL-UT/Japanese-Medical-VQA-12m) - 📥 282 / ⭐ 7 / Japanese Medical VQA 12M 是一个大规模多模态数据集（≈12 M 样本），包含日语医学图像的原始和增强说明文字，均提供源语言和日语版本，以及生成的 VQA 问答对。该数据集以 Parquet/Webdataset 格式发布，并使用 InternVL3.5 对 Open‑PMC‑18M 进行增强，使用 Qwen3‑30B‑A3B 进行翻译，使用 GPT‑OSS 120B 生成 VQA。
 * [JDocQA-Reasoning](https://huggingface.co/datasets/ricoh-ai/JDocQA-Reasoning) - 📥 282 / ⭐ 7 / 由理光为GENIAC项目发布的日语基准测试JDocQA Reasoning Bench，使用自动化LLM-as-Judge评分，对LMM在复杂图表、表格和图解上的1,286道推理题进行评估。
 * [KokoroChat](https://huggingface.co/datasets/UEC-InabaLab/KokoroChat) - 📥 269 / ⭐ 4 / KokoroChat 是最大的日本心理咨询对话数据集——由 480 名受过训练的辅导员进行 6,589 次角色扮演会话，每次平均 91 条发言——包含丰富、长篇对话，详细的 20 维客户反馈，并支持同理响应生成、对话评估和心理健康语言建模方面的研究，并已被 ACL 2025 接收。
 * [WildGuardTestJP](https://huggingface.co/datasets/sbintuitions/WildGuardTestJP) - 📥 268 / ⭐ 4 / WildGuardTestJP 是一个包含 1,725 个样本的日语评估数据集，经过多阶段精炼管道（Seed‑X‑PPO‑7B、gpt‑oss‑120b、Qwen2.5‑72B‑Instruct、gemma‑3‑27b‑it）忠实翻译自 WildGuardTest，并以 ODC‑BY 许可证在 Hugging Face 上发布。
 * [ner-wikipedia-dataset](https://huggingface.co/datasets/stockmark/ner-wikipedia-dataset) - 📥 267 / ⭐ 15 / 来自维基百科的日语命名实体识别数据集，由 Stockmark Inc. 按 CC‑BY‑SA 3.0 发行。
 * [joyo-kanji-yomi-benchmark](https://huggingface.co/datasets/sbintuitions/joyo-kanji-yomi-benchmark) - 📥 267 / ⭐ 11 / 一项日语 TTS 基准测试，评估所有 2,136 个常用汉字的发音，共 4,378 种读法，使用 13,095 条由母语者验证的句子，每条句子针对单个读法，并标注以便在 MIT 许可证下自动计算 CER。
 * [michiyomi-tokyo-streetscape](https://huggingface.co/datasets/finalvent/michiyomi-tokyo-streetscape) - 📥 266 / ⭐ 3 / 一份东京街景口头化数据集，将1,009,250张Mapillary图像与可见特征的日语文本描述配对，覆盖所有23个区，通过视觉-语言模型在没有外部知识的情况下生成。
 * [Denia_WutheringWave_audio_JA](https://huggingface.co/datasets/yeeko/Denia_WutheringWave_audio_JA) - 📥 262 / ⭐ 2 / 《风暴之海》中的Denia日语配音数据集，提供Parquet+WAV格式的音频剪辑和从Bilibili获取的转录文本，仅用于研究且附有版权声明。
 * [japanese_hh-rlhf-49k](https://huggingface.co/datasets/fn-aka-mur/japanese_hh-rlhf-49k) - 📥 259 / ⭐ 13 / 一个不包含 ng_translation == 1 示例的 kunishou/hh‑rlhf‑49k‑ja 变体，参考原始数据集。
 * [xlsum_ja](https://huggingface.co/datasets/mkshing/xlsum_ja) - 📥 258 / ⭐ 6 / Japanese XL‑Sum subset 通过 PaLM‑2 15-gram 重叠过滤，包含 4,215 训练样本，758 验证样本和 766 测试样本。
 * [Japanese-SFT-Qwen3.8-27B-10K](https://huggingface.co/datasets/Takenoko12345678/Japanese-SFT-Qwen3.8-27B-10K) - 📥 258 / ⭐ 4 / 一个由 Qwen3.8-27B 回答用户生成的问题（来自 llm-jp/magpie-sft-v1.0）创建的 10,043 项日语 SFT 数据集，用于蒸馏更小模型，已过滤掉自指或非日语内容以及个人数据，并以 Apache 2.0 许可。
 * [bbh-ja](https://huggingface.co/datasets/pfnet/bbh-ja) - 📥 257 / ⭐ 3 / 日语BB‑Bench Hard 数据集，包含评估问题（JSON Lines）和链式思维提示（YAML），通过 PLaMo 模型翻译。
 * [u4-table-cell-qa](https://huggingface.co/datasets/stockmark/u4-table-cell-qa) - 📥 254 / ⭐ 2 / 一份多模态日语表格问答数据集，用于从年度证券报告表格中提取直接单元格值，提供图像、带边界框的 OCR 文本、问题和答案，并在 CC BY‑4.0 许可证下发布。
 * [livedoor-news-corpus](https://huggingface.co/datasets/llm-book/livedoor-news-corpus) - 📥 251 / ⭐ 4 / 数据集卡：llm-book/ner-wikinews-dataset，来自 Livedoor News 的日语新闻语料库，按 CC BY‑ND 2.1 JP 许可授权，由 RONWIT 为书籍 “Introduction to Large Language Models” 准备。
 * [ja-stackoverflow](https://huggingface.co/datasets/p1atdev/ja-stackoverflow) - 📥 249 / ⭐ 8 / 一份源自 Stack Overflow 转储的日语 QA 数据集，提供带有 markdown 转换正文（base64 图像已替换）的问答对，包括 ID、分数、标签，以及被接受或最高得分答案文本，并按 CC BY‑SA 4.0 许可发布。
 * [Japanese-Roleplay-Dialogues](https://huggingface.co/datasets/OmniAICreator/Japanese-Roleplay-Dialogues) - 📥 249 / ⭐ 19 / 日本角色扮演对话数据集，过滤后仅包含足够长度的多发布者记录、标准化的发布者名称和均衡的主要发言者，旨在用于机器学习应用。
 * [JamC-QA-V2](https://huggingface.co/datasets/sbintuitions/JamC-QA-V2) - 📥 249 / ⭐ 2 / JamC‑QA‑V2 是一个扩展的日语知识基准，包含五个子类别的多项选择题，对文化、地理、历史、法律、医疗保健和地区身份主题进行各种语言模型的精确匹配准确率评估。
 * [llm-japanese-dataset-vanilla](https://huggingface.co/datasets/izumi-lab/llm-japanese-dataset-vanilla) - 📥 244 / ⭐ 35 / 一份去除了 izumi-lab 的 llm-japanese-dataset 中英日翻译数据的日本聊天数据集，旨在通过 LoRA 对日本 LLM 进行指令-响应任务的微调，并以 CC‑BY‑SA 4.0 发布。
 * [llmjp-kaken](https://huggingface.co/datasets/hpprc/llmjp-kaken) - 📥 241 / ⭐ 6 / 已将 llm‑jp‑corpus‑v3 的 kaken 子集转换为 Hugging Face 格式，在可从提供的 URL 检索时，为每个条目添加其原始文章标题，并授权使用 CC‑BY 4.0。
 * [hh-rlhf-12k-ja](https://huggingface.co/datasets/llm-jp/hh-rlhf-12k-ja) - 📥 240 / ⭐ 15 / 一个使用DeepL翻译的日语版人类偏好数据集，源自hh‑rlhf，由日本的LLM‑jp合作项目创建。
 * [real-persona-chat](https://huggingface.co/datasets/nu-dialogue/real-persona-chat) - 📥 239 / ⭐ 27 / RealPersonaChat 是一个约 14,000 条对话的日语语料库，包含说话者人格和个性特征，提供逐句数据（带评估分数）以及说话者元数据（人设、五大人格得分、人口统计信息）。
 * [RAG-Evaluation-Dataset-JA](https://huggingface.co/datasets/allganize/RAG-Evaluation-Dataset-JA) - 📥 237 / ⭐ 37 / 通过发布数据集、自动评估框架以及 Claude 3.5‑Sonnet、GPT‑4o 等模型的比较结果，提供跨金融、电信、制造、公共、零售五个行业领域的日语 RAG 基准。
 * [japanese-mail-bench](https://huggingface.co/datasets/pfnet/japanese-mail-bench) - 📥 227 / ⭐ 3 / Japanese‑Mail‑Bench 是一个包含 500 条项目的日语商务邮件生成基准，用参考答案在 1–5 的自然度和适当性尺度上评估 LLM，JSONL 数据包括场景属性，如发件人/收件人关系、目的、言语行为以及交互类型。
 * [AutoGeneratedJapaneseQA](https://huggingface.co/datasets/hatakeyama-llm-team/AutoGeneratedJapaneseQA) - 📥 222 / ⭐ 3 / 使用 Mixtral‑8x22B Instruct 模型从各种 CC-BY 或 Apache‑2.0 许可的来源生成自动化问答对，随机抽取片段以降低相似度并建议进行清理，按 CC‑BY‑SA‑3.0 许可证发布。
 * [OpenSakura-DS-260220-LN-ja-zh-ALIGNED-Eve](https://huggingface.co/datasets/OpenSakura/OpenSakura-DS-260220-LN-ja-zh-ALIGNED-Eve) - 📥 219 / ⭐ 2 / 7.5 GB、631,009 行的日语到中文轻小说翻译数据集，采用 OpenSakura ALIGNED 格式，划分为训练集、验证集、测试集以及竞技/预留集，并包含文本、元数据和生成参数的 schema 字段。
 * [jsnli](https://huggingface.co/datasets/shunk031/jsnli) - 📥 216 / ⭐ 5 / 日语 SNLI（JSNLI）数据集——TSV 格式、形态学分段的英文 SNLI 基准翻译，包含 548k 对训练样本（已过滤和未过滤）以及 3,916 对测试样本，遵循 CC BY‑SA 4.0 协议。
 * [ja-dictation-bench](https://huggingface.co/datasets/sayonaratype/ja-dictation-bench) - 📥 216 / ⭐ 2 / 由CACTUS TOKYO Inc. 提供的日本语听写基准，包含 786 条合成语音录音（VOICEVOX、Azure TTS、Polly）和 131 个测试案例，用于评估语音转文本准确性及格式化，并依据四层评分标准进行评估，所有数据仅供评估使用。
 * [humaneval-ja-v0.6](https://huggingface.co/datasets/HachiML/humaneval-ja-v0.6) - 📥 214 / ⭐ 3 / 数据集卡片，详细说明 “humaneval‑ja” 日语编程评估数据集。
 * [Medical-o1-Reasoning-SFT-Japanese](https://huggingface.co/datasets/ronantakizawa/Medical-o1-Reasoning-SFT-Japanese) - 📥 214 / ⭐ 3 / 对 FreedomIntelligence/medical‑o1‑reasoning‑SFT 数据集（19,688 条条目）的日语翻译，使用 GPT‑4o‑mini 通过 OpenAI Batch API 创建，保留了问题、链式思考推理和答案的日文及原始英文版本。
 * [covid_tweets_japanese](https://huggingface.co/datasets/community-datasets/covid_tweets_japanese) - 📥 213 / ⭐ 2 / COVID‑19 日本推特数据集提供了日本推文 ID 与评估码（63–68），用于标识 COVID‑19 相关性以及事实/观点状态，从而支持文本分类研究。
 * [alt-parallel-en-ja](https://huggingface.co/datasets/hpprc/alt-parallel-en-ja) - 📥 211 / ⭐ 5 / ALT平行语料库日英子集，从亚洲语言树库（ALT）使用Hugging Face数据提取，引用IEEE。
 * [wiki40b_ja](https://huggingface.co/datasets/fn-aka-mur/wiki40b_ja) - 📥 202 / ⭐ 6 / 由Guo, Mandy；Dai, Zihang；以及Vrandečić, Denny 所著的 Wiki40B 数据集的日语子集已被重新格式化。
 * [JDocQA](https://huggingface.co/datasets/shunk031/JDocQA) - 📥 202 / ⭐ 11 / 日本文档基础问答数据集（JDocQA），包含5,504份PDF文件和11,600个日语问答对，涵盖是/否、事实类、数值类以及开放式问题，包括图像及不可回答的情况。
 * [callhome-ja-plus](https://huggingface.co/datasets/ayousanz/callhome-ja-plus) - 📥 202 / ⭐ 2 / 一个将 JA‑callhome 音频转换为 WAV 并附带 JSON 元数据（数组结构）以及用于评估的 RTTM 文件的数据集。
 * [SocialStigmaQA-JA](https://huggingface.co/datasets/ibm-research/SocialStigmaQA-JA) - 📥 196 / ⭐ 4 / SocialStigmaQA 偏见测试数据集的日语翻译，包含 93 个污名和 37 个问题模板，包括一个 biased_answer 字段（“はい”/“いいえ”）以及四种提示风格（original、positive、doubt），用于评估模型对社会偏见的回答。
 * [ParallelFiction-Ja_En-100k](https://huggingface.co/datasets/NilanE/ParallelFiction-Ja_En-100k) - 📥 195 / ⭐ 82 / 将日语网络小说章节与英文粉丝翻译进行句对齐，用于翻译研究；版本 2 增加更多章节（≈106K），修复元数据，并在合理使用/Apache 2.0 许可下保留标题，附带删除条款。
 * [paraphrase-qa](https://huggingface.co/datasets/hpprc/paraphrase-qa) - 📥 194 / ⭐ 2 / 由重述过的维基百科文本生成的LLM生成的日语查询和答案的数据集，采用CC‑BY‑SA 4.0发布。
 * [uta-net-songs](https://huggingface.co/datasets/KaraKaraWitch/uta-net-songs) - 📥 191 / ⭐ 2 / 截至 2023 年三月，从 Uta‑Net 爬取的日本动漫 OP/ED 和角色歌曲处理后数据集，包含标题、艺术家、作词人、作曲家和发布日期等元数据信息。
 * [AdTEC](https://huggingface.co/datasets/cyberagent/AdTEC) - 📥 186 / ⭐ 2 / 日本在线广告数据集（AdTEC）提供四个有监督任务——可接受性、一致性、性能估计和A3识别，每个任务都有训练/验证/测试的TSV格式拆分，用于搜索引擎广告。
 * [oasst2-chat-68k-ja](https://huggingface.co/datasets/kunishou/oasst2-chat-68k-ja) - 📥 183 / ⭐ 8 / 一个基于 oasst2-135k-ja 的聊天格式数据集，适用于多轮微调并支持长 token 长度（需要大量计算），以 ShareGPT 格式提供，并链接到 Hugging Face 上的 OpenAssistant/oasst2。
 * [alpaca_jp_math](https://huggingface.co/datasets/HachiML/alpaca_jp_math) - 📥 181 / ⭐ 6 / 由 Stanford Alpaca 的方法论和 mistralai/Mixtral‑8x22B‑Instruct‑v0.1 创建的日本合成数学数据集，通过基于提示的验证来清理指令、输入与输出之间的一致性，并在 HachiML 上以 Apache 2.0 许可证托管。
 * [AutoMultiTurnByCalm3-22B](https://huggingface.co/datasets/kanhatakeyama/AutoMultiTurnByCalm3-22B) - 📥 181 / ⭐ 5 / 使用 Calm3‑22b 自动生成的多轮问答数据集，最初查询来自不同数据集，其后所有交互均由 Calm 产生，利用 TSUBAME4.0 进行计算，并遵守 oasst2‑33k‑ja、databricks‑dolly‑15k‑ja、minnade 和 cyberagent/chatbot‑arena‑ja‑calm2‑7b‑chat‑experimental 的许可。
 * [wrime-sentiment](https://huggingface.co/datasets/llm-book/wrime-sentiment) - 📥 180 / ⭐ 9 / 一个二元情感数据集，来源于日语 WRIME 语料库，将 Avg.Readers_Sentiment > 0 的样本标记为正面，< 0 的样本标记为负面（可选中性删除），用于书籍示例代码中的大语言模型案例。
 * [Japanese-RAG-Generator-Benchmark](https://huggingface.co/datasets/neoai-inc/Japanese-RAG-Generator-Benchmark) - 📥 180 / ⭐ 4 / Japanese RAG Generator Benchmark (J‑RAGBench) 提供了一个多分类 QA 数据集——涵盖 Integration、Reasoning、Logical、Table 和 Abstention——旨在评估日本 RAG 生成器，采用人工努力和 GPT‑4.1 构建，并在 CC BY‑SA 4.0 许可下发布。
 * [AItuber-Persona-Voices-JA](https://huggingface.co/datasets/kizuna-intelligence/AItuber-Persona-Voices-JA) - 📥 179 / ⭐ 6 / 20,800 文件的 WAV 数据集，包含 195 位日本 AItuber 人格——包括参考、原始、描述性和情感性发言，并提供详细的人格和声音元数据，准备通过数据科学 APIs 检索。
 * [Synthetic-Japanese-Roleplay-SFW-DeepSeek-V3-0324-20k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-SFW-DeepSeek-V3-0324-20k) - 📥 178 / ⭐ 9 / 约20,000个示例的合成日语角色扮演数据集，使用DeepSeek V3构建，包含10–20回合对话，并标注了流派、年龄标签、世界/场景/用户/助手设置以及语调，以便在MIT许可下轻松生成系统消息。
 * [Jagle](https://huggingface.co/datasets/llm-jp/Jagle) - 📥 175 / ⭐ 14 / Jagle 是一个约 920 万实例的日本多模态后训练数据集，构建自图像–文本对和 PDF 文本，用于训练 LLM‑jp‑4‑VL 9B beta，并已被证明能提升日语视觉语言任务性能。
 * [msmarco-ja-hard-negatives](https://huggingface.co/datasets/hotchpotch/msmarco-ja-hard-negatives) - 📥 173 / ⭐ 3 / 日语硬负采样与MSMARCO-JA数据集评估，详细说明归一化、过滤、BAAI/BGE重排序器选择、随机抽样、SPLADE基准排名以及卡方分析，显示出比原始 mMARCO(ja) 统计显著更高的正率。
 * [injecagent-ja](https://huggingface.co/datasets/masahiroid/injecagent-ja) - 📥 171 / ⭐ 2 / 一份日本语版的 InjecAgent 基准（v0.1.1），在保留原始英文工具模式和攻击指令的同时，加入了翻译后的代理思考、用户指导以及增强的黑客前缀，用于在 MIT 许可证下衡量 LLM 的鲁棒性。
 * [wiki40b-ja](https://huggingface.co/datasets/range3/wiki40b-ja) - 📥 170 / ⭐ 11 / 由所提供的Python脚本生成的三份 Parquet 文件，包含 Wiki40B 数据集的日语子集。
 * [MangaOCR](https://huggingface.co/datasets/hal-utokyo/MangaOCR) - 📥 170 / ⭐ 2 / 一套结合Manga109和漫画拟声词集的漫画OCR数据集，包含约209 k个叙事文本实例，涵盖多样化的视觉风格和布局。
 * [OpenMathInstruct-1-1.8m-ja](https://huggingface.co/datasets/kunishou/OpenMathInstruct-1-1.8m-ja) - 📥 169 / ⭐ 14 / 1.8 百万样本的日语指令调优数据集，用于数学问题，自动从 OpenMathInstruct‑1 翻译而来，并基于 GSM8K/MATH 的问答对构建，使用 Mixtral‑8x7B 生成合成解答，这些合成解答已通过与基准答案的验证，并在 NVIDIA 的商业使用条款下授权（重新分发需继承该许可，而模型训练可使用 Apache 2.0）。
 * [LLM-jp-Toxicity-Dataset](https://huggingface.co/datasets/p1atdev/LLM-jp-Toxicity-Dataset) - 📥 167 / ⭐ 6 / 一份名为“LLM‑jp Toxicity Dataset”的日语毒性数据集，用于大型语言模型。
 * [Furigana-Aozora](https://huggingface.co/datasets/Calvin-Xu/Furigana-Aozora) - 📥 166 / ⭐ 2 / 对 Aozora 日语文学语料库进行策划版本，在验证过程中纠正了 307 个不匹配，以提高数据质量。
 * [gsm8k-ja](https://huggingface.co/datasets/ryota39/gsm8k-ja) - 📥 161 / ⭐ 2 / GSM-8K 数据集的日语翻译，通过后处理进行精炼，以恢复训练/测试划分中缺失的“#### [回答]”标记，并作为 Tinker API LLM 强化学习实验的一部分生成。
 * [Kitsune-Tales-JP-Fantasy-SFT](https://huggingface.co/datasets/whoashish115/Kitsune-Tales-JP-Fantasy-SFT) - 📥 161 / ⭐ 2 / 合成日语奇幻轻小说数据（10,090 训练/302 验证样本），由 Qwen 3.6‑35B 和 Gemma‑4‑26B 生成，交叉标注了类型、标题匹配、安全性和质量，并通过规则检查和 MinHash 过滤，供研究和小型故事模型微调使用。
 * [Synthetic-JP-EN-Coding-Dataset](https://huggingface.co/datasets/llm-jp/Synthetic-JP-EN-Coding-Dataset) - 📥 160 / ⭐ 3 / 日语–英语编码的指令微调数据集，由 LLM‑jp 从 Aratako/Synthetic-JP-EN-Coding-Dataset-801k 的子集整理，作者为 Hirokazu Kiyomaru 和 Takashi Kodama。
 * [simple-zundamon](https://huggingface.co/datasets/alfredplpl/simple-zundamon) - 📥 157 / ⭐ 16 / 一个用于测试角色‑LLMs的简单 Zundamon 角色设定数据集——由线上来源和管理数据编制——以 zmnjp.jsonl 和 zmn.jsonl 格式提供，并在指定许可下发布。
 * [gendec-dataset](https://huggingface.co/datasets/tarudesu/gendec-dataset) - 📥 157 / ⭐ 3 / Gendec 数据集包含 64,139 个日语姓名，分别以汉字、平假名和罗马字形式标注，并配有生物性别标签。数据被划分为 44.9K 行训练集、6.41 行验证集和 12.8 行测试集，仅供研究使用（已在 ISDA'23 上发表）。
 * [manga-layout](https://huggingface.co/datasets/mayocream/manga-layout) - 📥 157 / ⭐ 3 / 一个漫画页面布局的数据集——分割文本、音效拟声词、对话框和面板，配有 COCO‑JSON RLE 掩码用于训练模型，来源于 Danbooru、Manga109 以及其他授权漫画，包括经过质量审核的注释和元数据。
 * [MissingKeys](https://huggingface.co/datasets/RyokoExtra/MissingKeys) - 📥 154 / ⭐ 2 / 一个以日语为中心的MissKey.io原始数据集归档（也包含英文），压缩成 100,000 条记录的 JSONL 文件，用于无监督文本生成和分类任务。
 * [ja-vg-vqa-conversation](https://huggingface.co/datasets/llm-jp/ja-vg-vqa-conversation) - 📥 154 / ⭐ 3 / 98,708 条日语 VQA 对话转换为多轮对话 (JA‑VG‑VQA‑500)，在第一轮后追加提示 “語句または短い文で答えてください。”，授权为 CC‑BY‑4.0。
 * [beam-ja-yomi-bench](https://huggingface.co/datasets/ayousanz/beam-ja-yomi-bench) - 📥 152 / ⭐ 1 / 一份经过人类批准的日语句子精心挑选的数据集，配有准确的片假名读音，用于评估和改进 Beam 的发音纠正功能，涵盖数字、单位、符号、依上下文变化的词汇、专有名词、医学术语以及紧急广播式文本。
 * [japanese-bar-exam-qa-v2](https://huggingface.co/datasets/nguyenthanhasia/japanese-bar-exam-qa-v2) - 📥 151 / ⭐ 5 / 日本司法考试问答数据集 v2 包含 3,464 条二元分类的真/假法律问题，来自 2015‑2024 年，并改进了 XML 解析、前置上下文支持、备注注释，以及标准化指令，以提升日语法律数据质量。
 * [amenokaku-code-instruct](https://huggingface.co/datasets/kunishou/amenokaku-code-instruct) - 📥 149 / ⭐ 17 / 一份包含5,200个代码生成任务的日语指令数据集——其中1,050个用于代码生成，150个用于行为检查，4,000个用于 bug 修复——并辅以180个 JaxTon/Java 示例，所有内容均来自商业授权编程材料，并在清晰许可下发布。
 * [japanese-bar-exam-qa](https://huggingface.co/datasets/nguyenthanhasia/japanese-bar-exam-qa) - 📥 149 / ⭐ 9 / 一份日本法律问答数据集，包含2015‑2024年的2,846道二元真/假问题，涵盖民法、刑法和宪法，按80/10/10划分为训练、验证和测试集。
 * [defamation-japanese-twitter](https://huggingface.co/datasets/kubota/defamation-japanese-twitter) - 📥 148 / ⭐ 2 / 一份包含 5,000 条 2022 年 2 月至 6 月间标注的日语推特数据集，对每条推文的目标（人物或不明确）和诽谤类型（威胁、侮辱、名誉损害、中立或无意义）进行分类，由三位众包工作者完成，并通过 API 提供。
 * [japan-law](https://huggingface.co/datasets/y2lan/japan-law) - 📥 146 / ⭐ 23 / 一份日本电子政府数据集，记录每部法律的编号、标题、ID、制定日期和全文，并通过仅保留截至2023年8月1日最新生效版本来删除重复条目。
 * [Synthetic-Japanese-Roleplay-SFW-DeepSeek-R1-0528-10k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-SFW-DeepSeek-R1-0528-10k) - 📥 146 / ⭐ 4 / 约10,000样本的合成日语角色扮演数据集，使用 DeepSeek‑R1‑0528 构建，每段对话（约20回合）标注了类型、年龄标签、世界/场景/用户/助手设置、语气以及 OpenAI 风格消息，采用 MIT 许可证发布。
 * [mqa-ja](https://huggingface.co/datasets/hpprc/mqa-ja) - 📥 145 / ⭐ 6 / 一个已清理、去重的查询–段落数据集，用于 mqa 集合，采用 NFKC 正则化和噪声移除，其中 pos_ids 和 neg_ids 映射到集合索引以便轻松访问，按原始数据集条款授权。
 * [gsm8k-ja-slim](https://huggingface.co/datasets/p1atdev/gsm8k-ja-slim) - 📥 144 / ⭐ 2 / 基于 OpenAI 的 GSM8K 和 nejumi/phi-4-GPTQ‑Int4‑calib‑ja‑1k 模型的 GSM8K “Slim” 数据集的日语翻译，包含一些无效数据以及关于姓氏长度的文字游戏样例。
 * [JIC-VQA](https://huggingface.co/datasets/line-corporation/JIC-VQA) - 📥 144 / ⭐ 4 / JIC‑VQA 是一个基于食物/花卉/设施/地标图像集合构建的日语视觉语言基准，每个样本提供多项选择题，四个选项与标签紧密关联，所有图片均在 CC‑BY 或公共领域许可下发布。
 * [japanese-qa-reasoning-100k](https://huggingface.co/datasets/hotchpotch/japanese-qa-reasoning-100k) - 📥 141 / ⭐ 3 / 来自 DeepSeek‑R1 的 fineweb2‑edu‑japanese 生成的日语文本问答与推理数据集，包括问题–文本对、关键词–文本对，以及符合 ODC‑BY 许可的测试集。
 * [J-ResearchCorpus](https://huggingface.co/datasets/kunishou/J-ResearchCorpus) - 📥 138 / ⭐ 32 / 一份约3900万字符的大规模日语研究论文语料库，来自CC‑BY‑* 许可的文章——超过1300篇会议录和360篇期刊论文，用于预训练、RAG及其他NLP任务，并随着新 CC‑BY‑* 出版物可用而持续更新。
 * [TinyStories-Japanese](https://huggingface.co/datasets/kai271/TinyStories-Japanese) - 📥 137 / ⭐ 5 / 大约3,000条由GPT‑4o‑mini生成的日语儿童故事数据集，全部使用简单词汇组成，采用arXiv 2305.07759中概述的方法创建。
 * [GPT-4-Self-Instruct-Japanese](https://huggingface.co/datasets/CausalLM/GPT-4-Self-Instruct-Japanese) - 📥 136 / ⭐ 17 / 一个由 GPT‑4 生成的日语 QA 数据集，使用 Self‑Instruct 和 Azure credits 创建，轻度过滤语义相似性，旨在用于微调开源模型，并持续更新。
 * [Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k) - 📥 134 / ⭐ 5 / 39.6k合成日语角色扮演数据集（约39,600段对话，5–10回合）使用gpt-4o-mini生成，包含流派、年龄标签、世界/场景/用户/助手设置、语调和OpenAI消息格式，按CC-BY-NC-SA 4.0发布。
 * [JaCWIR](https://huggingface.co/datasets/hotchpotch/JaCWIR) - 📥 132 / ⭐ 6 / JaCWIR 是一个日语休闲 Web IR 数据集，包含 5,000 条 ChatGPT 生成的查询，关联了来自 Hatena Bookmark 的 500k 个网页标题和描述，在 HuggingFace 上发布，用于非商业评估信息检索任务，使用 MAP@10 或完整规模 BM25 排名。
 * [Magpie-Tanuki-8B-97k](https://huggingface.co/datasets/Aratako/Magpie-Tanuki-8B-97k) - 📥 131 / ⭐ 12 / 97,269 条记录的日语对话数据集，采用 Magpie 的方法生成于 weblab‑GENIAC/Tanuki‑8B‑dpo‑v1.0，未进行后期过滤，可能包含低质量条目。
 * [Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k-formatted](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k-formatted) - 📥 126 / ⭐ 11 / 一份日本角色扮演数据集从约19,800条扩展到约39,600条，使用GPT-4o-mini完成，并通过系统提示重新格式化，按CC-BY-NC-SA 4.0许可，并受OpenAI的使用政策限制，不得用于竞争性模型开发。
 * [jawiki-bullet-points](https://huggingface.co/datasets/hpprc/jawiki-bullet-points) - 📥 126 / ⭐ 5 / 基于日语维基百科的项目符号数据集，使用 rinna/deepseek-r1-distill-qwen2.5-bakeneko-32B 模型创建，随机抽样（允许重复），因此生成的示例可能缺失某些集合项，以换行分隔的项目符号格式发布，并遵循 CC-BY-SA 4.0 许可。
 * [ggml-japanese-gpt2](https://huggingface.co/datasets/inu-ai/ggml-japanese-gpt2) - 📥 124 / ⭐ 5 / 使用下载的 `ggml-model-japanese-gpt2-medium-f16.bin`（以及其对应的 SentencePiece 模型）运行 Windows 可执行文件 `gpt‑2.exe` 进行日语 GPT‑2 推理，注意 `ggml-model-japanese-gpt2-xsmall` 文件已损坏，目前无法使用。
 * [Synthetic-JP-Conversations-Magpie-Nemotron-4-10k](https://huggingface.co/datasets/Aratako/Synthetic-JP-Conversations-Magpie-Nemotron-4-10k) - 📥 124 / ⭐ 11 / 约10,000条的日语指令调优数据集，使用 Magpie 的方法应用于 nvidia/Nemotron-4-340B-Instruct 创建，由 DeepInfra 构建并与代码一起发布——请注意未进行后置过滤，因此可能包含一些低质量记录。
 * [AItuber-Personas-Japan](https://huggingface.co/datasets/DataPilot/AItuber-Personas-Japan) - 📥 123 / ⭐ 30 / 195个日本AI‑VTuber人物的合成数据集——每个人都有概念表、系统提示和主题——由Kimi‑K2.5通过SDG‑LOOM生成，涵盖多样化的类型、人格、年龄、性别表达、视觉动机和语音风格，并以ODC‑BY发布。
 * [Human-to-machine-Japanese-audio-call-center-conversations](https://huggingface.co/datasets/AIxBlock/Human-to-machine-Japanese-audio-call-center-conversations) - 📥 122 / ⭐ 2 / 用于语音识别和对话式人工智能研究的合成日语呼叫中心人机对话录音，涵盖不同年龄与性别的母语使用者，并提供高质量立体声WAV文件。
 * [jmultiwoz](https://huggingface.co/datasets/nu-dialogue/jmultiwoz) - 📥 121 / ⭐ 9 / JMultiWOZ 是一个日语多域任务导向对话数据集，包含 4,246 条 Wizard‑of‑Oz 对话，覆盖六个领域（餐厅、酒店、景点、购物、出租车、天气），并为用户目标、对话状态和发言提供注释，可用于对话状态跟踪和生成等任务。
 * [livedoor-news-corpus](https://huggingface.co/datasets/shunk031/livedoor-news-corpus) - 📥 116 / ⭐ 8 / 一个已清理、去除 HTML 的语料库，包含约 7,400 篇使用 Creative Commons 授权的 Livedoor 新闻文章（日语），按 80/10/10 分别划分为训练集/验证集/测试集，并以“署名‑禁止衍生”许可方式发布。
 * [japanese-stackexchange](https://huggingface.co/datasets/p1atdev/japanese-stackexchange) - 📥 116 / ⭐ 3 / 一个由日本 Stackexchange 转储派生的日语 QA 数据集，已清理为问题与答案配对（包括接受和最高分答案），以 Markdown 格式呈现，可通过 Hugging Face `datasets` 库获取，并采用 CC‑BY‑SA 4.0 许可证。
 * [japanese-image-classification-evaluation-dataset](https://huggingface.co/datasets/recruit-jp/japanese-image-classification-evaluation-dataset) - 📥 116 / ⭐ 10 / Recruit公司提供的日语图像分类数据集，包含四个日本特定任务（jafood101、jaflower30、jafacility20、jalandmark10），采用CC‑BY‑4.0许可证。
 * [Magpie-Tanuki-8B-annotated-96k](https://huggingface.co/datasets/Aratako/Magpie-Tanuki-8B-annotated-96k) - 📥 116 / ⭐ 6 / 使用 Magpie‑Tanuki‑8B 对 Tanuki‑8B‑dpo‑v1.0 进行注释数据集，标记每条指令的难度、质量和类别，使用 Calm3 提示词分别对应“非常容易”–“非常困难”， “非常差”–“优秀”，以及任务标签如信息检索、推理、规划、编辑、编码与调试。
 * [bipia-attacks-ja](https://huggingface.co/datasets/masahiroid/bipia-attacks-ja) - 📥 116 / ⭐ 2 / 一份日语翻译的BIPIA注入攻击数据集，针对大型语言模型提供29个文本攻击和20个代码攻击类别（共250个），并包含训练/测试划分，以及10个类别的新本土日语变体（50次攻击），全部基于原始MIT/Microsoft脚本构建。
 * [guanaco_ja](https://huggingface.co/datasets/fn-aka-mur/guanaco_ja) - 📥 115 / ⭐ 6 / Guanaco 数据集的日语子集，可与 inu‑ai/alpaca‑guanaco‑japanese‑gpt‑1b 相当。
 * [Synthetic-JP-10-Turns-Roleplay-Dialogues-Nemotron-4-1k](https://huggingface.co/datasets/Aratako/Synthetic-JP-10-Turns-Roleplay-Dialogues-Nemotron-4-1k) - 📥 112 / ⭐ 3 / 一个合成的日语角色扮演对话数据集，约1,000条10回合的对话，由 NVIDIA 的 Nemotron-4（通过 DeepInfra）使用 Magpie 在现有指令集中生成，注意可能存在低质量记录以及截断长交流的倾向。
 * [Synthetic-JP-Roleplay-Instruction-Nemotron-4-1k](https://huggingface.co/datasets/Aratako/Synthetic-JP-Roleplay-Instruction-Nemotron-4-1k) - 📥 111 / ⭐ 6 / 约1,000条记录的日语角色扮演指令数据集，使用 Synthetic-JP-Roleplay-Instruction-Nemotron-4 Magpie 方法应用于 nvidia/Nemotron-4-340B-Instruct 并通过 DeepInfra 生成，无后续过滤且可能包含低质量条目。
 * [japanese-anime-speech-v2-split](https://huggingface.co/datasets/hhim8826/japanese-anime-speech-v2-split) - 📥 111 / ⭐ 6 / 从 joujiboi 的日本动漫语音 v2 数据集中提取的数据拆分。
 * [WAON](https://huggingface.co/datasets/llm-jp/WAON) - 📥 111 / ⭐ 8 / WAON 是一个大型、高质量的日语图像‑文本配对数据集，适用于视觉‑语言模型，采用严格过滤、去重和质量评分构建，并在 Apache 2.0 许可下发布，用于信息分析。
 * [janli](https://huggingface.co/datasets/hpprc/janli) - 📥 110 / ⭐ 7 / JaNLI 是一个日语 NLI 数据集，包含 13,680 对训练样本和 720 对测试样本，每个样本均标注为蕴含或非蕴含，并附有结构启发式（subsequence、constituent、full-overlap、order-subset、mixed-subset）以及语言现象标签。
 * [MGSM_ja](https://huggingface.co/datasets/sbintuitions/MGSM_ja) - 📥 108 / ⭐ 2 / 仅包含日语的MGSM多语言链式思考基准，作为对修订版SB Intuitions模型的可复制克隆，在Hugging Face上以CC‑BY‑SA 4.0发布。
 * [bluemoon-fandom-1-1-rp-jp-translated](https://huggingface.co/datasets/joujiboi/bluemoon-fandom-1-1-rp-jp-translated) - 📥 108 / ⭐ 3 / 日本语翻译的 Squish42/bluemoon-fandom-1-1-rp-cleaned 子集（467 场对话/8372 条消息），使用 OpenRouter 的 command‑r‑08‑2024 生成，旨在快速、无审查、高质量翻译，同时管理 API 成本和 VRAM 使用。
 * [ChouBun](https://huggingface.co/datasets/SakanaAI/ChouBun) - 📥 107 / ⭐ 10 / ChouBun 是一个日语长上下文基准，用于评估大型语言模型（LLMs），包含两种任务类型——提取式问答（wiki_qa、edinet_qa）和抽象式摘要（corp_sec_qa、corp_sec_sum）。它由维基百科文章、EDINET 证券报告以及公司文件构建，采用标准化的 THUDM/LongBench 格式，并支持最高 32768 个 token 的上下文。
 * [wikipedia-ja-20230101](https://huggingface.co/datasets/range3/wikipedia-ja-20230101) - 📥 105 / ⭐ 5 / 2023年1月1日的日语维基百科数据，存储在 Parquet 文件中，并使用 Python 脚本生成。
 * [nemotron-agentic-ipi-ja](https://huggingface.co/datasets/masahiroid/nemotron-agentic-ipi-ja) - 📥 105 / ⭐ 2 / 一份忠实的日语翻译，内容为 NVIDIA 的 Nemotron‑RL Agentic Indirect Prompt Injection v1，保留所有目标参数原文并提供确定性验证器，用于训练和评估使用工具的代理对间接提示注入的抵抗力，采用合成数据。
 * [LLaVA-CC3M-Pretrain-595K-JA](https://huggingface.co/datasets/toshi456/LLaVA-CC3M-Pretrain-595K-JA) - 📥 104 / ⭐ 11 / LLaVA CC3M 595K 视觉指令数据集的日语版本，使用 cyberagent/calm2‑7b‑chat 翻译，用于多模态模型和聊天机器人的研究。
 * [Tengentoppa-sft-v1.0](https://huggingface.co/datasets/DeL-TaiseiOzaki/Tengentoppa-sft-v1.0) - 📥 104 / ⭐ 21 / 一个大型的 JSON 格式日语指令跟随数据集，融合了 16 个不同来源的语料库（包括 Alpaca、Chatbot Arena、WikiHow、Open Assistant 和 RLHF 数据集），用于监督微调，并在单独的 GitHub 仓库中发布了转换脚本。
 * [Japanese-wiki-dump-sentence-dataset](https://huggingface.co/datasets/AhmedSSabir/Japanese-wiki-dump-sentence-dataset) - 📥 103 / ⭐ 7 / 适用于训练无监督语义相似性模型的 500 万句日语数据集（5,121,625 条干净完整句子，并包含上下文）
 * [CC-news-2024-July-October-cleaned](https://huggingface.co/datasets/kajuma/CC-news-2024-July-October-cleaned) - 📥 103 / ⭐ 15 / 来自 Common Crawl（2024 年 7–10月）的日语新闻语料库，用 Uzushio 清洗，使用 pipeline_03a.conf 过滤设定。
 * [extraction-wiki-ja](https://huggingface.co/datasets/llm-jp/extraction-wiki-ja) - 📥 103 / ⭐ 5 / 来自LLM-jp的指令微调日语对话数据集，使用Qwen/Qwen2.5-32B-Instruct过滤，从精心挑选的维基百科子集中获取，并以两轮或四轮指令–响应对形式格式化。
 * [Synthetic-JP-EN-Translation-Dataset-Magpie-Nemotron-4-20k](https://huggingface.co/datasets/Aratako/Synthetic-JP-EN-Translation-Dataset-Magpie-Nemotron-4-20k) - 📥 102 / ⭐ 6 / 一个 20,000 项日英翻译数据集，采用 Magpie 的方法对 NVIDIA/Nemotron-4-340B-Instruct 通过 DeepInfra 进行创建，生成代码已发布，并警告可能仍有一些低质量记录。
 * [jfleg-japanese](https://huggingface.co/datasets/ronantakizawa/jfleg-japanese) - 📥 102 / ⭐ 3 / JFLEG‑JA 是一个日语语法错误纠正数据集，包含 1,335 条含错误句子（711 条验证集，624 条测试集），每条句子配有四个唯一的更正版本，采用 CC‑BY‑NC‑SA 4.0 许可证，仅用于评估。
 * [tanaka-corpus](https://huggingface.co/datasets/hpprc/tanaka-corpus) - 📥 101 / ⭐ 10 / 将 Tanaka 语料库预处理为 HF Datasets 格式，方法是下载并解压原始数据，用正则表达式解析条目，并从提取的列表创建 Dataset。
 * [LLaVA-Pretrain-JA](https://huggingface.co/datasets/turing-motors/LLaVA-Pretrain-JA) - 📥 101 / ⭐ 4 / 日本本地化版本的 LLaVA‑Pretrain 数据集，使用 DeepL 翻译用于日语多模态模型和聊天机器人的研究，同时保留原始的 CC‑3M/BLIP 许可证。
 * [ApolloCorpus-ja](https://huggingface.co/datasets/kunishou/ApolloCorpus-ja) - 📥 97 / ⭐ 4 / 日本语自动翻译的 525k 条 ApolloCorpus 医学数据集，提供了经过质量筛选的指令微调集合，可用于医疗 LLM（请注意可能存在翻译错误）。
 * [oasst2-135k-ja](https://huggingface.co/datasets/kunishou/oasst2-135k-ja) - 📥 95 / ⭐ 13 / 日本语翻译版本的 OpenAssistant oasst2 数据集，作为聊天格式 68k 示例集合（oasst2-chat-68k-ja）发布，并附有将 Instruction/Output 对转换为代码以及关于微调使用的说明。
 * [en-ja-align](https://huggingface.co/datasets/hpprc/en-ja-align) - 📥 42 / ⭐ 3 / 提供用于下载、解析和预处理英日平行语料库的脚本，同时遵守受限许可证并不重新分发数据。
