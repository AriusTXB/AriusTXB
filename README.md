# Tran Xuan Bao

BSc Artificial Intelligence, VNU University of Engineering and Technology (2026).
Bao.X.Tran.Work@gmail.com 

· [LinkedIn](https://linkedin.com/in/baotran211/) · [GitHub](https://github.com/AriusTXB)

A trained model has written something down. Almost never in coordinates we can read.

That's the thing I keep circling. Fit a distribution and you have compressed it, so the
representation is a claim about the structure of the data — and yet we mostly evaluate
it by asking whether it scores well, which tells us nothing about what it stored. I want
to know what's provably in there. Not what a probe can be trained to see; what the model
actually encodes, and in what geometry.

The second question is the same one pointed outward. We now have cheap generative
surrogates for physics and chemistry, which is useful and slightly beside the point. The
interesting version is whether a model can hand back a law nobody put into it — whether
the compression can run in the direction of new physics rather than faster simulation of
old physics.

Most of what I build is in service of one of those two. Some of it is just because
gradients not converging is personally offensive to me.

## Now

- **AI Research Engineer** — Viettel AI Center, Hanoi (Apr 2026 – present).
  Autonomous knowledge-graph discovery for agents: building structure an agent can
  actually plan over, without a human drawing the schema first. Separately, low-NFE
  distillation for flow-matching TTS — progressive distillation, reflow, Heun-solver
  acceleration, real-time voice cloning in 4 steps — plus Zipformer training pipelines
  and the gradient instabilities that stop them training.
- **Research Assistant** — Institute of Artificial
  Intelligence, VNU-UET (Sep 2025 – present).
  Flow language models, diffusion reasoning, transport theory on the categorical data
  manifold. Getting recursive-reasoning architectures (Deep Thinking, HRM, TRM) to
  generalize.

## Selected work

**On Flow Language Models: deterministic paths and latent geometry.**
Word vector space has analogical arithmetic — king − male + female. The simplex doesn't.
So invert the flow numerically and check whether the *initial noise* does, and whether
Wasserstein distance between noises tracks semantic distance.

**An Attempt to Control the Flow of Language** (undergraduate thesis, A+).
Flow language models spend the same step size on easy and hard phases. Tokens are
one-hot, so sequence entropy is cheap to compute — use it to adapt step size during
training.

**Knowing when to slow down: a free signal for adaptive-order neural PDE integration.**
Diffusion-based PDE solvers pay for the expensive correction on every step, including
the steps that never needed it. The change in the solver's own predicted vector field
between consecutive steps is already computed; when it falls below its recent trend,
skip the correction.

**ZipCon-PD: progressive distillation for TTS.**
16-step ZipVoice down to 4 NFE via consistency flow matching — self-consistency and
velocity consistency losses, with the teacher as an EMA copy of the student updated
per batch, avoiding ZVD's chain of intermediate distillation stages.

**Deep learning analysis of ultrasonic guided waves in bone.** (NDE Lab, NAFOSTED,
Jan 2024 – Feb 2026.) Bone is poroelastic; single-phase wave models miss how guided
waves actually travel through it. Biot's equations embedded directly in a PINN loss,
so the ill-posed inverse — measured wave to hidden material parameters — is solvable
without ground-truth labels.

## Publication

*Ultrasonic material characterization using physics-informed deep learning.*
International Conference on Optimization, Modeling, Simulation and Analytics
(COMOSA), 2025.

## Tools

Python, PyTorch, NumPy. Docker, FastAPI, Git, Linux.

---

> *Computational results are believed by no one except for the person who wrote the
> code. Experimental results are believed by everyone, except for the person who ran
> the experiment.*
