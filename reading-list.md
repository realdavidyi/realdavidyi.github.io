---
layout: page
title: Reading List
---

The published research behind my [thesis work](/research.html), grouped by
topic. Each summary is my own short take on what the paper contributes.

## Adversarial examples and data poisoning

- **Szegedy et al. (2014). *Intriguing Properties of Neural Networks.* ICLR.**
  [arXiv](https://arxiv.org/abs/1312.6199)
  The paper that first showed tiny, invisible changes to an image can make a
  neural network confidently wrong, and that those changes often fool other
  models too.
- **Goodfellow, Shlens & Szegedy (2015). *Explaining and Harnessing Adversarial
  Examples.* ICLR.** [arXiv](https://arxiv.org/abs/1412.6572)
  Introduces the Fast Gradient Sign Method and argues adversarial examples come
  from networks behaving almost linearly in high dimensions.
- **Madry et al. (2018). *Towards Deep Learning Models Resistant to Adversarial
  Attacks.* ICLR.** [arXiv](https://arxiv.org/abs/1706.06083)
  Frames robustness as a min-max problem and makes projected gradient descent
  (PGD) the standard strong attack.
- **Biggio, Nelson & Laskov (2012). *Poisoning Attacks against Support Vector
  Machines.* ICML.** [arXiv](https://arxiv.org/abs/1206.6389)
  The original gradient-based training-data poisoning attack, which degrades a
  classifier by injecting crafted training points.
- **Shafahi et al. (2018). *Poison Frogs! Targeted Clean-Label Poisoning
  Attacks on Neural Networks.* NeurIPS.**
  [arXiv](https://arxiv.org/abs/1804.00792)
  Introduces clean-label "feature collision": poisons that look correctly
  labeled but sit next to a chosen target inside the model's feature space.
- **Zhu et al. (2019). *Transferable Clean-Label Poisoning Attacks on Deep
  Neural Nets.* ICML.** [arXiv](https://arxiv.org/abs/1905.05897)
  Surrounds the target with a "convex polytope" of poisons so the attack still
  works when the victim model is unknown.
- **Goldblum et al. (2023). *Dataset Security for Machine Learning: Data
  Poisoning, Backdoor Attacks, and Defenses.* IEEE TPAMI.**
  [arXiv](https://arxiv.org/abs/2012.10544)
  A survey that organizes poisoning and backdoor attacks, and the defenses
  against them, into one taxonomy.

## Poisoning attacks on generative and vision-language models

- **Shan et al. (2024). *Nightshade: Prompt-Specific Poisoning Attacks on
  Text-to-Image Generative Models.* IEEE S&P.**
  [arXiv](https://arxiv.org/abs/2310.13828)
  Poisons text-to-image diffusion models so a prompt for one concept produces
  images of another, using fewer than 100 samples.
- **Xu et al. (2024). *Shadowcast: Stealthy Data Poisoning Attacks Against
  Vision-Language Models.* NeurIPS.**
  [arXiv](https://arxiv.org/abs/2402.06659)
  Brings feature collision to vision-language models, so a poisoned model
  describes images of one concept as another. The starting point for my work.
- **Radford et al. (2021). *Learning Transferable Visual Models From Natural
  Language Supervision* (CLIP). ICML.**
  [arXiv](https://arxiv.org/abs/2103.00020)
  Trains a shared image-text embedding space on 400 million pairs. CLIP's image
  encoder is the vision front end of many larger multimodal models.
- **Rombach et al. (2022). *High-Resolution Image Synthesis with Latent
  Diffusion Models.* CVPR.** [arXiv](https://arxiv.org/abs/2112.10752)
  Runs diffusion in a compressed latent space, the design behind Stable
  Diffusion.
- **Zhang et al. (2018). *The Unreasonable Effectiveness of Deep Features as a
  Perceptual Metric* (LPIPS). CVPR.** [arXiv](https://arxiv.org/abs/1801.03924)
  Shows that distances between deep-network features match human judgments of
  image similarity far better than pixel-based metrics.
- **Geiping et al. (2021). *Witches' Brew: Industrial Scale Data Poisoning via
  Gradient Matching.* ICLR.** [arXiv](https://arxiv.org/abs/2009.02276)
  Scales targeted poisoning to full datasets by matching gradients, and makes
  poisons survive data augmentation by including it during crafting.
- **Liu et al. (2025). *A Survey of Attacks on Large Vision-Language Models:
  Resources, Advances, and Future Trends.* IEEE TNNLS.**
  A broad map of the attack surface of vision-language models.

## Detection and defense

- **He et al. (2016). *Deep Residual Learning for Image Recognition* (ResNet).
  CVPR.** [arXiv](https://arxiv.org/abs/1512.03385)
  Residual connections make very deep networks trainable. ResNet-50 is a common
  backbone for image classifiers, including poison detectors.
- **Smilkov et al. (2017). *SmoothGrad: Removing Noise by Adding Noise.***
  [arXiv](https://arxiv.org/abs/1706.03825)
  Averages gradients over noisy copies of an input to produce cleaner saliency
  maps that show what a classifier is looking at.
- **Tran, Li & Madry (2018). *Spectral Signatures in Backdoor Attacks.*
  NeurIPS.** [arXiv](https://arxiv.org/abs/1811.00636)
  Detects poisoned training data from the statistical "signature" it leaves in
  a model's learned representations.
- **Wang et al. (2019). *Neural Cleanse: Identifying and Mitigating Backdoor
  Attacks in Neural Networks.* IEEE S&P.**
  Finds and removes hidden backdoor triggers by reverse-engineering the
  smallest input change that flips a model's output.
- **Shan et al. (2023). *Glaze: Protecting Artists from Style Mimicry by
  Text-to-Image Models.* USENIX Security.**
  [arXiv](https://arxiv.org/abs/2302.04222)
  Adds protective perturbations to artwork so generative models can't learn
  an artist's style.
- **Foerster et al. (2025). *LightShed: Defeating Perturbation-Based Image
  Copyright Protections.* USENIX Security.**
  Detects and strips protective perturbations like Glaze and Nightshade.

## Adaptive attacks: testing defenses honestly

- **Carlini & Wagner (2017). *Towards Evaluating the Robustness of Neural
  Networks.* IEEE S&P.** [arXiv](https://arxiv.org/abs/1608.04644)
  Introduces the C&W attacks, which broke a leading defense and became a
  standard benchmark.
- **Carlini & Wagner (2017). *Adversarial Examples Are Not Easily Detected:
  Bypassing Ten Detection Methods.* AISec.**
  [arXiv](https://arxiv.org/abs/1705.07263)
  Shows that ten published detectors fail once the attacker knows they are
  there.
- **Athalye, Carlini & Wagner (2018). *Obfuscated Gradients Give a False Sense
  of Security.* ICML.** [arXiv](https://arxiv.org/abs/1802.00420)
  Many defenses only look robust because they hide gradients, and adaptive
  attacks get around them.
- **Tramèr et al. (2020). *On Adaptive Attacks to Adversarial Example
  Defenses.* NeurIPS.** [arXiv](https://arxiv.org/abs/2002.08347)
  A practical guide to building attacks tailored to a specific defense, with
  case studies breaking thirteen of them.
- **Papernot et al. (2017). *Practical Black-Box Attacks against Machine
  Learning.* AsiaCCS.** [arXiv](https://arxiv.org/abs/1602.02697)
  Attacks a model with no internal access by training a substitute model and
  transferring adversarial examples from it.

## Robustness to image transformations

- **Athalye et al. (2018). *Synthesizing Robust Adversarial Examples.* ICML.**
  [arXiv](https://arxiv.org/abs/1707.07397)
  Expectation over Transformation (EOT): adversarial examples that keep working
  under rotation, scaling, and other changes, even in the physical world.
- **Shocher (2018). *ResizeRight.*
  [GitHub](https://github.com/assafshocher/ResizeRight)**
  A correct, differentiable image-resizing library, useful when a crafting
  process needs to account for resizing.
