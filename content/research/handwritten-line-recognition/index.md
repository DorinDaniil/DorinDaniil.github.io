---
title: Efficient Recognition of Handwritten Text Lines in Russian and English under Limited Computational Resources
weight: 1
year: 2026
venue: Under review
authors: "**Daniil Dorin**, Kseniia Varlamova, Kirill Semkin"
cover: architecture.png
coverContain: true
summary: A compact bilingual model for handwritten text line recognition that runs on a CPU, decodes with a frame-wise classifier and an autoregressive character decoder, and reproduces the text exactly as written, errors included.
tags: [handwritten text recognition, bilingual model, synthetic data, CPU inference]
---

Handwritten text recognition is one of the key tasks of document image analysis and is required, in particular, for the automated assessment of written work. The use of pretrained transformer and multimodal language models in applied systems is limited by high computational cost. Moreover, such models tend to replace misspelled words with their correct forms, whereas in the assessment of written work the errors themselves are subject to evaluation. Joint recognition of handwritten Russian and English text by a single model remains an understudied direction. In this work, a compact architecture for handwritten text line recognition in Russian and English with a shared character alphabet, intended for inference on a central processing unit, is proposed. A line image of arbitrary width is transformed by a convolutional block and a transformer encoder into a hidden representation, which is decoded by two jointly trained modules: a frame-wise classifier and an autoregressive character-level decoder. Training includes pretraining on synthetic data and fine-tuning on public handwriting datasets in both languages. On pages of handwritten essays that were not used in training, the proposed model outperforms a widely used pretrained model in both languages and processes a page on a central processing unit almost six times faster. On Russian pages, in terms of character error rate, it outperforms most of the multimodal language models considered and is inferior only to the strongest of them while having orders of magnitude fewer parameters; on English pages it is inferior to the multimodal models. In addition, the model is trained to reproduce the text as written by the author.

![Architecture of the proposed model. A convolutional block transforms the line image into a sequence of feature vectors, the encoder forms a hidden representation of the line, and two jointly trained modules decode it: a frame-wise classifier and an autoregressive character-level decoder.](architecture.png)
