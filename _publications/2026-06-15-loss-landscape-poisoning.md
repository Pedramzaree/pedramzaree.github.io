---
title: "Loss Landscape Poisoning: Targeted Extraction of Unseen Training Data from LLMs"
collection: publications
category: conferences
permalink: /publication/2026-loss-landscape-poisoning
excerpt: "A training-time poisoning attack that reshapes the loss landscape around target secrets so they can later be extracted from LLMs and VLMs."
date: 2026-06-15
venue: "USENIX Security 2027 (to appear)"
paperurl: "https://arxiv.org/abs/2606.17110"
---

We introduce **Loss Landscape Poisoning (LLP)**, a new class of privacy attack in which an adversary who can poison part of the training data reshapes the model's loss landscape around targeted secrets, making unseen training data extractable after training.

LLP achieves up to **100% extraction on language models** and around **90% on vision-language models**, without meaningful loss of downstream utility. Differentially private training stops the poisoning attack, but we also introduce a **probing attack on the loss landscape that bypasses differential privacy**.

Authors: Md Abdullah Al Mamun, Ngoc Phu Doan, Pedram Zaree, Nael Abu-Ghazaleh, Ihsen Alouani.
