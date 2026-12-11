---
layout: page
title: Research
---

**Thesis (in progress):** *Robust and Concealed Data Poisoning for Image to
Language Models*

M.S. Engineering Science, Cyber Systems, Naval Postgraduate School, expected
June 2027

## The problem

Modern AI models that work with both images and text, such as
vision-language models (VLMs) that describe or answer questions about a
picture, are trained on huge collections of image-caption pairs gathered from
the open internet. Nobody can review those collections image by image.

That scale creates an opening for **data poisoning**. An adversary who slips a
small number of carefully altered images into a training set can implant a
targeted misbehavior in the model. The model works normally on almost
everything, but gives a confident, wrong answer for one concept the adversary
chose. Published research has shown this can work with fewer than a hundred
poisoned images.

## Why it matters

VLMs are increasingly used to describe imagery, draft reports from visual
material, and triage large volumes of images that no analyst has time to
review. A poisoned model fails quietly: there is nothing anomalous in its
output to warn the user. And the attack needs no access to the model or its
training pipeline, only the ability to put images on the internet. It is a
supply-chain problem.

The natural defense is an **automated poison detector** that screens images
before they enter a training set. But a defense is only as strong as its
performance against an adversary who knows it is there. Detectors that are
tested only against attacks not designed to evade them can overstate how well
they work, a pattern the adversarial machine learning literature has
documented many times.

![Threat model: an adversary posts poisoned images online; they are scraped into a training corpus, resized, screened by an automated poison detector, and used to train a model that then gives a wrong answer for one concept](/assets/diagrams/threat-model.svg)

*The threat model. No person reviews the scraped images; the automated
detector is the only inspection they get.*

## What this thesis asks

My research looks at **feature-collision poisoning** of VLMs, a family of
attacks in which a poisoned image is optimized so that, inside the model, it
"looks like" a different concept than it shows.

![Feature collision: a poison image looks like concept A to a person, but after the model's image encoder it lands among the features of concept B](/assets/diagrams/feature-collision.svg)

*Feature collision. The poison still looks like A, but inside the model it
sits with B.*

The core questions are:

1. **Detection transfer.** Do poison detectors trained on one
   feature-collision attack also catch a related attack aimed at a different
   kind of model?
2. **Evasion and its cost.** If the attacker accounts for the detector while
   crafting poisons, how much concealment can they gain, and how much attack
   effectiveness does that cost?
3. **Constraint geometry.** How do the size and shape of the allowed image
   perturbation affect that trade-off?
4. **Robustness.** Do the poisons survive the image resizing that every real
   training pipeline applies?

## A different idea of "concealed"

Earlier work defines a stealthy poison as one a **person** can't spot. But in
a web-scale training set, no person ever looks. The only inspection an image
gets is from automated filters. This thesis therefore treats concealment as
concealment **from a machine**, which is a harder standard, since a
classifier can learn to see artifacts the human eye cannot.

## Purpose

The goal is not to build a capability. It is to **measure a bound**: how much
an informed adversary could evade an automated detector, and at what cost.
That is the number a defender needs to judge whether detection alone is
enough, or whether training data must be protected by other means.

For the published research this work builds on, see the
[Reading List](/reading-list.html). For definitions of the terms used here,
see the [Glossary](/glossary.html).

---

*This page describes research in progress. It contains no experimental
results.*
