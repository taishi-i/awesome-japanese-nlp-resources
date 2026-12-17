# awesome-japanese-nlp-resources

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/taishi-i/awesome-japanese-nlp-resources)
[![RRs](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/taishi-i/awesome-japanese-nlp-resources/pulls)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![CC0](http://i.creativecommons.org/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)

<a href="https://trendshift.io/repositories/112745?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-112745" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/112745/weekly" alt="taishi-i%2Fawesome-japanese-nlp-resources | Trendshift" width="250" height="55"/></a>

A curated list of multilingual libraries, models, and datasets that are not Japanese-specific but also support Japanese
This page lists multilingual libraries, models and datasets that provide concrete Japanese features, such as Japanese language detection, Japanese tokenizers and analyzers, Japanese speech and OCR models, and Japanese splits of datasets. Currently, it includes 176 repositories.

_Updated on Dec 18, 2026_

[English](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/multilingual.en.md) | [日本語 (Japanese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/multilingual.ja.md) | [繁體中文 (Chinese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/multilingual.zh-hant.md) | [简体中文 (Chinese) ](https://github.com/taishi-i/awesome-japanese-nlp-resources/blob/main/docs/multilingual.zh-hans.md)

## Contents
 * [NLP pipelines](#nlp-pipelines)
 * [Tokenization and segmentation](#tokenization-and-segmentation)
 * [Language identification](#language-identification)
 * [Machine translation](#machine-translation)
 * [Speech recognition](#speech-recognition)
 * [Speech synthesis](#speech-synthesis)
 * [OCR and document AI](#ocr-and-document-ai)
 * [Embeddings and retrieval](#embeddings-and-retrieval)
 * [Full-text search](#full-text-search)
 * [Text normalization and phonetics](#text-normalization-and-phonetics)
 * [Evaluation and datasets](#evaluation-and-datasets)
 * [Text processing utilities](#text-processing-utilities)

## NLP pipelines
General-purpose multilingual NLP frameworks that ship Japanese models or tokenizers

 * [spaCy](https://github.com/explosion/spaCy) - 💫 Industrial-strength Natural Language Processing (NLP) in Python.
 * [stanza](https://github.com/stanfordnlp/stanza) - Stanford NLP Python library for tokenization, sentence segmentation, NER, and parsing of many human languages.
 * [HanLP](https://github.com/hankcs/HanLP) - Natural Language Processing for the next decade. Tokenization, Part-of-Speech Tagging, Named Entity Recognition, Syntactic & Semantic Dependency Parsing, Document Classification.
 * [trankit](https://github.com/nlp-uoregon/trankit) - Trankit is a Light-Weight Transformer-based Python Toolkit for Multilingual Natural Language Processing.
 * [udpipe](https://github.com/ufal/udpipe) - UDPipe: Trainable pipeline for tokenizing, tagging, lemmatizing and parsing Universal Treebanks and other CoNLL-U files.
 * [spark-nlp](https://github.com/JohnSnowLabs/spark-nlp) - State of the Art Natural Language Processing.
 * [openmed](https://github.com/maziyarpanahi/openmed) - Local-first healthcare AI: clinical NER & HIPAA PII de-identification that runs 100% on-device. 2,200+ medical models, 21 languages, Apple MLX + Python, no cloud, no patient data leaving your network. Apache-2.0.
 * [transformers](https://github.com/huggingface/transformers) - 🤗 Transformers: the model-definition framework for state-of-the-art machine learning models in text, vision, audio, and multimodal models, for both inference and training.
 * [nltk](https://github.com/nltk/nltk) - NLTK Source.
 * [natural](https://github.com/NaturalNode/natural) - general natural language facilities for node


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [spaCy](https://github.com/explosion/spaCy) | [![Downloads](https://static.pepy.tech/badge/spacy/week)](https://pepy.tech/project/spacy) | [![Downloads](https://static.pepy.tech/badge/spacy)](https://pepy.tech/project/spacy) | ⭐ 34k | 🟢 december|
| 🔗 [stanza](https://github.com/stanfordnlp/stanza) | [![Downloads](https://static.pepy.tech/badge/stanza/week)](https://pepy.tech/project/stanza) | [![Downloads](https://static.pepy.tech/badge/stanza)](https://pepy.tech/project/stanza) | ⭐ 7.9k | 🟢 november|
| 🔗 [HanLP](https://github.com/hankcs/HanLP) | [![Downloads](https://static.pepy.tech/badge/hanlp/week)](https://pepy.tech/project/hanlp) | [![Downloads](https://static.pepy.tech/badge/hanlp)](https://pepy.tech/project/hanlp) | ⭐ 37k | 🟢 november|
| 🔗 [trankit](https://github.com/nlp-uoregon/trankit) | [![Downloads](https://static.pepy.tech/badge/trankit/week)](https://pepy.tech/project/trankit) | [![Downloads](https://static.pepy.tech/badge/trankit)](https://pepy.tech/project/trankit) | ⭐ 796 | 🔴 july 2025|
| 🔗 [udpipe](https://github.com/ufal/udpipe) | [![Downloads](https://static.pepy.tech/badge/ufal.udpipe/week)](https://pepy.tech/project/ufal.udpipe) | [![Downloads](https://static.pepy.tech/badge/ufal.udpipe)](https://pepy.tech/project/ufal.udpipe) | ⭐ 426 | 🟡 june|
| 🔗 [spark-nlp](https://github.com/JohnSnowLabs/spark-nlp) | [![Downloads](https://static.pepy.tech/badge/spark-nlp/week)](https://pepy.tech/project/spark-nlp) | [![Downloads](https://static.pepy.tech/badge/spark-nlp)](https://pepy.tech/project/spark-nlp) | ⭐ 4.2k | 🟢 december|
| 🔗 [openmed](https://github.com/maziyarpanahi/openmed) | [![Downloads](https://static.pepy.tech/badge/openmed/week)](https://pepy.tech/project/openmed) | [![Downloads](https://static.pepy.tech/badge/openmed)](https://pepy.tech/project/openmed) | ⭐ 6.3k | 🟢 last monday|
| 🔗 [transformers](https://github.com/huggingface/transformers) | [![Downloads](https://static.pepy.tech/badge/transformers/week)](https://pepy.tech/project/transformers) | [![Downloads](https://static.pepy.tech/badge/transformers)](https://pepy.tech/project/transformers) | ⭐ 170k | 🟢 yesterday|
| 🔗 [nltk](https://github.com/nltk/nltk) | [![Downloads](https://static.pepy.tech/badge/nltk/week)](https://pepy.tech/project/nltk) | [![Downloads](https://static.pepy.tech/badge/nltk)](https://pepy.tech/project/nltk) | ⭐ 15k | 🟢 december|
| 🔗 [natural](https://github.com/NaturalNode/natural) | ![npm](https://img.shields.io/npm/dw/natural) | ![npm](https://img.shields.io/npm/dt/natural) | ⭐ 11k | 🟢 october|


## Tokenization and segmentation
Subword, word and sentence boundary handling that works on Japanese text

 * [sentencepiece](https://github.com/google/sentencepiece) - Unsupervised text tokenizer for Neural Network-based text generation.
 * [icu](https://github.com/unicode-org/icu) - The home of the ICU project source code.
 * [wtpsplit](https://github.com/segment-any-text/wtpsplit) - Toolkit to segment text into sentences or other semantic units in a robust, efficient and adaptable way.
 * [charabia](https://github.com/meilisearch/charabia) - Library used by Meilisearch to tokenize queries and documents.
 * [gse](https://github.com/go-ego/gse) - Go efficient multilingual NLP and text segmentation; support English, Chinese, Japanese and others.
 * [pySBD](https://github.com/nipunsadvilkar/pySBD) - 🐍💯pySBD (Python Sentence Boundary Disambiguation) is a rule-based sentence boundary detection that works out-of-the-box.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [sentencepiece](https://github.com/google/sentencepiece) | [![Downloads](https://static.pepy.tech/badge/sentencepiece/week)](https://pepy.tech/project/sentencepiece) | [![Downloads](https://static.pepy.tech/badge/sentencepiece)](https://pepy.tech/project/sentencepiece) | ⭐ 12k | 🟢 last tuesday|
| 🔗 [icu](https://github.com/unicode-org/icu) | - | - | ⭐ 3.7k | 🟢 last wednesday|
| 🔗 [wtpsplit](https://github.com/segment-any-text/wtpsplit) | [![Downloads](https://static.pepy.tech/badge/wtpsplit/week)](https://pepy.tech/project/wtpsplit) | [![Downloads](https://static.pepy.tech/badge/wtpsplit)](https://pepy.tech/project/wtpsplit) | ⭐ 1.4k | 🟢 november|
| 🔗 [charabia](https://github.com/meilisearch/charabia) | - | ![Crates.io](https://img.shields.io/crates/d/charabia) | ⭐ 359 | 🟡 august|
| 🔗 [gse](https://github.com/go-ego/gse) | - | - | ⭐ 2.9k | 🟢 december|
| 🔗 [pySBD](https://github.com/nipunsadvilkar/pySBD) | [![Downloads](https://static.pepy.tech/badge/pysbd/week)](https://pepy.tech/project/pysbd) | [![Downloads](https://static.pepy.tech/badge/pysbd)](https://pepy.tech/project/pysbd) | ⭐ 943 | 🔴 february 2021|


## Language identification
Detecting which language a text is written in, with Japanese among the supported labels

 * [fastText](https://github.com/facebookresearch/fastText) - Library for fast text representation and classification.
 * [lingua-py](https://github.com/pemistahl/lingua-py) - The most accurate natural language detection library for Python, suitable for short text and mixed-language text.
 * [lingua](https://github.com/pemistahl/lingua) - The most accurate natural language detection library for Java and the JVM, suitable for long and short text alike.
 * [lingua-rs](https://github.com/pemistahl/lingua-rs) - The most accurate natural language detection library for Rust, suitable for short text and mixed-language text.
 * [lingua-go](https://github.com/pemistahl/lingua-go) - The most accurate natural language detection library for Go, suitable for short text and mixed-language text.
 * [langdetect](https://github.com/Mimino666/langdetect) - Port of Google's language-detection library to Python.
 * [GlotLID](https://github.com/cisnlp/GlotLID) - [EMNLP 2023] 💬 Language Identification with Support for More Than 2000 Labels.
 * [whatlang-rs](https://github.com/greyblake/whatlang-rs) - Natural language detection library for Rust. Try demo online: https://whatlang.org/.
 * [franc](https://github.com/wooorm/franc) - Natural language detection.
 * [whichlang](https://github.com/quickwit-oss/whichlang) - A blazingly fast and lightweight language detection library for Rust.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [fastText](https://github.com/facebookresearch/fastText) | [![Downloads](https://static.pepy.tech/badge/fasttext/week)](https://pepy.tech/project/fasttext) | [![Downloads](https://static.pepy.tech/badge/fasttext)](https://pepy.tech/project/fasttext) | ⭐ 26k | 🔴 march 2024|
| 🔗 [lingua-py](https://github.com/pemistahl/lingua-py) | [![Downloads](https://static.pepy.tech/badge/lingua-language-detector/week)](https://pepy.tech/project/lingua-language-detector) | [![Downloads](https://static.pepy.tech/badge/lingua-language-detector)](https://pepy.tech/project/lingua-language-detector) | ⭐ 1.8k | 🟡 march|
| 🔗 [lingua](https://github.com/pemistahl/lingua) | - | - | ⭐ 833 | 🔴 december 2024|
| 🔗 [lingua-rs](https://github.com/pemistahl/lingua-rs) | - | ![Crates.io](https://img.shields.io/crates/d/lingua) | ⭐ 1.2k | 🟢 november|
| 🔗 [lingua-go](https://github.com/pemistahl/lingua-go) | - | - | ⭐ 1.4k | 🔴 december 2024|
| 🔗 [langdetect](https://github.com/Mimino666/langdetect) | [![Downloads](https://static.pepy.tech/badge/langdetect/week)](https://pepy.tech/project/langdetect) | [![Downloads](https://static.pepy.tech/badge/langdetect)](https://pepy.tech/project/langdetect) | ⭐ 1.9k | 🔴 march 2025|
| 🔗 [GlotLID](https://github.com/cisnlp/GlotLID) | - | - | ⭐ 228 | 🟢 last wednesday|
| 🔗 [whatlang-rs](https://github.com/greyblake/whatlang-rs) | - | ![Crates.io](https://img.shields.io/crates/d/whatlang) | ⭐ 1.1k | 🔴 december 2025|
| 🔗 [franc](https://github.com/wooorm/franc) | ![npm](https://img.shields.io/npm/dw/franc) | ![npm](https://img.shields.io/npm/dt/franc) | ⭐ 4.4k | 🔴 march 2024|
| 🔗 [whichlang](https://github.com/quickwit-oss/whichlang) | - | ![Crates.io](https://img.shields.io/crates/d/whichlang) | ⭐ 465 | 🟡 march|


## Machine translation
Translation models, engines and services with Japanese language pairs

 * [seamless_communication](https://github.com/facebookresearch/seamless_communication) - Foundational Models for State-of-the-Art Speech and Text Translation.
 * [argos-translate](https://github.com/argosopentech/argos-translate) - Open-source offline translation library written in Python.
 * [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) - Free and Open Source Machine Translation API. Self-hosted, offline capable and easy to setup.
 * [Opus-MT](https://github.com/Helsinki-NLP/Opus-MT) - Open neural machine translation models and web services.
 * [Seed-X-7B](https://github.com/ByteDance-Seed/Seed-X-7B) - Seed-X, a powerful series of open-source multilingual translation language models, including an instruction model, a reinforcement learning model, and a reward model, within 7 billion parameters.
 * [Hy-MT2](https://github.com/Tencent-Hunyuan/Hy-MT2) - Hy-MT2 is a family of "fast-thinking" multilingual translation models designed for complex real-world scenarios, in three sizes: 1.8B, 7B, and 30B-A3B.
 * [Hy-MT](https://github.com/Tencent-Hunyuan/Hy-MT) - Hunyuan Translation Model Version 1.5, including a 1.8B translation model (HY-MT1.5-1.8B) and a 7B translation model (HY-MT1.5-7B).
 * [gemmax](https://github.com/xiaomi-research/gemmax) - Gemma-based Multilingual Machine Translation Models.
 * [ALMA](https://github.com/fe1ixxu/ALMA) - State-of-the-art LLM-based translation models.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [seamless_communication](https://github.com/facebookresearch/seamless_communication) | - | - | ⭐ 12k | 🟢 december|
| 🔗 [argos-translate](https://github.com/argosopentech/argos-translate) | [![Downloads](https://static.pepy.tech/badge/argostranslate/week)](https://pepy.tech/project/argostranslate) | [![Downloads](https://static.pepy.tech/badge/argostranslate)](https://pepy.tech/project/argostranslate) | ⭐ 6.7k | 🟢 november|
| 🔗 [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) | [![Downloads](https://static.pepy.tech/badge/libretranslate/week)](https://pepy.tech/project/libretranslate) | [![Downloads](https://static.pepy.tech/badge/libretranslate)](https://pepy.tech/project/libretranslate) | ⭐ 18k | 🟢 last monday|
| 🔗 [Opus-MT](https://github.com/Helsinki-NLP/Opus-MT) | - | - | ⭐ 885 | 🟡 february|
| 🔗 [Seed-X-7B](https://github.com/ByteDance-Seed/Seed-X-7B) | - | - | ⭐ 171 | 🔴 august 2025|
| 🔗 [Hy-MT2](https://github.com/Tencent-Hunyuan/Hy-MT2) | - | - | ⭐ 1.9k | 🟢 december|
| 🔗 [Hy-MT](https://github.com/Tencent-Hunyuan/Hy-MT) | - | - | ⭐ 853 | 🟡 june|
| 🔗 [gemmax](https://github.com/xiaomi-research/gemmax) | - | - | ⭐ 96 | 🟡 august|
| 🔗 [ALMA](https://github.com/fe1ixxu/ALMA) | - | - | ⭐ 598 | 🔴 april 2025|


## Speech recognition
Multilingual ASR models, toolkits and aligners with Japanese coverage

 * [whisper](https://github.com/openai/whisper) - Robust Speech Recognition via Large-Scale Weak Supervision.
 * [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Port of OpenAI's Whisper model in C/C++.
 * [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Faster Whisper transcription with CTranslate2.
 * [whisper-ctranslate2](https://github.com/Softcatala/whisper-ctranslate2) - OpenAI Whisper-compatible CLI for local multilingual transcription, including Japanese, with batched inference and live microphone input.
 * [whisperX](https://github.com/m-bain/whisperX) - WhisperX: Automatic Speech Recognition with Word-level Timestamps (& Diarization)
 * [argmax-oss-swift](https://github.com/argmaxinc/argmax-oss-swift) - On-device Speech AI for Apple Silicon.
 * [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) - Qwen3-ASR is an open-source series of ASR models developed by the Qwen team at Alibaba Cloud, supporting stable multilingual speech/music/song recognition, language detection and timestamp prediction.
 * [SenseVoice](https://github.com/QwenAudio/SenseVoice) - Open-source SenseVoiceSmall model for Mandarin, Cantonese, English, Japanese, and Korean ASR, language ID, emotion recognition, and audio event detection.
 * [FunASR](https://github.com/modelscope/FunASR) - Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.
 * [omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr) - Omnilingual ASR Open-Source Multilingual SpeechRecognition for 1600+ Languages.
 * [moonshine](https://github.com/moonshine-ai/moonshine) - Very low latency speech to text, intent recognition, and text to speech, for building voice agents and interfaces.
 * [Dolphin](https://github.com/DataoceanAI/Dolphin) - Dolphin is a multilingual, multitask ASR model jointly trained by DataoceanAI and Tsinghua University.
 * [NeMo Speech](https://github.com/NVIDIA-NeMo/Speech) - A scalable generative AI framework built for researchers and developers working on Large Language Models, Multimodal, and Speech AI (Automatic Speech Recognition and Text-to-Speech)
 * [espnet](https://github.com/espnet/espnet) - End-to-End Speech Processing Toolkit.
 * [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - Speech-to-text, text-to-speech, speaker diarization, speech enhancement, source separation, and VAD using next-gen Kaldi with onnxruntime without Internet connection. Support embedded systems, Android, iOS, HarmonyOS, Raspberry Pi, RISC-V, RK NPU, Axera NPU, Ascend NPU, x86_64 servers, websocket server/client, support 12 programming languages.
 * [icefall](https://github.com/k2-fsa/icefall) - The icefall project contains speech-related recipes for various datasets using k2-fsa and lhotse.
 * [vosk-api](https://github.com/alphacep/vosk-api) - Offline speech recognition API for Android, iOS, Raspberry Pi and servers with Python, Java, C# and Node.
 * [Montreal-Forced-Aligner](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) - Command line utility for forced alignment using Kaldi.
 * [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) - Fun-ASR speech recognition models, with native Hugging Face Transformers support for Fun-ASR-Nano and separate FunASR, vLLM and llama.cpp deployment paths.
 * [FluidAudio](https://github.com/FluidInference/FluidAudio) - Frontier CoreML audio models in your apps — text-to-speech, speech-to-text, voice activity detection, and speaker diarization. In Swift, powered by SOTA open source.
 * [CrispASR](https://github.com/CrispStrobe/CrispASR) - C++ ggml runtime hub for multilingual ASR and TTS models: Cohere Transcribe, Parakeet TDT, Voxtral, Canary 1B v2, etc, plus universal forced alignment, and more.
 * [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) - ggml speech-to-text inference for 16+ model families.
 * [kaldi](https://github.com/kaldi-asr/kaldi) - kaldi-asr/kaldi is the official location of the Kaldi project.
 * [julius](https://github.com/julius-speech/julius) - Open-Source Large Vocabulary Continuous Speech Recognition Engine.
 * [smart-turn](https://github.com/pipecat-ai/smart-turn) - An open source, community-driven, native audio turn detection model.
 * [VibeVoice](https://github.com/microsoft/VibeVoice) - Open-Source Frontier Voice AI
 * [granite-speech-models](https://github.com/ibm-granite/granite-speech-models) - IBM Granite speech models for multilingual speech recognition and speech translation.
 * [bournemouth-forced-aligner](https://github.com/speech-industry/bournemouth-forced-aligner) - Extract phoneme-level timestamps from speech audio.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [whisper](https://github.com/openai/whisper) | [![Downloads](https://static.pepy.tech/badge/openai-whisper/week)](https://pepy.tech/project/openai-whisper) | [![Downloads](https://static.pepy.tech/badge/openai-whisper)](https://pepy.tech/project/openai-whisper) | ⭐ 115k | 🟡 august|
| 🔗 [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | - | - | ⭐ 56k | 🟢 december|
| 🔗 [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | [![Downloads](https://static.pepy.tech/badge/faster-whisper/week)](https://pepy.tech/project/faster-whisper) | [![Downloads](https://static.pepy.tech/badge/faster-whisper)](https://pepy.tech/project/faster-whisper) | ⭐ 28k | 🟢 november|
| 🔗 [whisper-ctranslate2](https://github.com/Softcatala/whisper-ctranslate2) | [![Downloads](https://static.pepy.tech/badge/whisper-ctranslate2/week)](https://pepy.tech/project/whisper-ctranslate2) | [![Downloads](https://static.pepy.tech/badge/whisper-ctranslate2)](https://pepy.tech/project/whisper-ctranslate2) | ⭐ 1.4k | 🟢 november|
| 🔗 [whisperX](https://github.com/m-bain/whisperX) | [![Downloads](https://static.pepy.tech/badge/whisperx/week)](https://pepy.tech/project/whisperx) | [![Downloads](https://static.pepy.tech/badge/whisperx)](https://pepy.tech/project/whisperx) | ⭐ 27k | 🟢 november|
| 🔗 [argmax-oss-swift](https://github.com/argmaxinc/argmax-oss-swift) | - | - | ⭐ 6.5k | 🟢 last monday|
| 🔗 [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | [![Downloads](https://static.pepy.tech/badge/qwen-asr/week)](https://pepy.tech/project/qwen-asr) | [![Downloads](https://static.pepy.tech/badge/qwen-asr)](https://pepy.tech/project/qwen-asr) | ⭐ 4k | 🟡 june|
| 🔗 [SenseVoice](https://github.com/QwenAudio/SenseVoice) | - | - | ⭐ 9.9k | 🟢 last wednesday|
| 🔗 [FunASR](https://github.com/modelscope/FunASR) | [![Downloads](https://static.pepy.tech/badge/funasr/week)](https://pepy.tech/project/funasr) | [![Downloads](https://static.pepy.tech/badge/funasr)](https://pepy.tech/project/funasr) | ⭐ 21k | 🟢 last wednesday|
| 🔗 [omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr) | [![Downloads](https://static.pepy.tech/badge/omnilingual-asr/week)](https://pepy.tech/project/omnilingual-asr) | [![Downloads](https://static.pepy.tech/badge/omnilingual-asr)](https://pepy.tech/project/omnilingual-asr) | ⭐ 3k | 🔴 december 2025|
| 🔗 [moonshine](https://github.com/moonshine-ai/moonshine) | [![Downloads](https://static.pepy.tech/badge/moonshine-voice/week)](https://pepy.tech/project/moonshine-voice) | [![Downloads](https://static.pepy.tech/badge/moonshine-voice)](https://pepy.tech/project/moonshine-voice) | ⭐ 12k | 🟢 november|
| 🔗 [Dolphin](https://github.com/DataoceanAI/Dolphin) | [![Downloads](https://static.pepy.tech/badge/dataoceanai-dolphin/week)](https://pepy.tech/project/dataoceanai-dolphin) | [![Downloads](https://static.pepy.tech/badge/dataoceanai-dolphin)](https://pepy.tech/project/dataoceanai-dolphin) | ⭐ 801 | 🟡 may|
| 🔗 [NeMo Speech](https://github.com/NVIDIA-NeMo/Speech) | [![Downloads](https://static.pepy.tech/badge/nemo-toolkit/week)](https://pepy.tech/project/nemo-toolkit) | [![Downloads](https://static.pepy.tech/badge/nemo-toolkit)](https://pepy.tech/project/nemo-toolkit) | ⭐ 19k | 🟢 yesterday|
| 🔗 [espnet](https://github.com/espnet/espnet) | [![Downloads](https://static.pepy.tech/badge/espnet/week)](https://pepy.tech/project/espnet) | [![Downloads](https://static.pepy.tech/badge/espnet)](https://pepy.tech/project/espnet) | ⭐ 10k | 🟢 yesterday|
| 🔗 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | [![Downloads](https://static.pepy.tech/badge/sherpa-onnx/week)](https://pepy.tech/project/sherpa-onnx) | [![Downloads](https://static.pepy.tech/badge/sherpa-onnx)](https://pepy.tech/project/sherpa-onnx) | ⭐ 17k | 🟢 yesterday|
| 🔗 [icefall](https://github.com/k2-fsa/icefall) | - | - | ⭐ 1.5k | 🟢 yesterday|
| 🔗 [vosk-api](https://github.com/alphacep/vosk-api) | [![Downloads](https://static.pepy.tech/badge/vosk/week)](https://pepy.tech/project/vosk) | [![Downloads](https://static.pepy.tech/badge/vosk)](https://pepy.tech/project/vosk) | ⭐ 15k | 🟢 last tuesday|
| 🔗 [Montreal-Forced-Aligner](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) | [![Downloads](https://static.pepy.tech/badge/montreal-forced-aligner/week)](https://pepy.tech/project/montreal-forced-aligner) | [![Downloads](https://static.pepy.tech/badge/montreal-forced-aligner)](https://pepy.tech/project/montreal-forced-aligner) | ⭐ 1.9k | 🟢 december|
| 🔗 [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) | - | - | ⭐ 1.6k | 🟢 last wednesday|
| 🔗 [FluidAudio](https://github.com/FluidInference/FluidAudio) | - | - | ⭐ 3.4k | 🟢 last saturday|
| 🔗 [CrispASR](https://github.com/CrispStrobe/CrispASR) | - | - | ⭐ 880 | 🟢 last wednesday|
| 🔗 [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) | - | - | ⭐ 2.3k | 🟢 december|
| 🔗 [kaldi](https://github.com/kaldi-asr/kaldi) | - | - | ⭐ 16k | 🔴 september 2025|
| 🔗 [julius](https://github.com/julius-speech/julius) | - | - | ⭐ 1.9k | 🔴 june 2025|
| 🔗 [smart-turn](https://github.com/pipecat-ai/smart-turn) | - | - | ⭐ 1.7k | 🟢 november|
| 🔗 [VibeVoice](https://github.com/microsoft/VibeVoice) | [![Downloads](https://static.pepy.tech/badge/vibevoice/week)](https://pepy.tech/project/vibevoice) | [![Downloads](https://static.pepy.tech/badge/vibevoice)](https://pepy.tech/project/vibevoice) | ⭐ 58k | 🟢 october|
| 🔗 [granite-speech-models](https://github.com/ibm-granite/granite-speech-models) | - | - | ⭐ 55 | 🟢 december|
| 🔗 [bournemouth-forced-aligner](https://github.com/speech-industry/bournemouth-forced-aligner) | [![Downloads](https://static.pepy.tech/badge/bournemouth-forced-aligner/week)](https://pepy.tech/project/bournemouth-forced-aligner) | [![Downloads](https://static.pepy.tech/badge/bournemouth-forced-aligner)](https://pepy.tech/project/bournemouth-forced-aligner) | ⭐ 175 | 🟢 last wednesday|


## Speech synthesis
Multilingual text-to-speech and voice cloning systems that can speak Japanese

 * [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) - Qwen3-TTS is an open-source series of TTS models developed by the Qwen team at Alibaba Cloud, supporting stable, expressive, and streaming speech generation, free-form voice design, and vivid voice cloning.
 * [CosyVoice](https://github.com/QwenAudio/CosyVoice) - Multi-lingual large voice generation model, providing inference, training and deployment full-stack ability.
 * [fish-speech](https://github.com/fishaudio/fish-speech) - SOTA Open Source TTS.
 * [chatterbox](https://github.com/resemble-ai/chatterbox) - SoTA open-source TTS.
 * [coqui-ai-TTS](https://github.com/idiap/coqui-ai-TTS) - 🐸💬 - a deep learning toolkit for Text-to-Speech, battle-tested in research and production.
 * [MeloTTS](https://github.com/myshell-ai/MeloTTS) - High-quality multi-lingual text-to-speech library by MyShell.ai. Support English, Spanish, French, Chinese, Japanese and Korean.
 * [OpenVoice](https://github.com/myshell-ai/OpenVoice) - Instant voice cloning by MIT and MyShell. Audio foundation model.
 * [kokoro](https://github.com/hexgrad/kokoro) - https://hf.co/hexgrad/Kokoro-82M.
 * [bark](https://github.com/suno-ai/bark) - 🔊 Text-Prompted Generative Audio Model.
 * [Zonos](https://github.com/Zyphra/Zonos) - Zonos-v0.1 is a leading open-weight text-to-speech model trained on more than 200k hours of varied multilingual speech, delivering expressiveness and quality on par with—or even surpassing—top TTS providers.
 * [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) - 1 min voice data can also be used to train a good TTS model! (few shot voice cloning)
 * [Amphion](https://github.com/open-mmlab/Amphion) - Amphion (/æmˈfaɪən/) is a toolkit for Audio, Music, and Speech Generation. Its purpose is to support reproducible research and help junior researchers and engineers get started in the field of audio, music, and speech generation research and development.
 * [index-tts](https://github.com/index-tts/index-tts) - An Industrial-Level Controllable and Efficient Zero-Shot Text-To-Speech System.
 * [VoxCPM](https://github.com/OpenBMB/VoxCPM) - VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation, Creative Voice Design, and True-to-Life Cloning.
 * [Step-Audio-EditX](https://github.com/stepfun-ai/Step-Audio-EditX) - A powerful 3B-parameter, LLM-based Reinforcement Learning audio edit model excels at editing emotion, speaking style, and paralinguistics, and features robust zero-shot text-to-speech.
 * [FireRedTTS2](https://github.com/FireRedTeam/FireRedTTS2) - Long-form streaming TTS system for multi-speaker dialogue generation.
 * [OuteTTS](https://github.com/edwko/OuteTTS) - Interface for OuteTTS models.
 * [MOSS-TTS](https://github.com/OpenMOSS/MOSS-TTS) - An open-source model family for long-form speech, dialogue synthesis, voice design, sound effects, and real-time streaming TTS.
 * [MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) - A 100M-parameter multilingual TTS model for real-time CPU inference, voice cloning, and 48 kHz stereo generation.
 * [mlx-audio](https://github.com/Neywa-Labs/mlx-audio) - A text-to-speech (TTS), speech-to-text (STT) and speech-to-speech (STS) library built on Apple's MLX framework, providing efficient speech analysis on Apple Silicon.
 * [Genie-TTS](https://github.com/High-Logic/Genie-TTS) - GPT-SoVITS ONNX Inference Engine & Model Converter.
 * [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) - A multilingual model for long-form, multi-speaker dialogue synthesis with flexible speaker control and zero-shot voice cloning.
 * [Confucius4-TTS](https://github.com/netease-youdao/Confucius4-TTS) - Confucius4-TTS: a Multilingual and Cross-Lingual Zero-Shot TTS Engine.
 * [kani-tts](https://github.com/nineninesix-ai/kani-tts) - Text-to-speech using neural audio codec and causal language models.
 * [OmniVoice](https://github.com/k2-fsa/OmniVoice) - High-Quality Voice Cloning TTS for 600+ Languages.
 * [T5Gemma-TTS](https://github.com/Aratako/T5Gemma-TTS) - Multilingual TTS model with voice cloning and duration control, based on T5Gemma encoder-decoder LLM.
 * [audio.cpp](https://github.com/0xShug0/audio.cpp) - An all-in-one, pure C++ inference engine for audio models, powered by ggml. Supports TTS, STT, VAD, voice conversion, music generation, and more, with highly optimized performance. No Python dependency.
 * [speech.cpp](https://github.com/nyosegawa/speech.cpp) - Speech synthesis, speech recognition and voice activity detection for voice conversation, in C++ on ggml: Qwen3-TTS, Irodori-TTS, Qwen3-ASR, ReazonSpeech, parakeet and Silero VAD on Metal, Vulkan and the CPU, with an OpenAI-compatible server and live transcription.
 * [FireRedTTS3](https://github.com/FireRedTeam/FireRedTTS3) - Multilingual and multi-dialect voice cloning with instruction-guided voice design and speech editing.
 * [Audio8_TTS](https://github.com/Edge0-AI/Audio8_TTS) - SOTA-class text-to-speech at compact scale.
 * [tada](https://github.com/HumeAI/tada) - Open-source speech language model for text-to-speech via text-acoustic dual alignment.
 * [voxtream](https://github.com/herimor/voxtream) - Multilingual full-stream zero-shot TTS model with extremely low latency and speaking rate control.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | [![Downloads](https://static.pepy.tech/badge/qwen-tts/week)](https://pepy.tech/project/qwen-tts) | [![Downloads](https://static.pepy.tech/badge/qwen-tts)](https://pepy.tech/project/qwen-tts) | ⭐ 15k | 🟡 march|
| 🔗 [CosyVoice](https://github.com/QwenAudio/CosyVoice) | - | - | ⭐ 25k | 🟢 december|
| 🔗 [fish-speech](https://github.com/fishaudio/fish-speech) | [![Downloads](https://static.pepy.tech/badge/fish-speech/week)](https://pepy.tech/project/fish-speech) | [![Downloads](https://static.pepy.tech/badge/fish-speech)](https://pepy.tech/project/fish-speech) | ⭐ 34k | 🟢 october|
| 🔗 [chatterbox](https://github.com/resemble-ai/chatterbox) | [![Downloads](https://static.pepy.tech/badge/chatterbox-tts/week)](https://pepy.tech/project/chatterbox-tts) | [![Downloads](https://static.pepy.tech/badge/chatterbox-tts)](https://pepy.tech/project/chatterbox-tts) | ⭐ 29k | 🟢 november|
| 🔗 [coqui-ai-TTS](https://github.com/idiap/coqui-ai-TTS) | [![Downloads](https://static.pepy.tech/badge/coqui-tts/week)](https://pepy.tech/project/coqui-tts) | [![Downloads](https://static.pepy.tech/badge/coqui-tts)](https://pepy.tech/project/coqui-tts) | ⭐ 2.4k | 🟢 last wednesday|
| 🔗 [MeloTTS](https://github.com/myshell-ai/MeloTTS) | - | - | ⭐ 7.7k | 🔴 december 2024|
| 🔗 [OpenVoice](https://github.com/myshell-ai/OpenVoice) | - | - | ⭐ 38k | 🔴 april 2025|
| 🔗 [kokoro](https://github.com/hexgrad/kokoro) | [![Downloads](https://static.pepy.tech/badge/kokoro/week)](https://pepy.tech/project/kokoro) | [![Downloads](https://static.pepy.tech/badge/kokoro)](https://pepy.tech/project/kokoro) | ⭐ 11k | 🔴 august 2025|
| 🔗 [bark](https://github.com/suno-ai/bark) | - | - | ⭐ 39k | 🔴 april 2024|
| 🔗 [Zonos](https://github.com/Zyphra/Zonos) | - | - | ⭐ 7.3k | 🔴 march 2025|
| 🔗 [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | - | - | ⭐ 65k | 🟢 november|
| 🔗 [Amphion](https://github.com/open-mmlab/Amphion) | - | - | ⭐ 10k | 🟡 march|
| 🔗 [index-tts](https://github.com/index-tts/index-tts) | - | - | ⭐ 26k | 🟡 september|
| 🔗 [VoxCPM](https://github.com/OpenBMB/VoxCPM) | [![Downloads](https://static.pepy.tech/badge/voxcpm/week)](https://pepy.tech/project/voxcpm) | [![Downloads](https://static.pepy.tech/badge/voxcpm)](https://pepy.tech/project/voxcpm) | ⭐ 44k | 🟢 november|
| 🔗 [Step-Audio-EditX](https://github.com/stepfun-ai/Step-Audio-EditX) | - | - | ⭐ 1k | 🟡 april|
| 🔗 [FireRedTTS2](https://github.com/FireRedTeam/FireRedTTS2) | - | - | ⭐ 1.4k | 🔴 october 2025|
| 🔗 [OuteTTS](https://github.com/edwko/OuteTTS) | [![Downloads](https://static.pepy.tech/badge/outetts/week)](https://pepy.tech/project/outetts) | [![Downloads](https://static.pepy.tech/badge/outetts)](https://pepy.tech/project/outetts) | ⭐ 1.4k | 🟡 march|
| 🔗 [MOSS-TTS](https://github.com/OpenMOSS/MOSS-TTS) | - | - | ⭐ 4.5k | 🟢 november|
| 🔗 [MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) | - | - | ⭐ 4.8k | 🟢 november|
| 🔗 [mlx-audio](https://github.com/Neywa-Labs/mlx-audio) | [![Downloads](https://static.pepy.tech/badge/mlx-audio/week)](https://pepy.tech/project/mlx-audio) | [![Downloads](https://static.pepy.tech/badge/mlx-audio)](https://pepy.tech/project/mlx-audio) | ⭐ 8.5k | 🟢 last tuesday|
| 🔗 [Genie-TTS](https://github.com/High-Logic/Genie-TTS) | [![Downloads](https://static.pepy.tech/badge/genie-tts/week)](https://pepy.tech/project/genie-tts) | [![Downloads](https://static.pepy.tech/badge/genie-tts)](https://pepy.tech/project/genie-tts) | ⭐ 1.9k | 🟢 november|
| 🔗 [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) | - | - | ⭐ 1.4k | 🟢 december|
| 🔗 [Confucius4-TTS](https://github.com/netease-youdao/Confucius4-TTS) | - | - | ⭐ 875 | 🟢 november|
| 🔗 [kani-tts](https://github.com/nineninesix-ai/kani-tts) | [![Downloads](https://static.pepy.tech/badge/kani-tts/week)](https://pepy.tech/project/kani-tts) | [![Downloads](https://static.pepy.tech/badge/kani-tts)](https://pepy.tech/project/kani-tts) | ⭐ 459 | 🔴 november 2025|
| 🔗 [OmniVoice](https://github.com/k2-fsa/OmniVoice) | [![Downloads](https://static.pepy.tech/badge/omnivoice/week)](https://pepy.tech/project/omnivoice) | [![Downloads](https://static.pepy.tech/badge/omnivoice)](https://pepy.tech/project/omnivoice) | ⭐ 19k | 🟢 december|
| 🔗 [T5Gemma-TTS](https://github.com/Aratako/T5Gemma-TTS) | - | - | ⭐ 313 | 🟢 november|
| 🔗 [audio.cpp](https://github.com/0xShug0/audio.cpp) | - | - | ⭐ 4.9k | 🟢 yesterday|
| 🔗 [speech.cpp](https://github.com/nyosegawa/speech.cpp) | - | - | ⭐ 806 | 🟢 last wednesday|
| 🔗 [FireRedTTS3](https://github.com/FireRedTeam/FireRedTTS3) | - | - | ⭐ 1.7k | 🟡 september|
| 🔗 [Audio8_TTS](https://github.com/Edge0-AI/Audio8_TTS) | - | - | ⭐ 2.8k | 🟢 december|
| 🔗 [tada](https://github.com/HumeAI/tada) | [![Downloads](https://static.pepy.tech/badge/hume-tada/week)](https://pepy.tech/project/hume-tada) | [![Downloads](https://static.pepy.tech/badge/hume-tada)](https://pepy.tech/project/hume-tada) | ⭐ 1k | 🟡 march|
| 🔗 [voxtream](https://github.com/herimor/voxtream) | [![Downloads](https://static.pepy.tech/badge/voxtream/week)](https://pepy.tech/project/voxtream) | [![Downloads](https://static.pepy.tech/badge/voxtream)](https://pepy.tech/project/voxtream) | ⭐ 317 | 🟢 december|


## OCR and document AI
Text recognition and document parsing that handles Japanese scripts

 * [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - Turn any PDF or image document into structured data for your AI. A powerful, lightweight OCR toolkit that bridges the gap between images/PDFs and LLMs. Supports 100+ languages.
 * [tesseract](https://github.com/tesseract-ocr/tesseract) - Tesseract Open Source OCR Engine (main repository)
 * [EasyOCR](https://github.com/JaidedAI/EasyOCR) - Ready-to-use OCR with 80+ supported languages and all popular writing scripts including Latin, Chinese, Arabic, Devanagari, Cyrillic and etc.
 * [surya](https://github.com/datalab-to/surya) - OCR, layout analysis, reading order, table recognition in 90+ languages.
 * [chandra](https://github.com/datalab-to/chandra) - OCR model that handles complex tables, forms, handwriting with full layout.
 * [MinerU](https://github.com/opendatalab/MinerU) - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.
 * [RapidOCR](https://github.com/RapidAI/RapidOCR) - 📄 Awesome OCR multiple programing languages toolkits based on ONNX Runtime, OpenVINO, MNN, PaddlePaddle, TensorRT and PyTorch.
 * [Pix2Text](https://github.com/breezedeus/Pix2Text) - An Open-Source Python3 tool with SMALL models for recognizing layouts, tables, math formulas (LaTeX), and text in images, converting them into Markdown format. A free alternative to Mathpix, empowering seamless conversion of visual content into text-based representations. 80+ languages are supported.
 * [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) - PDF Parser for AI-ready data. Automate PDF accessibility. Open-source.
 * [TurboOCR](https://github.com/aiptimizer/TurboOCR) - TurboOCR, >200 img/s OmnidocBench. TensorRT FP16, PP-OCRv6, HTTP + gRPC.
 * [tesseract.js](https://github.com/naptha/tesseract.js) - Pure Javascript OCR for more than 100 Languages 📖🎉🖥.
 * [pdfminer.six](https://github.com/pdfminer/pdfminer.six) - Community maintained fork of pdfminer - we fathom PDF.
 * [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - PyMuPDF is a high performance Python library for data extraction, analysis, conversion & manipulation of PDF (and other) documents.
 * [donut](https://github.com/clovaai/donut) - Official Implementation of OCR-free Document Understanding Transformer (Donut) and Synthetic Document Generator (SynthDoG), ECCV 2022.
 * [TextRecognitionDataGenerator](https://github.com/Belval/TextRecognitionDataGenerator) - A synthetic data generator for text recognition


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | [![Downloads](https://static.pepy.tech/badge/paddleocr/week)](https://pepy.tech/project/paddleocr) | [![Downloads](https://static.pepy.tech/badge/paddleocr)](https://pepy.tech/project/paddleocr) | ⭐ 95k | 🟢 december|
| 🔗 [tesseract](https://github.com/tesseract-ocr/tesseract) | - | - | ⭐ 78k | 🟢 last wednesday|
| 🔗 [EasyOCR](https://github.com/JaidedAI/EasyOCR) | [![Downloads](https://static.pepy.tech/badge/easyocr/week)](https://pepy.tech/project/easyocr) | [![Downloads](https://static.pepy.tech/badge/easyocr)](https://pepy.tech/project/easyocr) | ⭐ 30k | 🟢 november|
| 🔗 [surya](https://github.com/datalab-to/surya) | [![Downloads](https://static.pepy.tech/badge/surya-ocr/week)](https://pepy.tech/project/surya-ocr) | [![Downloads](https://static.pepy.tech/badge/surya-ocr)](https://pepy.tech/project/surya-ocr) | ⭐ 22k | 🟢 yesterday|
| 🔗 [chandra](https://github.com/datalab-to/chandra) | [![Downloads](https://static.pepy.tech/badge/chandra-ocr/week)](https://pepy.tech/project/chandra-ocr) | [![Downloads](https://static.pepy.tech/badge/chandra-ocr)](https://pepy.tech/project/chandra-ocr) | ⭐ 13k | 🟢 yesterday|
| 🔗 [MinerU](https://github.com/opendatalab/MinerU) | [![Downloads](https://static.pepy.tech/badge/mineru/week)](https://pepy.tech/project/mineru) | [![Downloads](https://static.pepy.tech/badge/mineru)](https://pepy.tech/project/mineru) | ⭐ 85k | 🟢 last monday|
| 🔗 [RapidOCR](https://github.com/RapidAI/RapidOCR) | [![Downloads](https://static.pepy.tech/badge/rapidocr/week)](https://pepy.tech/project/rapidocr) | [![Downloads](https://static.pepy.tech/badge/rapidocr)](https://pepy.tech/project/rapidocr) | ⭐ 8.8k | 🟢 yesterday|
| 🔗 [Pix2Text](https://github.com/breezedeus/Pix2Text) | [![Downloads](https://static.pepy.tech/badge/pix2text/week)](https://pepy.tech/project/pix2text) | [![Downloads](https://static.pepy.tech/badge/pix2text)](https://pepy.tech/project/pix2text) | ⭐ 3.3k | 🟡 august|
| 🔗 [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) | [![Downloads](https://static.pepy.tech/badge/opendataloader-pdf/week)](https://pepy.tech/project/opendataloader-pdf) | [![Downloads](https://static.pepy.tech/badge/opendataloader-pdf)](https://pepy.tech/project/opendataloader-pdf) | ⭐ 30k | 🟢 yesterday|
| 🔗 [TurboOCR](https://github.com/aiptimizer/TurboOCR) | - | - | ⭐ 1.2k | 🟡 september|
| 🔗 [tesseract.js](https://github.com/naptha/tesseract.js) | ![npm](https://img.shields.io/npm/dw/tesseract.js) | ![npm](https://img.shields.io/npm/dt/tesseract.js) | ⭐ 39k | 🟡 may|
| 🔗 [pdfminer.six](https://github.com/pdfminer/pdfminer.six) | [![Downloads](https://static.pepy.tech/badge/pdfminer.six/week)](https://pepy.tech/project/pdfminer.six) | [![Downloads](https://static.pepy.tech/badge/pdfminer.six)](https://pepy.tech/project/pdfminer.six) | ⭐ 7.1k | 🟢 november|
| 🔗 [PyMuPDF](https://github.com/pymupdf/PyMuPDF) | [![Downloads](https://static.pepy.tech/badge/pymupdf/week)](https://pepy.tech/project/pymupdf) | [![Downloads](https://static.pepy.tech/badge/pymupdf)](https://pepy.tech/project/pymupdf) | ⭐ 11k | 🟢 last monday|
| 🔗 [donut](https://github.com/clovaai/donut) | [![Downloads](https://static.pepy.tech/badge/donut-python/week)](https://pepy.tech/project/donut-python) | [![Downloads](https://static.pepy.tech/badge/donut-python)](https://pepy.tech/project/donut-python) | ⭐ 6.9k | 🔴 july 2023|
| 🔗 [TextRecognitionDataGenerator](https://github.com/Belval/TextRecognitionDataGenerator) | [![Downloads](https://static.pepy.tech/badge/trdg/week)](https://pepy.tech/project/trdg) | [![Downloads](https://static.pepy.tech/badge/trdg)](https://pepy.tech/project/trdg) | ⭐ 3.7k | 🟢 november|


## Embeddings and retrieval
Embedding libraries with Japanese-capable models, pretrained Japanese embeddings and retrieval toolkits with Japanese indexes

 * [wikipedia2vec](https://github.com/wikipedia2vec/wikipedia2vec) - A tool for learning vector representations of words and entities from Wikipedia.
 * [pyserini](https://github.com/castorini/pyserini) - Pyserini is a Python toolkit for reproducible information retrieval research with sparse and dense representations.
 * [sentence-transformers](https://github.com/huggingface/sentence-transformers) - State-of-the-Art Embeddings, Retrieval, and Reranking.
 * [bpemb](https://github.com/bheinzerling/bpemb) - Pre-trained subword embeddings in 275 languages, based on Byte-Pair Encoding (BPE)


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [wikipedia2vec](https://github.com/wikipedia2vec/wikipedia2vec) | [![Downloads](https://static.pepy.tech/badge/wikipedia2vec/week)](https://pepy.tech/project/wikipedia2vec) | [![Downloads](https://static.pepy.tech/badge/wikipedia2vec)](https://pepy.tech/project/wikipedia2vec) | ⭐ 977 | 🔴 january 2024|
| 🔗 [pyserini](https://github.com/castorini/pyserini) | [![Downloads](https://static.pepy.tech/badge/pyserini/week)](https://pepy.tech/project/pyserini) | [![Downloads](https://static.pepy.tech/badge/pyserini)](https://pepy.tech/project/pyserini) | ⭐ 2.3k | 🟢 yesterday|
| 🔗 [sentence-transformers](https://github.com/huggingface/sentence-transformers) | [![Downloads](https://static.pepy.tech/badge/sentence-transformers/week)](https://pepy.tech/project/sentence-transformers) | [![Downloads](https://static.pepy.tech/badge/sentence-transformers)](https://pepy.tech/project/sentence-transformers) | ⭐ 19k | 🟢 yesterday|
| 🔗 [bpemb](https://github.com/bheinzerling/bpemb) | [![Downloads](https://static.pepy.tech/badge/bpemb/week)](https://pepy.tech/project/bpemb) | [![Downloads](https://static.pepy.tech/badge/bpemb)](https://pepy.tech/project/bpemb) | ⭐ 1.2k | 🔴 october 2024|


## Full-text search
Search engines and databases with built-in Japanese analyzers or tokenizers

 * [lucene](https://github.com/apache/lucene) - Apache Lucene open-source search software.
 * [elasticsearch](https://github.com/elastic/elasticsearch) - Free and Open Source, Distributed, RESTful Search Engine.
 * [OpenSearch](https://github.com/opensearch-project/OpenSearch) - 🔎 Open source distributed and RESTful search engine.
 * [solr](https://github.com/apache/solr) - Apache Solr open-source search software.
 * [meilisearch](https://github.com/meilisearch/meilisearch) - A lightning-fast search engine API bringing AI-powered hybrid search to your sites and applications.
 * [typesense](https://github.com/typesense/typesense) - Open Source alternative to Algolia + Pinecone and an Easier-to-Use alternative to ElasticSearch ⚡ 🔍 ✨ Fast, typo tolerant, in-memory fuzzy Search Engine for building delightful search experiences.
 * [groonga](https://github.com/groonga/groonga) - An embeddable fulltext search engine. Groonga is the successor project to Senna.
 * [pgroonga](https://github.com/pgroonga/pgroonga) - PGroonga is a PostgreSQL extension to use Groonga as index. PGroonga makes PostgreSQL fast full text search platform for all languages!
 * [mroonga](https://github.com/mroonga/mroonga) - A MySQL pluggable storage engine based on Groonga.
 * [pg_bigm](https://github.com/pgbigm/pg_bigm) - The pg_bigm module provides full text search capability in PostgreSQL. This module allows a user to create 2-gram (bigram) index for faster full text search.
 * [paradedb](https://github.com/paradedb/paradedb) - One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
 * [weaviate](https://github.com/weaviate/weaviate) - Weaviate is an open-source vector database that stores both objects and vectors, allowing for the combination of vector search with structured filtering with the fault tolerance and scalability of a cloud-native database.
 * [milvus](https://github.com/milvus-io/milvus) - Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search.
 * [qdrant](https://github.com/qdrant/qdrant) - Qdrant - High-performance, massive-scale Vector Database and Vector Search Engine for the next generation of AI. Also available in the cloud https://cloud.qdrant.io/.
 * [flexsearch](https://github.com/nextapps-de/flexsearch) - Next-generation full-text search library for Browser and Node.js.
 * [sonic](https://github.com/valeriansaliou/sonic) - 🦔 Fast, lightweight & schema-less search backend. An alternative to Elasticsearch that runs on a few MBs of RAM.
 * [orama](https://github.com/oramasearch/orama) - 🌌 A complete search engine and RAG pipeline in your browser, server or edge network with support for full-text, vector, and hybrid search in less than 2kb.
 * [pagefind](https://github.com/Pagefind/pagefind) - Static low-bandwidth search at scale.
 * [lancedb](https://github.com/lancedb/lancedb) - Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
 * [bleve](https://github.com/blevesearch/bleve) - A modern text/numeric/geo-spatial/vector indexing library for go.
 * [lunr-languages](https://github.com/MihaiValentin/lunr-languages) - A collection of languages stemmers and stopwords for Lunr Javascript library.
 * [alyze](https://github.com/turbopuffer/alyze) - Tokenization and analysis pipeline for full-text search.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [lucene](https://github.com/apache/lucene) | - | - | ⭐ 3.6k | 🟢 last wednesday|
| 🔗 [elasticsearch](https://github.com/elastic/elasticsearch) | - | - | ⭐ 80k | 🟢 yesterday|
| 🔗 [OpenSearch](https://github.com/opensearch-project/OpenSearch) | - | - | ⭐ 14k | 🟢 yesterday|
| 🔗 [solr](https://github.com/apache/solr) | - | - | ⭐ 1.7k | 🟢 last wednesday|
| 🔗 [meilisearch](https://github.com/meilisearch/meilisearch) | - | - | ⭐ 60k | 🟢 yesterday|
| 🔗 [typesense](https://github.com/typesense/typesense) | - | - | ⭐ 27k | 🟢 last monday|
| 🔗 [groonga](https://github.com/groonga/groonga) | - | - | ⭐ 864 | 🟢 yesterday|
| 🔗 [pgroonga](https://github.com/pgroonga/pgroonga) | - | - | ⭐ 763 | 🟢 december|
| 🔗 [mroonga](https://github.com/mroonga/mroonga) | - | - | ⭐ 192 | 🟢 december|
| 🔗 [pg_bigm](https://github.com/pgbigm/pg_bigm) | - | - | ⭐ 163 | 🟢 november|
| 🔗 [paradedb](https://github.com/paradedb/paradedb) | - | - | ⭐ 9.6k | 🟢 yesterday|
| 🔗 [weaviate](https://github.com/weaviate/weaviate) | - | - | ⭐ 17k | 🟢 yesterday|
| 🔗 [milvus](https://github.com/milvus-io/milvus) | - | - | ⭐ 47k | 🟢 yesterday|
| 🔗 [qdrant](https://github.com/qdrant/qdrant) | - | - | ⭐ 36k | 🟢 last tuesday|
| 🔗 [flexsearch](https://github.com/nextapps-de/flexsearch) | ![npm](https://img.shields.io/npm/dw/flexsearch) | ![npm](https://img.shields.io/npm/dt/flexsearch) | ⭐ 14k | 🟡 may|
| 🔗 [sonic](https://github.com/valeriansaliou/sonic) | - | ![Crates.io](https://img.shields.io/crates/d/sonic-server) | ⭐ 21k | 🟢 december|
| 🔗 [orama](https://github.com/oramasearch/orama) | ![npm](https://img.shields.io/npm/dw/@orama/orama) | ![npm](https://img.shields.io/npm/dt/@orama/orama) | ⭐ 11k | 🟡 july|
| 🔗 [pagefind](https://github.com/Pagefind/pagefind) | ![npm](https://img.shields.io/npm/dw/pagefind) | ![npm](https://img.shields.io/npm/dt/pagefind) | ⭐ 5.6k | 🟢 november|
| 🔗 [lancedb](https://github.com/lancedb/lancedb) | [![Downloads](https://static.pepy.tech/badge/lancedb/week)](https://pepy.tech/project/lancedb) | [![Downloads](https://static.pepy.tech/badge/lancedb)](https://pepy.tech/project/lancedb) | ⭐ 12k | 🟢 yesterday|
| 🔗 [bleve](https://github.com/blevesearch/bleve) | - | - | ⭐ 11k | 🟢 yesterday|
| 🔗 [lunr-languages](https://github.com/MihaiValentin/lunr-languages) | ![npm](https://img.shields.io/npm/dw/lunr-languages) | ![npm](https://img.shields.io/npm/dt/lunr-languages) | ⭐ 459 | 🟢 november|
| 🔗 [alyze](https://github.com/turbopuffer/alyze) | - | ![Crates.io](https://img.shields.io/crates/d/alyze) | ⭐ 143 | 🟢 november|


## Text normalization and phonetics
Normalization, romanization and grapheme-to-phoneme tools with Japanese rules or data

 * [NeMo-text-processing](https://github.com/NVIDIA/NeMo-text-processing) - NeMo text processing for ASR and TTS.
 * [WeTextProcessing](https://github.com/wenet-e2e/WeTextProcessing) - Text Normalization & Inverse Text Normalization.
 * [misaki](https://github.com/hexgrad/misaki) - G2P.
 * [espeak-ng](https://github.com/espeak-ng/espeak-ng) - eSpeak NG is an open source speech synthesizer that supports more than hundred languages and accents.
 * [epitran](https://github.com/dmort27/epitran) - A tool for transcribing orthographic text as IPA (International Phonetic Alphabet)
 * [uroman](https://github.com/isi-nlp/uroman) - Universal Romanizer that can convert any unicode script to roman (latin) script.
 * [num2words](https://github.com/savoirfairelinux/num2words) - Modules to convert numbers to words. 42 --> forty-two.
 * [dateparser](https://github.com/scrapinghub/dateparser) - python parser for human readable dates.
 * [ipa-dict](https://github.com/open-dict-data/ipa-dict) - Monolingual wordlists with pronunciation information in IPA.
 * [Recognizers-Text](https://github.com/microsoft/Recognizers-Text) - Microsoft.Recognizers.Text provides recognition and resolution of numbers, units, date/time, etc. in multiple languages (ZH, EN, FR, ES, PT, DE, IT, TR, HI, NL. Partial support for JA, KO, AR, SV). Packages available at: https://www.nuget.org/profiles/Recognizers.Text, https://www.npmjs.com/~recognizers.text.
 * [chrono](https://github.com/wanasit/chrono) - A natural language date parser in Javascript.
 * [OpenCC](https://github.com/BYVoid/OpenCC) - Library for conversion between Traditional Chinese, Simplified Chinese and Japanese Shinjitai.


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [NeMo-text-processing](https://github.com/NVIDIA/NeMo-text-processing) | [![Downloads](https://static.pepy.tech/badge/nemo-text-processing/week)](https://pepy.tech/project/nemo-text-processing) | [![Downloads](https://static.pepy.tech/badge/nemo-text-processing)](https://pepy.tech/project/nemo-text-processing) | ⭐ 525 | 🟢 december|
| 🔗 [WeTextProcessing](https://github.com/wenet-e2e/WeTextProcessing) | [![Downloads](https://static.pepy.tech/badge/wetextprocessing/week)](https://pepy.tech/project/wetextprocessing) | [![Downloads](https://static.pepy.tech/badge/wetextprocessing)](https://pepy.tech/project/wetextprocessing) | ⭐ 851 | 🟢 december|
| 🔗 [misaki](https://github.com/hexgrad/misaki) | [![Downloads](https://static.pepy.tech/badge/misaki/week)](https://pepy.tech/project/misaki) | [![Downloads](https://static.pepy.tech/badge/misaki)](https://pepy.tech/project/misaki) | ⭐ 535 | 🔴 august 2025|
| 🔗 [espeak-ng](https://github.com/espeak-ng/espeak-ng) | - | - | ⭐ 7.1k | 🟢 last tuesday|
| 🔗 [epitran](https://github.com/dmort27/epitran) | [![Downloads](https://static.pepy.tech/badge/epitran/week)](https://pepy.tech/project/epitran) | [![Downloads](https://static.pepy.tech/badge/epitran)](https://pepy.tech/project/epitran) | ⭐ 845 | 🟢 december|
| 🔗 [uroman](https://github.com/isi-nlp/uroman) | [![Downloads](https://static.pepy.tech/badge/uroman/week)](https://pepy.tech/project/uroman) | [![Downloads](https://static.pepy.tech/badge/uroman)](https://pepy.tech/project/uroman) | ⭐ 260 | 🔴 july 2024|
| 🔗 [num2words](https://github.com/savoirfairelinux/num2words) | [![Downloads](https://static.pepy.tech/badge/num2words/week)](https://pepy.tech/project/num2words) | [![Downloads](https://static.pepy.tech/badge/num2words)](https://pepy.tech/project/num2words) | ⭐ 975 | 🔴 may 2025|
| 🔗 [dateparser](https://github.com/scrapinghub/dateparser) | [![Downloads](https://static.pepy.tech/badge/dateparser/week)](https://pepy.tech/project/dateparser) | [![Downloads](https://static.pepy.tech/badge/dateparser)](https://pepy.tech/project/dateparser) | ⭐ 2.9k | 🟢 yesterday|
| 🔗 [ipa-dict](https://github.com/open-dict-data/ipa-dict) | - | - | ⭐ 833 | 🟢 october|
| 🔗 [Recognizers-Text](https://github.com/microsoft/Recognizers-Text) | [![Downloads](https://static.pepy.tech/badge/recognizers-text-suite/week)](https://pepy.tech/project/recognizers-text-suite) | [![Downloads](https://static.pepy.tech/badge/recognizers-text-suite)](https://pepy.tech/project/recognizers-text-suite) | ⭐ 1.8k | 🟡 january|
| 🔗 [chrono](https://github.com/wanasit/chrono) | ![npm](https://img.shields.io/npm/dw/chrono-node) | ![npm](https://img.shields.io/npm/dt/chrono-node) | ⭐ 5.3k | 🟢 november|
| 🔗 [OpenCC](https://github.com/BYVoid/OpenCC) | [![Downloads](https://static.pepy.tech/badge/opencc/week)](https://pepy.tech/project/opencc) | [![Downloads](https://static.pepy.tech/badge/opencc)](https://pepy.tech/project/opencc) | ⭐ 10k | 🟢 last tuesday|


## Evaluation and datasets
Evaluation tools with Japanese settings and multilingual datasets that include Japanese

 * [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) - A framework for few-shot evaluation of language models.
 * [mteb](https://github.com/embeddings-benchmark/mteb) - MTEB: State-of-the-art evaluation of embeddings across languages and modalities.
 * [sacrebleu](https://github.com/mjpost/sacrebleu) - Reference BLEU implementation that auto-downloads test sets and reports a version string to facilitate cross-lab comparisons.
 * [xtreme](https://github.com/google-research/xtreme) - XTREME is a benchmark for the evaluation of the cross-lingual generalization ability of pre-trained multilingual models that covers 40 typologically diverse languages and includes nine tasks.
 * [belebele](https://github.com/facebookresearch/belebele) - Repo for the Belebele dataset, a massively multilingual reading comprehension dataset.
 * [miracl](https://github.com/project-miracl/miracl) - A large-scale multilingual dataset for Information Retrieval. Thorough human-annotations across 18 diverse languages.
 * [mr.tydi](https://github.com/castorini/mr.tydi) - Mr. TyDi is a multi-lingual benchmark dataset built on TyDi, covering eleven typologically diverse languages.
 * [tydiqa](https://github.com/google-research-datasets/tydiqa) - TyDi QA contains 200k human-annotated question-answer pairs in 11 Typologically Diverse languages, written without seeing the answer and without the use of translation, and is designed for the training and evaluation of automatic question answering systems. This repository provides evaluation code and a baseline system for the dataset.
 * [ml-mkqa](https://github.com/apple-aiml-research/ml-mkqa) - We introduce MKQA, an open-domain question answering evaluation set comprising 10k question-answer pairs aligned across 26 typologically diverse languages (260k question-answer pairs in total). The goal of this dataset is to provide a challenging benchmark for question answering quality across a wide set of languages. Please refer to our paper for details, MKQA: A Linguistically Diverse Benchmark for Multilingual Open Domain Question Answering.
 * [massive](https://github.com/alexa/massive) - Tools and Modeling Code for the MASSIVE dataset.
 * [paws](https://github.com/google-research-datasets/paws) - This dataset contains 108,463 human-labeled and 656k noisily labeled pairs that feature the importance of modeling structure, context, and word order information for the problem of paraphrase identification.
 * [xl-sum](https://github.com/csebuetnlp/xl-sum) - This repository contains the code, data, and models of the paper titled "XL-Sum: Large-Scale Multilingual Abstractive Summarization for 44 Languages" published in Findings of the Association for Computational Linguistics: ACL-IJCNLP 2021.
 * [url-nlp (MGSM)](https://github.com/google-research/url-nlp) - MGSM is a benchmark of grade-school math problems, proposed in the paper Language models are multilingual chain-of-thought reasoners.
 * [M-IFEval](https://github.com/lightblue-tech/M-IFEval) - This repository contains source code and data for M-IFEval: Multilingual Instruction-Following Evaluation.
 * [mintaka](https://github.com/amazon-science/mintaka) - Dataset from the paper "Mintaka: A Complex, Natural, and Multilingual Dataset for End-to-End Question Answering" (COLING 2022)
 * [Wikilingua](https://github.com/esdurmus/Wikilingua) - Multilingual abstractive summarization dataset extracted from WikiHow.
 * [speech-to-text-benchmark](https://github.com/Picovoice/speech-to-text-benchmark) - speech to text benchmark framework
 * [PolyMath](https://github.com/QwenLM/PolyMath) - [NeurIPS 2025 D&B Track] Evaluation Code Repo for Paper "PolyMath: Evaluating Mathematical Reasoning in Multilingual Contexts"


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | [![Downloads](https://static.pepy.tech/badge/lm-eval/week)](https://pepy.tech/project/lm-eval) | [![Downloads](https://static.pepy.tech/badge/lm-eval)](https://pepy.tech/project/lm-eval) | ⭐ 15k | 🟢 last wednesday|
| 🔗 [mteb](https://github.com/embeddings-benchmark/mteb) | [![Downloads](https://static.pepy.tech/badge/mteb/week)](https://pepy.tech/project/mteb) | [![Downloads](https://static.pepy.tech/badge/mteb)](https://pepy.tech/project/mteb) | ⭐ 3.5k | 🟢 yesterday|
| 🔗 [sacrebleu](https://github.com/mjpost/sacrebleu) | [![Downloads](https://static.pepy.tech/badge/sacrebleu/week)](https://pepy.tech/project/sacrebleu) | [![Downloads](https://static.pepy.tech/badge/sacrebleu)](https://pepy.tech/project/sacrebleu) | ⭐ 1.3k | 🟡 august|
| 🔗 [xtreme](https://github.com/google-research/xtreme) | - | - | ⭐ 649 | 🔴 january 2023|
| 🔗 [belebele](https://github.com/facebookresearch/belebele) | - | - | ⭐ 342 | 🔴 december 2024|
| 🔗 [miracl](https://github.com/project-miracl/miracl) | - | - | ⭐ 215 | 🔴 july 2024|
| 🔗 [mr.tydi](https://github.com/castorini/mr.tydi) | - | - | ⭐ 84 | 🔴 february 2022|
| 🔗 [tydiqa](https://github.com/google-research-datasets/tydiqa) | - | - | ⭐ 319 | 🔴 april 2020|
| 🔗 [ml-mkqa](https://github.com/apple-aiml-research/ml-mkqa) | - | - | ⭐ 199 | 🟡 september|
| 🔗 [massive](https://github.com/alexa/massive) | - | - | ⭐ 581 | 🔴 november 2022|
| 🔗 [paws](https://github.com/google-research-datasets/paws) | - | - | ⭐ 570 | 🔴 january 2022|
| 🔗 [xl-sum](https://github.com/csebuetnlp/xl-sum) | - | - | ⭐ 279 | 🔴 march 2024|
| 🔗 [url-nlp (MGSM)](https://github.com/google-research/url-nlp) | - | - | ⭐ 279 | 🔴 august 2025|
| 🔗 [M-IFEval](https://github.com/lightblue-tech/M-IFEval) | - | - | ⭐ 13 | 🔴 july 2025|
| 🔗 [mintaka](https://github.com/amazon-science/mintaka) | - | - | ⭐ 119 | 🔴 october 2022|
| 🔗 [Wikilingua](https://github.com/esdurmus/Wikilingua) | - | - | ⭐ 103 | 🔴 march 2025|
| 🔗 [speech-to-text-benchmark](https://github.com/Picovoice/speech-to-text-benchmark) | - | - | ⭐ 699 | 🟢 december|
| 🔗 [PolyMath](https://github.com/QwenLM/PolyMath) | - | - | ⭐ 46 | 🔴 may 2025|


## Text processing utilities
Corpus processing, word frequency and lexical database tools with Japanese-specific handling

 * [datatrove](https://github.com/huggingface/datatrove) - Freeing data processing from scripting madness by providing a set of platform-agnostic customizable pipeline processing blocks.
 * [Wordless](https://github.com/BLKSerene/Wordless) - An Integrated Corpus Tool With Multilingual Support for the Study of Language, Literature, and Translation.
 * [wordfreq](https://github.com/rspeer/wordfreq) - Access a database of word frequencies, in various natural languages.
 * [wn](https://github.com/goodmami/wn) - A modern, interlingual wordnet interface for Python.
 * [wiktextract](https://github.com/tatuylonen/wiktextract) - Wiktionary dump file parser and multilingual data extractor.
 * [scattertext](https://github.com/JasonKessler/scattertext) - Beautiful visualizations of how language differs among document types.
 * [sumy](https://github.com/miso-belica/sumy) - Module for automatic summarization of text documents and HTML pages.
 * [textlint](https://github.com/textlint/textlint) - textlint is the pluggable linter for natural language text.
 * [python-nameparser](https://github.com/derek73/python-nameparser) - Parse human names into title, given, middle, family, suffix, nickname and maiden name. Typed, zero-dependency, CJK-aware.
 * [stopwords-iso](https://github.com/stopwords-iso/stopwords-iso) - All languages stopwords collection


|Name|downloads/week|total downloads|stars|last commit|
-|-|-|-|-
| 🔗 [datatrove](https://github.com/huggingface/datatrove) | [![Downloads](https://static.pepy.tech/badge/datatrove/week)](https://pepy.tech/project/datatrove) | [![Downloads](https://static.pepy.tech/badge/datatrove)](https://pepy.tech/project/datatrove) | ⭐ 3.5k | 🟢 last monday|
| 🔗 [Wordless](https://github.com/BLKSerene/Wordless) | - | - | ⭐ 772 | 🔴 october 2025|
| 🔗 [wordfreq](https://github.com/rspeer/wordfreq) | [![Downloads](https://static.pepy.tech/badge/wordfreq/week)](https://pepy.tech/project/wordfreq) | [![Downloads](https://static.pepy.tech/badge/wordfreq)](https://pepy.tech/project/wordfreq) | ⭐ 1.8k | 🔴 january 2025|
| 🔗 [wn](https://github.com/goodmami/wn) | [![Downloads](https://static.pepy.tech/badge/wn/week)](https://pepy.tech/project/wn) | [![Downloads](https://static.pepy.tech/badge/wn)](https://pepy.tech/project/wn) | ⭐ 308 | 🟢 november|
| 🔗 [wiktextract](https://github.com/tatuylonen/wiktextract) | [![Downloads](https://static.pepy.tech/badge/wiktextract/week)](https://pepy.tech/project/wiktextract) | [![Downloads](https://static.pepy.tech/badge/wiktextract)](https://pepy.tech/project/wiktextract) | ⭐ 1.3k | 🟢 last tuesday|
| 🔗 [scattertext](https://github.com/JasonKessler/scattertext) | [![Downloads](https://static.pepy.tech/badge/scattertext/week)](https://pepy.tech/project/scattertext) | [![Downloads](https://static.pepy.tech/badge/scattertext)](https://pepy.tech/project/scattertext) | ⭐ 2.4k | 🟡 july|
| 🔗 [sumy](https://github.com/miso-belica/sumy) | [![Downloads](https://static.pepy.tech/badge/sumy/week)](https://pepy.tech/project/sumy) | [![Downloads](https://static.pepy.tech/badge/sumy)](https://pepy.tech/project/sumy) | ⭐ 3.7k | 🟢 last monday|
| 🔗 [textlint](https://github.com/textlint/textlint) | ![npm](https://img.shields.io/npm/dw/textlint) | ![npm](https://img.shields.io/npm/dt/textlint) | ⭐ 3.2k | 🟢 december|
| 🔗 [python-nameparser](https://github.com/derek73/python-nameparser) | [![Downloads](https://static.pepy.tech/badge/nameparser/week)](https://pepy.tech/project/nameparser) | [![Downloads](https://static.pepy.tech/badge/nameparser)](https://pepy.tech/project/nameparser) | ⭐ 723 | 🟢 last tuesday|
| 🔗 [stopwords-iso](https://github.com/stopwords-iso/stopwords-iso) | ![npm](https://img.shields.io/npm/dw/stopwords-iso) | ![npm](https://img.shields.io/npm/dt/stopwords-iso) | ⭐ 508 | 🔴 september 2020|

