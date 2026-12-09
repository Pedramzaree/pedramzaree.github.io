---
title: "AttenMIA: LLM Membership Inference Attack through Attention Signals"
collection: publications
category: conferences
permalink: /publication/2026-attenmia
excerpt: "First author. A membership inference attack on LLMs that uses self-attention signals to infer whether a sample was in the training data."
date: 2026-01-26
venue: "Under review"
paperurl: "https://arxiv.org/abs/2601.18110"
<!-- slidesurl: ""      # optional -->  
<!-- bibtexurl: ""       # optional -->  
---

We introduce **AttenMIA**, a framework for **membership inference attacks on large language models using attention signals**. On WikiMIA-32 with Llama-2-13B it reaches **0.996 ROC AUC** and **87.9% TPR at 1% FPR**. Our method demonstrates that internal attention patterns leak sensitive information about whether a sample was included in a model’s training data, even when output probabilities are unavailable.

This work exposes a new privacy risk at the architectural level of LLMs and shows that attention mechanisms can act as a previously overlooked side channel. Our results highlight the need for **privacy-aware design and defenses** that consider internal model representations, not just external model outputs.


