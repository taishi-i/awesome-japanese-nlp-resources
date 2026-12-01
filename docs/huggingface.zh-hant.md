# awesome-japanese-nlp-resources

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/taishi-i/awesome-japanese-nlp-resources)
[![RRs](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/taishi-i/awesome-japanese-nlp-resources/pulls)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![CC0](http://i.creativecommons.org/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)

<a href="https://trendshift.io/repositories/112745?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-112745" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/112745/weekly" alt="taishi-i%2Fawesome-japanese-nlp-resources | Trendshift" width="250" height="55"/></a>

專門收錄日語NLP相關的Python函式庫、LLM、詞典和語料庫資源的精選列表。
本頁面列出了Hugging Face上可用的日語NLP專用模型和資料集。目前包含314個模型和246個資料集。

_更新於2026年12月1日_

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
   * [image-to-text](#image-to-text)
   * [token-classification](#token-classification)
   * [text-classification](#text-classification)
   * [image-text-to-text](#image-text-to-text)
   * [audio-to-audio](#audio-to-audio)
   * [image-segmentation](#image-segmentation)
   * [any-to-any](#any-to-any)
   * [voice-activity-detection](#voice-activity-detection)
   * [zero-shot-classification](#zero-shot-classification)
   * [others](#others)
 * [Datasets](#Datasets)

## Ranking

### Models-ranking

| # | 模型名稱 | Downloads | Likes | 類別 |
|---|-------|-----------|-------|----------|
| 1 | [wav2vec2-large-xlsr-53-japanese](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-japanese) | 📥 16M | ⭐ 121 | automatic-speech-recognition |
| 2 | [Spark-X2.5-4B-Heretic-jp-gguf](https://huggingface.co/soyaakinohara/Spark-X2.5-4B-Heretic-jp-gguf) | 📥 643k | ⭐ 22 | text-generation |
| 3 | [japanese-gpt-neox-small](https://huggingface.co/rinna/japanese-gpt-neox-small) | 📥 631k | ⭐ 15 | text-generation |
| 4 | [LFM2.5-Audio-1.5B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-Audio-1.5B-JP-GGUF) | 📥 502k | ⭐ 38 | audio-to-audio |
| 5 | [plamo-embedding-1b](https://huggingface.co/pfnet/plamo-embedding-1b) | 📥 456k | ⭐ 48 | sentence-similarity |
| 6 | [bert-base-japanese-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-whole-word-masking) | 📥 435k | ⭐ 76 | fill-mask |
| 7 | [ruri-v3-310m](https://huggingface.co/cl-nagoya/ruri-v3-310m) | 📥 402k | ⭐ 89 | sentence-similarity |
| 8 | [llm-jp-4-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking-gguf) | 📥 279k | ⭐ 11 | text-generation |
| 9 | [manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) | 📥 240k | ⭐ 194 | image-to-text |
| 10 | [bert-finetuned-japanese-sentiment](https://huggingface.co/christian-phu/bert-finetuned-japanese-sentiment) | 📥 181k | ⭐ 16 | text-classification |
| 11 | [wav2vec2-large-xlsr-japanese-hiragana](https://huggingface.co/vumichien/wav2vec2-large-xlsr-japanese-hiragana) | 📥 163k | ⭐ 11 | automatic-speech-recognition |
| 12 | [llm-jp-4.1-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking) | 📥 155k | ⭐ 18 | text-generation |
| 13 | [ruri-v3-30m](https://huggingface.co/cl-nagoya/ruri-v3-30m) | 📥 138k | ⭐ 12 | sentence-similarity |
| 14 | [bert-base-japanese-char-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v3) | 📥 138k | ⭐ 11 | others |
| 15 | [plamo-3-translate-0.8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-0.8b-GGUF) | 📥 119k | ⭐ 53 | translation |
| 16 | [plamo-3-translate-2b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-2b-GGUF) | 📥 94k | ⭐ 37 | translation |
| 17 | [llm-jp-4-8b-instruct](https://huggingface.co/llm-jp/llm-jp-4-8b-instruct) | 📥 93k | ⭐ 16 | text-generation |
| 18 | [Drama-3-Japanese-speech-cpp-gguf](https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf) | 📥 84k | ⭐ 104 | text-to-speech |
| 19 | [ruri-v3-130m](https://huggingface.co/cl-nagoya/ruri-v3-130m) | 📥 84k | ⭐ 9 | sentence-similarity |
| 20 | [llm-jp-3-150m](https://huggingface.co/llm-jp/llm-jp-3-150m) | 📥 75k | ⭐ 9 | text-generation |

### Datasets-ranking

| # | 資料集名稱 | Downloads | Likes |
|---|---------|-----------|-------|
| 1 | [KakologArchives](https://huggingface.co/datasets/KakologArchives/KakologArchives) | 📥 92k | ⭐ 103 |
| 2 | [llm-course-final-2026](https://huggingface.co/datasets/bumbuboon/llm-course-final-2026) | 📥 28k | ⭐ 220 |
| 3 | [emilia-yodas](https://huggingface.co/datasets/TTS-AGI/emilia-yodas) | 📥 17k | ⭐ 8 |
| 4 | [fgo_voices_jp](https://huggingface.co/datasets/deepghs/fgo_voices_jp) | 📥 13k | ⭐ 17 |
| 5 | [Cauldron-JA](https://huggingface.co/datasets/turing-motors/Cauldron-JA) | 📥 12k | ⭐ 9 |
| 6 | [ClimbLab-Ja](https://huggingface.co/datasets/KantaHayashiAI/ClimbLab-Ja) | 📥 10k | ⭐ 3 |
| 7 | [fineweb-2-edu-japanese](https://huggingface.co/datasets/hotchpotch/fineweb-2-edu-japanese) | 📥 10k | ⭐ 37 |
| 8 | [financial-lakehouse](https://huggingface.co/datasets/Yoshi-Dai/financial-lakehouse) | 📥 8k | ⭐ 5 |
| 9 | [Nemotron-Personas-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Japan) | 📥 7k | ⭐ 137 |
| 10 | [Nemotron-Personas-Finance-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Finance-Japan) | 📥 5k | ⭐ 25 |
| 11 | [JMMMU](https://huggingface.co/datasets/JMMMU/JMMMU) | 📥 4k | ⭐ 20 |
| 12 | [python-code-instructions-japanese](https://huggingface.co/datasets/ronantakizawa/python-code-instructions-japanese) | 📥 4k | ⭐ 2 |
| 13 | [Galgame-VisualNovel-Reupload](https://huggingface.co/datasets/joujiboi/Galgame-VisualNovel-Reupload) | 📥 3k | ⭐ 71 |
| 14 | [RyokoAI_Syosetu711K](https://huggingface.co/datasets/botp/RyokoAI_Syosetu711K) | 📥 3k | ⭐ 36 |
| 15 | [JMedBench](https://huggingface.co/datasets/Coldog2333/JMedBench) | 📥 3k | ⭐ 8 |
| 16 | [japanese-anime-speech-v2](https://huggingface.co/datasets/joujiboi/japanese-anime-speech-v2) | 📥 3k | ⭐ 195 |
| 17 | [mc4-ja](https://huggingface.co/datasets/izumi-lab/mc4-ja) | 📥 3k | ⭐ 7 |
| 18 | [reazon-speech-v2-clone](https://huggingface.co/datasets/litagin/reazon-speech-v2-clone) | 📥 2k | ⭐ 12 |
| 19 | [JMedQA](https://huggingface.co/datasets/SIP-med-LLM/JMedQA) | 📥 2k | ⭐ 2 |
| 20 | [JGLUE](https://huggingface.co/datasets/shunk031/JGLUE) | 📥 2k | ⭐ 48 |

## Models
### text-generation
 * [Spark-X2.5-4B-Heretic-jp-gguf](https://huggingface.co/soyaakinohara/Spark-X2.5-4B-Heretic-jp-gguf) - 📥 643k / ⭐ 22 / 日本語対応 Spark-X2.5-4B 模型（Heretic JP），具備拒絕衰減、預訓練、指令調整與工具呼叫修復功能，提供從 BF16 至 Q4_K_M 的 GGUF 量化版本（約 2.5 GiB），可透過 llama.cpp 使用 1,048,576‑token 上下文。
 * [japanese-gpt-neox-small](https://huggingface.co/rinna/japanese-gpt-neox-small) - 📥 631k / ⭐ 15 / 一個 12 層、768 隱藏層的日本 GPT‑NeoX 模型，訓練於 CC‑100、C4 和 Wikipedia，兼容 Huggingface，並可選擇使用一個玩具前綴調優權重，使每句結尾強制出現笑臉表情符號。
 * [llm-jp-4-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking-gguf) - 📥 279k / ⭐ 11 / LLM‑jp‑4‑33b‑thinking‑gguf 是來自日本情報院（National Institute of Informatics）的 33 B 日語模型，已使用 SFT 和 DPO（無 RL）進行預訓練，可透過 llama.cpp 的 LLM‑jp fork 使用，並在其食譜中包含詳細的使用說明。
 * [llm-jp-4.1-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking) - 📥 155k / ⭐ 18 / LLM‑jp‑4.1‑8b‑thinking 是日本國立情報學研究所（NII）LLM 研發中心開發的 33 B 轉換器語言模型，僅在中途訓練階段完成預訓練，並透過 SFT/DPO（不使用 RL）進行對齊，專為日語 NLP 任務設計，並於食譜與技術博客中進行說明。
 * [llm-jp-4-8b-instruct](https://huggingface.co/llm-jp/llm-jp-4-8b-instruct) - 📥 93k / ⭐ 16 / llm‑jp‑4‑8b‑instruct 是 NII 的 LLM‑jp‑4 系列 4.1 B 參數的日語 LLM，先在大規模語料庫上進行預訓練，接著僅用監督式指令資料微調（不使用 DPO/REINFORCE），並附有類似食譜風格的使用指引與 byte‑fallback unigram tokenizer。
 * [llm-jp-3-150m](https://huggingface.co/llm-jp/llm-jp-3-150m) - 📥 75k / ⭐ 9 / LLM‑jp‑3‑150m — 來自日本情報學研究院 LLM 研發中心的 150M 參數日語語言模型，已以 Hugging Face Transformers 格式發佈，需安裝 torch ≥ 2.3.0、transformers ≥ 4.40.1、accelerate ≥ 0.29.3、flash‑attn ≥ 2.5.8，並以日語維基百科、Common Crawl、WARP/PDF、WARP/HTML 以及 Kaken 數據，使用 unigram byte‑fallback tokenizer 進行預訓練。
 * [llm-jp-4.1-33b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-33b-thinking) - 📥 21k / ⭐ 17 / 國立情報學研究所的 Large‑language model llm-jp‑4.1‑33b‑thinking 提供了一個 33 B 參數的 Transformer，該模型透過 pre‑training/mid‑training 訓練並以 SFT/DPO 進行對齊，其詳細資訊可在其 cookbook 與 technical blog 中查閱。
 * [llm-jp-4.1-32b-a3b-thinking-uncensored-heretic-GGUF](https://huggingface.co/OS-Software/llm-jp-4.1-32b-a3b-thinking-uncensored-heretic-GGUF) - 📥 14k / ⭐ 1 / 一個已去除敏感、降低安全風險的 llm-jp/llm‑jp‑4.1‑32b‑a3b‑thinking 版本，使用自訂 Heretic Abliteration 參數（目標層為 11, 13–18, 20–23，且各層權重不同，steer_bad_behavior_weight 0.03 等），與原始模型的 MMLU 和 HumanEval 分數相符，但注意更高的有害內容風險，僅供研究或安全測試使用。
 * [LFM2.5-1.2B-JP-202606-GGUF](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606-GGUF) - 📥 12k / ⭐ 32 / Hybrid LFM2 模型來自 Liquid AI，例如 1.2 B 的日語 GGUF 版本，提供高品質、快速且記憶體效率高的邊緣 AI，可在裝置上部署並透過 Hugging Face repo 使用 llama.cpp 本地執行。
 * [sarashina2.2-3b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-3b-instruct-v0.1) - 📥 12k / ⭐ 39 / 提供由 SB Intuitions 推出的自回歸日語語言模型 (sarashina2.2‑3B‑instruct‑v0.1)，已與其他模型進行基準測試，且附帶示例使用腳本，並註明安全訓練有限。
 * [LFM2.5-1.2B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-GGUF) - 📥 10k / ⭐ 36 / LFM2.5‑1.2B‑JP 是一個 1.2B 參數的日語文本生成模型，基於 LFM2.5 混合架構構建，優化用於生成和完成任務，托管於 Hugging Face 並可通過 llama.cpp 運行。
 * [Llama-3-70B-japanese-suzume-vector-v0.1](https://huggingface.co/mmnga/Llama-3-70B-japanese-suzume-vector-v0.1) - 📥 10k / ⭐ 4 / 實驗性日本模型，透過採用 chat‑vector 方法提取 lightblue/suzume‑llama‑3‑8B‑japanese 與 Meta‑Llama‑3‑8B‑Instruct 之間的差異，升樣後應用於 Meta‑Llama‑3‑70B‑Instruct，顯示變化不大，並計畫未來擴充。
 * [Llama-3-Swallow-8B-Instruct-v0.1](https://huggingface.co/tokyotech-llm/Llama-3-Swallow-8B-Instruct-v0.1) - 📥 10k / ⭐ 21 / Llama3 Swallow 是一款日本增強版 Meta Llama 3 系列，於 2024 年 7 月 1 日發布，提供 8B 與 70B 兩種版本，包含 Instruct 與 chat 形式，並使用 SFT 與 Chat Vector 在 Megatron‑LM 上微調，並在關鍵的日本 NLP 任務上進行基準測試。
 * [llm-jp-4.1-8b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-8b-thinking-gguf) - 📥 9k / ⭐ 18 / LLM‑jp‑4.1‑8b‑thinking 是來自國立資訊研究所的 33 B Transformer 語言模型，已完成預訓練和中間訓練且未使用強化學習，透過 SFT 與 DPO 進行對齊，可在 llama.cpp（需要 fork）上使用，詳細說明請參考所附的範例手冊。
 * [llm-jp-4-8b-base](https://huggingface.co/llm-jp/llm-jp-4-8b-base) - 📥 8k / ⭐ 8 / 一個存儲庫托管國立情報學研究院 LLM 研發中心的 8.6 B‑parameter llm‑jp‑4‑8b‑base transformer，該模型經由預訓練與中訓練，隨後進行監督式微調與直接優先權優化（未使用強化學習），並提供 PyTorch‑transformers 使用指南。
 * [llm-jp-3-980m](https://huggingface.co/llm-jp/llm-jp-3-980m) - 📥 7k / ⭐ 4 / 這個倉庫包含了來自 NII 的 980 M‑parameter LLM‑jp‑3 模型，已預訓練於日文維基百科、Common Crawl、WARP 和 Kaken，提供為 Hugging‑Face checkpoints，需使用 torch ≥ 2.3.0、transformers ≥ 4.40.1、accelerate ≥ 0.29.3，以及 flash‑attn ≥ 2.5.8。
 * [Qwen3-Swallow-8B-RL-v0.2](https://huggingface.co/tokyotech-llm/Qwen3-Swallow-8B-RL-v0.2) - 📥 6k / ⭐ 14 / Qwen3‑Swallow v0.2 提供日英語 LLM（30B‑A3B 和 32B），採用 CPT、SFT 與 RLVR 訓練，保持強大的數學、程式編寫與推理能力，已發布九個模型及 AWQ‑quantized 變體。
 * [Gemma-2-Llama-Swallow-9b-pt-v0.1](https://huggingface.co/tokyotech-llm/Gemma-2-Llama-Swallow-9b-pt-v0.1) - 📥 6k / ⭐ 1 / 日語增強版 Gemma‑2 Llama 模型（Swallow）提供持續預訓練與指令調校的版本，支援英日雙語，並以 2B/9B/27B 大小於 HuggingFace 發佈，在多語言基準測試上表現優異。
 * [japanese-gpt2-medium](https://huggingface.co/rinna/japanese-gpt2-medium) - 📥 6k / ⭐ 85 / Rinna 的 24 層、1024 隱藏單元的日本 GPT‑2‑medium 模型，使用 CC‑100 和 Wikipedia 進行訓練，採用 SentencePiece 分詞，已在 rinna/japanese‑pretrained‑models repo 中提供（MIT‑licensed，於 2021 年 4 月 7 日發布，於 2021 年 8 月 25 日更新）。
 * [Llama-3.1-Swallow-8B-Instruct-v0.5](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-Instruct-v0.5) - 📥 6k / ⭐ 20 / Llama 3.1 Swallow 是一組 8‑B 和 70‑B 模型，繼續對 Meta 的 Llama 3.1 進行預訓練以提升日語表現，然後在合成日語數據上進行 instruction‑fine‑tune，提供多個已發佈的變體，具有與 gemma‑3‑27b‑it 相當的對話行為改進。
 * [Llama-3.1-Swallow-8B-Instruct-v0.3](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-Instruct-v0.3) - 📥 6k / ⭐ 24 / Llama 3.1 Swallow 是一系列經過日本優化的 8B/70B Llama 3.1 模型，透過持續預訓練和日本專用說明微調進行訓練，最新的 8B‑Instruct‑v0.3 在日本 MT‑Bench 上取得了最先進的成果。
 * [Wanabi-Gemma4-31B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Gemma4-31B-GGUF) - 📥 5k / ⭐ 11 / 一個針對 Google 的 Gemma 4 31B 進行微調的 GGUF 版本，已為 Project Wannabe 的結構化提示格式與日文創作寫作進行優化，同時保留一般對話與推理功能，可用於各種聊天 UI。
 * [japanese-stablelm-instruct-gamma-7B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-gamma-7B-GGUF) - 📥 5k / ⭐ 10 / 此存儲庫提供 GGUF 格式、量化的模型檔，適用於 Stability AI 的日文 StableLM Instruct Gamma 7B，該模型由 Massed Compute 硬體製成，並屬於 TheBloke 的 a16z 資金支持的 LLM 專案的一部分。
 * [Llama-3-ELYZA-JP-8B](https://huggingface.co/elyza/Llama-3-ELYZA-JP-8B) - 📥 5k / ⭐ 150 / Llama‑3‑ELYZA‑JP‑8B 是 ELYZA 推出的日語改良版，8 億參數的 Llama 3 模型，已在 Meta‑Llama‑3‑8B‑Instruct 上為日語進行微調。
 * [LFM2.5-1.2B-JP-202606-ONNX](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606-ONNX) - 📥 5k / ⭐ 7 / 將日本 LFM2.5‑1.2B 模型匯出為 ONNX，以便於在 ONNX Runtime、Transformers.js 與 WebGPU 上進行跨平台推論，提供多種精度變體（FP32、FP16、INT4/FP16 混合）以及建議的 WebGPU 友好 INT4+FP16 格式。
 * [LFM2.5-1.2B-JP-202606](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606) - 📥 4k / ⭐ 82 / LFM 2.5‑1.2B‑JP‑202606 是一款高效能、通用的日語聊天模型，在知識、指令遵循、數學、程式碼與工具使用方面優於同類 200 億參數以下的模型，適合開發者打造具有文化細膩度的日語應用。
 * [japanese-gpt2-small](https://huggingface.co/rinna/japanese-gpt2-small) - 📥 4k / ⭐ 30 / rinna 的日語 GPT‑2 small 為 12 層、768 隱藏單元的 transformer，訓練於日語 CC‑100 和 Wikipedia，使用 SentencePiece 進行分詞，於 2021 年 8 月 25 日以 MIT 版發布（Hugging Face：rinna/japanese‑gpt2‑small，詳見 https://arxiv.org/abs/2404.01657）。
 * [llm-jp-4.1-32b-a3b-thinking](https://huggingface.co/llm-jp/llm-jp-4.1-32b-a3b-thinking) - 📥 4k / ⭐ 26 / 大型語言模型 **llm-jp-4.1-32b-a3b-thinking** 來自國立情報學研究所：一個 33 B‑參數的 Transformer（512 層，128 頭路由器），使用預訓練/中階訓練並透過 SFT/DPO 微調，可下載、使用指南與評估細節。
 * [llm-jp-4.1-32b-a3b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-32b-a3b-thinking-gguf) - 📥 4k / ⭐ 9 / LLM‑jp‑4.1‑32b‑a3b‑thinking 是由 NII 的 Large Language Model R&D Center 發佈的 33 B‑parameter 日語 Transformer，使用 pre‑/mid‑training、監督式微調以及 DPO（不含 RL）進行訓練，可透過 llama.cpp 與自訂 fork 使用。
 * [llm-jp-3-7.2b-instruct](https://huggingface.co/llm-jp/llm-jp-3-7.2b-instruct) - 📥 4k / ⭐ 1 / 大型語言模型（LLM‑jp‑3 系列）由資訊學研究院提供，參數量從 1.8 b 到 172 b，已在 Hugging Face 上上架，並以日文和英文資料進行預訓練。使用時需符合 torch≥2.3.0、transformers≥4.40.1、accelerate≥0.29.3 與 flash‑attn≥2.5.8 的版本要求。
 * [Inkling-2-Mini-JP-GGUF](https://huggingface.co/Aikimi/Inkling-2-Mini-JP-GGUF) - 📥 4k / ⭐ 7 / 一個日本調校的 Inkling 2 Mini GGUF 版本，提升了日語指令與對話詞彙預測（≈5% 更佳 PPL），提供 16GB/24GB 模型尺寸，保持原有常識與文法測試準確度，並以 Apache 2.0 授權發布，來源資料包含 Aya、OASST1、JaQuAD、JGLUE 與 JBLiMP。
 * [Wanabi-Novelist-24B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Novelist-24B-GGUF) - 📥 3k / ⭐ 2 / 一款以日語為重點、經過精細調校的 24B 語言模型，專門用於小說創作，可與 Project Wannabe 與 koboldcpp 一同使用，提供生成、延續及構思任務，同時附帶 GGUF 量化版本（可選擲入 imatrix），但需更新 Wannabe 才能相容。
 * [gpt-neox-japanese-2.7b](https://huggingface.co/abeja/gpt-neox-japanese-2.7b) - 📥 3k / ⭐ 59 / 一個 2.7‑B 參數的日語 GPT‑NeoX 模型，由 ABEJA Inc 在日語 CC‑100 與 OSCAR 上訓練，可透過 Hugging Face Transformers pipelines 或 PyTorch 使用，並以 MIT 授權釋出。
 * [TinySwallow-1.5B-Instruct-GGUF](https://huggingface.co/SakanaAI/TinySwallow-1.5B-Instruct-GGUF) - 📥 3k / ⭐ 31 / TinySwallow‑1.5B‑Instruct‑GGUF 是一款經過指令微調、支援日語的自回歸語言模型，通過 TAID 從 Qwen2.5‑32B‑Instruct 提煉而來，可在 iPhone 與其他平台上進行研究使用。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese](https://huggingface.co/nvidia/NVIDIA-Nemotron-Nano-9B-v2-Japanese) - 📥 3k / ⭐ 146 / 一個九十億參數的日文優化 LLM，NVIDIA Nemotron‑Nano‑9B‑v2‑Japanese，於 2024 年 9 月以前的資料進行訓練，採用混合的 Mamba‑2/MLP/4‑layer‑attention 架構，並在 Nemotron‑Personas‑Japan 工具呼叫資料集中進行微調，可選擇在產生最終答案前生成可控的推理回溯，且可商業使用。
 * [sarashina2.2-1b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-1b-instruct-v0.1) - 📥 3k / ⭐ 17 / 本倉庫托管 SB Intuitions 的 1 B‑參數自回歸式日本指令模型 sarashina2.2‑1b‑instruct‑v0.1，與其他日本‑BERT 進行日本與英語 MT 及指令任務的基準測試，提供一段 torch‑transformer 使用範例，並警告安全訓練有限。
 * [sarashina2.2-0.5b-instruct-v0.1](https://huggingface.co/sbintuitions/sarashina2.2-0.5b-instruct-v0.1) - 📥 3k / ⭐ 16 / SB Intuitions 的 Sarashina2.2‑0.5B instruct v0.1 是一個 5 億參數的日語自回歸模型，在日語和英語 MT 基準上表現優秀，並可透過 torch-transformers 載入。
 * [LFM2.5-1.2B-JP](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP) - 📥 3k / ⭐ 156 / LFM2.5‑1.2B‑JP 是一款為日語優化的聊天模型，在日語知識和指令遵循方面優於 LFM2，支援 LoRA 的微調、使用 Transformers、vLLM、llama.cpp 進行推論，並達到 50.7 JMMLU、58.1 M‑IFEval 和 56.0 GSM8K 分數。
 * [llm-jp-3.1-1.8b-instruct4](https://huggingface.co/llm-jp/llm-jp-3.1-1.8b-instruct4) - 📥 3k / ⭐ 23 / 提供由 NII 出品的 1.8 B 參數 llm‑jp‑3.1‑1.8b‑instruct4 日語指令調校模型，兼容 Hugging Face Transformers 及 Torch ≥ 2.3.0，包含預訓練與微調檢查點及使用示例。
 * [japanese-gpt2-xsmall](https://huggingface.co/rinna/japanese-gpt2-xsmall) - 📥 3k / ⭐ 16 / 一個 6 層、512 隱藏單元的 transformer，名為 Japanese GPT‑2 xSmall，訓練於日本 CC‑100 與 Wikipedia 並使用 SentencePiece tokenization；於 2021 年 8 月 25 日以 MIT 授權發布，並託管於 Hugging Face（rinna/japanese‑gpt2‑xsmall），在 arXiv 2404.01657 中被引用。
 * [ELYZA-japanese-Llama-2-7b-instruct](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-7b-instruct) - 📥 2k / ⭐ 75 / ELYZA‑japanese‑Llama‑2‑7b 是 Meta 的 Llama‑2 模型的 6.27‑B 參數擴充，已在包含 instruct 與 fast 變體的日文資料上進行預訓練，可透過 Hugging Face Transformers 使用。
 * [llm-jp-4-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4-8b-thinking) - 📥 2k / ⭐ 52 / 提供 NII 的 8B 參數 LLM‑jp‑4‑8b‑thinking 日文語言模型，已經以 pre/​mid‑training 訓練並通過 SFT/DPO 對齊，已準備好與 torch‑transformers 一起使用，並附有詳細的 cookbook 指南。
 * [LFM2-350M-PII-Extract-JP](https://huggingface.co/LiquidAI/LFM2-350M-PII-Extract-JP) - 📥 2k / ⭐ 62 / 一款輕量級日語 PII 擷取模型（LFM2‑350M‑PII‑Extract‑JP），僅含 3.5 億參數，能匹配 GPT‑5 的表現，可在裝置上對文件和電子郵件中的敏感資料進行遮蔽。
 * [llm-jp-4-32b-a3b-thinking](https://huggingface.co/llm-jp/llm-jp-4-32b-a3b-thinking) - 📥 2k / ⭐ 40 / 一個32十億參數的日語 transformer LLM (llm‑jp‑4‑32b‑a3b‑thinking)，來自國立情報學研究所 (National Institute of Informatics)，預訓練並通過有監督微調與直接偏好優化進行調整——未使用強化學習——採用 unigram byte‑fallback tokenizer。
 * [gemma-2-2b-jpn-it-GGUF](https://huggingface.co/bartowski/gemma-2-2b-jpn-it-GGUF) - 📥 2k / ⭐ 2 / 基於 Llama.cpp 的 imatrix-quantized 權重，適用於 gemma‑2‑2b‑jpn‑it 模型（f16、Q8_0、Q6_K、Q5_K、Q4_K、Q3_K、Q4_0 版本），已使用 release b3972 編譯，優化為低記憶體 ARM 推理（SVE/i8mm），並可在 LM Studio 中使用特定提示格式。
 * [llm-jp-3-1.8b](https://huggingface.co/llm-jp/llm-jp-3-1.8b) - 📥 2k / ⭐ 17 / 一套日本大型語言模型（1.8 b 至 172 b beta1，含 instruct 變體）來自 NII 研究發展中心，以 Hugging Face Transformers 格式打包，並在混合的日文、英文以及網路語料上預訓練，總 token 數量超過 1 trillion，需至少 torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29、flash‑attn ≥ 2.5。
 * [japanese-stablelm-instruct-beta-7B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-beta-7B-GGUF) - 📥 2k / ⭐ 1 / 倉庫提供使用Massed Compute硬體量化的GGUF格式7B日語StableLM Instruct Beta模型，已準備好可與llama.cpp及熱門AI UI框架一起使用。
 * [japanese-stablelm-instruct-beta-70B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-instruct-beta-70B-GGUF) - 📥 2k / ⭐ 12 / 提供 GGUF 格式、硬體量化的模型檔案，用於 Stability AI 的 70‑billion‑parameter 日本版 StableLM Instruct Beta，準備好與 LLaMA‑cpp‑based 工具一起使用。
 * [llm-jp-3-440m](https://huggingface.co/llm-jp/llm-jp-3-440m) - 📥 2k / ⭐ 2 / LLM‑jp‑3‑440m 是一個符合 Hugging Face 標準的日語 transformer 模型（0.44 billion 參數），屬於 NII 的 LLM‑jp‑3 系列，已在約 1 trillion tokens 上預訓練，且需要 torch ≥2.3.0、transformers ≥4.40.1、accelerate ≥0.29.3 與 flash‑attn ≥2.5.8。
 * [sarashina2-7b](https://huggingface.co/sbintuitions/sarashina2-7b) - 📥 2k / ⭐ 29 / Sarashina2‑7B 是一個擁有 7 B 參數的 Llama‑2 模型，訓練於約 1 T 的 Japanese Common Crawl tokens 與 SlimPajama English data，採用 RoPE‑based architecture，然而它仍未進行 instruction‑unfined，可能產生偏見或不準確的 outputs。
 * [llm-jp-3.1-1.8b](https://huggingface.co/llm-jp/llm-jp-3.1-1.8b) - 📥 2k / ⭐ 14 / llm‑jp‑3.1‑1.8b 是來自 NII 的大型語言模型研發中心的 1.8 億參數日語 LLM，作為 Hugging Face 檢查點發佈（torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29、flash‑attn ≥ 2.5），在倉庫中提供完整模型規格、分詞器和預訓練細節。
 * [Mistral-Nemo-Japanese-Instruct-2408-GGUF](https://huggingface.co/QuantFactory/Mistral-Nemo-Japanese-Instruct-2408-GGUF) - 📥 2k / ⭐ 19 / 一個量化的日語指令調教 Mistral 模型（Mistral‑Nemo‑Japanese‑Instruct‑2408），使用 llama.cpp 建構，授權為 Apache‑2.0，由 Ryosuke Ishigami 撰寫。
 * [Qwen3-Swallow-8B-CPT-v0.2](https://huggingface.co/tokyotech-llm/Qwen3-Swallow-8B-CPT-v0.2) - 📥 2k / ⭐ 2 / 雙語 30 B 及 32 B 參數 LLM——Qwen3‑Swallow v0.2，以 CPT、SFT 與 RLVR 構建，能在日文、日英翻譯、數學與程式編寫上表現卓越，與 Qwen3 相當或更優，並以 AWQ 量化形式於 Hugging Face 發佈。
 * [LFM2.5-1.2B-JP](https://huggingface.co/litert-community/LFM2.5-1.2B-JP) - 📥 2k / ⭐ 1 / 一款完全在裝置上運行的 1.2B 日語聊天模型，LFM2.5‑1.2B‑JP，已轉換為 LiteRT‑LM .litertlm 格式，並使用更新的 ExecutorMetadata 以支援 litert‑lm ≥ 0.15，可在沒有網路連線的筆記型電腦或智慧手機上進行 CPU 與 GPU 推論（int8/int4），平均速度約 100 tok/s。
 * [TinySwallow-1.5B-Instruct](https://huggingface.co/SakanaAI/TinySwallow-1.5B-Instruct) - 📥 2k / ⭐ 62 / TinySwallow‑1.5B‑Instruct 是一個 1.5 B 日語指令調校的自回歸語言模型，經由 TAID 從 Qwen2.5‑32B‑Instruct 蒸餾，僅供研究使用。
 * [llm-jp-3.1-13b-instruct4](https://huggingface.co/llm-jp/llm-jp-3.1-13b-instruct4) - 📥 2k / ⭐ 19 / LLM‑jp‑3.1‑13b‑instruct4 是一個 13‑B 的、已經進行指令預訓練的日語語言模型，由 NII 的 R&D Center 開發，並以 Hugging‑Face Transformers 的 checkpoint 形式發布，使用 UNIGRAM‑byte‑fallback tokenizer。
 * [llm-jp-4.1-33b-thinking-gguf](https://huggingface.co/llm-jp/llm-jp-4.1-33b-thinking-gguf) - 📥 2k / ⭐ 6 / LLM‑jp‑4.1‑33b‑thinking 是日本資訊學研究院 LLM‑R&D Center 所開發的 33 B transformer 語言模型，僅在中期訓練時預訓練，並透過監督式微調與直接偏好優化進行後續訓練，可通過 llama.cpp（經分支）使用，且於倉庫的 cookbook 中有詳細說明。
 * [gpt2-small-japanese-char](https://huggingface.co/ku-nlp/gpt2-small-japanese-char) - 📥 2k / ⭐ 3 / 日文字符級 GPT‑2 Small（90 M 參數），在約 171 GB 日語維基百科、CC‑100 和 OSCAR 上預訓練，使用 AdamW 優化器和線性學習率計畫，在單一 NVIDIA A100 上訓練約 3 個月，可透過 Hugging Face pipelines 用於文字生成或特徵擷取。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-gguf](https://huggingface.co/mmnga-o/NVIDIA-Nemotron-Nano-9B-v2-Japanese-gguf) - 📥 2k / ⭐ 54 / GGUF‑格式的 NVIDIA‑Nemotron‑Nano‑9B‑v2‑Japanese，從imatrix數據集重建，已準備好使用 llama.cpp 在 CUDA 上運行。
 * [ELYZA-Thinking-1.0-llm-jp-4-32b-a3b](https://huggingface.co/elyza/ELYZA-Thinking-1.0-llm-jp-4-32b-a3b) - 📥 2k / ⭐ 9 / 一個以日語為中心的推理模型（ELYZA‑Thinking 1.0‑llm‑jp‑4‑32b‑a3b），建立於 llm‑jp/llm‑jp‑4‑32b‑a3b‑base，經過中期及後期訓練，使用本地化的數學、編碼、STEM 與指令跟隨資料，以在基準套件中擁有優秀的日語知識回想與推理能力。
 * [llm-jp-3-7.2b-instruct3](https://huggingface.co/llm-jp/llm-jp-3-7.2b-instruct3) - 📥 2k / ⭐ 4 / 承載 LLM‑jp‑3‑7.2b‑instruct3 7.2 B‑parameter 的日語語言模型，該模型來自信息學國立研究院，已在日語維基百科和 Common Crawl 上進行預訓練，採用 Hugging Face Transformers 格式，並且需要 torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29 以及 flash‑attn ≥ 2.5。
 * [gpt2-large-japanese](https://huggingface.co/abeja/gpt2-large-japanese) - 📥 2k / ⭐ 18 / 由 ABEJA, Inc. 在日本 CC‑100、Wikipedia、OSCAR 上訓練的大型日語 GPT‑2 模型，使用 sentencepiece 進行分詞，可透過 Hugging Face transformers 在 PyTorch 或 TensorFlow 使用，並採用 MIT 授權。
 * [japanese-gpt-1b](https://huggingface.co/rinna/japanese-gpt-1b) - 📥 2k / ⭐ 108 / 一個 1.3‑B‑parameter、24‑layer transformer GPT‑1B，在 Japanese C4、CC‑100 以及 Wikipedia 上訓練，於 2022 年 1 月 26 日由 rinna Co. 發布，並以 MIT license 供使用。
 * [Kyalulu-E2B-JP-Rolepaly-beta-GGUF](https://huggingface.co/Naotaka0127/Kyalulu-E2B-JP-Rolepaly-beta-GGUF) - 📥 2k / ⭐ 3 / 日語角色扮演 Gemma‑4 檢查點（已量化為 GGUF）提供多種檔案尺寸，並建議使用 LM Studio/llama.cpp 的設定以達到最佳性能。
 * [open-calm-small](https://huggingface.co/cyberagent/open-calm-small) - 📥 2k / ⭐ 21 / OpenCALM 是 CyberAgent 發布的一系列日語僅解碼器 Transformer 語言模型（參數 160 M–6.8 B），訓練於日語維基百科和 Common Crawl，並以 CC BY‑SA 4.0 授權發行。
 * [llm-jp-3-1.8b-instruct](https://huggingface.co/llm-jp/llm-jp-3-1.8b-instruct) - 📥 1k / ⭐ 25 / 來自國立情報學研究所的 Hugging Face 兼容的以日語為中心的 transformer 模型（llm‑jp‑3‑1.8b、1.8b‑instruct、3.7b、3.7b‑instruct、13b、13b‑instruct、17.2b‑beta1、17.2b‑beta1‑instruct），已在多樣化的日語和英語語料庫（包括 Wikipedia、Common Crawl、WARP、Kaken、Dolma）上預訓練，並且需要 torch ≥ 2.3、transformers ≥ 4.40、accelerate 與 flash‑attn。
 * [llm-jp-3-13b-instruct](https://huggingface.co/llm-jp/llm-jp-3-13b-instruct) - 📥 1k / ⭐ 30 / 一個由 NII LLM 研發中心開發的日語大型 Transformer 模型（llm‑jp‑3‑13b‑instruct），基於 Hugging Face Transformers，並在混合日英語料庫上進行預訓練，擁有 2.1 T 個參數，支援 torch ≥ 2.3、transformers ≥ 4.40、accelerate ≥ 0.29 與 flash‑attn ≥ 2.5.8。
 * [jinen-v2-xsmall.gguf](https://huggingface.co/togatogah/jinen-v2-xsmall.gguf) - 📥 1k / ⭐ 1 / 一個 GGUF 格式的日語假名-漢字轉換模型（jinen‑v2‑xsmall，35.7 M），需要 NFKC 正規化提示，在 AJIMEE‑Bench 上以各種量化方式達到約 73–74 % 的準確率，可通過帶有特殊 Unicode token 標記的 llama‑server 使用，並遵循 CC BY‑SA 4.0 許可證。
 * [nova-uncensored-qwen3-swallow-8b-gguf](https://huggingface.co/nukonukomain/nova-uncensored-qwen3-swallow-8b-gguf) - 📥 1k / ⭐ 1 / NOVA Uncensored 是一個以日語為主的 Qwen3 Swallow 8B 推廣版本，採用 QLoRA+LoRA SFT 來降低過度拒絕，同時保持安全性，以 GGUF 格式提供，授權為 Apache 2.0。
 * [Mistral-Nemo-Japanese-Instruct-2408](https://huggingface.co/cyberagent/Mistral-Nemo-Japanese-Instruct-2408) - 📥 1k / ⭐ 49 / 一個日語持續預訓練的 Mistral‑Nemo 模型（Mistral‑Nemo‑Japanese‑Instruct‑2408），基於 mistralai/Mistral‑Nemo‑Instruct‑2407 建構，可透過 transformers 使用裝置映射與 ChatML 版面提示，並由 Ryosuke Ishigami 以 Apache‑2.0 授權發布。
 * [plamo-3-0.8b-fin-instruct](https://huggingface.co/pfnet/plamo-3-0.8b-fin-instruct) - 📥 1k / ⭐ 6 / PLaMo‑3‑0.8B‑Fin‑Instruct 是一個小型日本因果解碼器 LLM（262k‑token 上下文，BF16），在金融資料上進行指令調整與偏好優化的微調模型，採用 PLaMo 社群授權發布，需 Python ≥ 3.10、NumPy ≥ 1.26.4、Numba ≥ 0.60.0、Torch 2.6–2.9、Transformers 5+ 及 Accelerate。
 * [gpt2-base-japanese-v2](https://huggingface.co/ClassCat/gpt2-base-japanese-v2) - 📥 1k / ⭐ 1 / 一個基於日語的 GPT‑2 基礎模型（v2），使用 CC‑100/ja 子集訓練，採用 60,000 個 token 的 BPE 分詞器，可通過 Hugging Face transformers pipeline 使用。
 * [japanese-stablelm-base-beta-70B-GGUF](https://huggingface.co/TheBloke/japanese-stablelm-base-beta-70B-GGUF) - 📥 1k / ⭐ 2 / 提供由 Stability AI 生成的 GGUF‑量化 70 B 日語 StableLM Base Beta 模型檔案（使用 Massed Compute 硬體），並附上 a16z 補助、TheBloke Discord、Patreon 的連結，以及兼容的 UI 和庫，如 text‑generation‑webui、KoboldCpp、LM Studio、LoLLMS、Faraday.dev、ctransformers 與 llama‑cpp‑python。
 * [ELYZA-japanese-Llama-2-13b-fast-instruct-GGUF](https://huggingface.co/second-state/ELYZA-japanese-Llama-2-13b-fast-instruct-GGUF) - 📥 1k / ⭐ 1 / 量化的日本版 LLaMA‑2‑13B Fast Instruct 模型（各種 GGUF 格式）供 LlamaEdge v0.2.8+ 使用，提供多種尺寸-品質折衷方案以及命令列或 wasm API 範例。
 * [Gemma-2-Llama-Swallow-9b-it-v0.1](https://huggingface.co/tokyotech-llm/Gemma-2-Llama-Swallow-9b-it-v0.1) - 📥 1k / ⭐ 4 / Gemma‑2‑Llama‑Swallow 是一個日本增強、支援英語的 LLM 系列，透過對 Gemma‑2 的持續預訓練以及指令微調來構建，提供 2b/9b/27b 變體，包括預訓練模型與已進行指令微調的模型。
 * [gpt2-small-japanese](https://huggingface.co/nlp-waseda/gpt2-small-japanese) - 📥 1k / ⭐ 1 / 日文 GPT‑2 以維基百科與 CC‑100 為預訓練資料，可透過 Juman++ 進行詞語切分微調，並可使用 Hugging Face transformers 於生成或下游任務。
 * [plamo-3-8b-fin-instruct](https://huggingface.co/pfnet/plamo-3-8b-fin-instruct) - 📥 1k / ⭐ 10 / Instruction‑tuned PLaMo‑3‑8B-Fin-Instruct 是一款日語推理聊天模型，專為金融領域設計，使用金融語料訓練，支援函式呼叫並以指定的 Python/torch 依賴項構建。
 * [llm-jp-3-3.7b](https://huggingface.co/llm-jp/llm-jp-3-3.7b) - 📥 1k / ⭐ 11 / 日文 Transformer LLM（llm‑jp‑3‑1.8b、3‑3.7b、3‑13b、beta 1‑72b）來自 NII，Hugging Face 兼容的檢查點已在日本維基百科、Common Crawl、WARP、Kaken、Dolma 等資料上預訓練，需要 torch ≥ 2.3、transformers ≥ 4.40、accelerate 和 flash‑attn。
 * [llm-jp-4-33b-thinking](https://huggingface.co/llm-jp/llm-jp-4-33b-thinking) - 📥 1k / ⭐ 45 / 存放 NII 的 LLM 研究中心所開發的 llm‑jp‑4‑33b‑thinking 33 B‑parameter transformer 模型的倉庫，經由監督式與偏好優化進行微調，並提供實務使用指南。
 * [llm-jp-4-33b-base](https://huggingface.co/llm-jp/llm-jp-4-33b-base) - 📥 1k / ⭐ 8 / 一款 33 B 參數的日本 LLM‑jp-4 系列基礎模型，來自 NII 的 R&D Center，僅使用預訓練和中間訓練（不含 RL），可通過 SFT/DPO 進行微調，並在倉庫中的 cookbook 提供詳細使用指南。
 * [jinen-v1.1-beta.gguf](https://huggingface.co/togatogah/jinen-v1.1-beta.gguf) - 📥 1k / ⭐ 1 / 一個基於 GGUF 的日語假名-漢字轉換原型（jinen‑v1.1‑beta），針對 NFKC 正規化進行優化，使用 AJIMEE‑Bench 200 題目評估，在多種量化方式（Q8_0、Q5_K_M、Q4_K_M）下達到約 80% 的 Accuracy@1。
 * [gpt2-small-ja](https://huggingface.co/colorfulscoop/gpt2-small-ja) - 📥 1k / ⭐ 4 / 日語 GPT‑2‑small（32k 詞彙）於 2021 年 8 月的日本維基百科約 5.4 億個 token 上訓練，使用 Adam 與線性學習率熱身，在 30 個 epoch 後達到 29.13 的困惑度，可透過 Hugging Face pipeline 進行文字生成。
 * [gpt2-small-japanese-wikipedia](https://huggingface.co/nlp-waseda/gpt2-small-japanese-wikipedia) - 📥 1k / ⭐ 3 / 日語 GPT‑2 “gpt2-small-japanese-wikipedia” 是一個已預訓練的語言模型，經過在日文維基百科上的微調，需要使用 Juman++ 斷詞和 SentencePiece 分詞來進行文字生成或下游任務。
 * [gemma-2-baku-2b-it-GGUF](https://huggingface.co/MCZK/gemma-2-baku-2b-it-GGUF) - 📥 1k / ⭐ 2 / 將 rinna/gemma‑2‑baku‑2b‑it 模型轉換為 GGUF 格式，並應用 TFMC 的 c4_en_ja_imatrix.txt 中的 K‑quantized iMatrix。
 * [gpt2-japanese-lyric-small](https://huggingface.co/skytnt/gpt2-japanese-lyric-small) - 📥 1k / ⭐ 3 / 使用 143,587 個由 uta‑net 收集的日語歌詞所訓練的 Japanese GPT‑2 歌曲生成模型，可於 https://lyric.fab.moe/ 試用，推論方式採用 Hugging Face 的 T5Tokenizer 與 GPT2LMHeadModel。
 * [japanese-gpt-neox-3.6b-instruction-sft-v2](https://huggingface.co/rinna/japanese-gpt-neox-3.6b-instruction-sft-v2) - 📥 1k / ⭐ 26 / 日本語 3.6B 參數 GPT‑NeoX 模型經過調校以符合指令追蹤 (SFT‑v2)，在 100 個提示上與先前的 SFT 針對 ChatGPT 進行測試，於 2023 年 3 月 31 日發布。
 * [gpt2-medium-japanese-char](https://huggingface.co/ku-nlp/gpt2-medium-japanese-char) - 📥 1k / ⭐ 3 / 日語字符級 GPT‑2 Medium（3.10億參數），訓練於約171 GB 的日語維基百科、CC‑100 及 OSCAR 資料，可透過 Hugging Face pipelines 用於文字生成或特徵提取。
 * [llm-jp-3-7.2b](https://huggingface.co/llm-jp/llm-jp-3-7.2b) - 📥 1k / ⭐ 1 / NII R&D Center 的大型語言模型 (LLM-jp-3) 提供 37 億參數、基於 transformer 的日文 LLM，已在 Wikipedia、Common Crawl 與 WARP/PDF 上進行預訓練，可透過 Hugging Face 使用，需搭配 torch≥2.3.0、transformers≥4.40.1、accelerate≥0.29.3、flash-attn≥2.5.8，以及自訂的 Unigram tokenizer。
 * [open-calm-7b](https://huggingface.co/cyberagent/open-calm-7b) - 📥 1k / ⭐ 205 / OpenCALM 是 CyberAgent, Inc. 推出的日本式解碼器專用 Transformer 語言模型套件，參數量從 160 M 到 6.8 B 不等，已在 Wikipedia 和 Common Crawl 上進行預訓練，可透過 Transformers library 以 CC BY‑SA 4.0 授權取得。
 * [gpt2-xl-japanese](https://huggingface.co/nlp-waseda/gpt2-xl-japanese) - 📥 1k / ⭐ 13 / 日文 GPT‑2 XL（≈1.5 B 參數）預訓練於日文維基百科與 CC‑100，採用 Radford+2019 架構，已準備好進行文字生成或使用 Juman++ 詞彙切分及 neologdn 正規化進行微調。
 * [llm-jp-1.3b-v1.0](https://huggingface.co/llm-jp/llm-jp-1.3b-v1.0) - 📥 1k / ⭐ 15 / 來自 LLM‑jp 合作計畫的大型語言模型——變體包括 1.3 B 和 13 B 語句調校、LoRA 與預訓練檢查點——以 Hugging Face Transformers 格式提供，需安裝 torch≥2.0.0、transformers≥4.34.0、accelerate 0.23.0，並使用 Megatron‑DeepSpeed 在混合日語/英語/源碼資料上訓練。
 * [japanese-large-lm-1.7b](https://huggingface.co/line-corporation/japanese-large-lm-1.7b) - 📥 1k / ⭐ 27 / 1.7 B‑parameter 日本語模型，由 LINE 建立，基於 GPT‑2/GPTNeoX 架構，在約 650 GB 的日本 C4/CC‑100/Oscar 與內部網頁文本上訓練，達成 8.57 perplexity，並以 Apache 2.0 授權發布。
 * [ELYZA-japanese-Llama-2-13b-fast-instruct](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-13b-fast-instruct) - 📥 1k / ⭐ 24 / 一個日本語增強的 13 B Llama‑2 模型（ELYZA‑japanese‑Llama‑2‑13b）以及快速指令變體，基於 Llama 2 並進行額外預訓練以提升日文能力，並在 Meta 的 LLAMA 2 Community License 下發布。
 * [aibuncho-japanese-novel-gpt-j-6b-gguf](https://huggingface.co/mmnga/aibuncho-japanese-novel-gpt-j-6b-gguf) - 📥 1k / ⭐ 4 / 已將日本小說 GPT‑J‑6B 轉換為 GGUF，供 llama.cpp（分支 mmnga‑dev）使用，並提供了使用範例，但請注意當 llama.cpp 採用原生 gptneox 或 gpt2 支援時可能會失效。
 * [gpt2-large-japanese-char](https://huggingface.co/ku-nlp/gpt2-large-japanese-char) - 📥 1k / ⭐ 5 / 日文字符級別 GPT‑2 Large（717 M 參數），預訓練於 171 GB 的日文維基百科、CC‑100 與 OSCAR 資料，使用 AdamW 和線性學習率調度，在單顯卡 NVIDIA A100 GPU 上訓練約 8 個月。
 * [Swallow-7b-instruct-hf](https://huggingface.co/tokyotech-llm/Swallow-7b-instruct-hf) - 📥 997 / ⭐ 44 / TokyoTech‑LLM 提供 Swallow Llama 2 系列——日語加強、超監督微調與無詞彙擴展變體，適用於 7B、13B 與 70B 模型，最新發布包含 Swallow‑7b‑instruct‑v0.1 與 Swallow‑70b‑NVE‑hf。
 * [llm-jp-3-3.7b-instruct](https://huggingface.co/llm-jp/llm-jp-3-3.7b-instruct) - 📥 986 / ⭐ 13 / 由 NII 的 Large Language Models R&D Center 發佈的日語與多語言語言模型（1.8 bn 至 13 bn 參數，提供 base 與 instruct 變體），已打包為 Hugging Face Transformers，並已在 Japanese Wikipedia、Common Crawl、WARP/PDF/HTML、Kaken、English Wikipedia 與 Dolma 數據集上進行預訓練。
 * [ELYZA-japanese-Llama-2-7b-fast-instruct-GPTQ](https://huggingface.co/dahara1/ELYZA-japanese-Llama-2-7b-fast-instruct-GPTQ) - 📥 939 / ⭐ 3 / 一個 4‑bit 定量化、4.11 GB 的日本語指令調校版本的 Meta Llama 2‑7B（原始為 13.69 GB），需要 GPU 和 autoGPTQ 運行，提供更快的推理速度但相較於完整模型的指令跟隨性能降低，可選擇 AWQ、llama.cpp 與 gguf 變體等。
 * [japanese-large-lm-3.6b-instruction-sft](https://huggingface.co/line-corporation/japanese-large-lm-3.6b-instruction-sft) - 📥 921 / ⭐ 27 / 一個由LINE Corporation微調、擁有36億參數的日語語言模型，旨在提升對話表現，採用Apache 2.0 license發布。
 * [ELYZA-japanese-Llama-2-7b-fast](https://huggingface.co/elyza/ELYZA-japanese-Llama-2-7b-fast) - 📥 863 / ⭐ 22 / ELYZA‑japanese‑Llama‑2‑7b 是 Meta 的 Llama‑2‑7B 的 6.27‑B‑parameter 日本語擴展版本，進一步針對日本語語言任務進行預訓練，並提供 base、instruct、fast 和 fast‑instruct 變體，由 ELYZA 團隊在 Llama 2 Community License 下維護。
 * [Wanabi-Novelist-12B-GGUF](https://huggingface.co/kawaimasa/Wanabi-Novelist-12B-GGUF) - 📥 791 / ⭐ 2 / 一款日語小說寫作 LLM，Wanabi‑Novelist‑12B，由 Mistral‑Nemo‑Base‑2407 微調而成並為 Project Wannabe 優化，可透過 GUI 進行生成、延續與構思產生任務，支援 GGUF 量化（包含實驗性 imatrix），但需使用更新的 Wannabe 軟體並謹慎校準以避免性能損失。

### automatic-speech-recognition
 * [wav2vec2-large-xlsr-53-japanese](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-japanese) - 📥 16M / ⭐ 121 / 日語 wav2vec‑2 XLSR‑53 在 Common Voice 6.1、CSS10 與 JSUT 上微調，需要 16 kHz 音訊，並可透過 HuggingSound 或 HuggingFace pipelines 使用。
 * [wav2vec2-large-xlsr-japanese-hiragana](https://huggingface.co/vumichien/wav2vec2-large-xlsr-japanese-hiragana) - 📥 163k / ⭐ 11 / 一個經由 facebook/wav2vec2‑large‑xlsr‑53 在 Common Voice 與 JSUT corpus 微調的日語語音辨識模型，已優化為 16 kHz 音訊輸入。
 * [kotoba-whisper-v2.0](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.0) - 📥 36k / ⭐ 106 / Kotoba‑Whisper v2.0 是一款從 OpenAI Whisper large‑v3 提煉的日語ASR模型，使用 7.2 million ReazonSpeech 片段訓練，速度比原版快 6.3×，同時在領域測試中匹配教師模型的 CER/WER，並包含 stable‑ts/punctuation 支援及完整訓練程式碼於 GitHub。
 * [anime-whisper](https://huggingface.co/litagin/anime-whisper) - 📥 30k / ⭐ 167 / Anime Whisper 是一個輕量級的日語 ASR 模型，已在約 5,300 小時的動漫式對白上微調，提供低幻覺、節奏對齊的標點符號，並能準確轉錄非語音聲音和 NSFW 內容，必須在沒有初始提示的情況下運行。
 * [kotoba-whisper-v2.0-faster](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.0-faster) - 📥 15k / ⭐ 29 / Kotoba Whisper v2.0 已轉換為 CTranslate2 格式，可與 CTranslate2 與 faster‑whisper 一同使用，並提供安裝、推理範例、Apple M2 基準測試以及轉換說明。
 * [kotoba-whisper-v2.2](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.2) - 📥 15k / ⭐ 136 / Kotoba‑Whisper‑v2.2 是一款日語 ASR 模型，擴展了 kotoba‑whisper‑v2.0，整合了 integrated diarization 與 automatic punctuation，透過 HuggingFace‑Transformers pipeline 實現，並與 Asahi Ushio 和 Kotoba Technologies 合作開發。
 * [japanese-hubert-base-phoneme-ctc-v4](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v4) - 📥 13k / ⭐ 5 / 已微調日本 Hubert‑Base 的 CTC 音素辨識 (v4)，包含更新的句子過濾規則、發音調整，以及將 GPU 切換至 A6000，訓練停止於 110k 步。
 * [Qwen3-ASR-1.7B-JA](https://huggingface.co/neosophie/Qwen3-ASR-1.7B-JA) - 📥 12k / ⭐ 18 / Fine‑tuned Qwen3‑ASR‑1.7B for Japanese ASR，優化以準確轉錄專有名詞、組織及產品名稱、漢字濃厚以及日英混合技術術語。
 * [japanese-wav2vec2-large-rs35kh](https://huggingface.co/reazon-research/japanese-wav2vec2-large-rs35kh) - 📥 12k / ⭐ 4 / 使用了 ReazonSpeech v2.0 微調的日本語 wav2vec 2.0 Large (319 M 參數) 在日本語 ASR 上提供了平均 16.25 % CER，勝過其他 wav2vec 2.0 系列。
 * [japanese-hubert-base-phoneme-ctc-v2](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v2) - 📥 10k / ⭐ 4 / Fine‑tuned Japanese phoneme CTC model based on rinna/japanese-hubert-base, released as a higher‑accuracy v2 that excludes sentences containing “日本/方/明日”, removes those with “十/0/０” whose pyopenjtalk-plus pronunciation includes “ジュッ”, and changes the “言う” pronunciation from “イウ” to “ユー”.
 * [japanese-wav2vec2-base-rs35kh](https://huggingface.co/reazon-research/japanese-wav2vec2-base-rs35kh) - 📥 8k / ⭐ 3 / Japanese‑wav2vec2‑base‑rs35kh 是一個擁有 **96.7 M** 參數的 **wav2vec 2.0** Base 模型，已在 **ReazonSpeech v2.0 Japanese ASR corpus** 上微調，達到 **13.22 % CER**，可透過 **Hugging Face transformers** 部署，並以 **Apache 2.0 license** 發布。
 * [parakeet-tdt_ctc-0.6b-ja](https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja) - 📥 7k / ⭐ 74 / NVIDIA NeMo 的 0.6 B‑參數 Hybrid FastConformer‑TDT‑CTC ASR 模型能帶標點符號轉錄日語語音，並且可在 NeMo 框架內進行推論或微調。
 * [Haas-ja-v1.0-GGUF](https://huggingface.co/sakasegawa/Haas-ja-v1.0-GGUF) - 📥 7k / ⭐ 7 / Haas‑ja‑v1.0 是一個適用於 speech.cpp 0.9.4+ 的 GGUF 模型，實作了 FastConformer 日語辨識器並使用 Kimi Delta Attention，支援 Metal、Vulkan 與 CPU 推論，並提供 ASR、VAD、時間戳記、自訂詞彙表及伺服器部署的命令列工具。
 * [Haas-ja-v1.0](https://huggingface.co/third-intelligence/Haas-ja-v1.0) - 📥 5k / ⭐ 85 / Haas‑ja‑v1.0 是一款快速且準確的日語語音辨識模型，採用 NVIDIA 的 Parakeet‑TDT 架構，結合 FastConformer 編碼器與 Kimi Delta Attention 預測網路，達成嚴格 6.12 % CER，同時以極低成本超越商業 API。
 * [kotoba-whisper-bilingual-v1.0](https://huggingface.co/kotoba-tech/kotoba-whisper-bilingual-v1.0) - 📥 4k / ⭐ 19 / Kotoba‑Whisper‑Bilingual v1.0 提供 6.3 倍更快的蒸餾 Whisper 模型，支援日本語與英語的 ASR 以及雙向語音轉文字翻譯，這些模型由 OpenAI 的 Whisper large‑v3 透過 knowledge distillation 與 cross‑entropy 及 KL‑divergence loss 建構。
 * [reazonspeech-nemo-v2](https://huggingface.co/reazon-research/reazonspeech-nemo-v2) - 📥 4k / ⭐ 41 / reazonspeech-nemo-v2 是一款擁有 619‑M參數的日語長文語音識別模型，基於改進版 Fast‑Conformer 與 Linearly Scalable Attention 架構構建，訓練於 ReazonSpeech v2.0 資料集，透過 subword RNN‑T decoder（3000‑token SentencePiece）提供多小時推理，並以 Apache 2.0 授權方式分發。
 * [Qwen3-ASR-1.7B-JA-Anime-Galgame](https://huggingface.co/jaykwok/Qwen3-ASR-1.7B-JA-Anime-Galgame) - 📥 4k / ⭐ 4 / 完整微調的 1.7B Qwen3-ASR 檢查點，用於日語 galgame、視覺小說和動漫風格語音辨識，訓練於 Galgame_Speech_ASR 資料集，並提供推論權重與訓練恢復檔以支援領域調整及字幕生成工作流程。
 * [qwen3-asr-1.7b-ja-anime-GGUF](https://huggingface.co/cstr/qwen3-asr-1.7b-ja-anime-GGUF) - 📥 3k / ⭐ 4 / GGUF‑量化的 Qwen3‑ASR‑1.7B，針對日語動漫/美少女遊戲語音進行微調，支援 30+ 程式語言以及 CrispASR，提供兩種尺寸（約 1.3 GB Q4_K 與 約 2.5 GB Q8_0），採用 Apache 2.0 授權。
 * [parakeet-tdt-0.6b-ja-GGUF](https://huggingface.co/cstr/parakeet-tdt-0.6b-ja-GGUF) - 📥 3k / ⭐ 1 / 一個已轉換為 GGUF 的 0.6 B 日語 Parakeet TDT‑CTC 模型，可與 CrispASR 的 CLI 一起使用進行 TDT 解碼（CTC 回退），在 JSUT 上達到 6.4 % CER，並提供單詞級時間戳。它有完整的 1.24 GB 精確位元構建版本，以及約 470 MB 的 Q4_K 定量化變體（該變體在大約 8 個 token 後會退化，因此推薦使用 F16）。
 * [kotoba-whisper-v1.1](https://huggingface.co/kotoba-tech/kotoba-whisper-v1.1) - 📥 2k / ⭐ 34 / Kotoba‑Whisper v1.1 是一個日語 ASR 模型，透過整合標點符號添加後處理流程來擴充 kotoba‑whisper‑v1.0，在提升轉錄準確率（CER）的同時，也減少 50 分鐘日語音訊的推論延遲。
 * [Qwen3-ASR-1.7B-JA-Anime-Galgame-hf](https://huggingface.co/jaykwok/Qwen3-ASR-1.7B-JA-Anime-Galgame-hf) - 📥 2k / ⭐ 10 / 一個符合 Hugging Face 的 Qwen3‑ASR‑1.7B‑JA‑Anime‑Galgame checkpoint 轉換，保留微調權重，同時調整其佈局以便原生 Transformers 載入並支援日語動畫/美少女遊戲語音生成。
 * [mms-300m-ForcedAligner-karaoke-ja-Latn](https://huggingface.co/NextFire/mms-300m-ForcedAligner-karaoke-ja-Latn) - 📥 2k / ⭐ 3 / 一個針對日語羅馬字卡拉OK 歌詞的微調對齊模型（MMS-300M），附帶筆記本和 TrackIO 工具。
 * [japanese-hubert-base-phoneme-ctc](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc) - 📥 2k / ⭐ 5 / 基於 rinna/japanese‑hubert‑base 的微調日語音素 CTC 模型，使用 ReazonSpeech v2 數據與 pyopenjtalk‑plus 標籤訓練，在新版 v2 釋出（prj-beatrice/japanese-hubert-base-phoneme-ctc-v2）中達到更佳準確度。
 * [anime-whisper-ct2-int8](https://huggingface.co/quantumcookie/anime-whisper-ct2-int8) - 📥 2k / ⭐ 1 / CTranslate2 實作的 Anime Whisper（INT8‑quantized）用於快速、精準地轉錄日本動畫對白。
 * [kotoba-whisper-v2.1](https://huggingface.co/kotoba-tech/kotoba-whisper-v2.1) - 📥 1k / ⭐ 18 / Kotoba‑Whisper‑v2.1 是一款日語 ASR 模型，繼承了 kotoba‑whisper‑v2.0，並整合了標點符號後處理流程，能保持相當的 CER 性能，同時實現無縫、能感知標點符號的轉錄。
 * [whisper-ja-1.5B-ct2](https://huggingface.co/TransWithAI/whisper-ja-1.5B-ct2) - 📥 1k / ⭐ 12 / 將 Whisper‑large‑v3 日語微調模型（whisper‑ja‑1.5B）轉換為 CTranslate2 格式，使用 bfloat16 權重以提升 faster‑whisper 的速度，同時保持在 OOPPEENN、Reazon、小虫哥_、Common Voice 20 上的競爭性 SOTA CER，並已於 KitsuneX07、TEDxJP、kotoba‑tech、Saruwatari‑lab、grider‑withourai 進行測試。
 * [japanese-hubert-base-phoneme-ctc-v3](https://huggingface.co/prj-beatrice/japanese-hubert-base-phoneme-ctc-v3) - 📥 1k / ⭐ 5 / Fine‑tuned Japanese HuBERT‑base for CTC phoneme recognition (v3)，加入 MeCab N‑best 與 pyopenjtalk‑plus 後處理，使用結合 CTC 和 MeCab 成本的加權損失、更新排除規則，以及新增「ty」音素。
 * [Haas-ja-v1.0-dialogue](https://huggingface.co/dena-ai/Haas-ja-v1.0-dialogue) - 📥 1k / ⭐ 6 / 精調的 ASR 模型（Haas‑ja‑v1.0）能準確轉錄日語口語對話，處理回應聲與數字，並在僅含噪音的音訊中抑制輸出；同時保持原始速度，在 CER 與幻覺率方面優於基礎模型。
 * [moonshine-tiny-ja](https://huggingface.co/moonshine-ai/moonshine-tiny-ja) - 📥 1k / ⭐ 12 / Moonshine 提供緊湊的 ASR 模型，可在邊緣設備上實時轉錄日語語音，並提供預訓練權重、使用程式碼以及模型細節，以便與 transformer pipeline 整合。

### fill-mask
 * [bert-base-japanese-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-whole-word-masking) - 📥 435k / ⭐ 76 / Japanese BERT‑base 預訓練於 2019 年日本維基百科，使用 IPA 字典與整詞掩碼，12 層、768 維，32,000 詞表，512 令牌序列，1 百萬步；可於 cl‑tohoku/bert‑japanese 在 CC‑BY‑SA 條款下取得。
 * [bert-base-japanese-char-v2](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v2) - 📥 53k / ⭐ 6 / 一個 BERT‑base 日語模型（12 層，768 維隱藏狀態，12 頭）在 30 M 句子（約 4 GB）上訓練，使用 Unidic 2.1.2 詞級分詞，隨後進行字級分詞和整詞遮蔽，使用 512 令牌序列、256 批次及 1 M 訓練步驟。
 * [deberta-v2-large-japanese-char-wwm](https://huggingface.co/ku-nlp/deberta-v2-large-japanese-char-wwm) - 📥 52k / ⭐ 10 / Japanese DeBERTa V2 大型模型已在 171 GB 的日語維基百科、CC‑100、與 OSCAR 上訓練，採用字符級 sentencepiece tokenization 與 whole‑word masking，已準備好通過 Hugging Face Transformers 進行下游微調。
 * [modernbert-ja-310m](https://huggingface.co/sbintuitions/modernbert-ja-310m) - 📥 30k / ⭐ 33 / ModernBERT‑Ja‑310M 是一款日語 BERT 變體，結合了 local‑global attention 與 RoPE，已在 4.09 T 個日語/英語文本 token 上訓練，支持 102 400 個詞彙、8 192 token 序列，並被優化以配合 Flash Attention 2。
 * [deberta-v2-base-japanese](https://huggingface.co/ku-nlp/deberta-v2-base-japanese) - 📥 17k / ⭐ 30 / 日文 DeBERTa V2 基礎模型，已在 171 GB 日文維基百科、CC‑100 與 OSCAR 資料上使用 Juman++ 斷詞與 SentencePiece Tokenization 進行預訓練，訓練時間三週，使用八台 NVIDIA A100 GPU，已準備好進行微調。
 * [deberta-v2-base-japanese-char-wwm](https://huggingface.co/ku-nlp/deberta-v2-base-japanese-char-wwm) - 📥 17k / ⭐ 1 / 一個以 171 GB 日本維基百科、CC‑100 與 OSCAR 文本預訓練的日語 DeBERTa‑V2 基礎模型，採用字元級分詞、全詞遮罩模式，已在 8 台 A100 GPU 上訓練 20 天，並準備好進行下游微調。
 * [modernbert-ja-130m](https://huggingface.co/sbintuitions/modernbert-ja-130m) - 📥 14k / ⭐ 51 / 一個 132 百萬參數的 Japanese ModernBERT 模型，結合 local‑global 與 RoPE attention，在 4.39 T tokens（日語/英語）上訓練，含有 102‑k‑size 的 vocab，最大 token 長度 8,192，並優化為 Flash Attention 2。
 * [line-distilbert-base-japanese](https://huggingface.co/line-corporation/line-distilbert-base-japanese) - 📥 13k / ⭐ 50 / LINE DistilBERT Japanese 是一個 66‑million‑parameter 的 DistilBERT 模型，使用內部 BERT‑base 教師在 131 GB 的日本網路文本上進行預訓練，並於 JGLUE 上評估，採用 MeCab Unidic 與 SentencePiece 進行分詞，於 Apache 2.0 授權下釋出。
 * [bert-base-japanese-char](https://huggingface.co/tohoku-nlp/bert-base-japanese-char) - 📥 11k / ⭐ 8 / 一個 BERT‑base 日語模型（12 層，768‑維隱藏，12 頭），在約 1700 萬句來自日語維基百科（2.6 GB）的資料上進行預訓練，使用 MeCab IPA 單詞級分詞，隨後進行字符級分詞，建立一個 4000 單詞詞彙表。訓練程式碼位於 cl‑tohoku/bert‑japanese，並以 CC BY‑SA 3.0 釋出。
 * [bert-base-japanese](https://huggingface.co/tohoku-nlp/bert-base-japanese) - 📥 10k / ⭐ 42 / 一個基於 BERT base 的模型，預訓練於約 17 M 日文 Wikipedia 句子（2.6 GB），採用 IPA dictionary 與 WordPiece 進行 tokenization，擁有 12 layers／768‑dim hidden states／12 heads，32 000‑token 詞彙表，於 Cloud TPUs 上訓練 1 M steps，並以 CC‑BY‑SA 3.0 發布。
 * [deberta-v2-tiny-japanese](https://huggingface.co/ku-nlp/deberta-v2-tiny-japanese) - 📥 9k / ⭐ 5 / Japanese DeBERTa V2 tiny，預訓練於約 171 GB 的日語 Wikipedia、CC‑100 與 OSCAR 資料庫，需要 Juman++ 詞彙分割，已在 8 顆 NVIDIA A100 GPU 上訓練 33 小時，可進一步微調以應用於下游任務。
 * [japanese-roberta-base](https://huggingface.co/rinna/japanese-roberta-base) - 📥 7k / ⭐ 40 / Japanese‑Roberta‑Base 是由 rinna Co., Ltd. 推出的預訓練遮罩語言模型，含正確載入、token 預處理、position‑id 處理的指引，以及強調需放置於首位的 `[CLS]` token 和一致 tokenization 的使用範例。
 * [bert-base-japanese-v2](https://huggingface.co/tohoku-nlp/bert-base-japanese-v2) - 📥 5k / ⭐ 26 / Japanese BERT‑base (12 層, 768 hidden, 12 heads) 以 4 GB 的日本 Wikipedia（約 30 M 句）為預訓練資料，使用 Unidic 2.1.2 文字級別分詞、WordPiece 子分詞，與整詞掩碼。
 * [deberta-v2-base-japanese](https://huggingface.co/izumi-lab/deberta-v2-base-japanese) - 📥 3k / ⭐ 5 / DeBERTaV2 基礎模型在日本語語料庫（CC‑100、mC4、OSCAR2301、Wikipedia、Wikinews）上進行訓練，並採用 FP‑16 微調以應對 NLU 任務（JSTS、JNLI、JCommonsenseQA）。本模型以 CC BY‑SA 4.0 授權發佈，並獲得日本研究撥款資助。
 * [bigbird-base-japanese](https://huggingface.co/nlp-waseda/bigbird-base-japanese) - 📥 3k / ⭐ 5 / 日文 BigBird‑Base 模型預訓練於日本維基百科、CC‑100 以及 OSCAR，使用 Juman++ 與 SentencePiece 分詞，可微調以應用於下游任務，並在 JGLUE 基準上報告效能。
 * [roberta-base-japanese](https://huggingface.co/nlp-waseda/roberta-base-japanese) - 📥 3k / ⭐ 32 / Japanese RoBERTa‑base，於日本維基百科與日本 CC‑100 上進行預訓練，使用 Juman++ 詞彙分割與 SentencePiece 標記化，於一週內於 8 台 NVIDIA A100 GPU 上使用 Adam（lr = 1e‑4，native AMP）進行訓練，並可微調，且於 JGLUE 上報告結果。
 * [modernbert-ja-30m](https://huggingface.co/sbintuitions/modernbert-ja-30m) - 📥 3k / ⭐ 9 / ModernBERT‑Ja‑30M 是一款日語 BERT 變體，它將局部與全局注意力與 RoPE 混合起來，並在 4.39 TB 的日英文本上訓練，支援 8,192‑token 序列，參數規模從 30 M 至 130 M，並在使用 Flash Attention 2 時表現最佳。
 * [modernbert-ja-70m](https://huggingface.co/sbintuitions/modernbert-ja-70m) - 📥 2k / ⭐ 9 / ModernBERT‑Ja‑70M 是一款輕量級的日語 BERT 變體，結合局部與全局注意力與 RoPE，使用 4.39 T 混合語言令牌（詞彙表 102 400，最大 8 192 令牌）訓練，支援 Flash Attention 2，並提供 30 M 至 310 M 參數的多種規格。
 * [roberta-base-japanese-char-wwm](https://huggingface.co/ku-nlp/roberta-base-japanese-char-wwm) - 📥 2k / ⭐ 4 / 日語 RoBERTa 基礎模型，訓練於日語維基百科與 CC‑100，採用字符級分詞與全字遮蔽，18,377 令牌詞彙表，使用 8 顆 A100 GPU（總批次大小約 3,968）訓練兩週。
 * [bert-base-japanese-char-whole-word-masking](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-whole-word-masking) - 📥 2k / ⭐ 4 / 一個 12 層、768 維的 BERT-Base 日語模型，使用 2.6 GB 的維基百科（≈17 M 句子）進行訓練，採用 IPA-dictionary 字元分詞與整詞遮罩（whole‑word masking），並以 CC‑BY‑SA 3.0 版權授權釋出。
 * [roberta-base-japanese-with-auto-jumanpp](https://huggingface.co/nlp-waseda/roberta-base-japanese-with-auto-jumanpp) - 📥 1k / ⭐ 8 / 一個在維基百科和 CC‑100 上預訓練的日本語 RoBERTa base 模型，可透過 Hugging Face 微調，使用 BertJapaneseTokenizer 並可選擇 Juman++ 斷詞，於八台 A100 GPU 上進行超過 700k 步驟的訓練。
 * [roberta-large-japanese-seq512](https://huggingface.co/nlp-waseda/roberta-large-japanese-seq512) - 📥 1k / ⭐ 3 / 一個在維基百科和 CC‑100 上預訓練的日本語 RoBERTa‑large 模型，最大序列長度為512，可透過 Hugging Face 微調，使用 Juman++/SentencePiece 分詞，並於8台 A100 GPU上訓練約670k步。
 * [jmedroberta-base-sentencepiece-vocab50000](https://huggingface.co/alabnii/jmedroberta-base-sentencepiece-vocab50000) - 📥 1k / ⭐ 1 / Japanese RoBERTa base 模型，預訓練於約10 M醫學文章摘要（JST），使用50k SentencePiece 詞彙表，採用 CC‑BY‑4.0 授權並可透過 Hugging Face transformers 進行微調。

### translation
 * [plamo-3-translate-0.8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-0.8b-GGUF) - 📥 119k / ⭐ 53 / PLaMo 3 Translate 0.8B GGUF 是一個經過量化、適用於 llama.cpp 的版本，基於 PLaMo 3 NICT 模型，在數十億翻譯 token 上進行微調，支援 53 種語言的上下文與辭彙表處理、日本禮貌/平實風格、長達 32,768 個 token 的序列，並以免費個人使用的 PLaMo Community License 授權。
 * [plamo-3-translate-2b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-2b-GGUF) - 📥 94k / ⭐ 37 / PLaMo 3 Translate 2B GGUF 是一個 GGUF‑量化、兼容 llama.cpp 的 PFN/NICT PLaMo 3 NICT 翻譯模型版本，訓練於數十億 tokens，支援 53 種語言，具備上下文與詞彙表功能、日本禮貌／平實風格，以及長篇處理（最多 32,768 tokens），並以社群授權方式免費提供非商業使用。
 * [plamo-3-translate-8b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-8b-GGUF) - 📥 74k / ⭐ 28 / PLaMo 3 Translate 8B GGUF 是一個符合 llama.cpp 的量化版本，基於 PLaMo 3 NICT 模型進行微調，使用數十億翻譯 token，以支援 53 種語言的上下文、術語表和風格選項，在免費的 PLaMo Community License 下提供長篇段落翻譯，最高可達 32,768 個 token。
 * [opus-mt-ja-en](https://huggingface.co/Helsinki-NLP/opus-mt-ja-en) - 📥 49k / ⭐ 77 / 來自 Opus corpus 的日文-英語 Transformer‑Align MT 模型，使用 normalization 與 SentencePiece 先行處理，在 Tatoeba 測試集上達到 41.7 BLEU 與 0.589 chr‑F。
 * [plamo-3-translate-31b-GGUF](https://huggingface.co/pfnet/plamo-3-translate-31b-GGUF) - 📥 22k / ⭐ 16 / PLaMo 3 Translate 31B GGUF 是一個 310 億參數的量化翻譯模型，支援 53 種語言，包括對日語的先進上下文、辭彙表和風格選項，建構於 PLaMo 3 NICT 並以免費的 PLaMo Community License 授權。
 * [plamo-2-translate-base](https://huggingface.co/pfnet/plamo-2-translate-base) - 📥 16k / ⭐ 2 / Preferred Networks 的 PLaMo 翻譯模型是一種專門用於翻譯任務的大規模語言模型，採用 PLaMo 社群授權發布，並提供預訓練基礎版本與評估變體。
 * [vntl-llama3-8b-v2-gguf](https://huggingface.co/lmg-anon/vntl-llama3-8b-v2-gguf) - 📥 14k / ⭐ 17 / 一個以新 VNTL 數據集為基礎的 LLaMA 3 Youko qlora 微調模型，優化為準確、逐字的日語視覺小說到英文翻譯，不使用聊天模式，使用預設的 LLaMA 3 提示，並建議採用中性取樣（temperature 0，無重複懲罰）。
 * [Sugoi-14B-Ultra-GGUF](https://huggingface.co/sugoitoolkit/Sugoi-14B-Ultra-GGUF) - 📥 10k / ⭐ 19 / Sugoi LLM 14B Ultra (GGUF) 是一個日語轉英語的翻譯模型，BLEU 分數為 21.38——幾乎是其先前分數 13.67 的兩倍——在 RPG‑Maker 方括號文本上擅長，提示遵從性強，並為交互式聊天 UI 生成 JSON 輸出。
 * [plamo-3-translate-2b](https://huggingface.co/pfnet/plamo-3-translate-2b) - 📥 6k / ⭐ 17 / PLaMo 3 Translate 2B 是一個以日語為中心的大規模翻譯模型，建立於 PLaMo 3 NICT 上，經過數十億雙語標記微調，可支援 53 種語言、上下文、辭彙表與風格選擇，並在社群授權下提供長序列翻譯（最高可達 32,768 個 token）。
 * [LFM2-350M-ENJP-MT-GGUF](https://huggingface.co/LiquidAI/LFM2-350M-ENJP-MT-GGUF) - 📥 5k / ⭐ 45 / 微調、GGUF‑量化後的 LFM2‑350M checkpoint，適用於近即時雙向日英短至中篇文本翻譯，可透過 llama.cpp 使用。
 * [plamo-3-translate-0.8b](https://huggingface.co/pfnet/plamo-3-translate-0.8b) - 📥 4k / ⭐ 54 / PLaMo 3 Translate 0.8B 是一個以日語為中心的 0.8‑十億參數翻譯模型，建立於 PFN/NICT 的 PLaMo 3 上，使用數百億個翻譯標記進行訓練，以支援 53 種語言並提供上下文、辭彙表與風格選項，且根據 PLaMo Community License 免費授權給個人或學術用途。
 * [fugumt-ja-en](https://huggingface.co/staka/fugumt-ja-en) - 📥 3k / ⭐ 33 / FuguMT 是一個由 transformers 與 SentencePiece 建構的日文對英語 Marian‑NMT 翻譯模型，在 Tatoeba 上取得 39.1 BLEU 分數。
 * [fugumt-en-ja](https://huggingface.co/staka/fugumt-en-ja) - 📥 3k / ⭐ 54 / FuguMT 是一個基於 Marian‑NMT 的英日翻譯模型，使用 Hugging Face Transformers 和 SentencePiece 構建，於 Tatoeba 上達成 32.7 的 BLEU 分數。
 * [plamo-3-translate-8b](https://huggingface.co/pfnet/plamo-3-translate-8b) - 📥 2k / ⭐ 28 / PLaMo 3 Translate 8B 是一個大規模以日語為中心的翻譯模型，訓練於數百億個 token，可支援 53 種語言、具備上下文與辭彙表感知功能、日本風格選擇、長篇段落處理（最多可達 32,768 個 token），並在 PLaMo Community License 下提供強勁的多語言基準。
 * [ja-ko-vn-12b-v2-gguf](https://huggingface.co/hell0ks/ja-ko-vn-12b-v2-gguf) - 📥 2k / ⭐ 2 / ja‑ko‑vn‑12b V2 是一個 GGUF 模型，將日本視覺小說和遊戲文字翻譯成韓語，使用 CPT、SFT 和 DPO 進行訓練，以 Gemma‑3‑12B 為基礎，優化為直譯並支援單輪推理，建議的設定已包含。
 * [plamo-2-translate](https://huggingface.co/pfnet/plamo-2-translate) - 📥 1k / ⭐ 130 / PLaMo Translation Model 是 Preferred Networks 為翻譯任務所創建的大規模語言模型，可供 base、post‑trained 以及 evaluation 版本使用，並以 PLaMo community license 釋出，未對聊天或其他下游用途進行 instruction‑tuned。
 * [plamo-3-translate-31b](https://huggingface.co/pfnet/plamo-3-translate-31b) - 📥 1k / ⭐ 33 / PLaMo 3 Translate 31B 是一款 PFN 授權的、擁有 310 億參數的翻譯模型，已在數十億雙語 token 上微調，支援 53 種語言，可選擇上下文、詞彙表與風格設定（最多 32,768 個總 token），並對非商業用途免費。
 * [Hy-MT2-1.8B-JP-Manga-Finetune-v5-GGUF](https://huggingface.co/fumetodev/Hy-MT2-1.8B-JP-Manga-Finetune-v5-GGUF) - 📥 1k / ⭐ 9 / 一個微調過的 1.8B Hy‑MT2 日文→英文漫畫翻譯模型（v5），提供 Q4_K_M GGUF 與 bf16 權重，訓練於經清理的漫畫語料庫，以在 FumetoReaderPlus 等工具中準確轉換對話。它在短名稱/單詞方面表現優秀，但對真實世界專有名詞和專業術語的處理較弱。
 * [sugoi-v4-ja-en-ctranslate2](https://huggingface.co/entai2965/sugoi-v4-ja-en-ctranslate2) - 📥 1k / ⭐ 4 / Sugoi v4 是 MingShiba 開發的日語至英語 NMT 模型，可從 Hugging Face 下載，並使用 CTranslate2 進行批次翻譯。
 * [LFM2-350M-ENJP-MT](https://huggingface.co/LiquidAI/LFM2-350M-ENJP-MT) - 📥 761 / ⭐ 99 / LFM2‑350M‑ENJP‑MT 是一個經過微調的 LFM2‑350M checkpoint，能為短到中等長度輸入提供近乎即時、雙向日英翻譯，品質可與大十倍規模的模型媲美，示例涵蓋日常、技術、商業及新聞領域，並強調人工‑AI 協作使用。

### feature-extraction
 * [sentence-bert-base-ja-mean-tokens-v2](https://huggingface.co/sonoisa/sentence-bert-base-ja-mean-tokens-v2) - 📥 40k / ⭐ 51 / 一個日本語的 Sentence‑BERT v2，經過在 cl‑tohoku/bert‑base‑japanese‑whole‑word‑masking 上微調，並採用 MultipleNegativesRankingLoss，與 v1 相比提升了約 1.5–2 % 的準確率，並以 sonoisa/sentence‑bert‑base‑ja‑mean‑tokens‑v2 形式釋出。
 * [japanese-clip-vit-b-16](https://huggingface.co/rinna/japanese-clip-vit-b-16) - 📥 39k / ⭐ 25 / rinna/japanese-clip‑vit‑b‑16 是一個授權為 Apache‑2.0 的日語 CLIP 模型，基於 ViT‑B/16，訓練於翻譯成日語的 CC12M 標題，並於 2022 年 5 月 12 日發布。
 * [japanese-hubert-base](https://huggingface.co/yky-h/japanese-hubert-base) - 📥 36k / ⭐ 6 / 日本語 HuBERT Base，12 層 transformer 版本與 rinna 原始模型相同，訓練於約19,000 小時的 ReazonSpeech v1 日本語語音資料，並以 Apache 2.0 授權發佈。
 * [clip-japanese-base](https://huggingface.co/line-corporation/clip-japanese-base) - 📥 35k / ⭐ 30 / LY Corporation 的 clip‑japanese‑base 是一個訓練於約 1 B 影像‑文字配對的日文 CLIP 模型，使用 Eva02‑B Transformer 影像編碼器並配備 12 層 BERT 文字編碼器，於 STAIR 的 R@1 成績為 0.30，於 Recruit 的準確度為 0.89，以及於 ImageNet‑1K 的準確度為 0.58，並支援零樣本影像分類與檢索。
 * [transformers-ud-japanese-electra-base-ginza-510](https://huggingface.co/megagonlabs/transformers-ud-japanese-electra-base-ginza-510) - 📥 18k / ⭐ 2 / ja_ginza_electra 是一個 spaCy v3 Python 套件，提供已在 mC4 和 UD_Japanese_BCCWJ r2.8 上微調的日語 ELECTRA 模型（基於 megagonlabs/transformers‑ud‑japanese‑electra‑base‑discrimininator），並具備自訂 bunsetu‑phrase detection，依照 MIT license 發佈。
 * [sentence-bert-base-ja-mean-tokens](https://huggingface.co/sonoisa/sentence-bert-base-ja-mean-tokens) - 📥 12k / ⭐ 11 / Japanese Sentence‑BERT (v1) 模型，用於生成句子嵌入，並提供改進版 v2，並可透過 Hugging Face Transformers 與自訂的 `SentenceBertJapanese` 類別示範使用。
 * [sentence-luke-japanese-base-lite](https://huggingface.co/sonoisa/sentence-luke-japanese-base-lite) - 📥 11k / ⭐ 14 / Japanese Sentence‑LUKE 模型在與 Sentence‑BERT 相同的資料集上進行訓練，表現優於或相當於 Sentence‑BERT，基於 studio‑ousia/luke‑japanese‑base‑lite 建立，並透過 Hugging Face Transformers 的 MLukeTokenizer 與 LukeModel 使用。
 * [clip-japanese-base-v2](https://huggingface.co/line-corporation/clip-japanese-base-v2) - 📥 2k / ⭐ 18 / Japanese CLIP 模型 clip‑japanese‑base‑v2，升級至約 2 B 影像‑文字配對並 distillation，將 Eva02‑B 影像編碼器與 12 層 BERT 文本編碼器結合，以達到比其前身更高的 ImageNet‑1k 準確度 (0.708)。
 * [sarashina-embedding-v2-1b](https://huggingface.co/sbintuitions/sarashina-embedding-v2-1b) - 📥 2k / ⭐ 28 / Sarashina‑Embedding‑v2‑1B 是一個 1,792 維的日語句子變換器，透過多階段對比學習訓練，達到先進的 JMTEB 分數，可用於語義相似度、搜尋、同義句挖掘、分類和聚類，透過 Sentence‑Transformers 並可加上可選的指令前綴。
 * [japanese-clip-vit-b-32-roberta-base](https://huggingface.co/recruit-jp/japanese-clip-vit-b-32-roberta-base) - 📥 1k / ⭐ 9 / 一款日本 CLIP 模型，結合 Laion ViT‑B‑32 影像編碼器與 rinna/japanese‑roberta‑base，在 LAION2B‑multi 的日語子集上訓練，用於零射擊分類、檢索和特徵擷取，並採用 CC‑BY‑4.0 授權。
 * [t5-base-japanese](https://huggingface.co/sonoisa/t5-base-japanese) - 📥 1k / ⭐ 57 / 一個日語 T5 模型，預訓練於約 100 GB 的 Wikipedia 與 OSCAR 數據，使用 SentencePiece 分詞，超越了 Google 的多語言 T5，在新聞分類基準上表現更佳，但仍需要微調，且可能產生偏見輸出。
 * [japanese-hubert-base-k2](https://huggingface.co/reazon-research/japanese-hubert-base-k2) - 📥 1k / ⭐ 2 / 一個在 ReazonSpeech v2.0 语料库上使用 k2 預訓練的日本 Hubert‑Base 模型，提供多種變體，授權為 Apache 2.0，可透過 librosa、PyTorch 和 Hugging Face Transformers 呼叫。
 * [japanese-hubert-large](https://huggingface.co/yky-h/japanese-hubert-large) - 📥 1k / ⭐ 2 / 日語 HuBERT Large，為一個 24 層 transformer 模型，具有 16 個注意力頭，訓練於 rinna Co., Ltd 的 ReazonSpeech v1 約 19,000 小時資料集，並以 Apache 2.0 授權提供，透過 Hugging Face 可取得（發布日期：2024 年 3 月 7 日）。

### sentence-similarity
 * [plamo-embedding-1b](https://huggingface.co/pfnet/plamo-embedding-1b) - 📥 456k / ⭐ 48 / PLaMo‑Embedding‑1B 是 Preferred Networks 開發的日本文本嵌入模型，能將日文文本轉換為向量，用於資訊檢索、分類與聚類，在 JMTEB 基準測試上表現優異，且以 Apache v2.0 license 免費提供。
 * [ruri-v3-310m](https://huggingface.co/cl-nagoya/ruri-v3-310m) - 📥 402k / ⭐ 89 / Ruri v3 是一個尖端的日本語文本嵌入模型，建立於 ModernBERT‑Ja，支援最多 8,192‑token 輸入、100K‑token 詞彙表、FlashAttention‑加速推論，以及多種尺寸變體，方便快速使用 sentence‑transformer。
 * [ruri-v3-30m](https://huggingface.co/cl-nagoya/ruri-v3-30m) - 📥 138k / ⭐ 12 / Ruri v3 是一款最先進的日文文本嵌入模型，構建於 ModernBERT‑Ja，支持高達 8,192 tokens、一個 100k‑token 詞彙表、FlashAttention 加速，並提供從 37 M 到 315 M 參數的多種規模。
 * [ruri-v3-130m](https://huggingface.co/cl-nagoya/ruri-v3-130m) - 📥 84k / ⭐ 9 / Ruri v3 是一款最先進的日本語文本嵌入模型，基於 ModernBERT‑Ja 建構，支援長達 8192‑token 序列、10 萬詞彙、FlashAttention，並以 30 M 到 310 M 參數大小提供，以供 sentence‑transformers 使用。
 * [GLuCoSE-base-ja](https://huggingface.co/pkshatech/GLuCoSE-base-ja) - 📥 32k / ⭐ 34 / GLuCoSE 是一個基於 LUKE 的日語句子嵌入模型，輸出 768 維均值池化向量（最多 512 個 tokens），在網路及 NLI/搜尋資料上訓練，於相似度基準上達成 0.864 Spearman 與 0.818 Pearson。
 * [ruri-v3-70m](https://huggingface.co/cl-nagoya/ruri-v3-70m) - 📥 12k / ⭐ 5 / Ruri v3 提供高性能的日語文本嵌入，最多可達 8192 個 token，擁有 100k token 詞彙表，支援 FlashAttention，並提供多種模型尺寸 (30 m–310 m) 以供透過 sentence‑transformers 進行高效推理與微調。
 * [ruri-base](https://huggingface.co/cl-nagoya/ruri-base) - 📥 8k / ⭐ 13 / 日文通用文本嵌入模型 (Ruri‑v3, 30‑310 M 參數, 8192‑token 上限, 高 JMTEB 分數) 以 Sentence‑Transformers 使用範例提供，並與其他日文嵌入進行基準比較。
 * [GLuCoSE-base-ja-v2](https://huggingface.co/pkshatech/GLuCoSE-base-ja-v2) - 📥 7k / ⭐ 24 / GLuCoSE v2 是一款適合 CPU 的日語文本嵌入模型，透過蒸餾與多階段對比學習進行微調，提供優越的語義相似度與檢索性能—在 MIRACL 以及相關基準上超越同等規模模型。
 * [ruri-large](https://huggingface.co/cl-nagoya/ruri-large) - 📥 7k / ⭐ 47 / 一組可釋出的 Ruri v3 日文文本嵌入模型（30m–310m），包含 SentenceTransformer 使用技巧、查詢/段落前綴，以及 JMTEB 基準測試結果，展示它們與其他日文及多語言嵌入模型的比較。
 * [ruri-base-v2](https://huggingface.co/cl-nagoya/ruri-base-v2) - 📥 2k / ⭐ 5 / 此倉庫提供新的日文文字嵌入 v3 模型（30M‑310M 參數，最高 8k 令牌，JMTEB 74‑77），可使用 sentence_transformers（使用 query/passage 前綴）載入，並包含與有監督/無監督 SimCSE、LaBSE、E5 及其他模型的基準比較。
 * [sbert-jsnli-luke-japanese-base-lite](https://huggingface.co/oshizo/sbert-jsnli-luke-japanese-base-lite) - 📥 991 / ⭐ 36 / sbert-jsnli‑luke‑japanese‑base‑lite 是一個 768 維的句子轉換器，建立於 studio‑ousia/luke‑japanese‑base‑lite 上，已在 shunk031/jsnli 培訓一個 epoch，並包含聚類、語意搜尋以及同時適用於 Sentence‑Transformers 與 HuggingFace 的範例。

### text-ranking
 * [ruri-v3-reranker-310m](https://huggingface.co/cl-nagoya/ruri-v3-reranker-310m) - 📥 60k / ⭐ 18 / Ruri‑v3 Reranker 是一款以 ModernBERT‑Ja 為基礎的強大日語文本重排序器，支援多達 8,192 令牌序列、100k 令牌詞彙表、FlashAttention 以及 SentencePiece tokenizer，並可透過 sentence‑transformers 使用。
 * [japanese-reranker-xsmall-v2](https://huggingface.co/hotchpotch/japanese-reranker-xsmall-v2) - 📥 47k / ⭐ 7 / 快速、輕量級的日語 Reranker v2 模型（tiny、xsmall、small、base）具有基準分數和 GPU 速度，可通過 sentence_transformers CrossEncoder 和 transformers ≥ v4.48 （可選使用 flash‑attn 加速）使用，並且亦提供 ONNX/量化版本以供 CPU/ARM 使用。
 * [japanese-reranker-cross-encoder-xsmall-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-xsmall-v1) - 📥 27k / ⭐ 7 / 日本 CrossEncoder 重排序模型 覆蓋 xsmall 到 large（含 BGE），已於 JQaRA、JaCWIR、MIRACL 與 JSQuAD 進行評估，並附上可直接使用的 sentence_transformers 與 HuggingFace 整合範例。
 * [japanese-reranker-cross-encoder-small-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-small-v1) - 📥 20k / ⭐ 5 / 以日語訓練的 CrossEncoder 重新排序模型，規模從 xsmall（384）到 large（1024），並包含 BGE‑v2‑m3‑v1 模型，附有微調、推理的範例程式碼，以及在 JQaRA、JaCWIR、MIRACL 與 JSQuAD 上的基準分數。
 * [japanese-reranker-small-v2](https://huggingface.co/hotchpotch/japanese-reranker-small-v2) - 📥 3k / ⭐ 4 / Japanese‑reranker‑small‑v2 是一款輕量、快速的日語重排序模型系列（v2），提供從 tiny 到 base 的各種變體，最高可達平均 0.89 分，且 GPU 推論時間為 2–15 秒，亦包含 cross‑encoder 選項，並要求 Hugging Face Transformers v4.48+；可選擇 Flash Attention 2 以加速。
 * [ruri-reranker-small](https://huggingface.co/cl-nagoya/ruri-reranker-small) - 📥 2k / ⭐ 2 / 使用 Sentence Transformers（交叉編碼器）構建的日語重排序模型，可透過 `trust_remote_code` 加載，在 JQaRA、JaCWIR 和 MIRACL 數據集上進行基準測試，並由 hotchpotch 組織提供小到大尺寸版本。
 * [japanese-reranker-tiny-v2](https://huggingface.co/hotchpotch/japanese-reranker-tiny-v2) - 📥 2k / ⭐ 6 / 一個小型、高速的日語 re‑ranker 函式庫（v2），提供 tiny‑through‑base 與 cross‑encoder 模型，具有詳細的延遲與準確率統計資訊，需 Transformers ≥ 4.48（可選 Flash‑Attention 2）並支援 ONNX/quantization 用於 CPU/ARM 部署。
 * [japanese-reranker-base-v2](https://huggingface.co/hotchpotch/japanese-reranker-base-v2) - 📥 2k / ⭐ 8 / 一套日本 Reranker v2，發布從 tiny 到 large 的 CrossEncoder 與基礎模型，每個模型皆附有基準分數與 GPU 推論時間，且需要 HuggingFace Transformers ≥ 4.48（可選 flash‑attn 以加速推論）。
 * [japanese-reranker-cross-encoder-base-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-base-v1) - 📥 1k / ⭐ 2 / 日文 CrossEncoder Reranker 模型（xsmall、small、base、large、BGE‑v2 m3）隱藏層大小 384–1024，示例推理通過 sentence_transformers 和 Hugging Face，在 JQaRA、JaCWIR、MIRACL 和 JSQuAD 上獲得 0.71–0.97+ 的分數。
 * [japanese-reranker-cross-encoder-large-v1](https://huggingface.co/hotchpotch/japanese-reranker-cross-encoder-large-v1) - 📥 1k / ⭐ 16 / 由 xsmall 到 large 的日文 CrossEncoder 排序模型，使用日語文本訓練，透過 sentence_transformers 提供，並於 JQaRA、JaCWIR、MIRACL 與 JSQuAD 上進行評估。
 * [ruri-reranker-large](https://huggingface.co/cl-nagoya/ruri-reranker-large) - 📥 924 / ⭐ 12 / 一個可載入並執行推論的日語跨編碼器重排序模型，適用於 sentence transformers，並提供從小型到大型模型的基準測試（例如 61–71 % 的準確率，90–94 % 的 F1）。

### text-to-speech
 * [Drama-3-Japanese-speech-cpp-gguf](https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf) - 📥 84k / ⭐ 104 / 一款日語語音合成模型（Drama‑3‑Japanese），釋出多種 GGUF 定量化版本供 speech.cpp 使用，提供 35B 大小變體，具備快速執行時間與低 VRAM 用量，同時附帶音訊範例與快速入門指引。
 * [Irodori-TTS-v4.1-Small-MF-ONNX-int8](https://huggingface.co/Ryoppi/Irodori-TTS-v4.1-Small-MF-ONNX-int8) - 📥 9k / ⭐ 1 / ONNX‑runtime Int8 版本的 Irodori‑TTS v4.1‑Small，用於 Android CPU 上的機器裝置日語語音合成，提供較小檔案大小與更快推論速度，同時保持 decoder 為 float32 以維持品質，並被 UltraAlarm 的喚醒提示使用。
 * [Irodori-TTS-v4.1-Small-GGUF](https://huggingface.co/sakasegawa/Irodori-TTS-v4.1-Small-GGUF) - 📥 6k / ⭐ 2 / 一個僅包含 speech.cpp 的 GGUF 模型，用於日語 TTS，能以參考聲音或描述/自動選擇的聲音提供單句音訊，採用 Euler 取樣（預設 40 步）並支援自訂指引、排程與講者縮放。
 * [piper-plus-tsukuyomi-chan](https://huggingface.co/ayousanz/piper-plus-tsukuyomi-chan) - 📥 4k / ⭐ 12 / 一個名為 **tsukuyomi‑wavlm** 的日語 TTS 模型—在 tsukuyomi 語料庫 100 條語句上 fine‑tuned 300 epochs，使用 WavLM discriminator 和 A1/A2/A3 prosody features 於 VITS architecture，匯出為 61 MB 的 ONNX file，能生成 22.05 kHz syntheses。
 * [Drama-3-Japanese](https://huggingface.co/Aratako/Drama-3-Japanese) - 📥 2k / ⭐ 62 / 日語微調的 Fish Audio Drama 3 模型，支持單說話者文字轉語音，可選擇參考音頻、描述性字幕，以及內嵌情感標籤以實現表達性傳遞。
 * [Irodori-TTS-v4.1-Small-MF-CoreML](https://huggingface.co/AILogDev/Irodori-TTS-v4.1-Small-MF-CoreML) - 📥 1k / ⭐ 1 / 一個 Core ML 模型與 Swift SDK，用於在 iPhone/Apple‑Silicon Mac 上進行日語 TTS，支援完整尺寸和輕量級 INT8 版本、聲音克隆、文字驅動的說話風格、離線合成至 48 kHz 單聲道 PCM16 WAV，並提供簡易下載、驗證與範例專案。
 * [sarashina2.2-tts](https://huggingface.co/sbintuitions/sarashina2.2-tts) - 📥 1k / ⭐ 76 / 一個以日語為中心的雙語文字轉語音系統，基於大型語言模型，能夠為日語和英語（包括混合代碼切換）提供高度準確、自然且穩定的發音，並支持跨多種說話風格的零樣本聲音克隆，其訓練資料皆來自負責任來源。
 * [irodori-tts-GGUF](https://huggingface.co/cstr/irodori-tts-GGUF) - 📥 987 / ⭐ 1 / Irodori‑TTS‑500M‑v3 是一款 500 M‑parameter Rectified Flow Diffusion Transformer，適用於日文/混合文字。它以 GGUF/ggml 量化模型發佈（F16 ≈1.9 GB、Q4_K ≈852 MB、Q8_0 ≈896 MB），並提供可選的 reference‑latent encoder 與 semantic DAC‑VAE decoder，採用 MIT 授權。

### image-to-text
 * [manga-ocr-base](https://huggingface.co/kha-white/manga-ocr-base) - 📥 240k / ⭐ 194 / Manga OCR 是一個 Vision Encoder‑Decoder OCR 工具，能閱讀垂直與水平的日語漫畫文字（包含振假名），適用於多種字體與低品質圖像，且源碼免費提供。
 * [meiki.txt.recognition.v0](https://huggingface.co/rtr46/meiki.txt.recognition.v0) - 📥 32k / ⭐ 7 / Meikiocr的 `meiki.text.recognition.v0`——一個基於 D‑FINE 的 MobileNetV4 模型，在日語視訊遊戲文字上微調——為水平文字提供最先進的準確性和延遲，能從 960×32 的輸入中偵測多達 48 個字符，並輸出每個字符的外框與置信度分數。
 * [meiki.text.detect.v0](https://huggingface.co/rtr46/meiki.text.detect.v0) - 📥 18k / ⭐ 3 / meikiocr 提供一款基於 D‑FINE 的開源權重文字偵測模型，適用於遊戲視訊（v0.1 版，採用 MobileNet‑v4 主幹，提供兩種解析度變體與 64 框限制），以及實驗性低延遲 tiny 與 small 變體，已在日本遊戲及漫畫上訓練。
 * [manga-ocr-2025-onnx](https://huggingface.co/l0wgear/manga-ocr-2025-onnx) - 📥 9k / ⭐ 10 / 一款基於 kha‑white 的 manga‑ocr 與 jzhang533 2025 基線構建的 ONNX Vision‑Encoder‑Decoder Manga OCR 模型，支援垂直/水平日文文字、振假名、疊加與低品質影像，訓練資料包含 manga109‑s 與合成數據，可透過 Hugging Face Optimum 使用 TrOCRProcessor 與 ORTModelForVision2Seq 部署。
 * [manga-ocr](https://huggingface.co/mayocream/manga-ocr) - 📥 1k / ⭐ 4 / Manga OCR 是一個 Vision Encoder‑Decoder 系統，能在各種字體與低品質影像中提供高品質的日本漫畫 OCR，包括帶有假名覆蓋的垂直與水平文字，亦可用於一般印刷日語 OCR。
 * [sarashina2.2-ocr](https://huggingface.co/sbintuitions/sarashina2.2-ocr) - 📥 1k / ⭐ 34 / Sarashina2.2‑OCR 是一款 3‑B 參數、端到端的 OCR 模型，經過人類偏好優化後，能將日文與英文文件解析為 Markdown，並將表格轉換為 HTML，數學轉換為 LaTeX，圖形轉換為 bounding‑box 註釋；它透過將 SigLIP2 為基礎的視覺編碼器與 Sarashina2.2‑3B‑Instruct LLM 整合，實現高解析度視覺‑語言理解。
 * [sarashina2.2-vision-3b](https://huggingface.co/sbintuitions/sarashina2.2-vision-3b) - 📥 1k / ⭐ 20 / Sarashina2.2‑Vision‑3B 是一款日本大型視覺語言模型（3 B 參數），建立於 Sarashina2.2‑3B‑Instruct 和 SigLIP 的影像編碼器之上，在日本 VQA 基準如 BussinessSlide、Heron‑Bench、JDocQA 與 JMMMU 上取得競爭性分數，同時在英語任務 DocVQA、InfoVQA 及 RealworldQA 上亦表現優異。

### token-classification
 * [bert-base-japanese-v3-ner-wikipedia-dataset](https://huggingface.co/llm-book/bert-base-japanese-v3-ner-wikipedia-dataset) - 📥 6k / ⭐ 11 / Fine‑tuned Japanese BERT‑Base 用於在維基百科資料集上的命名實體識別，已在《Large Language Model Introduction》一書第六章展示，可透過 Hugging Face transformers pipeline 部署（Apache 2.0 授權）。
 * [bert-ner-japanese](https://huggingface.co/jurabi/bert-ner-japanese) - 📥 5k / ⭐ 11 / 使用 cl‑tohoku/bert‑base‑japanese‑v2 的日語 NER，可提取八種實體類型（公司、政治/其他組織、設施、產品、事件），透過 `BertForTokenClassification`，在 Stockmark Wikipedia 數據集上訓練，並可透過 `transformers`、`unidic_lite`、`fugashi` 安裝，採用 CC BY‑SA 3.0 許可證。
 * [xlm-roberta-ner-japanese](https://huggingface.co/tsmatz/xlm-roberta-ner-japanese) - 📥 4k / ⭐ 28 / 使用 5 週期 Adam (lr 5e‑5, batch 12) 微調 XLM‑RoBERTa‑base，針對日語 NER 資料集（tags PER, ORG, LOC, INS, PRD, EVT）以達成 0.0173 的驗證損失，已於 Transformers 4.23.1 與 PyTorch 1.12.1 發佈。
 * [yomi-linter-modernbert-ja-130m](https://huggingface.co/ayousanz/yomi-linter-modernbert-ja-130m) - 📥 1k / ⭐ 3 / 一個已經微調過的 ModernBERT‑Ja 模型，能夠在文本中檢測日本語 TTS 的誤讀風險，並回傳可能被 G2P/字典式系統（如 OpenJTalk、piper‑plus 或 VOICEVOX）錯誤發音的專有名詞與未知單詞區塊。
 * [sumi-ja-pii](https://huggingface.co/NagaYu/sumi-ja-pii) - 📥 1k / ⭐ 1 / 一個功能完整的日文 PII 檢測器（“Sumi”），基於合成資料構建，能對 10 種個人資料類型中的 21 個 BIO 標籤進行分類。它旨在降低暴露敏感文本的風險，但並非合規工具，需要使用者自行驗證其在各自文件上的效能。

### text-classification
 * [bert-finetuned-japanese-sentiment](https://huggingface.co/christian-phu/bert-finetuned-japanese-sentiment) - 📥 181k / ⭐ 16 / 在 Amazon 商品評論上微調日本 BERT（cl‑tohoku/bert‑base‑japanese‑v2）以進行情感分類，達到約 81% 的準確率與 0.73 的 F1 分數，在 6 個 epoch 之後，學習率為 2 × 10⁻⁵。
 * [japanese-sentiment-analysis](https://huggingface.co/jarvisx17/japanese-sentiment-analysis) - 📥 4k / ⭐ 15 / 在 chABSA 數據集上訓練的日文情感分析模型，達到 loss 0.0001、accuracy 1.0、以及 F1 1.0。使用 Transformers 4.24.0 和 PyTorch 1.12.1+cu113 構建，使用 Adam 進行優化（learning rate 2e‑05，10 epochs，batch size 16），並通過 `model(**inputs)` 評估。
 * [bert-base-japanese-v2-wrime-fine-tune](https://huggingface.co/patrickramos/bert-base-japanese-v2-wrime-fine-tune) - 📥 2k / ⭐ 6 / 一個針對 WRIME 數據集微調的日本 BERT BASE 模型，為作者和讀者預測八種情感（喜悅、悲傷、期待、驚訝、憤怒、恐懼、厭惡、信任）的 0‑4 強度分數；代碼可用，訓練耗時 3 小時於 K80 上，對作者達到約 0.6 MSE，對讀者達到約 0.2 MSE。
 * [gpr-1-nasubi-massive](https://huggingface.co/openif/gpr-1-nasubi-massive) - 📥 0 / ⭐ 0 / 一款輕量級、僅使用 CPU 的日語意圖分類模型（GPR‑1 Nasubi）來自 OpenIF，採用基於規則的特徵和線性頭部，在 MASSIVE 測試集上達到 85.34% 的準確率，模型大小為 15.98 MiB。

### image-text-to-text
 * [plamo-2.1-2b-vl](https://huggingface.co/pfnet/plamo-2.1-2b-vl) - 📥 24k / ⭐ 5 / PLaMo 2.1‑2B‑VL 是 Preferred Networks 推出的輕量化、指令調校的視覺語言模型，能在無人機與機器人等邊緣裝置上高效執行。它支援英日雙語 VQA、視覺定位（包括參照表達理解）以及工廠任務分析，採用 LLaVA 風格架構並結合 Samba‑based PLaMo 2 與 SigLIP2。
 * [PaddleOCR-VL-For-Manga](https://huggingface.co/jzhang533/PaddleOCR-VL-For-Manga) - 📥 3k / ⭐ 138 / PaddleOCR‑VL‑For‑Manga 由 PaddleOCR‑VL 微調，於 Manga109 的對話框裁切圖像上達成 70％完整句子準確率——高於 27％基準的三倍以上——使用多語系資料集，並提供訓練程式碼與開發人員指南。
 * [llm-jp-4-vl-9b](https://huggingface.co/llm-jp/llm-jp-4-vl-9b) - 📥 3k / ⭐ 19 / LLM‑jp‑4‑VL 9B 是 LLM‑jp 推出的視覺語言模型，基於 llm‑jp‑4‑8b‑thinking 與 SigLIP 2‑SO400m 建構，使用商業友善資料訓練，在答案前加入推理痕跡，並在 CharXiv、HakushoBench 等文字與圖表基準測試中優於其 beta 版本。
 * [plamo-2.1-8b-vl](https://huggingface.co/pfnet/plamo-2.1-8b-vl) - 📥 535 / ⭐ 11 / 由 Preferred Networks 推出的輕量級、指令調校的視覺語言模型—PLaMo 2.1‑8B‑VL，支援英日雙語 VQA 及在邊緣裝置上的視覺定位。其架構類似 LLaVA，採用 Samba 為基礎的 PLaMo 2 作為大語言模型（LLM），並使用 SigLIP2 進行圖像編碼，並以 PLaMo 社群授權發布。

### audio-to-audio
 * [LFM2.5-Audio-1.5B-JP-GGUF](https://huggingface.co/LiquidAI/LFM2.5-Audio-1.5B-JP-GGUF) - 📥 502k / ⭐ 38 / 量化 GGUF 版本的 LiquidAI LFM 2.5‑Audio 1.5B JP 模型，包括語言、音訊編碼器和聲碼器權重（F32/F16/Q8_0/Q4_0），以及使用 llama.cpp 的 ASR 與 TTS CLI/Server 運行器。
 * [Anime-XCodec2-44.1kHz-v2](https://huggingface.co/NandemoGHS/Anime-XCodec2-44.1kHz-v2) - 📥 1k / ⭐ 14 / Anime‑XCodec2‑44.1kHz‑v2 是 Anime‑XCodec2 的僅解碼器微調版，使用上採樣層和 RMS 損失將 16 kHz 日語語音升頻至高保真度的 44.1 kHz 音訊，同時保持編碼器、字典與語音 token 與原始模型相同。

### image-segmentation
 * [koharu-layout-highres](https://huggingface.co/mayocream/koharu-layout-highres) - 📥 8k / ⭐ 8 / Koharu Layout HighRes An RF-DETR Seg 2XL 是一個漫畫頁面佈局模型，能預測文字、對話、說明文字、標題、音效泡泡、語句氣球、格子及面板的邊界框和實例遮罩，在 Manga109 數據集上達到高 COCO AP 分數，但不具備 OCR 或閱讀順序功能。

### any-to-any
 * [gemma-4-12B-it-qat-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-12B-it-qat-UD-japanese-imatrix) - 📥 2k / ⭐ 16 / 一個 1/4 大小、CPU 友善的日語優化量化 Gemma 4 模型（Apache 2.0），完全在本機運行，提供可選開發者支援和穩健基準。

### voice-activity-detection
 * [Namo-Turn-Detector-v1-Japanese](https://huggingface.co/videosdk-live/Namo-Turn-Detector-v1-Japanese) - 📥 2k / ⭐ 2 / 一個基於 DistilBERT、已量化的 ONNX 模型，能以 93.5% 的準確率偵測日語說話輪次，延遲 <14 ms，可即時整合至 Python、ONNX Runtime 或 VideoSDK。

### zero-shot-classification
 * [bert-base-japanese-v3_nli-jsnli-jnli-jsick](https://huggingface.co/akiFQC/bert-base-japanese-v3_nli-jsnli-jnli-jsick) - 📥 1k / ⭐ 5 / 一個基於 `tohoku-nlp/bert-base-japanese-v3` 的日本 NLI Cross‑Encoder，訓練於 JSNLI、JNLI 和 JSICK 數據集，輸出 entailment/neutral/contradiction 分數，在 JGLUE‑JNLI 驗證集上達到約 91.4 % 的準確率。

### others
 * [bert-base-japanese-char-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-char-v3) - 📥 138k / ⭐ 11 / Japanese‑language BERT‑Base（12層，768‑次元，12頭）以 Unidic 為基礎的單詞層級加字符層級標記化以及整詞遮蔽，在 CC‑100 和 2023 Wikipedia 上進行預訓練，產生了 7,027‑token 詞彙。
 * [bert-large-japanese-v2](https://huggingface.co/tohoku-nlp/bert-large-japanese-v2) - 📥 66k / ⭐ 14 / Japanese‑BERT‑Large 在 CC‑100 和 Wikipedia 上訓練，使用 Unidic‑lite 詞級分詞，結合 WordPiece 子詞與全詞遮蔽，模型為 24 層、1024 維隱藏、16 頭、32k 詞表；預訓練程式碼位於 cl‑tohoku/bert‑japanese。
 * [bert-base-japanese-v3](https://huggingface.co/tohoku-nlp/bert-base-japanese-v3) - 📥 47k / ⭐ 65 / Japanese BERT‑base (12 層, 768‑維度隱藏, 12 頭, 32k 詞彙) 以完整詞遮蔽在 CC‑100 與 2023‑Jan Wikipedia 上預訓練，使用 Unidic 2.1.2 詞級分詞加 WordPiece，訓練 200 萬步。
 * [kana-whisper](https://huggingface.co/sbintuitions/kana-whisper) - 📥 34k / ⭐ 22 / 一個經過微調的 Whisper large-v3-turbo 模型，能將日語語音轉錄成片假名，作為 Sarashina2.2-TTS 專案內 Joyo Kanji Yomi Benchmark 的 ASR 組件，同時驅動 Kana CER Usage With Transformers 管道。
 * [t5-base-japanese-v1.1](https://huggingface.co/sonoisa/t5-base-japanese-v1.1) - 📥 17k / ⭐ 11 / 一個以約 100 GB 的 Wikipedia 與 OSCAR CC‑100 數據（混合 10:1、Byte‑fallback 的 SentencePiece）預訓練的日本 T5‑v1.1 模型，需對下游任務進行微調，包含遷移學習範例程式碼，提示輸出可能存在偏差，且採用 CC‑BY‑SA 4.0 授權。
 * [deberta-v3-base-japanese](https://huggingface.co/ku-nlp/deberta-v3-base-japanese) - 📥 13k / ⭐ 21 / 日文 DeBERTa V3 基礎版本，預訓練於 LLM‑jp v1.0 的 540 B 個 token，使用已調整的 DeBERTa V3 設定，採用 unigram byte‑fallback tokenizer（無形態學分析器），並進行 fine‑tuned 於 JGLUE NLU 任務。
 * [Moonlight-16B-A3B-Instruct-gguf](https://huggingface.co/mmnga/Moonlight-16B-A3B-Instruct-gguf) - 📥 10k / ⭐ 14 / 一個 gguf 格式的 moonshotai 的 Moonlight‑16B‑A3B‑Instruct，已經在 TFMC 的 imatrix 日語資料集上訓練，準備好可與 llama.cpp (CUDA‑enabled) 一同使用，並可透過執行 recipe‑request 提示來展示。
 * [Llama-3.1-Swallow-8B-Instruct-v0.5-gguf](https://huggingface.co/mmnga/Llama-3.1-Swallow-8B-Instruct-v0.5-gguf) - 📥 8k / ⭐ 3 / GGUF 轉換 Llama‑3.1‑Swallow‑8B‑Instruct‑v0.5 由 tokyotech‑llm，結合 TFMC/imatrix‑dataset‑for‑japanese‑LLM，附帶 Build/Run 指令 for llama.cpp.
 * [Drama-3-Japanese-GGUF](https://huggingface.co/mradermacher/Drama-3-Japanese-GGUF) - 📥 6k / ⭐ 2 / 提供了多種品質等級（Q2_K 至 Q8_0）的「Drama‑3‑Japanese」模型的靜態 GGUF‑量化版本，並附有下載連結、檔案大小資訊，以及使用與串接多部份檔案的說明；進一步的量化選項可透過社群討論取得。
 * [llm-jp-4-8b-instruct-gguf](https://huggingface.co/mmnga-o/llm-jp-4-8b-instruct-gguf) - 📥 5k / ⭐ 5 / gguf 格式轉換的 llm‑jp‑4‑8b‑instruct 容器，使用 imatrix 資料構建，含 LMStudio 設定及範例 llama.cpp CUDA 命令。
 * [Llama-3-ELYZA-JP-8B-gguf](https://huggingface.co/mmnga/Llama-3-ELYZA-JP-8B-gguf) - 📥 4k / ⭐ 4 / 由 elyza 提供的 GGUF‑converted Llama‑3‑ELYZA‑JP‑8B，使用 TFMC/imatrix‑dataset‑for‑japanese‑LLM 構建，已準備好供 llama.cpp 使用。
 * [sarashina2.2-3b-instruct-v0.1-gguf](https://huggingface.co/mmnga/sarashina2.2-3b-instruct-v0.1-gguf) - 📥 4k / ⭐ 10 / 一個以 GGUF 格式轉換的 sbintuitions 的 sarashina2.2‑3b‑instruct‑v0.1 模型，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 建構，已準備好通過 llama.cpp 進行 CUDA 啟用推理。
 * [llm-jp-3.1-1.8b-instruct4-gguf](https://huggingface.co/mmnga/llm-jp-3.1-1.8b-instruct4-gguf) - 📥 3k / ⭐ 3 / 一個 GGUF 格式的 llm‑jp‑3.1‑1.8b‑instruct4 版本，基於 TFMC/imatrix‑dataset‑for‑japanese‑llm 構建，可與 llama.cpp 的 CUDA 編譯版一起使用，以進行日語 LLM 推理。
 * [transformers-ud-japanese-bert-large-ginza](https://huggingface.co/megagonlabs/transformers-ud-japanese-bert-large-ginza) - 📥 3k / ⭐ 1 / 一個 spaCy‑v3 的日語 BERT‑large 模型，已在 UD_Japanese_BCCWJ 上微調，建立於 tohoku‑nlp/bert‑large‑japanese‑v2 之上，使用 fugashi 與 unidic‑lite 分詞，作為 MIT 授權的 ja_ginza_bert_large GiNZA v5 套件發佈，用於 bunsetu-phrase 解析。
 * [gemma-4-E2B-it-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-E2B-it-UD-japanese-imatrix) - 📥 3k / ⭐ 3 / 一個已轉換為 GGUF 的 Gemma‑4‑E2B‑it 模型，經過針對日語能力的微調，使用 Unsloth® Dynamic Quantization 2.0 構建，加入社群錯誤修復與日語校正資料，可在 CPU（≥8 GB RAM、≥4 GB 硬碟）上執行 via llama.cpp。
 * [bert-large-japanese-char-v2](https://huggingface.co/tohoku-nlp/bert-large-japanese-char-v2) - 📥 2k / ⭐ 2 / 一個日語 BERT 大型模型（24 層，隱藏尺寸 1024，16 頭），在 CC‑100 和 Wikipedia 上使用 Unidic 2.1.2 的單詞級別分詞後再進行字符拆分、採用整詞遮蔽（whole‑word masking）來訓練 MLM，可透過 cl-tohoku/bert-japanese 取得。
 * [Llama-3.1-Swallow-8B-v0.5](https://huggingface.co/tokyotech-llm/Llama-3.1-Swallow-8B-v0.5) - 📥 2k / ⭐ 9 / Llama 3.1 Swallow v0.5 是一個擁有 80 億參數的 LLM，透過持續預訓練以及在合成日語數據上進行指令調整微調，提升了 Meta 的 Llama 3.1 在日語語言以及程式碼／數學推理方面的表現，同時保持英語流暢度。
 * [Llama-3-ELYZA-JP-8B-GGUF](https://huggingface.co/elyza/Llama-3-ELYZA-JP-8B-GGUF) - 📥 2k / ⭐ 78 / Llama‑3‑ELYZA‑JP‑8B 是一款日本優化的 8‑B Llama 3 模型，採用 GGUF (Q4_K_M) 與 AWQ 量化，能以 llama.cpp、LM Studio 或 OpenAI‑相容 API 執行。
 * [Qwen3.5-9B-UD-japanese-imatrix](https://huggingface.co/dahara1/Qwen3.5-9B-UD-japanese-imatrix) - 📥 2k / ⭐ 9 / 一個為日語微調的 Qwen 3.5‑9B GGUF 模型，採用 Unsloth Dynamic Quantization 2.0，進行了廣泛的錯誤修復、大規模日語校準，並可在 CPU 上運行，需 16 GB RAM 及 6 GB 磁碟空間，透過 llama.cpp。
 * [japanese-splade-v2](https://huggingface.co/hotchpotch/japanese-splade-v2) - 📥 2k / ⭐ 17 / 高效能日文 SPLADE v2 透過 WebUI demo 可進行稀疏向量轉換與推理，使用 YAST 訓練，提供 YASEM 嵌入，並報告 JMTEB 基準結果。
 * [ABEJA-Qwen3-14B-Agentic-256k-v0.1-gguf](https://huggingface.co/mmnga-o/ABEJA-Qwen3-14B-Agentic-256k-v0.1-gguf) - 📥 2k / ⭐ 2 / 一個已轉換為 GGUF 版本的 ABEJA‑Qwen3‑14B‑Agentic‑256k‑v0.1，基於 TFMC/imatrix 資料集構建，用於日語 LLM 並可透過 CUDA 啟用的 llama.cpp 進行推論。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-i1-GGUF](https://huggingface.co/mradermacher/NVIDIA-Nemotron-Nano-9B-v2-Japanese-i1-GGUF) - 📥 2k / ⭐ 1 / NVIDIA Nemotron Nano 9B 日語加權與 imatrix GGUF 量化變體目錄，包括下載連結、靜態‑quant 頁面、GGUF 檔案使用說明，以及供選擇最佳折衷的量化類型與尺寸表。
 * [t5-small-short](https://huggingface.co/retrieva-jp/t5-small-short) - 📥 2k / ⭐ 3 / A T5 v1.1 日語模型，預訓練於 mC4/ja 與 Wikipedia，採用 GEGLU 激活函式，在預訓練期間無 dropout，具有獨立的 embedding / classifier 層，以及較大的 d_model 但頭數更少，授權為 CC‑BY‑SA 4.0，可商業使用。
 * [haqishen-Llama-3-8B-Japanese-Instruct-gguf](https://huggingface.co/mmnga/haqishen-Llama-3-8B-Japanese-Instruct-gguf) - 📥 2k / ⭐ 4 / gguf‑formatted 轉換的 Llama‑3‑8B 日語 Instruct，基於 imatrix 資料集構建，已準備好使用 llama.cpp 進行推理。
 * [gemma-4-E4B-it-UD-japanese-imatrix](https://huggingface.co/dahara1/gemma-4-E4B-it-UD-japanese-imatrix) - 📥 2k / ⭐ 1 / 一個高度優化的 GGUF 版本，基於 google/gemma‑4‑E4B‑it，使用 Unsloth Dynamic Quantization 2.0 與廣泛修復，調校以擅長日語，並可在 llama.cpp 上運行，至少需要 16 GB RAM 與 6 GB 硬碟空間（GPU 為選用）。
 * [Qwen3-8B-JP-Uncensored-GGUF](https://huggingface.co/ryo559/Qwen3-8B-JP-Uncensored-GGUF) - 📥 2k / ⭐ 4 / 一個 GGUF‑量化的 Qwen3‑8B 日語無審查模型（約 5 GB 用 Q4_K_M、約 8.5 GB 用 Q8_0），可在本地透過 Ollama 或 llama.cpp 運行，並釋出供研究使用，但用戶須對生成內容負責。
 * [llm-jp-3-3.7b-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-3.7b-instruct3-gguf) - 📥 2k / ⭐ 1 / 一個使用 imatrix 資料構建的 GGUF 轉換日本 LLM（llm‑jp‑3‑3.7b‑instruct3），可在 CUDA 上與 llama.cpp 一起推理，並且兼容列出的三種模型變體。
 * [llm-jp-3.1-13b-instruct4-gguf](https://huggingface.co/mmnga/llm-jp-3.1-13b-instruct4-gguf) - 📥 2k / ⭐ 6 / 一個 GGUF 格式的 llm-jp-3.1-13b-instruct4 版本，使用 TFMC/imatrix-dataset-for-japanese-llm 的 imatrix 資料構建，可透過 llama.cpp 在 CUDA 上用於日語任務。
 * [llama-3-youko-8b-instruct-i1-GGUF](https://huggingface.co/mradermacher/llama-3-youko-8b-instruct-i1-GGUF) - 📥 2k / ⭐ 1 / GGUF 量化版本的 rinna/llama‑3‑youko‑8b‑instruct 集合，列出其大小/品質折衷，並提供使用指引、比較圖表及 FAQ／模型請求連結。
 * [Qwen3-Swallow-8B-SFT-v0.2-gguf](https://huggingface.co/mmnga-o/Qwen3-Swallow-8B-SFT-v0.2-gguf) - 📥 2k / ⭐ 1 / 一個以 gguf 格式編寫的 Qwen3‑Swallow‑8B‑SFT‑v0.2 版本，使用 imatrix 日本 LLM 數據構建，可通過 llama.cpp（支援 CUDA）進行提示式推理。
 * [tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.1-gguf](https://huggingface.co/mmnga/tokyotech-llm-Llama-3.1-Swallow-8B-Instruct-v0.1-gguf) - 📥 2k / ⭐ 2 / 一個已轉換為 GGUF 的 Llama 3.1 “Swallow‑8B‑Instruct” 模型，來自 tokyotech‑llm，以 imatrix 數據構建，可透過 llama.cpp 用於日語推理。
 * [sarashina2.2-0.5b](https://huggingface.co/sbintuitions/sarashina2.2-0.5b) - 📥 2k / ⭐ 16 / Sarashina2.2 提供 0.5‑B、1‑B、和 3‑B 的語言模型，這些模型由 SB Intuitions 透過三階段流程及合成資料進行訓練，達成優異的日文 QA、數學及編碼分數，同時提供未經指令微調的預訓練權重，可能產生有偏差的輸出。
 * [Llama-3-ELYZA-JP-8B-Heretic-i1-GGUF](https://huggingface.co/mradermacher/Llama-3-ELYZA-JP-8B-Heretic-i1-GGUF) - 📥 1k / ⭐ 1 / Llama‑3‑ELYZA‑JP‑8B‑Heretic 模型的加權與 imatrix GGUF 量化列表，從 0.1 GB 的 imatrix 檔案到 6.7 GB 的 Q6_K 變體，下載連結及使用說明可於 Hugging Face 查閱。
 * [llama-3-youko-8b-GGUF](https://huggingface.co/mradermacher/llama-3-youko-8b-GGUF) - 📥 1k / ⭐ 2 / 本倉庫提供 8 B “rinna/llama‑3‑youko” 模型的 GGUF-量化靜態權重集合（例如 Q2_K 約 3.3 GB，f16 約 16.2 GB），並包含使用說明、品質指引，以及請求額外量化或討論可用性的連結。
 * [gemma-2-2b-jpn-it-translate-gguf](https://huggingface.co/webbigdata/gemma-2-2b-jpn-it-translate-gguf) - 📥 1k / ⭐ 13 / 一個 20 億參數的小型語言模型（約 2 GB），提供接近大型 70 億參數模型的日英翻譯品質，針對逐句輸入進行優化，適合快速本地或客戶端/伺服器使用。
 * [ELYZA-japanese-Llama-2-7b-fast-instruct-gguf](https://huggingface.co/mmnga/ELYZA-japanese-Llama-2-7b-fast-instruct-gguf) - 📥 1k / ⭐ 45 / 已將 ELYZA 的 7 b 日文 Llama‑2 instruct 模型轉成 GGUF，加入日文詞彙以提升 1.8× 速度，並可在 llama.cpp 上執行，符合 Llama 2 license。
 * [cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-gguf](https://huggingface.co/mmnga/cyberagent-DeepSeek-R1-Distill-Qwen-14B-Japanese-gguf) - 📥 1k / ⭐ 55 / Cyberagent 的 gguf‑converted DeepSeek‑R1‑Distill‑Qwen‑14B‑Japanese 模型（基於 TFMC imatrix 數據集構建）已在 mmnga 可用，並且可使用 llama.cpp 在帶 CUDA 支持的環境中運行。
 * [Qwen3.5-4B-UD-japanese-imatrix](https://huggingface.co/dahara1/Qwen3.5-4B-UD-japanese-imatrix) - 📥 1k / ⭐ 7 / Qwen3.5-4B‑UD‑japanese‑imatrix by dahara1 是一款頂級、以日文為焦點的 GGUF 模型，採用 Unsloth Dynamic Quantization 2.0，具備廣泛的日文校準和社區修正的缺陷，即使沒有 GPU 也能在 llama.cpp 上運行，最低需要 8 GB RAM 及 3 GB 磁碟空間。
 * [llm-jp-4-8b-thinking-gguf](https://huggingface.co/mmnga-o/llm-jp-4-8b-thinking-gguf) - 📥 1k / ⭐ 12 / 一個 GGUF 格式的 llm‑jp‑4‑8b‑thinking，使用 TFMC/imatrix 資料構建，並為 llama.cpp 用戶提供自訂聊天模板。
 * [sarashina2.2-3b](https://huggingface.co/sbintuitions/sarashina2.2-3b) - 📥 1k / ⭐ 22 / 一款以日語為重點的 3 十億參數 LLM，名為 Sarashina2.2‑3B，在三個階段訓練（包括合成的數學/程式碼資料和在小型應用資料上的微調）後，其在日語 QA、數學與程式碼基準測試中表現優於更大型模型，但缺乏指令微調，且可能產生偏見或不合理輸出。
 * [Sync-shared-native-gguf-abliterated-huihui](https://huggingface.co/hisaki-13/Sync-shared-native-gguf-abliterated-huihui) - 📥 1k / ⭐ 1 / 一個可直接替換Sync‑Strata共享的Qwen3.8‑Flash‑Next GGUF模型的即插即用版本，已使用huihui‑ai 的 v2 abliteration 進行修補，以降低拒絕率並削弱安全過濾功能，只適用於研究或受控使用。
 * [CAT-Translate-1.4b-gguf](https://huggingface.co/mmnga-o/CAT-Translate-1.4b-gguf) - 📥 1k / ⭐ 3 / 一個以 GGUF 格式的 cyberagent 的 CAT‑Translate‑1.4b 模型，已在 TFMC/imatrix 資料上訓練，用於日文到英文翻譯，可透過 llama.cpp 連同 GPU 支援使用。
 * [umiyuki-Umievo-itr012-Gleipnir-7B-gguf](https://huggingface.co/mmnga/umiyuki-Umievo-itr012-Gleipnir-7B-gguf) - 📥 1k / ⭐ 9 / 一個以 gguf 格式的 Umievo‑itr012‑Gleipnir‑7B 版本（在 TFMC/imatrix‑dataset‑for‑japanese‑llm 上訓練），已準備好在 llama.cpp 執行。
 * [Qwen3-8B-JP-Uncensored-GGUF](https://huggingface.co/mradermacher/Qwen3-8B-JP-Uncensored-GGUF) - 📥 1k / ⭐ 1 / 提供了 Qwen3‑8B‑JP‑Uncensored 模型的靜態量化版本（GGUF），從低品質的 Q2_K（3.4 GB）到高品質的 Q8_0（8.8 GB）不等，並附有在 Hugging Face 與 TheBloke 的 READMEs 上的下載連結與使用說明。
 * [RakutenAI-2.0-mini-instruct-gguf](https://huggingface.co/mmnga/RakutenAI-2.0-mini-instruct-gguf) - 📥 1k / ⭐ 8 / 一個以 GGUF 格式製作的 RakutenAI‑2.0‑mini‑instruct，基於 TFMC 的 imatrix 資料集構建，可與 llama.cpp 一同使用於日語 LLM 任務。
 * [DataPilot-ArrowPro-7B-KUJIRA-gguf](https://huggingface.co/mmnga/DataPilot-ArrowPro-7B-KUJIRA-gguf) - 📥 1k / ⭐ 10 / ArrowPro‑7B‑KUJIRA 以 GGUF 格式發布，由 DataPilot 製作，來源於 TFMC/imatrix-dataset-for-japanese-LLM，可使用 llama.cpp 在日本語 LLM 推理中使用。
 * [Vecteus-v1-gguf](https://huggingface.co/mmnga/Vecteus-v1-gguf) - 📥 1k / ⭐ 7 / 一個以 gguf‑format 轉換的 Vecteus‑v1（自 Local‑Novel‑LLM），使用 imatrix dataset 構建，可透過 `Vecteus‑v1‑Q4_0.gguf` 在 llama.cpp 執行，並列出其他相關模型。
 * [plamo-2-translate-gguf](https://huggingface.co/mmnga/plamo-2-translate-gguf) - 📥 1k / ⭐ 22 / 一個 GGUF‑格式的 pfnet 的 plamo‑2‑translate 發行版，基於 TFMC/imatrix‑dataset‑for‑japanese‑LLM 的 imatrix 數據構建，並附有使用 llama.cpp 在支援 CUDA 的硬體上編譯與執行的說明。
 * [jasmine-yomi-2b-GGUF](https://huggingface.co/mradermacher/jasmine-yomi-2b-GGUF) - 📥 1k / ⭐ 1 / 提供多個「jasmine‑yomi‑2b」模型的 GGUF 量化版本（Q2_K–Q8_0，f16），包含尺寸與品質說明，以及下載連結和使用指引。
 * [ELYZA-Thinking-1.0-Qwen-32B-gguf](https://huggingface.co/mmnga/ELYZA-Thinking-1.0-Qwen-32B-gguf) - 📥 1k / ⭐ 1 / 一個 gguf 格式的 ELYZA “ELYZA‑Thinking‑1.0‑Qwen‑32B” 模型轉換，使用 TFMC/imatrix 數據集構建，可在支援 CUDA 的 llama.cpp 構建中使用。
 * [rinna-llama-3-youko-70b-instruct-gguf](https://huggingface.co/mmnga/rinna-llama-3-youko-70b-instruct-gguf) - 📥 1k / ⭐ 1 / 一個 GGUF 格式的轉換版本，針對 rinna 的 Llama 3 Youko 70B Instruct 模型，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 資料構建，可透過 llama.cpp 使用（例如 `./llama-cli -m rinna-…-Q4_0.gguf`）。
 * [c4ai-command-r-plus-gguf](https://huggingface.co/mmnga/c4ai-command-r-plus-gguf) - 📥 1k / ⭐ 4 / 一個 gguf 格式、由日本語訓練的 CohereForAI 的 c4ai-command-r-plus 模型版本，從 TFMC/imatrix-dataset 構建而成，需要對 split q6_k/q8_0 文件進行連接，並可透過 llama.cpp 使用 `./main -m` 指令執行。
 * [sarashina2.2-0.5b-instruct-v0.1-gguf](https://huggingface.co/mmnga/sarashina2.2-0.5b-instruct-v0.1-gguf) - 📥 1k / ⭐ 2 / 一個 GGUF 格式的「sarashina2.2‑0.5b‑instruct‑v0.1」模型，經 sbintuitions 轉換並在 TFMC/imatrix‑dataset‑for‑japanese‑llm 上訓練完成，可使用 llama.cpp（已啟用 CUDA）透過提供的 clone‑build‑run 指令進行使用。
 * [llm-jp-moshi-v1](https://huggingface.co/llm-jp/llm-jp-moshi-v1) - 📥 1k / ⭐ 50 / LLM‑jp‑Moshi‑v1 是一個基於 7‑B‑parameter Moshi 架構的實驗性日語全雙工語音聊天模型，經 J‑CHAT 和 Zoom 對話資料微調，並以 Apache 2.0 許可證釋出，附帶適用於 Linux GPU 系統的 web‑UI 示範。
 * [DeepSeek-R1-Distill-Llama-8B-gguf](https://huggingface.co/mmnga/DeepSeek-R1-Distill-Llama-8B-gguf) - 📥 1k / ⭐ 1 / 一個 gguf 格式的 DeepSeek‑R1‑Distill‑Llama‑8B 版本，使用來自 TFMC/imatrix‑dataset‑for‑japanese‑llm 的 imatrix 數據構建，可通過 llama.cpp 的 CUDA 啟用 CLI 用於日語 LLM 推理。
 * [t5-base-long](https://huggingface.co/retrieva-jp/t5-base-long) - 📥 1k / ⭐ 2 / 一個 T5 v1.1 日本語編碼器-解碼器模型，預訓練於 mC4/ja 和日本維基百科，使用 GEGLU 激活函數，預訓練期間無 dropout，更大的 d_model 與更小的 heads，採用 CC‑BY‑SA 4.0 授權並可商業使用，但需事先聯繫。
 * [ELYZA-japanese-Llama-2-7b-instruct-gguf](https://huggingface.co/mmnga/ELYZA-japanese-Llama-2-7b-instruct-gguf) - 📥 1k / ⭐ 24 / GGUF 格式化的 ELYZA 日語 Llama‑2 7b‑instruct 模型，包括 fast、CodeLlama 和 GPTQ 變體，已準備好在 llama.cpp 上執行。
 * [llm-jp-3-980m-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-980m-instruct3-gguf) - 📥 1k / ⭐ 1 / 一個 GGUF 格式的日文 LLM，名為 llm‑jp‑3‑980m‑instruct3‑gguf，由 llm‑jp‑3‑980m‑instruct3 轉換而來，使用 TFMC/imatrix‑dataset-for-japanese‑llm，並可在支援 CUDA 的 llama.cpp 中使用自訂聊天提示。
 * [sarashina2.2-1b](https://huggingface.co/sbintuitions/sarashina2.2-1b) - 📥 1k / ⭐ 14 / 一個擁有 10 億參數的日語語言模型，經過三階段訓練——使用合成資料進行數學/程式碼任務，再在應用任務上微調——在 NIILC、JMMLU、MGSM‑ja 與 JHumanEval 基準測試中優於更大規模的前身，但仍未針對指令跟隨進行調整。
 * [tokyotech-llm-Llama-3.3-Swallow-70B-Instruct-v0.4-gguf](https://huggingface.co/mmnga/tokyotech-llm-Llama-3.3-Swallow-70B-Instruct-v0.4-gguf) - 📥 1k / ⭐ 1 / 一個 GGUF 格式的 tokyotech‑llm 的 Llama 3.3 Swallow 70B Instruct v0.4，使用 imatrix 資料集構建，可透過 llama.cpp 在 CUDA 上執行日本語 LLM 任務。
 * [Holy-fox-Qwen3.5-0.8B-JP-gguf](https://huggingface.co/mmnga-o/Holy-fox-Qwen3.5-0.8B-JP-gguf) - 📥 1k / ⭐ 1 / 一個由 Holy‑fox 轉換的 gguf 格式 Qwen3.5‑0.8B‑JP 模型，使用 llama.cpp（啟用 CUDA）構建，訓練於 TFMC/imatrix‑dataset-for-japanese‑llm，可通過 `llama-cli` 用於日語 LLM 任務。
 * [Llama-3.1-Swallow-JP-EN-Translator-v1-8B-i1-GGUF](https://huggingface.co/mradermacher/Llama-3.1-Swallow-JP-EN-Translator-v1-8B-i1-GGUF) - 📥 1k / ⭐ 1 / 可在 GGUF 格式下載 Llama‑3.1 Swallow JP‑EN Translator 模型的 Weighted/Imatrix 量化版本，涵蓋多個 IQ 等級（從 i1-IQ1_S 到 i1-Q6_K），每一等級都列出大小與品質說明，可透過 Hugging Face 下載或使用 TheBloke 的 READMEs 進行多部分拼接。
 * [japanese-stablelm-2-instruct-1_6b-gguf](https://huggingface.co/mmnga/japanese-stablelm-2-instruct-1_6b-gguf) - 📥 988 / ⭐ 3 / GGUF 格式版本的 stabilityai 的 japanese-stablelm-2-instruct-1_6b，使用 TFMC 的 imatrix-dataset 建置，需要授權協議（商業用途需會員），並包含使用 llama.cpp 的轉換腳本。
 * [DeepSeek-R1-Distill-Qwen-7B-Japanese-GGUF](https://huggingface.co/mradermacher/DeepSeek-R1-Distill-Qwen-7B-Japanese-GGUF) - 📥 961 / ⭐ 8 / 本倉庫包含各種 GGUF-quantized 版本的 DeepSeek-R1-Distill-Qwen-7B 日本語模型，列出檔案大小與品質等級，以及使用說明、比較圖表和請求額外量化或支援的連結。
 * [NVIDIA-Nemotron-Nano-9B-v2-Japanese-GGUF](https://huggingface.co/mradermacher/NVIDIA-Nemotron-Nano-9B-v2-Japanese-GGUF) - 📥 921 / ⭐ 1 / NVIDIA‑Nemotron‑Nano‑9B‑v2 日文模型的量化 GGUF 檔案可用（Q2_K–Q8_0, f16），大小從 5.1 GB 到 17.9 GB；請參閱 Hugging Face 以取得下載與使用說明。
 * [Llama-3.1-70B-Japanese-Instruct-2407-gguf](https://huggingface.co/mmnga/Llama-3.1-70B-Japanese-Instruct-2407-gguf) - 📥 872 / ⭐ 8 / 一個 gguf‑格式的 cyberagent’s Llama‑3.1‑70B‑Japanese‑Instruct‑2407，使用 TFMC/imatrix‑dataset‑for‑japanese‑llm 資料構建，並以 llama.cpp 的 CLI 執行。
 * [Fugaku-LLM-13B-instruct-gguf](https://huggingface.co/mmnga/Fugaku-LLM-13B-instruct-gguf) - 📥 863 / ⭐ 8 / Fugaku‑LLM‑13B‑instruct‑gguf 是 Fugaku‑LLM‑13B‑instruct 的 gguf 格式轉換，使用來自 TFMC/imatrix-dataset-for-japanese-llm 的 imatrix 數據構建，用戶需同意其使用條款。
 * [llm-jp-3-7.2b-instruct3-gguf](https://huggingface.co/mmnga/llm-jp-3-7.2b-instruct3-gguf) - 📥 559 / ⭐ 5 / 一個已轉換為 GGUF 的 llm‑jp‑3‑7.2b‑instruct3 版本，用於 llama.cpp（由 TFMC/imatrix‑dataset 構建），注意不支援自訂聊天模板，並附上相關模型發布的連結及範例執行命令。
 * [umiyuki-Japanese-Chat-Umievo-itr001-7b-gguf](https://huggingface.co/mmnga/umiyuki-Japanese-Chat-Umievo-itr001-7b-gguf) - 📥 553 / ⭐ 3 / 一個已轉換為 GGUF 的日本語聊天模型「Japanese-Chat-Umievo-itr001-7b」，由 TFMC/imatrix 數據集構建，可透過 llama.cpp 使用單檔命令列執行。
 * [Tanuki-8B-dpo-v1.0-GGUF](https://huggingface.co/team-hatakeyama-phase2/Tanuki-8B-dpo-v1.0-GGUF) - 📥 552 / ⭐ 5 / Tanuki‑8B‑dpo‑v1.0‑GGUF 是 GENIAC 的 Tanuki 專案所產出的 GGUF 量化 LLM，基於 weblab‑GENIAC/Tanuki‑8B‑dpo‑v1.0 並使用 Wikitext‑JA 進行矩陣計算，建議使用者改用 AWQ 4bit、GPTQ 4/8bit 等量化格式，或參考原始模型以取得詳細資訊。
 * [tokyotech-llm-Swallow-13b-instruct-v0.1-gguf](https://huggingface.co/mmnga/tokyotech-llm-Swallow-13b-instruct-v0.1-gguf) - 📥 540 / ⭐ 1 / 一個由 TokyoTech‑LLM 提供的 GGUF 格式 13B 語言指令模型，已在 TFMC 的日語資料集上進行微調，可使用 llama.cpp 處理日文提示。
 * [mame-singer-oss](https://huggingface.co/kizuna-intelligence/mame-singer-oss) - 📥 375 / ⭐ 5 / 非商業神經歌聲合成器，將短語音片段轉換為演唱譜，包含 GitHub 上的推論程式碼與 Hugging Face 的網頁示範，基於多個開源模型（vocoder、F0、consonant‑duration、acoustic model）並以 MIT/CC‑BY 授權發布。

## Datasets
 * [KakologArchives](https://huggingface.co/datasets/KakologArchives/KakologArchives) - 📥 92k / ⭐ 103 / 聚合自 2009‑2024 年的 NicoNico Live 評論日誌超過 150 GB，包括轉換前、轉換後及實時 NX‑Jikkyo 捕獲，並提供 API 以方便檢索歷史 TV‑broadcast 討論。
 * [llm-course-final-2026](https://huggingface.co/datasets/bumbuboon/llm-course-final-2026) - 📥 28k / ⭐ 220 / 基於日文 Wikipedia 的 RAG 資料集，供 LLM 課程期末競賽使用，包含約 100 萬個文本片段及搜尋索引。
 * [emilia-yodas](https://huggingface.co/datasets/TTS-AGI/emilia-yodas) - 📥 17k / ⭐ 8 / 來自 Fate/Stay Night 角色「Emilia」的對話與傳說資料集，格式化用於訓練與評估對話語言模型。
 * [fgo_voices_jp](https://huggingface.co/datasets/deepghs/fgo_voices_jp) - 📥 13k / ⭐ 17 / FGO Waifu 的 JP Voice‑Text 資料集：包含 30,800 條記錄、66.4 小時的日語音訊集合，涵蓋單一配音員角色台詞（每條約 7.76 秒），適用於 ASR/ASV 微調與評估。
 * [Cauldron-JA](https://huggingface.co/datasets/turing-motors/Cauldron-JA) - 📥 12k / ⭐ 9 / Cauldron‑JA 是一套日本視覺‑語言資料集，包含 44 個子資料集，這些子資料集是使用 DeepL API 將 The Cauldron 翻譯而成，通過 HuggingFace’s datasets library 可取得，授權條件與原始資料集完全相同，提示（prompts）則以 CC‑BY‑4.0 授權釋出。
 * [ClimbLab-Ja](https://huggingface.co/datasets/KantaHayashiAI/ClimbLab-Ja) - 📥 10k / ⭐ 3 / ClimbLab‑Ja 是一個三千億標記的日語語料庫，從 LLM‑jp Corpus v4 過濾後分成 20 個群集，用於預訓練語言模型，以 ODC‑BY 授權發佈，保留原始來源授權並以 parquet 格式存儲。
 * [fineweb-2-edu-japanese](https://huggingface.co/datasets/hotchpotch/fineweb-2-edu-japanese) - 📥 10k / ⭐ 37 / FineWeb2 Edu Japanese 交付約 120 million 高品質教育用日語文本（≈89.3 billion tokens）來自 FineWeb2，經 DeepSeek‑API classifier（score ≥ 2.5）過濾，使用 ModernBERT‑Ja‑130M 分詞，並包含小型 token 子集（≤512 tokens）。
 * [financial-lakehouse](https://huggingface.co/datasets/Yoshi-Dai/financial-lakehouse) - 📥 8k / ⭐ 5 / 一個受限、非商業性的衍生資料集，基於 EDINET XBRL 財務資料，禁止再散佈、AI 訓練及商業使用，存取需手動批准。
 * [Nemotron-Personas-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Japan) - 📥 7k / ⭐ 137 / Nemotron‑Personas‑Japan是一個開源、CC BY 4.0資料集，提供高品質的合成生成日本人格資料——包含姓名、性別、年齡、背景、婚姻狀況、教育、職業和地理位置——基於真實世界的人口、地理和個性分佈設計，使用概率圖形模型和GPT‑OSS‑120B進行優化，以提升多樣性、減少偏見、避免模型崩潰，協助主權AI發展並支持商業使用。
 * [Nemotron-Personas-Finance-Japan](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Finance-Japan) - 📥 5k / ⭐ 25 / 以真實人口統計、地理及人格資料為基礎，構建的合成日語金融人設資料集，擴充了 Nemotron‑Personas‑Japan，加入家庭收入、資產、家庭結構與健康特徵，以支援 AI 開發、使用者模擬及財務情境中的偏見緩解。
 * [JMMMU](https://huggingface.co/datasets/JMMMU/JMMMU) - 📥 4k / ⭐ 20 / JMMMU 是一個日語多模態基準，已擴充十倍至 1,320 個文化多樣化問題 (720 個文化中立，600 個文化特定)，由母語專家翻譯，現在擁有公開排行榜。
 * [python-code-instructions-japanese](https://huggingface.co/datasets/ronantakizawa/python-code-instructions-japanese) - 📥 4k / ⭐ 2 / 18,612個將Python指令–回應對日文翻譯—使用 GPT‑4o‑mini 生成，保留原始英文提示、程式碼與範例—為訓練、微調、聊天機器人、研究與教育提供多樣的編程任務，全部以 MIT 許可證發布。
 * [Galgame-VisualNovel-Reupload](https://huggingface.co/datasets/joujiboi/Galgame-VisualNovel-Reupload) - 📥 3k / ⭐ 71 / 重構後重新上傳 Galgame VisualNovel 資料集 (OOPPEENN/5669736E6F76656C5F44617461736574)，為了提高 Hugging Face 資料集載入效率，保留所有原始音訊 / 文字，並提供一段提取腳本，支援多種遊戲子集選項。
 * [RyokoAI_Syosetu711K](https://huggingface.co/datasets/botp/RyokoAI_Syosetu711K) - 📥 3k / ⭐ 36 / Syosetu711K 是一個日本資料集，於 2023 年 3 月 26‑27 日從小説家になろう抓取約 711,700 本小說，提供全文和元資料（標題、作者、NCode、簡介等）供無監督文本生成和分類任務使用。
 * [JMedBench](https://huggingface.co/datasets/Coldog2333/JMedBench) - 📥 3k / ⭐ 8 / JMedBench 是一個日本醫學領域 LLM 基準，包含 20 個資料集，涵蓋五個任務（MCQA、NER、STS 等），資料來源於 MedMCQA、PubMedQA、MMLU 及其他，每個資料集都有自己的授權，並附有註記指出翻譯可能存在偏差，需人工審核。
 * [japanese-anime-speech-v2](https://huggingface.co/datasets/joujiboi/japanese-anime-speech-v2) - 📥 3k / ⭐ 195 / Japanese Anime Speech Dataset V2 提供 292,637 對乾淨的音頻-文本對，約 397.5 小時為 SFW，52.4 小時為 NSFW，存於 128‑kbps MP3 檔案中按安全性分割，專為訓練自動語音識別模型而設。
 * [mc4-ja](https://huggingface.co/datasets/izumi-lab/mc4-ja) - 📥 3k / ⭐ 7 / 日文 MC4 資料集卡片 (mc4-ja)
 * [reazon-speech-v2-clone](https://huggingface.co/datasets/litagin/reazon-speech-v2-clone) - 📥 2k / ⭐ 12 / 一份托管於 Hugging Face 的 Reazon Speech v2 Japanese dataset 的鏡像，採用 CDLA‑Sharing‑1.0 發行，使用僅限於《Japanese Copyright Act Article 30‑4》，包含 4,096 個 16 kHz FLAC 音訊檔案以及對應的 TSV/CSV format 文字稿。
 * [JMedQA](https://huggingface.co/datasets/SIP-med-LLM/JMedQA) - 📥 2k / ⭐ 2 / JMedQA 是一套日本醫師執照考試基準，提供 3,581 題結構化多項選擇題，附帶元資料與裁切圖像，用於評估僅文本 LLM 與視覺語言模型在需視覺、單純影像以及多模態設定中的表現。
 * [JGLUE](https://huggingface.co/datasets/shunk031/JGLUE) - 📥 2k / ⭐ 48 / 更新了 JGLUE 數據集卡和載入腳本，適用於由 Yahoo Japan 和 Waseda University 創建的日本 NLP 基準，涵蓋文本分類（MARC‑ja、JCoLA）、句子對分類（JNLI）和 QA（JSQuAD、JCommonsenseQA），發布版本已在 GitHub 和 Hugging Face 上連結。
 * [aozorabunko-clean](https://huggingface.co/datasets/globis-university/aozorabunko-clean) - 📥 2k / ⭐ 49 / 使用者友善、去重的 CSV 資料集，包含來自 Aozora Bunko 的公有領域日語文本，已使用 globis‑org/aozorabunko‑extractor 處理並為現代日語機器學習用途做過清理。
 * [JMTEB](https://huggingface.co/datasets/sbintuitions/JMTEB) - 📥 2k / ⭐ 20 / JMTEB 是一套日語文本嵌入基準，包含 5 個任務（聚類、分類、STS、檢索、重排序）與 28 個資料集，提供一行式評估腳本並邀請社群貢獻。
 * [ELYZA-tasks-100](https://huggingface.co/datasets/elyza/ELYZA-tasks-100) - 📥 2k / ⭐ 103 / 一個包含 100 筆樣本的日本語 instruction‑tuning 評估資料集，內含標註任務——從摘要校正、數學推理到翻譯、創意生成及使用者意圖理解——設計用於手動或自動 5‑point rating 的 fine‑tuned models 評估。
 * [JamC-QA](https://huggingface.co/datasets/sbintuitions/JamC-QA) - 📥 2k / ⭐ 6 / JamC‑QA 是一個涵蓋八個日本文化與知識類別的雙語多選題基準測試，並以排行榜指標對比最先進模型。
 * [emb](https://huggingface.co/datasets/hpprc/emb) - 📥 2k / ⭐ 16 / 日語及多語系 QA、NLI 與同義句資料集的目錄，說明各資料集的檢索或 QA 任務以及其授權規範（Apache 2.0、CC‑BY‑SA/CC‑BY、MIT 等）。
 * [JCommonsenseQA](https://huggingface.co/datasets/sbintuitions/JCommonsenseQA) - 📥 2k / ⭐ 4 / JCommonsenseQA 是一個日語多選題常識推理資料集——CommonsenseQA 的改編版——授權為 CC BY‑SA 4.0，並以 doi:10.5715/jnlp.30.63 引用。
 * [ogiri-bokete](https://huggingface.co/datasets/YANS-official/ogiri-bokete) - 📥 2k / ⭐ 4 / 一個僅包含日文的數據集，來自 Bokete crowdsourced joke 網站，分為三項任務——文字到文字、圖像到文字以及圖像中的文字完成，每項各有 100 個提示（約 900 答案），圖像到文字則有 500 個提示（2355 答案）。資料經過 OCR 處理並篩除不當內容。
 * [Japanese-Creative-Writing-39.6k](https://huggingface.co/datasets/Aratako/Japanese-Creative-Writing-39.6k) - 📥 2k / ⭐ 9 / 39,600 個樣本的日語小說寫作任務資料集，由 deepseek-ai/DeepSeek-V3-0324 生成，包含兩回合 OpenAI 風格對話（包括可選的 NSFW 內容），並以 MIT 授權發佈。
 * [JFinBench](https://huggingface.co/datasets/SakanaAI/JFinBench) - 📥 2k / ⭐ 3 / JFinBench 是一項評估基準，要求使用者不得將其資料用於模型訓練或重新分發，但須依據資料卡對考題發布者給予署名。
 * [voicevox-voice-corpus](https://huggingface.co/datasets/ayousanz/voicevox-voice-corpus) - 📥 2k / ⭐ 7 / VOICEVOX‑generated synthetic voice dataset comprising 445,793 .wav files (totaling 577 h 51 m 23 s) built from the ITA, つくよみちゃん, and ROHAN corpora.
 * [JMMLU](https://huggingface.co/datasets/nlp-waseda/JMMLU) - 📥 2k / ⭐ 14 / JMMLU 是一個日本大型多任務語言理解基準，包含 7,536 個由教師精心編寫的問題，涵蓋 56 個科目，包含專業醫學、心理學、會計、哲學，以及多種高中學科。
 * [auto-wiki-qa](https://huggingface.co/datasets/cl-nagoya/auto-wiki-qa) - 📥 1k / ⭐ 24 / AutoWikiQA 是最大的免費日語問答資料集，提供超過230萬個手工篩選的問答對，這些問答對自維基百科自動生成，使用 Swallow‑MX 和 LLMs（無規則基模板），以支援知識傳授與檢索增強生成應用。
 * [Japanese-Eroge-Voice-V2](https://huggingface.co/datasets/NandemoGHS/Japanese-Eroge-Voice-V2) - 📥 1k / ⭐ 64 / Japanese‑Eroge‑Voice‑V2 提供 2,657 小時的匿名化 1,033,142 對 eroge 音訊–轉錄配對 (大多為女性，NSFW)，MIT授權，用於學術研究。
 * [databricks-dolly-15k-ja](https://huggingface.co/datasets/kunishou/databricks-dolly-15k-ja) - 📥 1k / ⭐ 89 / 一個自動翻譯的日語版 databricks‑dolly‑15k dataset，採用 CC‑BY‑SA‑3.0 授權，最後更新於 2023‑05‑11。
 * [STAIR-Captions](https://huggingface.co/datasets/shunk031/STAIR-Captions) - 📥 1k / ⭐ 7 / STAIR‑Captions 在 2017 年發布，提供 820,310 條日語字幕，用於字幕生成、多模態檢索和圖像生成，並帶有詳細標註、元資料以及 Creative Commons BY‑4.0 license。
 * [llm-japanese-dataset](https://huggingface.co/datasets/izumi-lab/llm-japanese-dataset) - 📥 1k / ⭐ 149 / 日語說明式對話資料集，用於微調 LLM（例如 LoRA），9M+ 範例，最近更新為去除授權的 Alpaca 數據，清理 Wikipedia 和 ALT 輸出，並以 CC‑BY‑SA 4.0 發佈。
 * [sayoko-tts-corpus](https://huggingface.co/datasets/bandad/sayoko-tts-corpus) - 📥 1k / ⭐ 5 / 可透過 Google Drive 下載的81歲日本女性語音資料庫（Fusic Saoyoshi），包含原始雜訊錄音與已清理的 wav 檔，附帶音素、假名及韻律標籤，可在滿足署名要求下免費用於學術或商業用途。
 * [Japanese-Novels-23M](https://huggingface.co/datasets/OmniAICreator/Japanese-Novels-23M) - 📥 1k / ⭐ 32 / 僅供合法機器學習研究使用的私人23百萬筆日本網路小說紀錄（≈80.8億個字元）集合，需詳細申請存取。
 * [Lux-Japanese-Speech-Corpus](https://huggingface.co/datasets/Lami/Lux-Japanese-Speech-Corpus) - 📥 1k / ⭐ 5 / Lux 日語語音語料庫是一個 CC-BY-4.0 資料集，包含 96 kHz/16‑bit WAV 錄音，由角色 Lux 所錄製，提供原始及清理後的音訊檔案，以及位於 `metadata.csv` 的文字轉錄，可用於 TTS 研究與訓練。
 * [reazon-speech-v2-denoised](https://huggingface.co/datasets/litagin/reazon-speech-v2-denoised) - 📥 1k / ⭐ 17 / 鏡像 Reazon Speech v2 數據集，提供 3,674‑of‑4,096 個已去除背景音樂（透過 UVR）的降噪音訊檔案，在八台 A800 GPU 上處理約 10 天，並以 CDLA‑Sharing‑1.0 發布，只限於日本版權第 30‑4 條款使用。
 * [AnswerCarefully](https://huggingface.co/datasets/llm-jp/AnswerCarefully) - 📥 1k / ⭐ 196 / AnswerCarefully Dataset 提供日語及多語言資料，用於商業或非商業 LLM 安全增強；禁止任何其他用途——包括安全繞過；允許帶歸屬的衍生作品；並附帶創作者對損害或服務變更之非責任免責聲明。
 * [japanese-themed-dialogue](https://huggingface.co/datasets/IngCrowd/japanese-themed-dialogue) - 📥 1k / ⭐ 2 / 一份長121分鐘、包含十段自然兩人對話的日語錄音集，主題預先設定；提供混合與說話者分離的WAV音檔，以及手工逐字轉寫和 ELAN 時間同步標註。
 * [JaQuAD](https://huggingface.co/datasets/SkelterLabsInc/JaQuAD) - 📥 1k / ⭐ 12 / JaQuAD 是 2022 年的日本 QA 資料集，包含 39,696 對 SQuAD‑style 抽取式問答對，來源於 Wikipedia，總量 73.2 MB，當使用 BERT‑Japanese 微調時，F1 分數達 78.92 %（EM 63.38 %）。
 * [JMMMU-Pro](https://huggingface.co/datasets/JMMMU/JMMMU-Pro) - 📥 1k / ⭐ 9 / JMMMU‑Pro 是一個基於圖像的日語多模態基準，透過現實模型生成視覺問題並經由人工驗證而創建，顯示目前開源 LMM 在此任務表現不佳，同時提供一種成本效益高的方法供未來 VQA 基準發展使用。
 * [jhumaneval](https://huggingface.co/datasets/kogi-jwu/jhumaneval) - 📥 1k / ⭐ 7 / JHumanEval 是手工翻譯的日本版 HumanEval benchmark，提供 164 個 Python 程式設計問題，並提供對應的英文與日文註解，旨在評估 Japanese-LLM 程式產生，同時保留原始英文錯誤。
 * [japanese2010](https://huggingface.co/datasets/hatakeyama-llm-team/japanese2010) - 📥 1k / ⭐ 4 / 2010 年的日本網路語料庫已上傳至 HuggingFace，並按 2009 年版權改革為研究授權，包含自動帶標點的文本，這些文本來自形態學解析和轉換腳本。
 * [Nemotron-PII-Japan](https://huggingface.co/datasets/nvidia/Nemotron-PII-Japan) - 📥 1k / ⭐ 12 / 一個由 NVIDIA NeMo Data Designer 生成的合成日文 PII 資料集，基於 Nemotron‑Personas‑Japan 人格設計，涵蓋姓名、地址、識別碼、財務、組織與商業文件上下文，用於訓練偵測、提取及隱匿模型，而不使用真實機密紀錄。
 * [SS-JDSC](https://huggingface.co/datasets/JDSC-Project/SS-JDSC) - 📥 986 / ⭐ 3 / 一個包含 15 小時、單一說話者的日語失語症語音資料集，提供平行、語素難度高以及日常使用的句子，供 ASR 研究之用，採 44.1 kHz RIFF WAV 格式。
 * [honkoku-lines](https://huggingface.co/datasets/yuta1984/honkoku-lines) - 📥 962 / ⭐ 2 / 一份公民科學資料集，包含 1,169,304 行經過轉錄的日本歷史文本，來源於 79,086 張 IIIF 頁面影像。該資料集以約 1 GB 的 WebDataset 分片形式提供，其中包括高度為 256 px 的 JPEG 行圖裁剪以及相應的元數據，已準備好進行訓練/驗證/測試分割。
 * [qg_jaquad](https://huggingface.co/datasets/lmqg/qg_jaquad) - 📥 904 / ⭐ 5 / Japanese JaQuAD（QG‑Bench 的子集）提供句子級和段落級資料，並以高亮顯示答案 token，用於訓練日語提問生成模型，評估指標包括 BLEU4、METEOR、ROUGE‑L、BERTScore 與 MoverScore。
 * [Japanese_Documents_Dataset_PDF](https://huggingface.co/datasets/HumynLabs/Japanese_Documents_Dataset_PDF) - 📥 885 / ⭐ 2 / 一個經過精心挑選的日語 PDF 集合——包括教科書、研究論文、新聞、公共領域書籍和政府文件——針對 OCR、文件理解與多語言 NLP 基準測試，特色為縱排與混合文字版面、類型分類，以及偏重正式教育及官方資料。
 * [azurlane_voices_jp](https://huggingface.co/datasets/deepghs/azurlane_voices_jp) - 📥 879 / ⭐ 11 / 一份日語聲音文字資料集，涵蓋 30,160 條錄音（≈75.8 小時），來源於單一演員的聲音，可用於微調或評估 ASR/ASV 模型。
 * [reazonspeech](https://huggingface.co/datasets/reazon-research/reazonspeech) - 📥 846 / ⭐ 140 / ReazonSpeech 是一個免費的 FLAC‑encoded 日語語音語料庫，附帶文字稿，提供五種規模，從 8.5 小時到 35,000 小時，可透過 Hugging Face 下載，採用 CDLA‑Sharing‑1.0 授權，並受限於日本版權法第 30‑4 條使用。
 * [nri-fin-reasoning](https://huggingface.co/datasets/nri-ai/nri-fin-reasoning) - 📥 836 / ⭐ 3 / 日本語指令資料集，含 632,636 個多回合樣本（約 6.35 億 tokens）以及 GPT‑OSS‑120b 理由痕跡，針對開放式、數學、寫作與多選題 (MCQA) 任務，在 135 個財務主題及 20 個一般主題中使用，旨在微調 LLM 在財務領域的推理能力。
 * [ABEJA-CC-JA](https://huggingface.co/datasets/kajuma/ABEJA-CC-JA) - 📥 832 / ⭐ 3 / Hugging Face 的 ABEJA‑CC‑JA 資料集鏡像，存放於 OpenData AWS 註冊庫，並附有連結至 Abeja 技術部落格的說明文件。
 * [jaCappella](https://huggingface.co/datasets/jaCappella/jaCappella) - 📥 826 / ⭐ 11 / 一個包含六聲部（lead、soprano、alto、tenor、bass、vocal percussion）的日本無伴奏合唱語料庫，涵蓋 70 多首跨多種風格的歌曲——爵士、龐克搖滾、波薩諾瓦、大眾音樂、雷鬼、演歌、中性、抒情詩、EDM、靈魂/放克，並提供可通過 Hugging Face 下載的譜面和獨立錄音。
 * [EDINET-Bench](https://huggingface.co/datasets/SakanaAI/EDINET-Bench) - 📥 820 / ⭐ 16 / EDINET‑Bench 是一個日本金融基準，評估 LLM 在會計欺詐檢測、盈餘預測以及產業預測等任務，使用十年的 EDINET‑API 公開報告。提供構建與評估代碼，資料集已重新授權為 PDL 1.0。
 * [japanese-anime-speech](https://huggingface.co/datasets/joujiboi/japanese-anime-speech) - 📥 796 / ⭐ 167 / Japanese Anime Speech Dataset 提供 73,004 對音頻-文字對（共 110 小時，從 V1 演進至 V5），用於提升 ASR 模型（如 OpenAI 的 Whisper），在開放授權下可供任何使用，若能標明來源將不勝感激。
 * [joyo-kanji-yomi-benchmark-parakeet](https://huggingface.co/datasets/Parakeet-Inc/joyo-kanji-yomi-benchmark-parakeet) - 📥 786 / ⭐ 7 / 一套基準資料集與評估工具包，用於測量日本語 G2P、形態素分析器和 TTS 系統在朗讀文化省「常用漢字」列表時的準確度，包含 4,512 個漢字-閱讀對，每個對應三句帶標註的範例句，以及多重讀音的詳細註解。
 * [oscar_2023_filtered](https://huggingface.co/datasets/if001/oscar_2023_filtered) - 📥 754 / ⭐ 3 / 從 Hugging Face（if001/oscar_2023_filtered）載入 Oscar 2023 資料集的 312,396 行篩選子集，並在 GitHub 上的 if001/HojiChar_OSCAR_sample 儲存庫提供範例程式碼。
 * [japanese-corpus-categorized](https://huggingface.co/datasets/kanhatakeyama/japanese-corpus-categorized) - 📥 741 / ⭐ 3 / 一個經過清理的日語網路語料庫（例如 mc4‑ja），透過非監督式學習聚類成約 10,000 組，可用於合法分析；在 “out” 資料夾中僅列出部分文件為 Parquet 格式，並可透過 Git LFS 下載。
 * [JaMARD](https://huggingface.co/datasets/elyza/JaMARD) - 📥 728 / ⭐ 11 / JaMARD 是一個高品質的日文數學問題資料集，具有經驗證的思考鏈推理，由透過 Qwen2-7B-Instruct 將英文來源（PRM800K、GSM8K）翻譯並篩選出正確性後創建。
 * [anime-with-caption-cc0](https://huggingface.co/datasets/alfredplpl/anime-with-caption-cc0) - 📥 682 / ⭐ 25 / 使用英文提示生成的 AI 動漫插圖，以及來自 Phi‑3 Vision 的字幕（英文與日文），已釋出至公共領域供免費使用。
 * [cv-corpus-17.0-ja-client_id-grouped](https://huggingface.co/datasets/masuidrive/cv-corpus-17.0-ja-client_id-grouped) - 📥 663 / ⭐ 2 / 日本 Common Voice 17.0 子集已過濾至 649 個客戶 ID，每個包含 30–300 個樣本，按 8:2 分成訓練/驗證，分批成 1,000 個樣本的 Parquet 檔，總計 45,668 個樣本 (CC0 授權)。
 * [oasst2-33k-ja](https://huggingface.co/datasets/llm-jp/oasst2-33k-ja) - 📥 663 / ⭐ 13 / LLM‑jp 提供一個日語指令調校數據集，來自 oasst2 的英語子集經 DeepL 翻譯（源自 kunishou/oasst2‑135k‑ja）並由 Kiyomaru 與 Kodama 編譯。
 * [Wiki-JA-Pair](https://huggingface.co/datasets/llm-jp/Wiki-JA-Pair) - 📥 640 / ⭐ 2 / 一個由 jawiki-20250501 文章構建的日本維基百科圖片說明文字資料集，包含 1,054,434 個獨特（圖像、說明）對，以及 1,047,565 張已下載圖像，並附帶尺寸、hash、頁面資訊等元資料，下載成功率為 99.35%。
 * [awesome-japanese-corpus](https://huggingface.co/datasets/nakasyou/awesome-japanese-corpus) - 📥 635 / ⭐ 2 / 一個包含日語文本的 Parquet 语料库，将四个数据源标准化为三列（text、from_license 等），采样自 FineWeb 和预先下载的公共数据集（hotchpotch/fineweb-2‑edu‑japanese，ruggsea/infini-news-corpus，turing-motors/MOMIJI，AhmedSSabir/Japanese-wiki-dump-sentence-dataset）并包含许可元数据，排除空字符串和图像二进制。
 * [JQaRA](https://huggingface.co/datasets/hotchpotch/JQaRA) - 📥 633 / ⭐ 21 / 一個日語 QA 數據集，用於評估 Retrieval‑Augmented Generation (RAG)，由 JAQKET 題目與 Wikipedia 文章構建，帶有金鑰檢索相關性標簽，已於 HuggingFace 和 GitHub 發布，主要以 nDCG@10 作為評分指標。
 * [mc4-ja-filter-ja-normal](https://huggingface.co/datasets/izumi-lab/mc4-ja-filter-ja-normal) - 📥 631 / ⭐ 5 / 資料集卡片詳述日語變體 “mc4‑ja‑filter‑ja‑normal”，附加資訊待補充。
 * [japanese-singing-voice](https://huggingface.co/datasets/tts-dataset/japanese-singing-voice) - 📥 605 / ⭐ 2 / 一個1,000小時的日本歌聲資料集（約73 GB），以WebDataset格式提供，用於訓練SVC模型，包含15,311個MP3檔案，附有豐富的YouTube元資料和品質分數。
 * [JAMMEval](https://huggingface.co/datasets/llm-jp/JAMMEval) - 📥 604 / ⭐ 5 / JAMMEval 是七個日本 VQA 數據集的蒸餾基準，經過兩輪人工註釋以消除歧義和非視覺問題，提供對多模態日本任務的視覺‑語言模型可靠評估。
 * [Hadou-Voice-Dataset](https://huggingface.co/datasets/hadou1225/Hadou-Voice-Dataset) - 📥 603 / ⭐ 2 / 一個日語語音資料集，包含 966 個「Calm Voice」片段（約 114 分鐘）和 424 個「ITA Corpus」片段（約 39 分鐘），由 Hadou 提供，可用於 AI 訓練、TTS、聲音轉換、LoRA 創建或直接納入任何專案，並可選擇給予署名。
 * [mbpp-ja](https://huggingface.co/datasets/llm-jp/mbpp-ja) - 📥 602 / ⭐ 3 / 一個名為「mbpp-ja LLM‑jp」的日語合作專案，使用 DeepL 以及原始 mbpp 資料集（HuggingFace 與 GitHub 上有連結），作者包括 Namgi Han、Masatoshi Otake、Shintaro Ozaki、Yusuke Miyao，聯絡方式為 llm-jp(at)nii.ac.jp。
 * [Galgame_Speech_ASR_16kHz](https://huggingface.co/datasets/litagin/Galgame_Speech_ASR_16kHz) - 📥 598 / ⭐ 49 / Galgame_Speech_ASR_16kHz 是一個 16 kHz ASR 資料集，包含 3.75 百萬對（≈5,354 h），由 Galgame_Dataset 派生，採 GPL v3.0 授權，禁止商業使用，且任何訓練出來的模型必須開源（引用可選）。
 * [zenz-v2.5-dataset](https://huggingface.co/datasets/Miwa-Keita/zenz-v2.5-dataset) - 📥 595 / ⭐ 21 / 一個 190 M‑pair 的 JSONL 資料集，用於日語假名到漢字的轉換，包含「左側上下文 – 輸入 – 輸出」三元組，以及預訓練模型（medium、small、xsmall）和 AJIMEE-Bench 基準測試，採用 CC BY‑SA 4.0 授權發布，其子集來源於 Wikipedia 和 Common Crawl。
 * [KokushiMD-10](https://huggingface.co/datasets/humanalysis-square/KokushiMD-10) - 📥 585 / ⭐ 8 / KokushiMD‑10 是一個多語言基準，涵蓋十種日本醫療保健職業，提供純文字與圖像的單選、多選、計算以及填空題，並附有思考鏈解釋，可分別以日文、英文或混合拆分方式使用。
 * [JGLUE](https://huggingface.co/datasets/llm-book/JGLUE) - 📥 565 / ⭐ 16 / JGLUE 資料集卡片，使用於《Large Language Model Introduction》一書，來源自原始倉庫，程式碼採用 CC BY‑SA 4.0 許可，資料受發行者授權，引用 Kurihara & Kawahara（以日文）並建立於 Shunsuke Kitada 的倉庫。
 * [wikipedia-passages-jawiki-embeddings](https://huggingface.co/datasets/hotchpotch/wikipedia-passages-jawiki-embeddings) - 📥 558 / ⭐ 3 / 日文維基百科句子被轉換為各種嵌入，並建立 FAISS 索引，提供 Hugging Face Space 的演示、轉換腳本，以及對搜尋、問答和 OpenAI text‑embedding‑3‑small 在 RAG 中的評估；嵌入採用 OpenAI 授權，其他則採用 CC‑BY‑SA‑4.0。
 * [vntl-leaderboard](https://huggingface.co/datasets/lmg-anon/vntl-leaderboard) - 📥 558 / ⭐ 44 / 一個排行榜，根據大型語言模型在將日文視覺小說翻譯成英文時的語義準確度進行排名，使用 256 個樣本的餘弦相似度並報告 chrF 分數，以便與 Sugoi Translator、Google Translate、Naver Papago 和 Alibaba Translate 等工具比較。
 * [2ch.sc](https://huggingface.co/datasets/DSULT-Core/2ch.sc) - 📥 542 / ⭐ 3 / 大型日語匿名論壇資料集，來源於 2ch.sc/2ch.net 的抓取，存為壓縮的 JSONL 檔案。每則主題紀錄包含 ID、標題、區域、板塊名稱、回覆數量，以及一個帖子陣列，其中包括使用者、信箱、日期、內容和可選的貼文標題。
 * [japanese-casual-conversational-speech-golden-dataset-preview](https://huggingface.co/datasets/HTH-inc/japanese-casual-conversational-speech-golden-dataset-preview) - 📥 539 / ⭐ 2 / 一個 60 小時、商業授權的日本日常口語資料集，包含真實非劇本對話、可用於說話者分離的頻道分離立體聲音訊、預先切割且經人工驗證的發話及其 JSONL 對應文字稿，價格合理。
 * [Creative-Writing-Dataset](https://huggingface.co/datasets/DataPilot/Creative-Writing-Dataset) - 📥 533 / ⭐ 2 / 由 Aratako/Japanese-Creative-Writing-39.6k 派生的合成日語創意寫作資料集，經 Kimi K2.5（高推理努力）透過 SDG‑LOOM 重新生成，包含 1–2 回 JSONL 對話，含 R15 限制內容、詳細推理痕跡與品質指引，採用 ODC‑BY 授權發布。
 * [AnimuSubtitle-JP](https://huggingface.co/datasets/KaraKaraWitch/AnimuSubtitle-JP) - 📥 530 / ⭐ 5 / 一個可透過 `ass` Python 函式庫或字幕編輯器（如 Aegisub）使用的日語動畫字幕資料集，採用 Advanced SubStation Alpha (SSA/ASS) 格式，授權為 ODC‑BY。
 * [JaGovFaqs-22k](https://huggingface.co/datasets/matsuxr/JaGovFaqs-22k) - 📥 518 / ⭐ 30 / 一份由手工從日本政府網站提取的 FAQ 數據集，採用 CC‑BY‑4.0 授權，旨在供大型語言模型進行指令微調與 RAG 測試使用，提供高品質問答對及來源網址。
 * [JA-VG-VQA-500](https://huggingface.co/datasets/SakanaAI/JA-VG-VQA-500) - 📥 518 / ⭐ 17 / JA‑VG‑VQA‑500 是日本 Visual Genome VQA 資料集的一個 500 個樣本子集，授權為 CC BY 4.0，用於基準測試 EvoVLM‑JP‑v1‑7B。
 * [AzurLane-Irodori-TTS-Dataset](https://huggingface.co/datasets/Myduso/AzurLane-Irodori-TTS-Dataset) - 📥 512 / ⭐ 2 / 日語遊戲內配音台詞與官方文字稿，涵蓋五位 Azur Lane 角色（約 250 MB 的 32 kHz 單聲道 16‑bit WAV），並附帶非商業 TTS 訓練與 LoRA 微調所需的元資料。
 * [oscar2301-ja-filter-ja-normal](https://huggingface.co/datasets/izumi-lab/oscar2301-ja-filter-ja-normal) - 📥 505 / ⭐ 6 / Dataset card for “oscar2301‑ja‑filter‑ja‑normal”，為 Oscar 資料庫中日語過濾與正常子集。
 * [llm-jp-eval](https://huggingface.co/datasets/llm-book/llm-jp-eval) - 📥 494 / ⭐ 3 / 資料集卡為「Introduction to Large‑Scale LLM II」一書中使用的 ja‑vicuna‑qa‑benchmark，並由 llm‑jp‑eval 為跨資料集的日語 LLM 評估所創建（Apache 2.0）。
 * [scaling-data-constrained-llms](https://huggingface.co/datasets/llm-jp/scaling-data-constrained-llms) - 📥 489 / ⭐ 5 / 一組日文與英文網路語料庫，包括 9 B‑token 日文集（JA‑WEB‑9B）、63 B‑token 英文及日文集（EN‑WEB‑63B、JA‑WEB‑63B）以及合成版本，如改寫版 JA‑PARAPHRASE‑63B、指令式 JA‑INSTRUCT‑63B 與翻譯版 JA‑TRANSLATE‑63B，供在資料受限情境下研究對日文 LLM 進行預訓練的資料增強。
 * [Japanese-Medical-VQA-12m](https://huggingface.co/datasets/MIL-UT/Japanese-Medical-VQA-12m) - 📥 488 / ⭐ 7 / Japanese Medical VQA 12M 是一個大型多模態資料集（約 12 M 個樣本），包含日語醫學影像及其原始和擴充的說明文字，說明文字同時以源語言與日語呈現，並附帶生成的 VQA 問答對。此資料集以 Parquet/Webdataset 格式發布，來源為 Open‑PMC‑18M，使用 InternVL3.5 進行擴充、Qwen3‑30B‑A3B 進行翻譯，以及 GPT‑OSS 120B 生成 VQA。
 * [Qiita-1.07M](https://huggingface.co/datasets/OmniAICreator/Qiita-1.07M) - 📥 470 / ⭐ 3 / 1,074,174 篇 Qiita 文章的資料集
 * [cc100-ja](https://huggingface.co/datasets/range3/cc100-ja) - 📥 469 / ⭐ 24 / cc100-ja 是 cc100 資料集的日本語部分，提供為分片 Parquet 檔案。
 * [arknights_voices_jp](https://huggingface.co/datasets/deepghs/arknights_voices_jp) - 📥 461 / ⭐ 5 / JP Voice‑Text Dataset for Arknights Waifus：10,905 條日本語音頻片段（總計 26.3 小時，平均 8.7 秒），來自單一演員角色，適用於微調或評估 ASR/ASV 模型。
 * [spoken-magpie-ja](https://huggingface.co/datasets/Atotti/spoken-magpie-ja) - 📥 447 / ⭐ 3 / 日語說話型 LLM Spoken‑magpie 的指令微調資料集，使用 CosyVoice2 TTS 在 10 台 NVIDIA H200 GPU 上構建，包含多樣化的講者聲音與對 500 字以下提示的音訊回應，公開提供 50 範例條目。
 * [databricks-dolly-15k-ja](https://huggingface.co/datasets/llm-jp/databricks-dolly-15k-ja) - 📥 446 / ⭐ 18 / Databricks‑dolly‑15k‑ja 數據集是一個 DeepL 翻譯的日文版本，為指令微調而由日本 LLM‑jp 專案創建，作者為 Hirokazu Kiyomaru、Hiroshi Matsuda、Jun Suzuki、Namgi Han、Saku Sugawara、Shota Sasaki、Shuhei Kurita、Taishi Nakamura、Takashi Kodama 與 Takumi Okamoto。
 * [JEMHopQA](https://huggingface.co/datasets/sbintuitions/JEMHopQA) - 📥 445 / ⭐ 4 / 日本多跳問答資料集（JEMHopQA），提供問題、答案以及將兩篇維基百科文章連結的半結構化推導步驟，並更新了推導格式及擴充了跨多個版本發布的答案集合。
 * [cc100-ja-documents](https://huggingface.co/datasets/hotchpotch/cc100-ja-documents) - 📥 441 / ⭐ 4 / 一個日文文件級別的 cc100 資料集版本，從 HuggingFace 上的逐行拆分資料合併而來，並依照原始 cc100 條款授權。
 * [sumi-ja-pii-corpus](https://huggingface.co/datasets/NagaYu/sumi-ja-pii-corpus) - 📥 432 / ⭐ 2 / 一個維護中的合成日語PII語料庫，利用種子隨機數生成器產生看似真實的姓名、地址、電話號碼、電子郵件、出生日期、銀行帳戶、會員ID以及類似 My‑Number 的字串，故意使卡片和 My‑Number 校驗失效，並設計用於測試 Sumi PII 檢測器，包括常見的混淆案例，如作為名詞的姓氏或看起來像地址的地名。
 * [oscor-2301-ja-text-content](https://huggingface.co/datasets/ayousanz/oscor-2301-ja-text-content) - 📥 429 / ⭐ 2 / 從 OSCOR-2301-ja JSON 文件的「content」欄位提取出的文字檔，透過一個解析每行 JSON 並將內容值寫入輸出檔案的 Python 腳本產生。
 * [JAQKET](https://huggingface.co/datasets/kumapo/JAQKET) - 📥 424 / ⭐ 5 / 一個日語開放領域問答資料集 JAQKET，提供測驗式多選題（v1.0）與自由文字答案生成（v2.0），其中 v1.0 具有 13 061 個訓練範例和 271 個驗證範例，而 v2.0 擁有 2 154 個訓練範例和 1 164 個驗證範例。
 * [nagatoro-sound](https://huggingface.co/datasets/ezfiez/nagatoro-sound) - 📥 424 / ⭐ 2 / 一份包含140段的日語聲音資料集，來源為《長門小學》中的長門瀨奈，供 RVC、So‑VITS‑SVC、TTS 微調及音頻自編碼器使用。
 * [sentence_transformer_japanese](https://huggingface.co/datasets/hotchpotch/sentence_transformer_japanese) - 📥 420 / ⭐ 7 / 一個經過重新格式化以符合 SentenceTransformers 友好列與結構的日本資料集，透過 RelRank 分數篩選為正向（≥0.7）和負向（≤0.3）對，來自多個 HuggingFace 資源，用於對比學習。
 * [manga109-segmentation](https://huggingface.co/datasets/mayocream/manga109-segmentation) - 📥 388 / ⭐ 6 / Manga109 Segmentation 是一個 v2.0.0 的僅註解資料集，提供漫畫文字、擬聲泡、面板、包含關係和日文翻譯的 COCO RLE 掩碼，以及更新後的監督式文字掩碼、清理過的正樣本與書籍獨立分割；圖像需另行從 Manga109 集合取得。
 * [DEJIMA-dataset](https://huggingface.co/datasets/MIL-UT/DEJIMA-dataset) - 📥 384 / ⭐ 6 / DEJIMA 是一個大規模的日本圖像資料集，包含 3.88 M 張圖片與標題對，以及 3.88 M 張圖片、問題與答案對。該資料集透過嚴格篩選、重複移除、以檢測為驅動的證據擷取以及在基礎約束下使用 LLM 的圖像說明/ VQA 產生，並為每項任務提供多個精心策劃的變體。
 * [JetCopper-10B](https://huggingface.co/datasets/sudy-super/JetCopper-10B) - 📥 383 / ⭐ 6 / JetCopper‑10B 是一個約 4.7 億詞彙（外加 0.9 億英文程式碼）的日本文本語料庫，來源於 CC‑100、OSCAR‑2301、HPLT v1.2 和 wiki40b‑ja，在清理和去重後使用，以預訓練 Contrail‑200m‑64k 用於 LOCAL AI HACKATHON #000 calm2‑chat，但缺乏句子邊界和困惑度過濾。
 * [CABankSakuraCHJP](https://huggingface.co/datasets/Fhrozen/CABankSakuraCHJP) - 📥 382 / ⭐ 2 / 日本電話語音語料庫（CallHome），包含在美國錄製的200通電話，來自120名參與者，已轉寫並分為80個訓練集、20個開發測試集以及100個評估測試集，可透過 DOI 10.21415/T5H59V 獲取。
 * [Hachi-Alpaca](https://huggingface.co/datasets/HachiML/Hachi-Alpaca) - 📥 379 / ⭐ 16 / 一個日語 Alpaca 風格的合成資料集，使用 mistralai/Mixtral‑8x22B‑Instruct‑v0.1 建立並透過 Deepinfra 精煉，其中「_cleaned」條目已經驗證其指令清晰度、語言一致性與相關性，並以 Apache 2.0 授權發佈。
 * [Japanese_Spontaneous_Conversation_Training_Dataset](https://huggingface.co/datasets/MagicHub/Japanese_Spontaneous_Conversation_Training_Dataset) - 📥 379 / ⭐ 2 / 一個在手機裝置上錄製的10小時日本語對話語音資料集，用於非商業學術用途，強調真實對話並需引用「Japanese Duplex Conversation Training Dataset」（2025）由北京 Magic Data Technology 所發佈。
 * [SyntheticText](https://huggingface.co/datasets/kanhatakeyama/SyntheticText) - 📥 378 / ⭐ 2 / 來自 Wikibooks、Wikipedia、Cosmopedia、案例法數據以及大型 parquet 文件（十幾 GB）的隨機抽取文本摘錄，已使用 phi3 重新生成，需要 git‑lfs 完整下載並部分使用 TSUBAME4.0 超級電腦進行某些計算。
 * [alt-parallel-en-ja](https://huggingface.co/datasets/hpprc/alt-parallel-en-ja) - 📥 376 / ⭐ 5 / ALT 平行語料庫日英子集，從使用 Hugging Face 資料的亞洲語言樹庫（Asian Language Treebank, ALT）中提取，並在 IEEE 引用。
 * [alpaca_jp_python](https://huggingface.co/datasets/HachiML/alpaca_jp_python) - 📥 366 / ⭐ 8 / 一個由 mistralai/Mixtral‑8x22B‑Instruct‑v0.1 建立的日本風 Alpaca 合成資料集，並透過 Deepinfra 進行精煉，其中「_cleaned」版本已經審核以確保語言一致性與相關性。
 * [JFWIR](https://huggingface.co/datasets/hotchpotch/JFWIR) - 📥 362 / ⭐ 4 / JFWIR 是一個大型的日語資訊檢索資料集，包含超過 6400 萬個文件–查詢對 — 由高品質教育網頁內容生成，具備七種查詢類型與難題負例，以提升對比學習並在 JQaRA、MIRACL(ja)、jsquad 與 JaCWIR 等任務上進行基準測試。
 * [girlsfrontline_voices_jp](https://huggingface.co/datasets/deepghs/girlsfrontline_voices_jp) - 📥 361 / ⭐ 10 / 一個日本語音-文字語料庫，包含 12 508 條錄音（總計約 20.9 小時），來源於 Girls Front Line 的「waifus」，每個檔案僅包含單一配音演員，用於微調和評估 ASR/ASV 模型。
 * [jawiki](https://huggingface.co/datasets/hpprc/jawiki) - 📥 358 / ⭐ 18 / 一個適合 NLP 的 Wikipedia 文章資料集，來源自 2024 年 1 月的 HTML 資料快照，保留段落結構、元資料（如消歧、性、暴力旗標、模板、時間戳）以及在 GitHub 上托管的相關抽取腳本。
 * [Denia_WutheringWave_audio_JA](https://huggingface.co/datasets/yeeko/Denia_WutheringWave_audio_JA) - 📥 358 / ⭐ 2 / 一個由《風暴之海》中的Denia所構成的日語配音資料集，提供音頻片段（Parquet + WAV）以及來自 Bilibili 的逐字稿，僅供研究使用，並附有版權說明。
 * [rakuda-questions](https://huggingface.co/datasets/yuzuai/rakuda-questions) - 📥 354 / ⭐ 8 / Rakuda 提供 40 個日文問題—針對歷史、社會與政府的開放式題目，以及針對地理的專門題目—作為基準測試日本 AI 助手的資料，與 vicuna‑eval 相似，並可透過 `datasets.load_dataset` 載入。
 * [Japanese-Eroge-Voice](https://huggingface.co/datasets/NandemoGHS/Japanese-Eroge-Voice) - 📥 350 / ⭐ 38 / 一個 409 小時的日本 eroge 語音資料集，經 2-pass loudnorm 處理（‑23 LUFS、‑1 dB peak、11 LRA），由 litagin/anime-whisper 轉錄，已匿名化，存儲為 WebDataset（FLAC、JSON、TXT），主要包含女性聲音，可能存在 AI 轉錄錯誤，並以 MIT‑licensed 供學術研究。
 * [steinsgate-voice](https://huggingface.co/datasets/ntaquan0125/steinsgate-voice) - 📥 346 / ⭐ 2 / A curated STEINS;GATE voice dataset featuring extracted dialog pairs from .mpk files, automatic text‑audio mapping (incomplete and unverified), usage instructions, and a disclaimer on copyright liability.

一份精選的 STEINS;GATE 語音資料集，包含從 .mpk 檔案中提取的對話配對、自动文本-語音映射（不完整且未經驗證）、使用說明，以及關於版權責任的免責聲明。
 * [asr-ja-bench](https://huggingface.co/datasets/third-intelligence/asr-ja-bench) - 📥 344 / ⭐ 3 / 此倉庫記錄了「asr‑ja‑bench」日語 ASR 基準的修正稿集，詳細說明從 JSUT、JVNV、TEDxJP‑10K、FLEURS 和 SpeechBSD 中納入樣本、應用標籤修復、哈希檢查，以及版本化結果（Haas‑ja‑v1.0），同時指出因授權限制未重新發布任何音訊或稿件。
 * [Umamusume-voice-transcription](https://huggingface.co/datasets/TLME/Umamusume-voice-transcription) - 📥 341 / ⭐ 9 / 一個針對遊戲 Umamusume 的轉錄資料集，包含 77 個角色的語音與相應的音訊剪輯，其總時長約為 12,000 秒，涵蓋 50 匹命名馬匹。
 * [japanese-math-synthetic-108k](https://huggingface.co/datasets/yamaTK/japanese-math-synthetic-108k) - 📥 341 / ⭐ 2 / 一份已清理、去重的日本中小學至高中 IIIC 級數學題目資料集，由 GPT‑OSS 120B 生成並驗證，包含 108,710 題目，附有主題／關鍵字元資料、規劃者提示、逐步推理、解算器答案與模型產生的答案。
 * [kaken-trans-ja-en](https://huggingface.co/datasets/hpprc/kaken-trans-ja-en) - 📥 338 / ⭐ 11 / 日本語テキスト（kaken サブセットの llm-jp-corpus-v3 から）を Qwen/Qwen2.5-32B-Instruct で英訳し、CC-BY 4.0 ライセンスのもとでオープンな日本語–英語パラレルコーパスとして公開。元データセットの利用規約は継承されます。
 * [michiyomi-tokyo-streetscape](https://huggingface.co/datasets/finalvent/michiyomi-tokyo-streetscape) - 📥 338 / ⭐ 3 / 一份東京街景語音化資料集，將 1,009,250 張 Mapillary 圖像與全市 23 個區域內可見特徵的日文文字描述配對，該資料集透過視覺‑語言模型生成，未使用外部知識。
 * [japanese_alpaca_data](https://huggingface.co/datasets/fn-aka-mur/japanese_alpaca_data) - 📥 337 / ⭐ 16 / 資料集「japanese_alpaca_data」在 masa3141 的 Japanese‑Alpaca‑LORA 工作基礎上，提供了一個精心策劃的日本 Alpaca 資料集，用於研究與應用。
 * [JParaCrawl-Filtered-English-Japanese-Parallel-Corpus](https://huggingface.co/datasets/Verah/JParaCrawl-Filtered-English-Japanese-Parallel-Corpus) - 📥 326 / ⭐ 3 / 一個經過篩選的日語到英語語料庫，已從 JParaCrawl 清理完成，由合併的 Mistral‑Instruct/StableLM 模型評估，該模型僅接受高品質翻譯並拒絕任何不完整或不準確的翻譯。
 * [swallow-magpie-ultra-v0.1](https://huggingface.co/datasets/tokyotech-llm/swallow-magpie-ultra-v0.1) - 📥 325 / ⭐ 5 / 一個日英對照指令調教資料集（各 42k 對），作為 Swallow‑Magpie‑Ultra‑v0.1 的一部分發布，用於訓練 tokyotech‑llm 模型，從 magpie‑ultra‑v0.1 中提取，平均品質良好。
 * [reranker-scores](https://huggingface.co/datasets/hpprc/reranker-scores) - 📥 325 / ⭐ 4 / 提供一個日文搜尋/問答資料集，包含每個查詢的分數，這些分數由五個多語言／日文再排序器計算（如 BAAI/bge‑reranker‑v2‑m3、Alibaba‑NLP/gte‑multilingual‑reranker‑base），並包括每個查詢大約 200 篇正面與負面範例文件的平均分數。
 * [llm-jp-chatbot-arena-conversations](https://huggingface.co/datasets/llm-jp/llm-jp-chatbot-arena-conversations) - 📥 323 / ⭐ 10 / 包含模型 ID、對話記錄、評審者 ID、語言標籤、OpenAI 檢舉輸出、時間戳以及安全研究用的無 PII 內容，的 2,541 條日語 LLM 聊天機器人對話資料集，其中包含成對的人類偏好投票。
 * [snow_simplified_japanese_corpus](https://huggingface.co/datasets/SNOW-NLP/snow_simplified_japanese_corpus) - 📥 322 / ⭐ 21 / 這是一份 SNOW T15/T23 Japanese simplification corpus 的資料集卡片，包含 50 k 手動對齊的原始簡化日語 (≤2 k‑word vocab) 與 English translation records，以及 35 k 擴充集，供日英文本簡化與翻譯使用。
 * [Japanese-Creative-Writing-GLM4.5](https://huggingface.co/datasets/Aratako/Japanese-Creative-Writing-GLM4.5) - 📥 321 / ⭐ 5 / 一個約 8,000 項的日文創意寫作提示與 GLM‑4.5 回應資料集，來源於 Aratako/Japanese-Creative-Writing-39.6k，包含 OpenAI‑style 訊息、指示、輸出、隨機系統提示，一些 NSFW 內容，並以 MIT 授權發佈。
 * [wikipedia-ja-20230720](https://huggingface.co/datasets/izumi-lab/wikipedia-ja-20230720) - 📥 319 / ⭐ 15 / Dataset 卡片（針對 “wikipedia-ja-20230720” 日文維基百科快照）
 * [llm-jp-instructions](https://huggingface.co/datasets/llm-jp/llm-jp-instructions) - 📥 314 / ⭐ 10 / llm‑jp‑instructions 是一個手動編輯的日語指示資料集 (v1.0)，提供 train、dev 和 test 分割，可透過 load_dataset 存取。
 * [jsick](https://huggingface.co/datasets/hpprc/jsick) - 📥 313 / ⭐ 9 / JSICK 是一個日英 NLI 與 STS 數據集，透過翻譯 SICK 語料庫而創建，包含一組壓力測試資料，用於探討詞序與格助詞處理，分別有 1,666、797 和 1,006 對句子對應不同的語法關係。
 * [oasst1-89k-ja](https://huggingface.co/datasets/kunishou/oasst1-89k-ja) - 📥 299 / ⭐ 26 / 此倉庫存放了 OpenAssistant/oasst1 資料集的日文翻譯版本，包括帶有錯誤標記的自動翻譯條目、約 2,000 筆人工更正、以聊天格式擷取的子集，以及將資料轉換為指令‑輸出對以便微調的腳本。
 * [oasst1-21k-ja](https://huggingface.co/datasets/llm-jp/oasst1-21k-ja) - 📥 299 / ⭐ 17 / oasst1‑21k‑ja 是一個由 DeepL 從英文 OASST1 子集衍生而來的日語指令調整資料集，通過日本的 LLM‑jp 合作項目創建；如需聯繫，請發送電子郵件至 llm‑jp@nii.ac.jp，作者包括 Kiyomaru、Matsuda、Suzuki、Han、Sugawara、Sasaki、Kurita、Nakamura、Kodama 以及 Okamoto。
 * [JA-Multi-Image-VQA](https://huggingface.co/datasets/SakanaAI/JA-Multi-Image-VQA) - 📥 297 / ⭐ 10 / JA‑Multi‑Image‑VQA 是一個含有 39 張影像與 55 對日文問答對的資料集，用於評估多圖像 VQA，授權為 Apache 2.0（圖片除外）。
 * [Japanese-Heron-Bench](https://huggingface.co/datasets/turing-motors/Japanese-Heron-Bench) - 📥 296 / ⭐ 11 / Japanese‑Heron‑Bench 是一個日本 VLM 基準測試，包含七個子分類的 21 張圖像，每張圖像配有三類問題（對話、細節、複雜），共計 102 個查詢，並採用 CC BY 授權。
 * [liz-nojaloli-ja-ds](https://huggingface.co/datasets/ebisuke/liz-nojaloli-ja-ds) - 📥 293 / ⭐ 3 / 手動整理的日文文本資料集，用於訓練 ebisuke/liz-nojaloli-ja，目的是為 RLHF 準備數據，並在相關 Python 代碼（Qiita）中引用。
 * [makise-kurisu-vn-voicelines](https://huggingface.co/datasets/zhonglongbao/makise-kurisu-vn-voicelines) - 📥 290 / ⭐ 7 / 使用 Whisper Large‑V2 從影片中轉錄 Makise Kurisu VN 對話，並以 pydub 分割成片段；未經清理的文字僅供 TTS 模型訓練之用，並非作者作品。
 * [wrime](https://huggingface.co/datasets/shunk031/wrime) - 📥 286 / ⭐ 27 / WRIME 數據集是一個日本語收藏，包含 42,200 篇文章，已用 Plutchik 的八種情緒為作者、三位讀者以及他們的平均值進行標註，並結構為 40k‑train、1.2k‑validation、2k‑test 的分割，供情感分析任務使用。
 * [JDocQA-Reasoning](https://huggingface.co/datasets/ricoh-ai/JDocQA-Reasoning) - 📥 282 / ⭐ 7 / 由理光為GENIAC計畫發佈的日本基準，JDocQA Reasoning Bench，評估LMM在 1,286 個關於複雜圖表、表格與圖解的推論問題上，並使用自動化 LLM-as‑Judge 評分。
 * [livedoor-news-corpus](https://huggingface.co/datasets/llm-book/livedoor-news-corpus) - 📥 271 / ⭐ 4 / 資料集卡片：llm‑book/ner‑wikinews‑dataset，來源為 Livedoor News 的日語新聞語料庫，授權條款為 CC BY‑ND 2.1 JP，由 RONWIT 為書籍「Introduction to Large Language Models」準備。
 * [Galgame_Speech_SER_16kHz](https://huggingface.co/datasets/litagin/Galgame_Speech_SER_16kHz) - 📥 271 / ⭐ 18 / 一個 104 GB、包含 370 萬檔案的 Galgame 語音資料集，採用 16 kHz 壓縮並帶有情感標籤（由 LLM 自動註記，準確度未經保證），需要符合 GNU GPL v3 條款，禁止商業使用，且必須開源模型基於此資料集進行訓練。
 * [u4-table-cell-qa](https://huggingface.co/datasets/stockmark/u4-table-cell-qa) - 📥 267 / ⭐ 2 / 一個多模態日語表格問答資料集，用於從年度證券報告表格中提取直接單元格值，提供圖像、帶邊界框的 OCR 文本、問題和答案，採用 CC BY‑4.0 許可。
 * [ner-wikipedia-dataset](https://huggingface.co/datasets/stockmark/ner-wikipedia-dataset) - 📥 264 / ⭐ 15 / 來自維基百科的日語命名實體識別資料集，受 Stockmark Inc. 授權於 CC‑BY‑SA 3.0 發佈。
 * [RAG-Evaluation-Dataset-JA](https://huggingface.co/datasets/allganize/RAG-Evaluation-Dataset-JA) - 📥 260 / ⭐ 53 / 提供日文 RAG 基準，涵蓋金融、電訊、製造、公共、零售五大產業領域，透過發布資料集、自動評估框架，以及比較結果，例如 Claude 3.5‑Sonnet、GPT‑4o 等模型。
 * [xlsum_ja](https://huggingface.co/datasets/mkshing/xlsum_ja) - 📥 254 / ⭐ 6 / Japanese XL‑Sum 子集經 PaLM‑2 15‑gram 重疊過濾，包含 4,215 個訓練、758 個驗證以及 766 個測試範例。
 * [danbooru-ja-tag-pair-20241015](https://huggingface.co/datasets/p1atdev/danbooru-ja-tag-pair-20241015) - 📥 251 / ⭐ 10 / 一個 150 K 條目資料集，包含 Danbooru 標籤及其日文翻譯（於 2024‑10‑15 更新），由擴充的 wiki 資源構建，經 FastText 過濾以移除非日語標籤，並使用 Calam Chat 的少量示例翻譯補全缺失項目。
 * [ja-stackoverflow](https://huggingface.co/datasets/p1atdev/ja-stackoverflow) - 📥 250 / ⭐ 8 / 一個來自 Stack Overflow Dumps 的日語 QA 數據集，提供帶有 Markdown 轉換正文（已替換 Base64 圖像）的問答對，包含 ID、分數、標籤，以及被接受或最高得分的答案文本，採用 CC BY-SA 4.0 授權。
 * [WAON](https://huggingface.co/datasets/speed/WAON) - 📥 250 / ⭐ 2 / WAON 是一個大型、高品質的日語圖像-文字配對資料集，透過規模、SigLIP‑score 過濾以及去重（按 URL、標題和 pHash）建立，並以 Apache 2.0 於 HuggingFace 釋出，用於資訊分析。
 * [jsnli](https://huggingface.co/datasets/shunk031/jsnli) - 📥 246 / ⭐ 5 / 日語 SNLI（JSNLI）資料集 – 一份 TSV 格式、形態學分段的英語 SNLI 基準翻譯，包含 548k 訓練對（已過濾與未過濾）以及 3,916 個測試對，採用 CC BY‑SA 4.0 授權。
 * [joyo-kanji-yomi-benchmark](https://huggingface.co/datasets/sbintuitions/joyo-kanji-yomi-benchmark) - 📥 243 / ⭐ 11 / 一個日本 TTS 基準，評估所有 2,136 個常用漢字的發音，共有 4,378 種讀法，使用 13,095 條由母語者驗證的句子，每條句子針對單一讀法並標註自動 CER 計算，採 MIT 授權。
 * [bbh-ja](https://huggingface.co/datasets/pfnet/bbh-ja) - 📥 239 / ⭐ 3 / 日語 BB‑Bench Hard 資料集，包含評估問題（JSON Lines）與 Chain‑of‑Thought 版提示（YAML），已透過 PLaMo 模型進行翻譯。
 * [MOMIJI](https://huggingface.co/datasets/turing-motors/MOMIJI) - 📥 234 / ⭐ 21 / 一個日本網路文件與影像資料集（約5600萬頁、1100億字元、2.49億張圖像），名為MOMIJI，設計用於訓練視覺‑語言模型，並附帶互動式可視化工具及生成文字欄位的實用腳本。
 * [AutoGeneratedJapaneseQA](https://huggingface.co/datasets/hatakeyama-llm-team/AutoGeneratedJapaneseQA) - 📥 233 / ⭐ 3 / 由多種 CC‑BY 或 Apache‑2.0 授權來源使用 Mixtral‑8x22B Instruct 模型生成的自動化問答對，隨機提取片段以降低相似度並建議進行清理，並以 CC‑BY‑SA‑3.0 授權發布。
 * [JamC-QA-V2](https://huggingface.co/datasets/sbintuitions/JamC-QA-V2) - 📥 231 / ⭐ 2 / JamC‑QA‑V2 是一個擴充的日語知識基準，涵蓋文化、地理、歷史、法律、醫療保健及地方身份等五大子類別的多項選擇題，並以各種語言模型在這些主題上的完全符合度為評估指標。
 * [OpenSakura-DS-260220-LN-ja-zh-ALIGNED-Eve](https://huggingface.co/datasets/OpenSakura/OpenSakura-DS-260220-LN-ja-zh-ALIGNED-Eve) - 📥 229 / ⭐ 2 / 一個 7.5 GB、631,009 行的日文對中文輕小說翻譯資料集，採用 OpenSakura ALIGNED 格式，分為訓練、驗證、測試，以及 arena/reserve 集合，欄位包含文本、元數據與生成參數。
 * [OpenSakura-DS-260220-LN-ja-zh-COT-Lilith](https://huggingface.co/datasets/OpenSakura/OpenSakura-DS-260220-LN-ja-zh-COT-Lilith) - 📥 225 / ⭐ 2 / 692,587 行的輕小說資料集（日→中）包含 COT 推理內容，分為 train/arena/reserve/validation/test (70%/5%/5%/10%/10%)，存於約 8 GB 的 parquet 檔案。
 * [japanese_hh-rlhf-49k](https://huggingface.co/datasets/fn-aka-mur/japanese_hh-rlhf-49k) - 📥 224 / ⭐ 14 / 一個排除 ng_translation == 1 範例的 kunishou/hh‑rlhf‑49k‑ja 變體，參照原始資料集。
 * [JA_Emilia_Yodas_266h](https://huggingface.co/datasets/MrDragonFox/JA_Emilia_Yodas_266h) - 📥 224 / ⭐ 4 / 一份 266 小時的日語音訊資料集，已由 Scribe v1 與 Facebook Audio Aesthetics 進行分類以作前置過濾，可於 Hugging Face（https://huggingface.co/datasets/MrDragonFox/JN_Emilia_Yodas_266h_raw_timestamps）取得，並邀請透過 Discord 合作。
 * [real-persona-chat](https://huggingface.co/datasets/nu-dialogue/real-persona-chat) - 📥 223 / ⭐ 27 / RealPersonaChat 是一份約 14,000 條對話的日語語料庫，包含說話者的人格特質與角色設定，同時提供逐句評分資料以及說話者的元資料（人格、五大性格指標、人口統計）。
 * [llm-japanese-dataset-vanilla](https://huggingface.co/datasets/izumi-lab/llm-japanese-dataset-vanilla) - 📥 221 / ⭐ 35 / 一份去除 izumi-lab 的 llm-japanese-dataset 中英日翻譯資料的日本聊天數據集，旨在通過 LoRA 進行指令回應任務的日語 LLM 微調，並以 CC‑BY‑SA 4.0 授權公開。
 * [ja-dictation-bench](https://huggingface.co/datasets/sayonaratype/ja-dictation-bench) - 📥 221 / ⭐ 2 / 由 CACTUS TOKYO Inc. 提供的日本語聽寫基準，包含 786 條合成語音錄製（VOICEVOX、Azure TTS、Polly）和 131 個測試案例，用於評估語音轉文字精度與格式化，採用四層級別評分標準，所有資料僅授權用於評估。
 * [callhome-ja-plus](https://huggingface.co/datasets/ayousanz/callhome-ja-plus) - 📥 219 / ⭐ 2 / 將 JA‑callhome 音訊轉換為 WAV，並附上 JSON 版元資料（陣列結構），同時新增 RTTM 檔案以供評估。
 * [KokoroChat](https://huggingface.co/datasets/UEC-InabaLab/KokoroChat) - 📥 216 / ⭐ 4 / KokoroChat 是最大的日本心理諮詢對話資料集—由 480 位受訓顧問進行了 6,589 次角色扮演會談，平均每次 91 則發言—包含豐富且長篇的對話、詳細的 20 維客戶回饋，並支援同理心回應生成、對話評估以及心理健康語言模型的研究，並已於 ACL 2025 接受。
 * [Japanese-Roleplay-Dialogues](https://huggingface.co/datasets/OmniAICreator/Japanese-Roleplay-Dialogues) - 📥 209 / ⭐ 19 / 僅包含足夠長度的多發佈者記錄、已標準化發佈者名稱及平衡主要發言者的日本角色扮演對話資料集，供機器學習應用。
 * [humaneval-ja-v0.6](https://huggingface.co/datasets/HachiML/humaneval-ja-v0.6) - 📥 208 / ⭐ 3 / Dataset 卡片詳細說明「humaneval-ja」日本程式評估資料集。
 * [covid_tweets_japanese](https://huggingface.co/datasets/community-datasets/covid_tweets_japanese) - 📥 204 / ⭐ 8 / COVID‑19 日本 Twitter 數據集提供日本推文 ID 與評估碼 (63–68)，指出 COVID‑19 的相關性以及事實／意見狀態，從而促進文本分類研究。
 * [JDocQA](https://huggingface.co/datasets/shunk031/JDocQA) - 📥 204 / ⭐ 11 / 基於日文文件的問答資料集（JDocQA）包含5,504份PDF文件和11,600個日語問答對，涵蓋是非題、事實性題、數值題與開放式問題，包括圖片及無法回答的情況。
 * [AdTEC](https://huggingface.co/datasets/cyberagent/AdTEC) - 📥 203 / ⭐ 2 / 一個日本線上廣告資料集（AdTEC）提供四項監督式任務——可接受性、一致性、效能估計與 A3 辨識，每項都有 TSV 格式的訓練/驗證/測試分割，針對搜尋引擎廣告。
 * [llmjp-kaken](https://huggingface.co/datasets/hpprc/llmjp-kaken) - 📥 202 / ⭐ 6 / 已將 llm‑jp‑corpus‑v3 的 kaken 子集轉換為 Hugging Face 格式，並在可從提供的 URL 獲取時為每個條目添加其原始文章標題，授權協議為 CC‑BY 4.0。
 * [EliteVoiceProject](https://huggingface.co/datasets/Elite35P-Server/EliteVoiceProject) - 📥 196 / ⭐ 13 / 一個非官方的 Hololive VTuber 樱井みこ（Sakura Miko）語音資料集，用於語音辨識研究，按來源平台整理並分為訓練/測試資料夾；使用受 Hololive 的粉絲創作指引所管制，版權屬於 Cover Corp。
 * [gsm8k-ja-slim](https://huggingface.co/datasets/p1atdev/gsm8k-ja-slim) - 📥 196 / ⭐ 2 / 基於 OpenAI 的 GSM8K 以及 nejumi/phi-4-GPTQ‑Int4‑calib‑ja‑1k 模型的日本語翻譯版「GSM8K “Slim”」資料集，包含一些無效數據及一個關於姓氏長度的文字遊戲範例。
 * [uta-net-songs](https://huggingface.co/datasets/KaraKaraWitch/uta-net-songs) - 📥 195 / ⭐ 2 / 一份已處理的日本動畫 OP/ED 與角色歌曲資料集，來源於截至 2023 年 3 月從 Uta‑Net 擷取，包括標題、演出者、作詞人、作曲人以及發行日期等元數據。
 * [WildGuardTestJP](https://huggingface.co/datasets/sbintuitions/WildGuardTestJP) - 📥 191 / ⭐ 4 / WildGuardTestJP 是一份包含 1,725 個樣本的日文評估資料集，透過多階段精煉流程（Seed‑X‑PPO‑7B、gpt‑oss‑120b、Qwen2.5‑72B‑Instruct、gemma‑3‑27b‑it）忠實翻譯自 WildGuardTest，並於 Hugging Face 上以 ODC‑BY 許可發布。
 * [Jagle](https://huggingface.co/datasets/llm-jp/Jagle) - 📥 191 / ⭐ 17 / Jagle 是一個約 920 萬筆的日本多模態後訓練資料集，由圖像–文字配對和 PDF 文本庫構成，用於訓練 LLM‑jp‑4‑VL 9B beta，並證明能提升日語視覺-語言任務的表現。
 * [SocialStigmaQA-JA](https://huggingface.co/datasets/ibm-research/SocialStigmaQA-JA) - 📥 189 / ⭐ 4 / 社會污名問答（SocialStigmaQA）偏見測試資料集的日文翻譯，包含 93 種污名與 37 個問題模板，包括 biased_answer 欄位（「はい」/「いいえ」）以及四種提示風格（original、positive、doubt），用於評估模型對社會偏見的回應。
 * [voicebench-ja](https://huggingface.co/datasets/sbintuitions/voicebench-ja) - 📥 189 / ⭐ 9 / 一個數據集量化比較語音輸入與文字輸入在聲語言模型中的智能和推理差異，透過將 TTS 應用於三個基準（Elyza‑tasks‑100、M‑IFEval、JamC‑QA）的樣本，產生四個子集—Elyza、Spoken‑Elyza、M‑IFEval 和 JamC‑QA，在非商業使用下以 CC BY‑SA 4.0 授權提供 1,452 個可用音訊範例。
 * [AItuber-Persona-Voices-JA](https://huggingface.co/datasets/kizuna-intelligence/AItuber-Persona-Voices-JA) - 📥 189 / ⭐ 6 / 這份 20,800 檔案的 WAV 數據集包含 195 位日本 AItuber 人格──其中包括參考、原始、描述性和情感語句──並附帶詳細的人格與聲音元資料，準備好透過數據科學 API 進行檢索。
 * [Japanese-SFT-Qwen3.8-27B-10K](https://huggingface.co/datasets/Takenoko12345678/Japanese-SFT-Qwen3.8-27B-10K) - 📥 188 / ⭐ 4 / 一個 10,043 項日語 SFT 數據集，透過 Qwen3.8‑27B 回答用戶生成的問題（來自 llm-jp/magpie‑sft‑v1.0）以蒸餾較小模型而創建，經篩選去除自我參照或非日語內容以及個人資料，並採用 Apache 2.0 授權。
 * [hh-rlhf-12k-ja](https://huggingface.co/datasets/llm-jp/hh-rlhf-12k-ja) - 📥 184 / ⭐ 16 / 一份使用 DeepL 從 hh‑rlhf 轉譯而成的日文版人類偏好資料集，由日本的 LLM‑jp 合作專案創建。
 * [wiki40b-ja](https://huggingface.co/datasets/range3/wiki40b-ja) - 📥 180 / ⭐ 11 / 三個 Parquet 檔案，包含 Wiki40B 數據集的日語子集，由提供的 Python 腳本產生。
 * [gsm8k-ja](https://huggingface.co/datasets/ryota39/gsm8k-ja) - 📥 180 / ⭐ 2 / 日文版的 GSM‑8K 數據集，經過後處理以恢復訓練/測試分割中缺失的「#### [回答]」標記，並作為 Tinker API LLM 強化學習實驗的一部分產出。
 * [japanese-mail-bench](https://huggingface.co/datasets/pfnet/japanese-mail-bench) - 📥 180 / ⭐ 3 / Japanese‑Mail‑Bench 是一個 500 項的日本商務郵件生成基準，透過參考答案在 1–5 的自然度與適切度尺度評估 LLMs，資料以 JSONL 格式提供，其中包含情境屬性，例如寄件人/收件人關係、目的、語用行為以及互動類型。
 * [ParallelFiction-Ja_En-100k](https://huggingface.co/datasets/NilanE/ParallelFiction-Ja_En-100k) - 📥 178 / ⭐ 82 / 句對齊的日文網路小說章節與英文粉絲翻譯，用於翻譯研究；第二版新增更多章節（≈106K）、修正元資料，並在公平使用/Apache 2.0 授權下保留標題，附有撤除條款。
 * [alpaca_jp_math](https://huggingface.co/datasets/HachiML/alpaca_jp_math) - 📥 173 / ⭐ 6 / 一份使用 Stanford Alpaca 方法學及 mistralai/Mixtral‑8x22B‑Instruct‑v0.1 生成的日本合成數學資料集，透過基於提示的驗證來確保指令、輸入與輸出之間的一致性進行清理，並以 Apache 2.0 授權在 HachiML 上託管。
 * [oasst2-chat-68k-ja](https://huggingface.co/datasets/kunishou/oasst2-chat-68k-ja) - 📥 170 / ⭐ 8 / 一份以聊天格式編排的資料集，來源於 oasst2-135k-ja，適合用於多輪微調並需使用大量令牌長度（需要相當多計算資源），採用 ShareGPT 格式提供，並連結至 Hugging Face 上的 OpenAssistant/oasst2。
 * [Synthetic-JP-EN-Coding-Dataset](https://huggingface.co/datasets/llm-jp/Synthetic-JP-EN-Coding-Dataset) - 📥 165 / ⭐ 3 / 由 LLM‑jp 從 Aratako/Synthetic-JP-EN-Coding-Dataset-801k 的子集精選的日英編碼指令調整資料集，作者為 Hirokazu Kiyomaru 和 Takashi Kodama。
 * [LLM-jp-Toxicity-Dataset](https://huggingface.co/datasets/p1atdev/LLM-jp-Toxicity-Dataset) - 📥 162 / ⭐ 6 / 一個名為「LLM‑jp Toxicity Dataset」的日語毒性資料集。
 * [msmarco-ja-hard-negatives](https://huggingface.co/datasets/hotchpotch/msmarco-ja-hard-negatives) - 📥 162 / ⭐ 3 / 日語硬負樣本挖掘與 MSMARCO‑JA 數據集評估，說明正規化、過濾、BAAI/BGE 重排序器選擇、隨機抽樣、SPLADE 基於排名，以及卡方分析顯示統計上顯著的正率高於原始 mMARCO(ja)。
 * [simple-zundamon](https://huggingface.co/datasets/alfredplpl/simple-zundamon) - 📥 160 / ⭐ 16 / 一個簡易的 Zundamon 角色設定資料集—由線上來源及管理數據編輯—用於測試 character‑LLMs，提供於 zmnjp.jsonl 與 zmn.jsonl 格式，並依指定授權提供。
 * [mqa-ja](https://huggingface.co/datasets/hpprc/mqa-ja) - 📥 160 / ⭐ 6 / 一份已清理、去重的查詢–段落資料集，適用於 mqa 集合，採用 NFKC 正規化及噪音移除，其中 pos_ids 與 neg_ids 對應於集合索引，方便存取，並依原始資料集條款授權。
 * [gendec-dataset](https://huggingface.co/datasets/tarudesu/gendec-dataset) - 📥 159 / ⭐ 3 / Gendec 資料集包含 64,139 個日文姓名，分別以漢字、平假名和羅馬拼音表示，並附有生物性別標籤。資料集被劃分為 44.9K 行的訓練集、6.41 行的驗證集以及 12.8 行的測試集，僅供研究使用（已於 ISDA'23 接受）。
 * [injecagent-ja](https://huggingface.co/datasets/masahiroid/injecagent-ja) - 📥 159 / ⭐ 2 / 一份 InjecAgent 基準（v0.1.1）的日文翻譯，保留原始英文工具架構與攻擊指令，同時加入已翻譯的代理思考、使用者引導，以及增強的駭客前綴，以在 MIT 授權下測量 LLM 的韌性。
 * [wiki40b_ja](https://huggingface.co/datasets/fn-aka-mur/wiki40b_ja) - 📥 158 / ⭐ 6 / 由 Guo, Mandy、Dai, Zihang 與 Vrandečić, Denny 撰寫的 Wiki40B 數據集日本語子集重新排版。
 * [AutoMultiTurnByCalm3-22B](https://huggingface.co/datasets/kanhatakeyama/AutoMultiTurnByCalm3-22B) - 📥 158 / ⭐ 5 / 一個多輪問答資料集，使用 Calm3‑22b 自動從開放資料來源生成；初始查詢來自多樣化的資料集，其後所有互動均由 Calm 產生，並利用 TSUBAME4.0 進行計算，同時遵守 oasst2‑33k‑ja、databricks‑dolly‑15k‑ja、minnade 與 cyberagent/chatbot‑arena‑ja‑calm2‑7b‑chat‑experimental 的授權條款。
 * [paraphrase-qa](https://huggingface.co/datasets/hpprc/paraphrase-qa) - 📥 158 / ⭐ 2 / 由 LLM 生成的日語查詢與答案資料集，來源於改寫的 Wikipedia 文字，並以 CC‑BY‑SA 4.0 釋出。
 * [wrime-sentiment](https://huggingface.co/datasets/llm-book/wrime-sentiment) - 📥 157 / ⭐ 9 / 一個從日本 WRIME 語料庫衍生出的二元情感資料集，將 Avg.Readers_Sentiment > 0 的樣本標記為正面、< 0 標記為負面（可選擇去除中立），用於書籍範例程式碼中的大型語言模型示例。
 * [MGSM_ja](https://huggingface.co/datasets/sbintuitions/MGSM_ja) - 📥 157 / ⭐ 2 / 僅包含日語的 MGSM 多語言 chain‑of‑thought 基準，作為在 Hugging Face 上以 CC‑BY‑SA 4.0 發布的修訂版 SB Intuitions 模型可重現克隆版本。
 * [MangaOCR](https://huggingface.co/datasets/hal-utokyo/MangaOCR) - 📥 156 / ⭐ 2 / 一個結合 Manga109 與漫畫擬音集的漫畫 OCR 數據集，包含約 209 k 個敘事文字實例，覆蓋多元化的視覺風格與版面。
 * [amenokaku-code-instruct](https://huggingface.co/datasets/kunishou/amenokaku-code-instruct) - 📥 155 / ⭐ 17 / 一個日語指令資料集，共5,200個程式碼生成任務—1,050 用於程式碼生成、150 用於行為檢查、4,000 用於錯誤修復—增強了180個 JaxTon/Java 範例，並來自商業授權的程式設計內容，全部以明確許可證發佈。
 * [Furigana-Aozora](https://huggingface.co/datasets/Calvin-Xu/Furigana-Aozora) - 📥 155 / ⭐ 2 / 一個經過策劃的《青空文庫》日語文學語料庫版本，在驗證期間修正了 307 個不匹配項，以提升資料品質。
 * [OpenMathInstruct-1-1.8m-ja](https://huggingface.co/datasets/kunishou/OpenMathInstruct-1-1.8m-ja) - 📥 154 / ⭐ 14 / 一份包含180萬樣本的日語指令微調資料集，用於數學，該資料集自動翻譯自 OpenMathInstruct‑1 並基於 GSM8K/MATH 的問題–解答對生成，使用 Mixtral‑8x7B 產生合成解答，這些合成解答已經被驗證符合基準答案。此資料集在 NVIDIA 商業用途條款下授權（重新發布時須繼承該授權），而模型訓練則可使用 Apache 2.0。
 * [Synthetic-Japanese-Roleplay-SFW-DeepSeek-V3-0324-20k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-SFW-DeepSeek-V3-0324-20k) - 📥 153 / ⭐ 9 / 一個約20,000例的合成日語角色扮演資料集，使用 DeepSeek V3 建構，包含 10–20 回合對話，並標註類型、年齡標籤、世界/場景/用戶/助手設定與語氣，以便在 MIT 授權下輕鬆產生系統訊息。
 * [japanese-bar-exam-qa](https://huggingface.co/datasets/nguyenthanhasia/japanese-bar-exam-qa) - 📥 151 / ⭐ 9 / 一份日本法律問答資料集，包含 2,846 題二元真假題，涵蓋民法、刑法與憲法，時間範圍為 2015‑2024，並以 80/10/10 的比例分成訓練、驗證及測試集合。
 * [japanese-bar-exam-qa-v2](https://huggingface.co/datasets/nguyenthanhasia/japanese-bar-exam-qa-v2) - 📥 150 / ⭐ 5 / 日本國家司法試驗 QA 數據集 v2 包含 3,464 個二元分類的 True/False 法律問題，涵蓋 2015‑2024 年，改進了 XML 解析、前置上下文支援、備註註解，以及標準化指示，以提升日本法律資料的品質。
 * [JIC-VQA](https://huggingface.co/datasets/line-corporation/JIC-VQA) - 📥 148 / ⭐ 4 / JIC‑VQA 是一個由食物／花卉／設施／地標圖像集合構建的日本視覺語言基準，為每張樣本提供多項選擇題，每題有四個選項與標籤密切相關，所有圖像均採用 CC‑BY 或公眾領域授權。
 * [Medical-o1-Reasoning-SFT-Japanese](https://huggingface.co/datasets/ronantakizawa/Medical-o1-Reasoning-SFT-Japanese) - 📥 144 / ⭐ 3 / 使用 OpenAI Batch API 透過 GPT‑4o‑mini 所創建的 FreedomIntelligence/medical‑o1‑reasoning‑SFT 數據集（19,688 條條目）的日語翻譯，保留問題、思考鏈推理以及日語和原始英語兩種答案。
 * [Human-to-machine-Japanese-audio-call-center-conversations](https://huggingface.co/datasets/AIxBlock/Human-to-machine-Japanese-audio-call-center-conversations) - 📥 142 / ⭐ 2 / 合成日語呼叫中心音訊錄音，用於語音辨識與對話式人工智慧研究，包含各年齡、各性別的母語使用者，並附有高品質立體聲 WAV 檔。
 * [Japanese-RAG-Generator-Benchmark](https://huggingface.co/datasets/neoai-inc/Japanese-RAG-Generator-Benchmark) - 📥 142 / ⭐ 4 / 「Japanese RAG Generator Benchmark (J‑RAGBench)」供應一份多分類 QA 數據集—涵蓋 Integration、Reasoning、Logical、Table 與 Abstention—旨在評估日文 RAG 生成器，並由人力與 GPT‑4.1 建構，且以 CC BY‑SA 4.0 授權發布。
 * [AItuber-Personas-Japan](https://huggingface.co/datasets/DataPilot/AItuber-Personas-Japan) - 📥 141 / ⭐ 30 / 一個由 Kimi‑K2.5 透過 SDG‑LOOM 生成的195位日本 AI‑VTuber 人物合成資料集——每位人物都有概念表、系統提示和主題，涵蓋多樣化的類型、人格、年齡、性別表達、視覺動機及語音風格，並以 ODC‑BY 釋出。
 * [ggml-japanese-gpt2](https://huggingface.co/datasets/inu-ai/ggml-japanese-gpt2) - 📥 140 / ⭐ 5 / 執行 Windows 可執行檔 `gpt‑2.exe`，並使用已下載的 `ggml-model-japanese-gpt2-medium-f16.bin`（以及其相對應的 SentencePiece 模型）進行日語 GPT‑2 推論，請注意 `ggml-model-japanese-gpt2-xsmall` 檔案已損毀，目前無法使用。
 * [Magpie-Tanuki-8B-97k](https://huggingface.co/datasets/Aratako/Magpie-Tanuki-8B-97k) - 📥 140 / ⭐ 12 / 一個 97,269 條記錄的日語對話資料集，透過將 Magpie 的方法應用於 weblab‑GENIAC/Tanuki‑8B‑dpo‑v1.0 創建，未進行後續篩選且可能包含低品質項目。
 * [JaCWIR](https://huggingface.co/datasets/hotchpotch/JaCWIR) - 📥 138 / ⭐ 6 / JaCWIR 是一個日文休閒式 Web IR 數據集，包含 5,000 條由 ChatGPT 生成的查詢，對應於來自 Hatena Bookmark 的 50 萬網頁標題和描述，已在 HuggingFace 上發布，用於非商業評估資訊檢索任務，可使用 MAP@10 或完整規模 BM25 排名。
 * [Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k) - 📥 136 / ⭐ 5 / 一份 39.6k 合成日語角色扮演資料集（約 39,600 條 5–10 回合對話），使用 gpt‑4o‑mini 生成，包含類型、年齡標籤、世界/場景/用戶/助手設定、語氣以及 OpenAI 訊息格式，並以 CC‑BY‑NC‑SA 4.0 授權發布。
 * [GPT-4-Self-Instruct-Japanese](https://huggingface.co/datasets/CausalLM/GPT-4-Self-Instruct-Japanese) - 📥 134 / ⭐ 17 / 一份由 GPT‑4 生成的日語問答資料集，使用 Self‑Instruct 與 Azure 信用創建，僅做輕度語義相似性篩選，用於微調開源模型並持續更新。
 * [livedoor-news-corpus](https://huggingface.co/datasets/shunk031/livedoor-news-corpus) - 📥 133 / ⭐ 8 / 一個已清理、去除 HTML 的語料庫，包含約7,400 篇 Creative Commons 授權的 Livedoor 日文新聞文章，按 80/10/10 分成訓練集／驗證集／測試集，並以「署名-禁止改作」授權發佈。
 * [Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k-formatted](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-gpt-4o-mini-39.6k-formatted) - 📥 131 / ⭐ 11 / 一個日語角色扮演資料集，使用 GPT‑4o‑mini 從約 19,800 條擴增至約 39,600 條項目，並以系統提示重新格式化，採用 CC‑BY‑NC‑SA 4.0 授權，同時受到 OpenAI 使用政策的限制，禁止進行競爭性模型開發。
 * [TinyStories-Japanese](https://huggingface.co/datasets/kai271/TinyStories-Japanese) - 📥 128 / ⭐ 5 / 約3,000篇由GPT‑4o‑mini生成的日本兒童故事資料集，僅包含簡單詞彙，採用arXiv 2305.07759中所述的方法製作。
 * [Synthetic-Japanese-Roleplay-SFW-DeepSeek-R1-0528-10k](https://huggingface.co/datasets/Aratako/Synthetic-Japanese-Roleplay-SFW-DeepSeek-R1-0528-10k) - 📥 127 / ⭐ 4 / 一個約10,000筆合成日語角色扮演資料集，使用 DeepSeek‑R1‑0528 建構，每段對話（約20回合）標註類型、年齡標籤、世界/場景/用戶/助手設定、語氣，以及 OpenAI 風格訊息，採 MIT 授權發佈。
 * [MissingKeys](https://huggingface.co/datasets/RyokoExtra/MissingKeys) - 📥 126 / ⭐ 2 / 一個以日語為中心的 MissKey.io 原始資料集存檔（同時包含英文），已壓縮成 100,000 筆筆記的 JSONL 檔案，供無監督文本生成和分類任務使用。
 * [beam-ja-yomi-bench](https://huggingface.co/datasets/ayousanz/beam-ja-yomi-bench) - 📥 126 / ⭐ 2 / 一份經人工審核的日語句子與準確片假名讀音配對的精選資料集，用於評估和改進 Beam 的發音修正，涵蓋數字、單位、符號、依上下文而定的詞彙、專有名詞、醫學術語，以及緊急廣播風格文本。
 * [WAON](https://huggingface.co/datasets/llm-jp/WAON) - 📥 120 / ⭐ 8 / WAON 是一個大型且高品質的日文圖像-文字配對資料集，專為視覺語言模型設計。該資料集經過嚴格篩選、去重與品質評分，並以 Apache 2.0 授權釋出供資訊分析使用。
 * [J-ResearchCorpus](https://huggingface.co/datasets/kunishou/J-ResearchCorpus) - 📥 119 / ⭐ 32 / 一個大型（≈3900萬字元）的日語研究論文語料庫，從CC-BY-*授權的文章編譯而成——超過1,300篇會議錄與360篇期刊論文，用於預訓練、RAG及其他NLP任務，隨著新CC‑BY‑*出版物可用將持續更新。
 * [CC-news-2024-July-October-cleaned](https://huggingface.co/datasets/kajuma/CC-news-2024-July-October-cleaned) - 📥 118 / ⭐ 15 / 一份來自 Common Crawl（2024 年 7 月至 10 月）的日本新聞語料庫，已經使用 Uzushio 清理並應用了 pipeline_03a.conf 的過濾設定。
 * [Japanese-wiki-dump-sentence-dataset](https://huggingface.co/datasets/AhmedSSabir/Japanese-wiki-dump-sentence-dataset) - 📥 117 / ⭐ 7 / 一個適合訓練無監督語義相似度模型的 5 百萬句日語資料集（5,121,625 個乾淨完整句子，帶有上下文）
 * [japanese-image-classification-evaluation-dataset](https://huggingface.co/datasets/recruit-jp/japanese-image-classification-evaluation-dataset) - 📥 117 / ⭐ 10 / Recruit Co., Ltd. 提供的日本圖像分類資料集，包含四個專屬於日本的任務（jafood101、jaflower30、jafacility20、jalandmark10），採用 CC‑BY‑4.0 授權。
 * [japanese-stackexchange](https://huggingface.co/datasets/p1atdev/japanese-stackexchange) - 📥 115 / ⭐ 3 / 一個由日本 Stackexchange 轉存檔衍生的日語 QA 資料集，已清理成問題與答案配對（包含接受和最高分的答案），以 Markdown 格式提供，並可透過 Hugging Face `datasets` library 於 CC‑BY‑SA 4.0 授權下存取。
 * [Synthetic-JP-10-Turns-Roleplay-Dialogues-Nemotron-4-1k](https://huggingface.co/datasets/Aratako/Synthetic-JP-10-Turns-Roleplay-Dialogues-Nemotron-4-1k) - 📥 113 / ⭐ 3 / 一個合成的日語角色扮演對話資料集，約 1,000 條 10 回合的對話，由 NVIDIA 的 Nemotron‑4（透過 DeepInfra）使用 Magpie 在現有指令集上生成，並注意潛在低品質記錄及長互動被截斷的傾向。
 * [extraction-wiki-ja](https://huggingface.co/datasets/llm-jp/extraction-wiki-ja) - 📥 113 / ⭐ 5 / LLM‑jp 的指令微調日語對話資料集，使用 Qwen/Qwen2.5‑32B‑Instruct 篩選，來源為精選的維基百科子集，以兩回合或四回合的指令–回應配對格式呈現。
 * [ChouBun](https://huggingface.co/datasets/SakanaAI/ChouBun) - 📥 112 / ⭐ 10 / ChouBun 是一個日語長文本基準，針對 LLM 設計，包含兩種任務類型——抽取式 QA（wiki_qa、edinet_qa）和摘要式 summarization（corp_sec_qa、corp_sec_sum），其資料來源為 Wikipedia 文章、EDINET 安全報告與公司文件，採用標準化的 THUDM/LongBench 格式，支援最高 32768 個 token 的上下文。
 * [Synthetic-JP-Conversations-Magpie-Nemotron-4-10k](https://huggingface.co/datasets/Aratako/Synthetic-JP-Conversations-Magpie-Nemotron-4-10k) - 📥 111 / ⭐ 11 / 一個約 10,000 項日文指令調整資料集，透過將 Magpie 的方法應用於 nvidia/Nemotron-4-340B-Instruct 所創建，使用 DeepInfra 構建並與程式碼一起發佈——請注意未進行後續篩選，因此可能存在一些低品質紀錄。
 * [japan-law](https://huggingface.co/datasets/y2lan/japan-law) - 📥 110 / ⭐ 23 / 一份日本電子政府資料集，編目每條法律的號碼、標題、ID、制定日期及全文，並於 2023 年 8 月 1 日前僅保留最新有效版本以去除重複項目。
 * [japanese-anime-speech-v2-split](https://huggingface.co/datasets/hhim8826/japanese-anime-speech-v2-split) - 📥 108 / ⭐ 6 / 從 joujiboi 的日語動畫演說 v2 數據集提取的數據分割。
 * [bluemoon-fandom-1-1-rp-jp-translated](https://huggingface.co/datasets/joujiboi/bluemoon-fandom-1-1-rp-jp-translated) - 📥 107 / ⭐ 3 / 由 OpenRouter 的 command‑r‑08‑2024 產生的日本語翻譯子集，屬於 Squish42/bluemoon‑fandom‑1‑1‑rp‑cleaned（467 個對話 / 8372 條訊息），旨在快速、無審查、高品質地完成翻譯，同時管理 API 成本與 VRAM 使用。
 * [Synthetic-JP-Roleplay-Instruction-Nemotron-4-1k](https://huggingface.co/datasets/Aratako/Synthetic-JP-Roleplay-Instruction-Nemotron-4-1k) - 📥 106 / ⭐ 6 / 約1,000筆的日語角色扮演指令資料集，使用 Synthetic-JP-Roleplay-Instruction-Nemotron-4 Magpie 方法應用於 nvidia/Nemotron-4-340B-Instruct，並透過 DeepInfra 建立；未進行後續篩選，可能包含低品質項目。
 * [japanese-qa-reasoning-100k](https://huggingface.co/datasets/hotchpotch/japanese-qa-reasoning-100k) - 📥 105 / ⭐ 3 / 一個日本語文本問題、答案與推理的資料集，從 fineweb2-edu-japanese 使用 DeepSeek-R1 生成，包括問題–文本對、關鍵字–文本對，以及 ODC-BY 授權的測試集。
 * [Tengentoppa-sft-v1.0](https://huggingface.co/datasets/DeL-TaiseiOzaki/Tengentoppa-sft-v1.0) - 📥 104 / ⭐ 21 / 一個大型、JSON 格式的日語指令遵循資料集，融合了 16 個不同來源的語料庫（包括 Alpaca、Chatbot Arena、WikiHow、Open Assistant 和 RLHF 資料集），用於監督微調；轉換腳本則發佈在單獨的 GitHub 倉庫中。
 * [tanaka-corpus](https://huggingface.co/datasets/hpprc/tanaka-corpus) - 📥 103 / ⭐ 10 / 將田中語料庫預處理為 HF Datasets 格式，方法是下載並解壓原始數據，用 regex 解析條目，然後從提取的列表創建一個 Dataset。
 * [Synthetic-JP-EN-Translation-Dataset-Magpie-Nemotron-4-20k](https://huggingface.co/datasets/Aratako/Synthetic-JP-EN-Translation-Dataset-Magpie-Nemotron-4-20k) - 📥 103 / ⭐ 6 / 一個包含 20,000 項的日英翻譯資料集，透過在 NVIDIA/Nemotron‑4‑340B‑Instruct 上應用 Magpie 的方法並使用 DeepInfra 建立；生成程式碼已釋出，且警告部分低品質記錄可能仍然存在。
 * [bipia-attacks-ja](https://huggingface.co/datasets/masahiroid/bipia-attacks-ja) - 📥 102 / ⭐ 2 / 一個日文翻譯的 BIPIA 注入攻擊資料集，針對大型語言模型提供 29 個文本攻擊與 20 個程式碼攻擊類別（共 250 種），包含訓練/測試分割，以及為 10 個類別新增本地日文變體（50 次攻擊），全部由原始 MIT/Microsoft 腳本構建。
 * [wikipedia-ja-20230101](https://huggingface.co/datasets/range3/wikipedia-ja-20230101) - 📥 101 / ⭐ 5 / 日本語Wikipedia資料，來源於 2023 年 1 月 1 日，以 Parquet 檔案形式儲存，並使用 Python 腳本產生。
 * [guanaco_ja](https://huggingface.co/datasets/fn-aka-mur/guanaco_ja) - 📥 100 / ⭐ 6 / Guanaco 數據集的日語子集，與 inu‑ai/alpaca‑guanaco‑japanese‑gpt‑1b 相當。
 * [oasst2-135k-ja](https://huggingface.co/datasets/kunishou/oasst2-135k-ja) - 📥 93 / ⭐ 13 / 日文翻譯版的 OpenAssistant oasst2 數據集，作為 68k 範例集合（oasst2-chat-68k-ja）發布，包含將 Instruction/Output 對轉換成聊天格式的程式碼，以及關於微調使用的說明。
 * [ApolloCorpus-ja](https://huggingface.co/datasets/kunishou/ApolloCorpus-ja) - 📥 92 / ⭐ 4 / 日語自動翻譯的 525k 項 ApolloCorpus 醫療資料集，提供經品質篩選的指令調校集合，可用於醫療 LLM（請注意可能存在翻譯錯誤）。
 * [en-ja-align](https://huggingface.co/datasets/hpprc/en-ja-align) - 📥 44 / ⭐ 3 / 提供下載、解析與預處理英日平行語料庫的腳本，同時遵守限制性授權並避免重新散布資料。
