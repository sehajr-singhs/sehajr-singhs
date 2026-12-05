## Hi, I'm Sehaj

I'm a junior at Queens High School for the Sciences in New York. I work on the power grid, mostly on one question: when a millisecond answer about the grid comes from a PINN or any other learned model, how do you know, mathematically, when it's certified to be used? I also like building things for the grid's electromechanical machines (generators, inverters and UPS systems) and the systems around them.

### What I'm working on

- **Certified Interconnection.** An open study engine that works out how much new generation or load the grid can take, for each request and for whole clusters asking at once, and which fast answers can be trusted without a full study. Built on Power Grid Model. [certified-interconnection.github.io](https://certified-interconnection.github.io/)
- **Certified neural Lyapunov functions**, with Prof. Wenqi Cui at NYU Tandon. Putting a sound verifier inside training, so a learned stability certificate for the grid is proven over a region instead of sampled. [Project page](https://sehajr-singhs.github.io/neural-lyapunov/)
- **Open source.** I added the IEEE 118-bus validation case to [Power Grid Model], Alliander's open-source power-flow solver,(https://github.com/PowerGridModel/power-grid-model/pull/1720) (merged) and its [24-hour time-series version](https://github.com/PowerGridModel/power-grid-model/pull/1739) (approved), and I'm working with the OpenGridFM maintainers at IBM Research and Hydro-Québec on a [certify-or-reject check](https://sehajr-singhs.github.io/genco-certify/) for their grid foundation model.

### Experience

- **Power-systems modeling, grid infrastructure** (2025 to present). Power-flow and interconnection studies in PowerGEM TARA and on the Nira Energy platform for grid infrastructure design, and the engineering reports that inform decisions like line selection and routing. Held under confidentiality.

### Papers and talks

- *Learning Lyapunov Functions for Power System Transient Stability: Neural Verification and Retraining*, with W. Cui. Tackling Climate Change with ML workshop, **NeurIPS 2026** (accepted). [Paper](https://openreview.net/forum?id=iAKq71lqO6) · [Talk](https://recorder-v3.slideslive.com/#/share?share=116446&s=fd9fdaa4-98a6-4110-9763-871531f9ce8b) · [Slides](https://sehajr-singhs.github.io/share/tccml/TCCML-talk-Singh-Cui.pdf)
- A few papers under review at the **IEEE PES General Meeting 2027**. Full list on [my site](https://sehajr-singhs.github.io/).
- **Talk, PJM Applied Innovation** (Oct 2026): *A certified screen for the interconnection study step.* How much a bus can take in about 1.4 ms instead of hundreds of power-flow solves, with a certificate that says which answers to trust and which to send to a full study. [Slides](https://sehajr-singhs.github.io/share/pjm/PJM-Certified-Screen.pdf)

### Projects

**Certified control and verification for the grid**

| Project | |
|---|---|
| [Certify or reject](https://sehajr-singhs.github.io/genco-certify/) · [code](https://github.com/sehajr-singhs/genco-certify) | an AC check on a grid foundation model's outage predictions: 609 of 989 certified, 0 wrong |
| [Certified AI UPS](https://sehajr-singhs.github.io/ai-ups-cert/) · [code](https://github.com/sehajr-singhs/ai-ups-cert) | a proved grid-side ramp limit for AI training campuses, battery sizing within 1.43x of a lower bound, and a fleet that damps the grid |
| [Certified voltage control](https://sehajr-singhs.github.io/verified-voltage-control/) · [code](https://github.com/sehajr-singhs/verified-voltage-control) | exact and CROWN-certified voltage guarantees for AI data centers on a distribution feeder |
| [Compositional grid certificates](https://sehajr-singhs.github.io/compositional-grid-certs/) · [code](https://github.com/sehajr-singhs/compositional-grid-certs) | per-machine stability certificates on the lossy 39-bus system, and an audit of my own verifier |
| [Operator](https://sehajr-singhs.github.io/operator/) · [code](https://github.com/sehajr-singhs/operator) | stability certificates for electromechanical machines (motors, generators) that age with the machine they control |
| [Stochastic Lyapunov bounds](https://sehajr-singhs.github.io/stochastic-latent-bounds/) · [code](https://github.com/sehajr-singhs/stochastic-latent-bounds) | a sound verifier for learned stochastic dynamics, and the audit that overturned its headline |

**With Prof. Cui**

| Project | |
|---|---|
| [Certified training for neural Lyapunov functions](https://sehajr-singhs.github.io/neural-lyapunov/) · [code](https://github.com/sehajr-singhs/certified-training-lyapunov) | the verifier inside training: a certified square of side 2.5 on every seed, vs 1.8 for counterexample repair |
| [Certified neural Lyapunov functions](https://github.com/sehajr-singhs/certified-neural-lyapunov) | the starting point: 200,000 random tests passed, and a targeted search still found failures |

### Outside of research

I love reading and learning about Sikhi in my own way. Right now that's the *Dasam Granth* (Guru Gobind Singh's Granth) and *Sicques, Tigers, or Thieves*, outsiders' accounts of the Sikhs.
