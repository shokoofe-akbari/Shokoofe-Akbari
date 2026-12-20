<!-- Shokoofeh's lab: refined synaptic-vesicle artwork + a lively, research-led profile. -->
<div align="center">

# Hey, I'm Shokoofeh! 👋

### 💻 Scientific programmer · 🧠 Scientific digital twin designer · 🚀 Educator & builder

**PhD Candidate in Applied Mathematics @ Tarbiat Modares University**

*A busy mind, a love for mechanisms, and a very specific question about that axis label.*

[My world](#my-world) · [Research](#research-mode) · [Projects](#things-i-build) · [My process](#how-i-work) · [Connect](#say-hello)

[🧑‍💼 LinkedIn](https://www.linkedin.com/in/shokoofeh-akbari) · [📫 Email](mailto:roz1996akbari@gmail.com) · [🌙 Instagram](https://www.instagram.com/shokoofeh.akbari_com) · [🆔 ORCID](https://orcid.org/0009-0007-5009-9503)

### Download my CV

[![Download English CV (PDF)](./assets/download-cv-en.svg)](https://github.com/shokoofe-akbari/Shokoofe-Akbari/raw/refs/heads/master/cv/Shokoofeh_Akbari_CV_EN.pdf)
[![Download Persian CV (PDF)](./assets/download-cv-fa.svg)](https://github.com/shokoofe-akbari/Shokoofe-Akbari/raw/refs/heads/master/cv/Shokoofeh_Akbari_CV_FA.pdf)

![My coding stack: C++ for scientific modeling, Python for machine learning and AI, R for data analysis, NetLogo for agent-based simulation, and MATLAB for dynamical systems](./assets/coding-stack.svg)

**Featured public project:** [3DSimDataProcessor · Python toolkit for 3D simulation trajectory analysis](https://github.com/shokoofe-akbari/3DSimDataProcessor)

**Doctoral research:** [SimulationSV · C++ agent-based simulation of synaptic vesicles](#research-mode)

<br />

<picture>
  <source media="(max-width: 600px)" srcset="./assets/synapse-sim-mobile.svg" />
  <img src="./assets/synapse-sim.svg" width="100%" alt="My animated synaptic vesicle lab: a C++ model sketch, gold synaptic vesicles, purple synapsin, and the presynaptic active zone" />
</picture>

<sub>An animated illustration of my research world — code, motion, and geometry are conceptual, not simulation results.</sub>

<br />

**I turn biological mechanisms into computational experiments — then ask one more question.**

</div>

## My world

Hi! I'm **Shokoofeh Akbari**, a **PhD Candidate in Applied Mathematics** working where mathematical biology, computational neuroscience, and scientific programming meet.

My main research obsession is the **synaptic vesicle cycle**: how tiny biological agents move, interact, organize, and give rise to behavior we can study through models. I work with **agent-based modeling, stochastic simulation, and scientific computing**, mainly in **C++ and Python**.

I like switching between a noisy trajectory, a Git lesson, and a sketch for Instagram. In all three, I'm looking for the moment when something complicated finally makes sense. 🧩

> **Curiosity keeps the tabs open. Attention to detail makes the work useful.**

<picture>
  <source media="(max-width: 600px)" srcset="./assets/brain-workbench-mobile.svg" />
  <img src="./assets/brain-workbench.svg" width="100%" alt="Shokoofeh's workbench: research, build, teach, learn, create, and write — many projects connected by curiosity and attention to detail" />
</picture>

## Research mode

### 🔬 Small vesicles. Big mathematical questions.

My doctoral research focuses on mechanistic models of **synaptic-vesicle motion and organization**, including **synapsin-mediated interactions**. **SimulationSV** is my doctoral research codebase, currently under research development.

The questions I keep coming back to:

- **🧠 Mechanisms:** how do stochastic motion, interactions, and spatial constraints shape vesicle behavior?
- **⚙️ Numerics:** how do timestep choices and constraint handling affect the quantities we measure?
- **📊 Evidence:** which patterns survive numerical checks, and what scientific conclusions do they support?

My research connects **mathematical assumptions → simulation behavior → observable quantities → careful interpretation**. The public projects below show parts of the surrounding engineering and analysis work.

**Research keywords:** `Agent-Based Models` · `Brownian Dynamics` · `Computational Neuroscience` · `Mechanistic Modeling` · `Numerical Validation`

<picture>
  <source media="(max-width: 600px)" srcset="./assets/vesicle-cycle-mobile.svg" />
  <img src="./assets/vesicle-cycle.svg" width="100%" alt="Three animated views of the synaptic vesicle cycle: motion and synapsin-associated organization, calcium-triggered exocytosis, and recycling" />
</picture>

<sub>A simplified biological context: my current research focus is motion and organization. The full cycle shown here does not imply that every process is implemented in SimulationSV. Recycling pathways and timing are schematic.</sub>

## Things I build

### 📐 TMU Thesis Template — making the document behave

[**TMU-Thesis-Template**](https://github.com/shokoofe-akbari/TMU-Thesis-Template) is a maintained LaTeX system for MSc and PhD theses: Persian typesetting, mathematical environments, bibliography options, build scripts, CI, and versioned releases.

I also use LaTeX and XePersian for writing and editing my doctoral dissertation, preparing scientific manuscripts with equations, figures and tables, managing BibTeX/BibLaTeX references, translating mathematical books, and maintaining bilingual CVs. Git and GitHub Actions support version-controlled document builds.

**My part:** technical maintenance and extension, while preserving the original authors' credit and third-party notices.

**The details I care about:** theorem environments, bibliography behavior, build reliability, and instructions that students can actually follow.

`LaTeX` · `XeLaTeX` · `GitHub Actions` · `Documentation`

[📂 Source](https://github.com/shokoofe-akbari/TMU-Thesis-Template) · [📦 Releases](https://github.com/shokoofe-akbari/TMU-Thesis-Template/releases) · [✅ Build history](https://github.com/shokoofe-akbari/TMU-Thesis-Template/actions/workflows/latex.yml)

### 🧪 Git State Lab — let the mental model click

[**Git State Lab**](https://github.com/shokoofe-akbari/git-portal-lab-github) turns Git into an interactive learning experience: file states, graph scenarios, merge/rebase concepts, quizzes, and command sequences.

Built around the questions that come up in my **Git & GitHub workshop**. Because watching a file move from working directory to staging to commit makes the explanation come alive. 💡

`TypeScript` · `React` · `Vite` · `Interactive Education`

[🚀 Try the lab](https://git-portal-lab-github.vercel.app/) · [📂 Source](https://github.com/shokoofe-akbari/git-portal-lab-github) · [📚 Workshop resources](https://github.com/shokoofe-akbari/GitAndGitHubWorkshop)

### 📊 3D Simulation Data Processor — coordinates with a story

[**3DSimDataProcessor**](https://github.com/shokoofe-akbari/3DSimDataProcessor) is my public Python toolkit for analyzing simulated three-dimensional particle motion. It computes step-size distributions, spatial density maps, and correlations, and exports trajectory plots and other figures to PDF. These analyses help interpret particle-based biological simulations.

This is where the question changes from **“where did the particles go?”** to **“what does that movement tell us?”**

`Python` · `NumPy` · `SciPy` · `Matplotlib` · `Seaborn`

[📂 Explore the code](https://github.com/shokoofe-akbari/3DSimDataProcessor)

### [COVID-19 Data Visualization & Network Analysis (2020)](https://github.com/shokoofe-akbari/covid19-r-portfolio)

An academic R project exploring historical case, recovery, and mortality data through comparative visualizations and a directed travel network. I used ggplot2 and igraph to explore network centrality and community structure.

`R` · `R Markdown` · `ggplot2` · `igraph`

[Explore the reproducible analysis](https://github.com/shokoofe-akbari/covid19-r-portfolio)

### 🎒 Also on the workbench

- [**Git & GitHub Workshop**](https://github.com/shokoofe-akbari/GitAndGitHubWorkshop) — a cheat sheet, Persian contribution and licensing guides, README guidance, and a reusable GitHub Actions prompt. Teaching real collaboration, one practical question at a time.
- [**Wealth Scenario Simulator**](https://github.com/shokoofe-akbari/wealth-app-deploy) — an educational React interface for compound growth, scenario assumptions, and uncertainty. A side quest in making mathematical models explorable.
- [**Mathematical modeling notes**](https://github.com/shokoofe-akbari/MyArticles) — LaTeX sources on reaction–diffusion modeling and cellular dynamics. Ideas deserve clear equations and readable pages. ✍️

## How I work

<picture>
  <source media="(max-width: 600px)" srcset="./assets/research-pipeline-mobile.svg" />
  <img src="./assets/research-pipeline.svg" width="100%" alt="My scientific workflow: model, simulate, validate, interpret, and communicate" />
</picture>

**Stochastic simulations. Deliberate decisions.**

I make assumptions explicit, design computational experiments, and connect conclusions to inspectable evidence. Numerical stability, observable convergence, and biological interpretation each need their own checks. AI helps me explore and document ideas while the reasoning stays accountable.

When a pattern changes with the timestep, that's where my questions start.

### 🔎 Little things that get my attention

- units that stay consistent from the equations to the plots;
- an axis label that says exactly what was measured;
- configurations, seeds, and sources that make a result traceable;
- a README whose quick start includes all the steps;
- clear diagrams, consistent typography, and links that work;
- a claim whose wording matches the evidence behind it.

<sub>Yes, I am the person who will notice that one label. 😄</sub>

## The toolbox

**💻 My daily anchors**<br />
`C++` · `Python` · `Git` · `LaTeX`

**📊 Scientific sidekicks**<br />
`NumPy` · `SciPy` · `pandas` · `Matplotlib` · `Seaborn` · `Plotly` · `Jupyter`

**🛠️ Things that keep the work moving**<br />
`GitHub Actions` · `Markdown` · `React` · `TypeScript`

**🤖 My AI & automation playground**<br />
`LLM workflows` · `Hugging Face` · `n8n` · `Prompt Design`

<details>
<summary><strong>📚 Open my learning shelf</strong></summary>

I am deepening my LLM knowledge through coursework and practical exercises, exploring how AI can support scientific work, and connecting simulation research with the foundations of multiscale models and digital twins.

[**Hands-On Large Language Models**](https://github.com/shokoofe-akbari/Hands-On-Large-Language-Models) and [**NotebookLM Prompt Styles**](https://github.com/shokoofe-akbari/notebooklm-prompt-styles) are part of my learning/reference shelf. These repositories are forks of other authors' work; credit belongs to their original creators.

</details>

## Beyond the terminal

###  🌙 Science content · 🎓 Academic community

I am the **co-founder and CEO of [BugCharm](https://bugcharm.com/)**, where I develop educational content and work on workflow automation. I teach **Git, GitHub, and artificial intelligence**, and enjoy building learning experiences that make complicated ideas click.

I also taught **AI fundamentals** in collaboration with **[Bishtar Az Yek Nafar](https://bishtarazyek.com/)**. The recorded course is included in its School for Instructors, Business School, and Business Plus programs.

I serve as **Secretary-General of the Student Scientific Associations** at the Faculty of Mathematical Sciences, Tarbiat Modares University. I previously served as Secretary of the Applied Mathematics Student Scientific Association, where I prepared scientific, educational, and cultural content for the university community.

On [**Instagram**](https://www.instagram.com/shokoofeh.akbari_com), I create dark-themed educational content about **mathematical modeling, simulation, AI, and digital twins**. The same attention I bring to a numerical experiment also finds its way into a diagram, a slide, and an explanation. 🎨

<details>
<summary><strong>🗺️ The longer-term quests</strong></summary>

- Advance my doctoral research and develop it into defensible research papers.
- Write about mathematical modeling and translate Simon Serovajsky's *Mathematical Modeling*.
- Keep improving my teaching and building practical courses.
- Grow into specialized work in scientific software, simulation engineering, and AI for Science.

</details>

## Say hello

Have a biological mechanism to model, a scientific tool to build, a research question to investigate, or a technical idea to teach? **Let's connect the dots.** 🧩

I welcome **research collaborations and specialized opportunities** in computational modeling, simulation engineering, scientific software, **AI for Science**, and digital-twin research.

<div align="center">

[**📫 Email**](mailto:roz1996akbari@gmail.com) · [**🧑‍💼 LinkedIn**](https://www.linkedin.com/in/shokoofeh-akbari)· [**🌙 Instagram**](https://www.instagram.com/shokoofeh.akbari_com)

<br />

**Biology × Mathematics × Simulation × AI**

<sub>A busy workbench. A curious mind. Details included. ✨</sub>

</div>

## Research activity

<picture>
  <source media="(max-width: 600px)" srcset="./assets/research-activity-2026-mobile.svg" />
  <img src="./assets/research-activity-2026.svg" width="100%" alt="GitHub activity from Sep 27 to Dec 19, 2026: 97 contributions across 28 active days, with at most 19 in one day." />
</picture>

<sub>A dated snapshot of the public GitHub calendar. <a href="https://github.com/shokoofe-akbari#js-contribution-activity-description">See the live contribution graph</a>.</sub>
