---
layout: page
title: SoonStack
description: A 3D reminder app with a Korean sentence parser that runs entirely on the device
img: assets/img/projects/soonstack/hero.jpg
importance: 2
category: projects
---

### Overview
An individual project. SoonStack is an iPhone reminder app that shows time as depth: the sooner a reminder is due, the closer and larger its card appears. Typing one Korean sentence fills in the title, time, repeat, and category.

<div class="mt-3 mb-4 mx-auto" style="max-width: 760px;">
  {% include figure.liquid path="assets/img/projects/soonstack/hero.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="SoonStack home screen in the day, evening, and night" caption="The sky follows the time of the reminder in front." %}
</div>

### On-Device Language Model
Reminders are personal, so the sentence never leaves the phone. That required a model small enough to run in the app.

- **Tagging:** A character-level BiLSTM with 54,760 parameters finds the title, time, and repeat. It reads Korean as individual consonants and vowels, which helps with unfamiliar words.
- **Classification:** fastText word vectors (40,000 words) assign one of four categories.
- **Deployment:** Trained in PyTorch, quantized to `int8`, and run with inference code written in TypeScript.

### Results
A sentence counts as correct only when the title, time, repeat, and category all match. BiLSTM rows show the range over three seeds.

| Parser | Category (Holdout, n = 40) | All Correct (Holdout) | All Correct (Benchmark, n = 100) |
| :--- | :---: | :---: | :---: |
| **Rules** | 42.5% | 40.0% | 39.0% |
| **Rules + word vectors** | 82.5% | 77.5% | 57.0% |
| **BiLSTM + word vectors** (in the app) | 80.0% | 75.0-80.0% | **64.0-66.0%** |

Word vectors helped the most. The BiLSTM and the rules tie on ordinary sentences, and the BiLSTM leads on the benchmark, which has more irregular wording.

### Limitations
The test sentences were written and labeled by AI, and the benchmark was also used for error analysis. The parser still needs to be evaluated on sentences from real users.

**Stack:** PyTorch, React Native, Expo, TypeScript

[View the code on GitHub](https://github.com/songyh00/soon-stack)
