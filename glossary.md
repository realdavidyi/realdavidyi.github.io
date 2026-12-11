---
layout: page
title: Glossary
---

Plain-language definitions of the terms used on my [Research](/research.html)
and [Reading List](/reading-list.html) pages.

## Models

**Vision-language model (VLM)**
: A model that takes an image (and often a text prompt) and produces text,
  for example describing a picture or answering a question about it.

**Image encoder**
: The part of a model that turns an image into a list of numbers (a feature
  vector) that the rest of the model works with.

**Feature space**
: The space those feature vectors live in. Images the model considers
  similar end up close together in it.

**CLIP**
: A widely used image encoder, trained to place images and their matching
  text descriptions close together. Many VLMs use it as their "eyes."

**Fine-tuning**
: Further training of an already-trained model on a smaller, task-specific
  dataset. Poisons usually enter during this step.

## Attacks

**Adversarial example**
: An input changed very slightly, often invisibly, so that a model gets it
  wrong. It attacks a model at test time.

**Data poisoning**
: Corrupting a model by slipping crafted examples into its training data. It
  attacks the model itself, so the effect persists after training.

**Targeted poisoning**
: Poisoning aimed at one specific behavior, such as misdescribing a single
  concept, while the model works normally on everything else.

**Clean-label attack**
: A poisoning attack whose poisoned examples carry correct-looking labels or
  captions, so a person inspecting the data sees nothing wrong.

**Feature collision**
: A clean-label technique: change an image so that, in the model's feature
  space, it lands next to a different concept than the one it shows. See the
  diagram on the [Research](/research.html) page.

**Perturbation**
: The change an attacker adds to an image.

**Perturbation budget**
: The limit on how large that change can be. Common choices are the
  **L-infinity (L∞) norm**, which caps how much any single pixel can change,
  and the **L2 norm**, which caps the total size of the change across all
  pixels.

**Projected gradient descent (PGD)**
: The standard way to craft a perturbation: repeatedly nudge the image in the
  direction that best serves the attacker's goal, then pull it back inside
  the budget after every step.

## Measuring attacks and defenses

**Attack success rate (ASR)**
: The share of test cases in which the attack produces the behavior the
  attacker wanted.

**LPIPS**
: Learned Perceptual Image Patch Similarity, a measure of how different two
  images look to a person, computed from deep-network features. Lower means
  more similar.

**ROC curve and AUC**
: A detector gives each image a score. The ROC curve shows the trade-off
  between catching poisons and falsely flagging clean images as the score
  threshold moves. AUC, the area under that curve, summarizes it in one
  number: 1.0 is a perfect detector, and 0.5 is no better than a coin flip.

**False positive rate**
: The share of clean images a detector wrongly flags as poisoned.

## Defenses and evaluation

**Poison detector**
: A classifier that screens images before training and flags the ones it
  believes are poisoned.

**Adaptive attack**
: An attack designed with full knowledge of a specific defense, built to get
  around it. Testing against adaptive attacks is how the field checks whether
  a defense really holds up.

**Threat model**
: A precise statement of what the attacker knows, what they can do, and what
  they are trying to achieve. Every security claim is relative to one.
