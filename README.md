# ReLaMIC

**MLLM-Enhanced Reliable Relation Learning for Multiple Image Clustering**  
Accepted at the 41st AAAI Conference on Artificial Intelligence (AAAI-27)

Yu Guo, Jiaxuan Xu, Zhengzhong Zhu, and Lei Duan  
Sichuan University

> **Code coming soon.** The official implementation will be released in this repository.

## Overview

Should a red apple be grouped with a green apple or with red grapes?
The answer depends on whether the user wants to group fruit by species or by color.
ReLaMIC learns different ways to cluster the same images from a natural-language description of the desired criterion.

Rather than asking a multimodal large language model (MLLM) to partition the entire collection, ReLaMIC asks a local question: **Should these two images be grouped together under the specified criterion?**

## How ReLaMIC works

1. **Criterion-Grounded Relation Construction (CGRC).** An MLLM judges selected image pairs as same, different, or uncertain. ReLaMIC discards uncertain and low-confidence judgments and limits the number of edges per image to build a sparse, confidence-weighted graph.
2. **Criterion-Aware Dual-View Representation (CDVR).** For each image, ReLaMIC extracts an implicit representation from the model's hidden state and an explicit representation from a generated description.
3. **Confidence-Weighted Relation Learning (CWRL).** The graph guides contrastive learning in both views. ReLaMIC aligns and fuses the learned representations, then applies K-means to obtain the final partition.

We evaluate ReLaMIC on 17 criterion-specific clustering tasks across eight image datasets, including grouping playing cards by rank or suit and faces by expression, glasses, or pose.

