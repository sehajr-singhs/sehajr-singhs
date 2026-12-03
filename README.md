### Hi, I'm Sehaj

I'm a junior at Queens High School for the Sciences in New York. I work on the power grid, mostly on one question: when a fast answer about the grid comes from a learned model or a quick screen, how do you know whether to trust it? So I build the check that decides, and I try hard to break my own results before anyone else has to.

**What I'm working on**

- **[Certified Interconnection](https://certified-interconnection.github.io/)**: an open study engine that works out how much new generation or load the grid can take, for each request and for whole clusters asking at once, and which fast answers can be trusted without a full study. Built on [Power Grid Model](https://github.com/PowerGridModel/power-grid-model).
- **Certified neural Lyapunov functions** with Prof. Wenqi Cui at NYU Tandon: putting a sound verifier inside training so a learned stability certificate is proven over a region, not just sampled. [Project page](https://sehajr-singhs.github.io/neural-lyapunov/).
- **Open source**: I added the IEEE 118-bus validation case to [Power Grid Model](https://github.com/PowerGridModel/power-grid-model/pull/1720) (merged), and a check for [GENCO](https://sehajr-singhs.github.io/genco-certify/), a grid foundation model, that certifies or rejects its predictions.

**Papers**

- *Learning Lyapunov Functions for Power System Transient Stability: Neural Verification and Retraining*, with W. Cui. Tackling Climate Change with ML workshop, NeurIPS 2026 (accepted).
- Five papers under review at the IEEE PES General Meeting 2027 and two at L4DC 2027. Full list on [my site](https://sehajr-singhs.github.io/).

**Projects**

| | |
|---|---|
| [Certified thermal twin](https://sehajr-singhs.github.io/transformer-thermal-twin/) | a neural operator for a transformer's winding hot spot, and a certified, aging-aware overload rating |
| [Certify or reject](https://sehajr-singhs.github.io/genco-certify/) | an AC check for a grid foundation model's outage predictions, 0 false certifies on 989 cases |
| [Certified voltage control](https://sehajr-singhs.github.io/verified-voltage-control/) | exact and neural voltage-band certificates for AI data centers on a distribution feeder |
| [AI UPS ramp certificate](https://sehajr-singhs.github.io/ai-ups-cert/) | a battery controller proven to keep an AI campus's grid ramp and voltage in limits, for every load |
| [Compositional grid certificates](https://sehajr-singhs.github.io/compositional-grid-certs/) | per-machine stability certificates on the lossy 39-bus system, with an audit of my own verifier |
| [Operator](https://sehajr-singhs.github.io/operator/) | stability certificates that age with the machine they control |
| [Stochastic Lyapunov bounds](https://sehajr-singhs.github.io/stochastic-latent-bounds/) | a sound verifier for learned stochastic dynamics, and the audit that overturned its headline |
| [Tie-line interface](https://sehajr-singhs.github.io/gen-tie-grid-ai/) | a GNN screen and learned P/Q control at a generator's point of interconnection |

More at **[sehajr-singhs.github.io](https://sehajr-singhs.github.io/)**.
