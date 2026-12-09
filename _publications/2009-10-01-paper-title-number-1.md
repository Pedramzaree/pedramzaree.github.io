---
title: "Attention Eclipse: Manipulating Attention to Bypass LLM Safety-Alignment"
collection: publications
category: conferences
permalink: /publication/2025-10-01-attention-eclipse
excerpt: "First author. An attention-manipulation jailbreak framework showing that targeted attention shifts can bypass safety alignment in LLMs with high success and low cost."
date: 2025-10-01
venue: "EMNLP 2025 (Main Conference)"
paperurl: "https://aclanthology.org/2025.emnlp-main.842/"        # add PDF link when available
<!-- slidesurl: ""       # optional -->
<!--bibtexurl: ""       # optional   --> 
---

We propose **Attention Eclipse**, a jailbreak framework that directly manipulates attention mechanisms to bypass safety alignment in large language models. The amplified GCG attack reaches **91.2% attack success on Llama-2-7B-chat** (vs. 67.9% for the original) using **less than a third of the generation time**, and demonstrates strong **cross-model transferability**.

This work reveals a previously unexplored vulnerability at the architectural level of LLMs and highlights the critical role of attention in model alignment and safety. Our findings suggest that alignment defenses must consider internal attention dynamics rather than relying solely on surface-level prompt filtering.


