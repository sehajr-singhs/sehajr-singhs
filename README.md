## Hi, I'm Sehaj

I'm a junior at Queens High School for the Sciences in New York, working on the power grid.

Mostly I chase one question: when a millisecond answer about the grid comes from a PINN or any other learned model, how do you know, mathematically, when it's certified to be used? I build the checks that decide, and I try to break my own results before anyone else has to. I also just like building things for the grid's electromechanical machines (generators, inverters, transformers) and the systems around them.

[![Site](https://img.shields.io/badge/site-sehajr--singhs.github.io-111?style=flat-square)](https://sehajr-singhs.github.io/)
[![CV](https://img.shields.io/badge/CV-pdf-111?style=flat-square)](https://sehajr-singhs.github.io/Sehaj-Randhir-Singh-CV.pdf)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--9806--328X-111?style=flat-square&logo=orcid)](https://orcid.org/0009-0002-9806-328X)
[![OpenReview](https://img.shields.io/badge/OpenReview-profile-111?style=flat-square)](https://openreview.net/profile?id=~Sehaj_Randhir_Singh2)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sehaj--randhir--singh-111?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/sehaj-randhir-singh)
[![Email](https://img.shields.io/badge/email-sehajrsinghs%40gmail.com-111?style=flat-square&logo=gmail)](mailto:sehajrsinghs@gmail.com)

### What I'm working on

- **Certified Interconnection.** An open study engine that works out how much new generation or load the grid can take, for each request and for whole clusters asking at once, and which fast answers can be trusted without a full study. Built on Power Grid Model. [certified-interconnection.github.io](https://certified-interconnection.github.io/)
- **Certified neural Lyapunov functions**, with Prof. Wenqi Cui at NYU Tandon. Putting a sound verifier inside training, so a learned stability certificate for the grid is proven over a region instead of sampled. [Project page](https://sehajr-singhs.github.io/neural-lyapunov/)
- **Open source.** I added the IEEE 118-bus validation case to [Power Grid Model](https://github.com/PowerGridModel/power-grid-model/pull/1720) (merged), and I'm working with the OpenGridFM maintainers at IBM Research and Hydro-Québec on a [certify-or-reject check](https://sehajr-singhs.github.io/genco-certify/) for their grid foundation model.

### Experience

- **Data center research intern** (2025 to present). Power-distribution bottlenecks and grid strain from large-scale data centers, including generation-and-tie planning for how new load connects to the grid. Held under confidentiality.
- **Power-systems modeling, grid infrastructure** (2025 to present). Power-flow simulations for grid infrastructure design, and the engineering reports that inform decisions like line selection and routing. Held under confidentiality.

### Papers and talks

- *Learning Lyapunov Functions for Power System Transient Stability: Neural Verification and Retraining*, with W. Cui. Tackling Climate Change with ML workshop, **NeurIPS 2026** (accepted). [Paper](https://openreview.net/forum?id=iAKq71lqO6) · [Slides](https://sehajr-singhs.github.io/share/tccml/TCCML-talk-Singh-Cui.pdf)
- A few papers under review at the **IEEE PES General Meeting 2027**. Full list on [my site](https://sehajr-singhs.github.io/).
- **Talk, PJM Applied Innovation** (Oct 2026): *A certified screen for the interconnection study step.* How much a bus can take in about 1.4 ms instead of hundreds of power-flow solves, with a certificate that says which answers to trust and which to send to a full study. [Slides](https://sehajr-singhs.github.io/share/pjm/PJM-Certified-Screen.pdf)

### Projects

**Certified control and verification for the grid**

| Project | |
|---|---|
| [Certify or reject](https://sehajr-singhs.github.io/genco-certify/) · [code](https://github.com/sehajr-singhs/genco-certify) | an AC check on a grid foundation model's outage predictions: 609 of 989 certified, 0 wrong |
| [Certified voltage control](https://sehajr-singhs.github.io/verified-voltage-control/) · [code](https://github.com/sehajr-singhs/verified-voltage-control) | exact and CROWN-certified voltage guarantees for AI data centers on a distribution feeder |
| [Compositional grid certificates](https://sehajr-singhs.github.io/compositional-grid-certs/) · [code](https://github.com/sehajr-singhs/compositional-grid-certs) | per-machine stability certificates on the lossy 39-bus system, and an audit of my own verifier |
| [Operator](https://sehajr-singhs.github.io/operator/) · [code](https://github.com/sehajr-singhs/operator) | stability certificates that age with the machine they control |
| [Stochastic Lyapunov bounds](https://sehajr-singhs.github.io/stochastic-latent-bounds/) · [code](https://github.com/sehajr-singhs/stochastic-latent-bounds) | a sound verifier for learned stochastic dynamics, and the audit that overturned its headline |

**With Prof. Cui**

| Project | |
|---|---|
| [Certified training for neural Lyapunov functions](https://sehajr-singhs.github.io/neural-lyapunov/) · [code](https://github.com/sehajr-singhs/certified-training-lyapunov) | the verifier inside training: a certified square of side 2.5 on every seed, vs 1.8 for counterexample repair |
| [Certified neural Lyapunov functions](https://github.com/sehajr-singhs/certified-neural-lyapunov) | the starting point: 200,000 random tests passed, and a targeted search still found failures |

**More**

| Project | |
|---|---|
| [Multi-agent ISS certificates](https://sehajr-singhs.github.io/multiagent-iss-certificates/) · [code](https://github.com/sehajr-singhs/multiagent-iss-certificates) | certified stability for swarms of learned agents |
| [Tie-line interface](https://sehajr-singhs.github.io/gen-tie-grid-ai/) · [code](https://github.com/sehajr-singhs/gen-tie-grid-ai) | a GNN screen and learned P/Q control at a generator's point of interconnection |
| [Rank fidelity](https://sehajr-singhs.github.io/rank-fidelity-paradox/) · [code](https://github.com/sehajr-singhs/rank-fidelity-paradox) | when it's safe to optimize against a certificate |

### Recognition

- Semifinalist, MIT THINK Scholars Program, top 29 of 1,042 (2026)
- Anthropic AI for Science program, and a participant in an MIT and Anthropic study on researchers (2026)

### Outside of research

I like reading and learning about Sikhi in my own way. Right now that's the *Dasam Granth* (Guru Gobind Singh's Granth) and *Sicques, Tigers, or Thieves*, outsiders' accounts of the Sikhs. I also love trail running, rock climbing and a good cup of cha, and I like building things with my hands.
