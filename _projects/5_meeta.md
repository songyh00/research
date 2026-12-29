---
layout: page
title: "ME:ETA"
description: Recommending a meeting place that works for the whole group (in progress)
img: assets/img/projects/meeta/overview.jpg
importance: 4
category: projects
---

### Overview
A team project, in progress. ME:ETA is an app that recommends where a group should meet by combining everyone's starting point and preferences. I am responsible for the recommendation AI.

<div class="mt-3 mb-4 mx-auto" style="max-width: 760px;">
  {% include figure.liquid path="assets/img/projects/meeta/overview.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="ME:ETA app overview" caption="App concept. Personal names are blurred." %}
</div>

### Synthetic Dataset
Records of real group decisions are hard to collect, and location data is private. I designed a rule-based synthetic dataset instead, so that models can be trained and compared.

| Simulated users | Groups | Candidate stations | Group size |
| :---: | :---: | :---: | :---: |
| 120,000 | 30,000 | 655 | 2-8 people |

- **Preferences:** Each user has individual weights over seven factors, including distance, restaurants, and cafes.
- **Stations:** Each station is described by the number of places of each type within 500 m, collected with the Kakao Local API.
- **Scores:** Each user's preference and distance scores are summed over the group to rank the stations.

In most groups, the top two stations differed by less than 0.02 on a 0-1 scale, so a model has to learn fine distinctions.

### Models
1. **Base model (done):** Computes scores directly from preferences and distance.
2. **Imitation learning (in development):** Learns from the base model's choices together with a reward signal.
3. **Reinforcement learning (in development):** Aims to improve recommendations using feedback from real users.

### Limitations
Because the data follows rules, it does not capture relationships between group members, time of day, or weather. Candidates are also limited to subway stations.
