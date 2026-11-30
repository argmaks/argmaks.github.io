---
title: "Is Inter-Seed Cross-Play Enough? Assessing the Standard Evaluation Protocol for Zero-Shot Coordination"
collection: publications
category: workshops
permalink: /publication/2026-inter-seed-cross-play
excerpt: 'Zero-shot coordination algorithms are usually evaluated by cross-play between seeds of a single implementation. We introduce cross-implementation cross-play (XIXP), which also varies PPO implementation details, and apply it to Other-Play with IPPO in Yokai. We find no evidence that these variations hurt cross-play beyond what inter-seed evaluation already shows.'
date: 2026-12-06
venue: 'Workshop paper, NeurIPS 2026 Workshop: TAE (Trust-AI-Eval): Can We Trust AI Evaluation?'
authors: 'Maksymilian Wolski, Nicholas Hoernle, Johannes Forkel, Jakob Foerster'
image: '/images/publications/xixp.webp'
image_alt: 'Cross-play score matrix across 11 implementations of Other-Play'
paperurl: 'https://openreview.net/pdf?id=t215oqXjl1'
---
Agents deployed in the real world will have to coordinate with humans and with other agents they have never met. Zero-shot coordination (ZSC) algorithms try to make this possible by specifying learning rules such that independently engineered agents can coordinate at test time.

Ideally, a ZSC algorithm would be tested by having several parties implement it independently and measuring cross-play between their agents. In practice, almost every paper trains one implementation across random seeds and treats inter-seed cross-play as a proxy. We test that assumption with cross-implementation cross-play (XIXP), which varies PPO implementation details known to affect MARL performance. For Other-Play with IPPO in Yokai, the variations we introduce do not degrade cross-play beyond what inter-seed evaluation already reveals.
