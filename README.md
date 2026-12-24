## Hi, I'm Sehaj

I'm a junior at Queens High School for the Sciences in New York. I work on the power grid, mostly on one question: when a fast answer about the grid comes from a learned model, how do you know, mathematically, whether it can be trusted before someone acts on it? I also like building things for the grid's machines (generators and inverters) and the grid systems around them.

### What I'm working on

- **Certified Interconnection.** An open study engine that works out how much new generation or load the grid can take, for each request and for whole clusters asking at once, and which fast answers can be trusted without a full study. Built on Power Grid Model. [certified-interconnection.github.io](https://certified-interconnection.github.io/)
- **Certified neural Lyapunov functions**, with Prof. Wenqi Cui at NYU Tandon. Putting a sound verifier inside training, so a learned stability certificate for the grid is proven over a region instead of sampled. [Project page](https://sehajr-singhs.github.io/neural-lyapunov/)
- **Open source.** I added the IEEE 118-bus validation case to [Power Grid Model](https://github.com/PowerGridModel/power-grid-model/pull/1720), Alliander's open-source power-flow solver (merged), and its [24-hour time-series version](https://github.com/PowerGridModel/power-grid-model/pull/1739) (merged), and I'm working with the OpenGridFM maintainers at IBM Research and Hydro-Québec on a [certify-or-reject check](https://sehajr-singhs.github.io/genco-certify/) for their grid foundation model.

### Experience

- **Research collaborator, Cui Group, NYU Tandon ECE** (fall 2025 to present). Verification and certified training for learned grid stability certificates, with Prof. Wenqi Cui. I write the code and run the experiments; Prof. Cui advises. First-author paper at the Tackling Climate Change with ML workshop, NeurIPS 2026. [Project page](https://sehajr-singhs.github.io/neural-lyapunov/)
- **Research collaborator, Siemens Technology** (Dec 2026 to present). Certified fault ride-through for grid-forming inverters with Dr. Ulrich Münz's Advanced Control and Optimization group in Princeton: proving an inverter stays synchronized through every fault in a class, instead of testing one fault at a time. I proposed the project; they advise it. First study, on a public pilot model: [gfm-ride-through-generalization](https://github.com/sehajr-singhs/gfm-ride-through-generalization).
- **Power-systems modeling, grid infrastructure** (2025 to present). Power-flow and interconnection studies in PowerGEM TARA and on the Nira Energy platform for grid infrastructure design, and the engineering reports that inform decisions like line selection and routing. Held under confidentiality.

### Papers and talks

- *Learning Lyapunov Functions for Power System Transient Stability: Neural Verification and Retraining*, with W. Cui. Tackling Climate Change with ML workshop, **NeurIPS 2026** (presented December 11, 2026, talk and poster). [Paper](https://openreview.net/forum?id=iAKq71lqO6) · [Talk](https://recorder-v3.slideslive.com/#/share?share=116446&s=fd9fdaa4-98a6-4110-9763-871531f9ce8b) · [Slides](https://sehajr-singhs.github.io/share/tccml/TCCML-talk-Singh-Cui.pdf)
- *Certified Capacity Screening for Generation Interconnection Queues*. IEEE PES General Meeting 2027 (under review). [Paper](https://sehajr-singhs.github.io/papers/pesgm2027-certified-interconnection-screen.pdf)
- **Talk, PJM Applied Innovation** (Oct 2026): *A certified screen for the interconnection study step.* How much a bus can take in about 1.4 ms instead of hundreds of power-flow solves, with a certificate that says which answers to trust and which to send to a full study. [Slides](https://sehajr-singhs.github.io/share/pjm/PJM-Certified-Screen.pdf)
- **Talk, Siemens Technology** (Dec 2026): *Certified ride-through for grid-forming inverters.* The first result and a 12-week plan, presented to the Advanced Control and Optimization group in Princeton; the collaboration started from this meeting.
- **Talk, GridFM developers meeting** (2026): *Certify or reject for GENCO.* The physics check on a grid foundation model's predictions, presented to the OpenGridFM developers at IBM Research and Hydro-Québec.
- Full list, with manuscripts, on [my site](https://sehajr-singhs.github.io/).

### Projects

**Trusting fast grid answers**

| Project | |
|---|---|
| [Certified Interconnection](https://certified-interconnection.github.io/) · [code](https://github.com/certified-interconnection/grid-engine) | per-request and cluster capacity under outages, with a calibrated screen that knows when to defer |
| [Certified voltage control](https://sehajr-singhs.github.io/verified-voltage-control/) · [code](https://github.com/sehajr-singhs/verified-voltage-control) | exact and CROWN-certified voltage guarantees for AI data centers on a distribution feeder |
| [Certify or reject](https://sehajr-singhs.github.io/genco-certify/) · [code](https://github.com/sehajr-singhs/genco-certify) | an AC check on a grid foundation model's outage predictions: 609 of 989 certified, 0 wrong |

**Proving stability**

| Project | |
|---|---|
| [Certified training for neural Lyapunov functions](https://sehajr-singhs.github.io/neural-lyapunov/) · [code](https://github.com/sehajr-singhs/certified-training-lyapunov) | with Prof. Cui: the verifier inside training, a certified square of side 2.5 on every seed vs 1.8 for counterexample repair |
| [Certified neural Lyapunov functions](https://github.com/sehajr-singhs/certified-neural-lyapunov) | with Prof. Cui: the starting point, 200,000 random tests passed and a targeted search still found failures |
| [Compositional grid certificates](https://sehajr-singhs.github.io/compositional-grid-certs/) · [code](https://github.com/sehajr-singhs/compositional-grid-certs) | per-machine stability certificates on the lossy 39-bus system, and an audit of my own verifier |
| [Operator](https://sehajr-singhs.github.io/operator/) · [code](https://github.com/sehajr-singhs/operator) | stability certificates for electromechanical machines (motors, generators) that age with the machine they control |

**Also**

| Project | |
|---|---|
| [MIT THINK proposal](https://sehajr-singhs.github.io/mit-think-proposal/) · [code](https://github.com/sehajr-singhs/mit-think-proposal) | semifinalist (top 29 of 1,042): an inverter-fed induction motor that models and re-tunes itself as it ages |
| [MANTA in TokaMaker](https://github.com/sehajr-singhs/columbia-shp-manta) | Columbia SHP: rebuilding a negative-triangularity tokamak equilibrium, within about 5% of the published design |
| [Power Grid Model contributions](https://github.com/PowerGridModel/power-grid-model/pull/1720) · [scripts](https://github.com/sehajr-singhs/pgm-ieee118-scripts) | the IEEE 118-bus validation case and its 24-hour version (both merged) |

### Outside of research

I love reading and learning about Sikhi in my own way. Right now that's the *Dasam Granth* (Guru Gobind Singh's Granth) and *Sicques, Tigers, or Thieves*, outsiders' accounts of the Sikhs.
