# Towards Generalizable Medical Vision-Language Models for Pathology Classification via Reinforcement Learning

[**Project Page**](https://ahmetyaman16.github.io/generalizable-medvlm-rl/) | [**Paper**](https://ahmetyaman16.github.io/generalizable-medvlm-rl/static/paper.pdf) | **arXiv** (coming soon)

Ahmet Salih Yaman<sup>1,2</sup>, Yaşar Utku Alcalar<sup>1</sup>, Yingxue Zhou<sup>3</sup>, Mehmet Akçakaya<sup>1</sup>

<sup>1</sup>University of Minnesota, <sup>2</sup>Marmara University, <sup>3</sup>Apple

Contact: [yamanahmet409@gmail.com](mailto:yamanahmet409@gmail.com)

A shorter version was accepted at the [NeurIPS 2026 Workshop on World Models for High-Stakes Health (WMHS)](https://wmhs-neurips.github.io/WMHS/).

---

## 🚧 Code Coming Soon

The code and models will be released here. Stay tuned!

Medical vision-language models (VLMs) for pathology recognition are commonly trained and evaluated with multiple-choice questions (MCQs). On a fastMRI+ derived knee and brain MRI benchmark, an MCQ-trained VLM reaches 96% accuracy in the standard MCQ setting, but drops to 57% when the answer choices are shuffled and falls below 7% when it must name the pathology from the full curated vocabulary.

We propose a two-stage training framework over the full pathology vocabulary, with parameter-efficient supervised fine-tuning followed by Group Relative Policy Optimization (GRPO). It raises full-vocabulary accuracy from 30.23% to 40.01% and strongly reduces sensitivity to answer-option order. Rank-DDx extends the framework to a ranked top-3 differential with rank-wise credit assignment and raises top-3 recall to 64.91%, well above the image-independent canonical output list, while keeping top-1 accuracy close to that of the single-answer policy.

<p align="center">
  <img src="./docs/static/images/teaser.png" alt="Overview: MCQ accuracy hides a shortcut, and the full-vocabulary training pipeline" width="100%"/>
</p>
