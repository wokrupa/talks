---
marp: true
theme: lhcb
paginate: true
title: "Why your MC doesn't look like your data"
subtitle: "How LHCb simulation is built, validated and corrected"
author: "Wojciech Krupa"
affiliation: "CERN · LHCb Simulation Project"
event: "LHCb-UK Student Talks"
event_url: "https://indico.cern.ch/event/1756746/"
date: "2026-12-10"
description: "Where data/MC disagreement comes from in LHCb simulation, how the Simulation Project finds and fixes it, and what analysts do about what is left."
footer: "Why your MC doesn't look like your data · W. Krupa"
---

<style>
/* Deck-only helpers */
section.dense { font-size: 23px; }
section.dense h2 { font-size: 38px; }
section.dense table { font-size: 19px; }
section.dense th, section.dense td { padding: 4px 12px; }
.small { font-size: 0.75em; color: var(--muted); }
.center { text-align: center; }
.cols-60 { display: grid; grid-template-columns: 3fr 2fr; gap: 40px; align-items: start; }
p:has(> img:only-child) { text-align: center; }
.credit { position: absolute; right: 40px; bottom: 50px; font-size: 15px; color: var(--muted); }
.credit a { color: var(--muted); }
a { text-decoration: none; border-bottom: 1px dotted currentColor; }
a:hover { border-bottom-style: solid; background: #e8f1fc; }
.cols3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.shifts { display: grid; grid-template-columns: 1fr 1fr 230px; gap: 24px; align-items: start; }
.card { background: #fff; border: 1px solid var(--rule); border-top: 4px solid var(--accent); border-radius: 10px; padding: 14px 20px; }
.card h3 { margin: 0 0 0.3em; font-size: 26px; }
.card ul { padding-left: 1em; }
.chain { font-size: 20px; margin-top: 1em; color: var(--muted); }
.contacts { display: flex; flex-wrap: wrap; gap: 10px 28px; margin-top: 0.8em; font-size: 20px; align-items: center; }
.contacts a, .contacts span { display: inline-flex; align-items: center; gap: 8px; border: none; color: var(--accent); }
.contacts span { color: var(--muted); }
.contacts img { height: 28px; width: 28px; border-radius: 5px; }
.contacts svg { height: 28px; width: 28px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.box { border-left: 5px solid var(--accent); padding: 0.4em 0.8em 0.4em 20px; margin: 0.4em 0; background: #e8f1fc; border-radius: 0 10px 10px 0; }
</style>

<!-- _class: title -->
<!-- _footer: "" -->

<div class="logos"><img src="assets/lhcb-logo.png" alt="LHCb"><img src="assets/cern-logo.png" alt="CERN"></div>

# Why your MC doesn't look like your data

## How LHCb simulation is built, validated and corrected

Wojciech Krupa · CERN, LHCb Simulation Project

LHCb-UK Student Talks · 10 December 2026

<!--
30–40 min + 10 min questions. Audience: early-stage PhD students, most saw the Starterkit (24 Nov).
Part 0 reuses I. Celestino's Starterkit slides 3–13 as a quick refresher — go fast there.
-->

---

## The question

Sooner or later every analysis makes this plot: **data vs MC**, and they don't agree.

- Is it a bug in my selection?
- Is it the simulation?
- Can I trust my efficiencies, my templates, my systematics?

<div class="box">

This talk: **where** the disagreement comes from, **how** the Simulation Project finds and fixes it, and **what you do** about what is left.

</div>

<!--
TODO: put a real (public) data/MC comparison plot here — e.g. a PID or multiplicity variable.
-->

---

## Outline

0. **Simulation at LHCb** — the basics, the project and the people
1. **Inside the simulation** — Gauss, Gaussino and what actually runs
2. **Where mismodelling comes from** — the usual suspects, with real examples
3. **Validation** — how we catch it before (and after) it reaches you
4. **Impact on analysis** — PID as the example
5. **How you can help**

---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 0 · Simulation at LHCb

---

## Simulation at LHCb

<div class="cols-60">
<div>

**Monte Carlo (MC) simulation**: events produced *and reconstructed* in the LHCb detector

- **Generation + decay** — initial state ($pp$, ions, beam-gas…), decay to the final state with an amplitude model
- **Propagation + digitisation** — particles interact with the detector; the response is digitised into hits
- **Reconstruction and trigger** — simulated hits go through the same chain as data

</div>
<div>

![w:470](assets/event-display.png)

</div>
</div>

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## Why do we need simulation?

<div class="cols-60">
<div>

Simulation lets us study effects:
- with / without combinatorial or physics **backgrounds**
- knowing the **mother particle**
- with **unobserved particles** (e.g. neutrinos)
- with different trigger and detector configurations

Typical uses: trigger and selection **efficiencies**, geometrical **acceptance**, signal and background **shapes**, **systematic uncertainties**

</div>
<div>

![w:330](assets/why-sim-ipd.png)
![w:330](assets/why-sim-mass.png)

</div>
</div>

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## Simulation is powerful — but requires care

- **Powerful**: some effects cannot be disentangled with data alone
- **But** only as good as the geometry, conditions and physics models — *the subject of this talk*
- **Expensive**: ~88% of grid jobs and ~96% of CPU time are MC; requests need WG-convener approval and must respect PPG limits
  <span class="small">Live: <a href="https://monit-grafana.cern.ch/d/lhcb-mc-queue/lhcb-mc-simulation-queue?orgId=46" title="Grafana: LHCb MC simulation queue">MC queues</a> · <a href="https://monit-grafana.cern.ch/d/lhcb-mc-activity/mc-activity?orgId=46" title="Grafana: LHCb MC activity">MC activity</a> · <a href="https://indico.cern.ch/event/1651767/timetable/#9-computing-report" title="Computing report, LHCb week">Computing report</a></span>

![h:175](assets/grid-jobs.png)


<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## The LHCb simulation framework

![w:1000](assets/sim-framework.png)

Generation (Pythia, EvtGen) → simulation (Geant4) → digitisation (Boole), linked by the **event model** (MCParticles, MCVertices, MCHits) — then **processed as if they were real data hits**.

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## From collisions to ntuples

![h:470](assets/sk-chain.png)

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## Event generation: Pythia, EvtGen and DecFiles

<div class="cols">
<div>

### Generation
Model of the $pp$ (or ion–ion, SMOG…) collision
- Pythia8, EPOS, GenXicc, …
- software: **Gauss**

</div>
<div>

### Decay
Amplitude model of the decay with **EvtGen**
- described by a **DecFile**
- software: **Gauss**

</div>
</div>

<div class="box">

**DecFiles** control the decay: signal decay and amplitude model, **generator-level cuts** to save CPU, and an 8-digit **event type** that identifies the sample.

</div>

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

<!-- _class: dense -->

## Detector simulation and digitisation

<div class="cols3">
<div class="card">

### Propagation
- software: **Gauss**
- Geant4-based (<a href="https://gitlab.cern.ch/lhcb/Detector" title="LHCb Detector on GitLab">GitLab</a>)
- conditions database: choose the data-taking conditions
- output: `.SIM`

</div>
<div class="card">

### Digitisation
- software: **Boole**
- simulates the hits left by MC particles in the detector
- output: `.DIGI`

</div>
<div class="card">

### Reconstruction & trigger
- same chain as data: HLT1, HLT2, (Sprucing)
- software: **Allen, Moore, DaVinci**
- output: `.DST` (and similar)

</div>
</div>

<p class="center chain">Gauss (Pythia + EvtGen) → <code>.RGEN</code> → Gauss (Geant4) → <code>.SIM</code> → Boole → <code>.DIGI</code> → Allen / Moore / DaVinci → <code>.DST</code> → storage (DIRAC)</p>

<span class="credit">Adapted from I. Celestino &amp; R. Mangrulkar, LHCb Starterkit 2026</span>

---

## LHCb Simulation Software

### A shared responsibility

![w:780](assets/sim-chain.png)

Simulation, RTA, DPA, sub-detectors and Core Software each own part of the chain.

<!--
Simulated hits go through exactly the same processing as data — so any mismatch originates in
generation, transport or digitisation (or in the conditions fed to them).
-->

---

<!-- _class: dense -->

## The Simulation Project

| Work package | Covers | Coordinators |
|---|---|---|
| **Project leaders** | | Mark Whitehead (PL), Gloria Corti, Erika De Lucia (DPLs) |
| **WP G** – Generators | Pythia8, EvtGen, Herwig, MadGraph, tuning | Tom Hadavizadeh, Qiuchan Lu, Michal Kreps |
| **WP F** – Frameworks & new technologies | Gauss, Gaussino, releases | Witek Pokorski, Wojciech Krupa |
| **WP S** – Detailed & fast simulation | Geant4 physics, ReDecay, point library, ML | Michał Mazurek, Adam Morris |
| **WP D** – Detector modelling | geometry, materials, conditions | Menglin Xu, Hangyi Wu |
| **WP P** – MC productions | LbMCSubmit, MC requests | Lucio Anderlini, Jan Peter Wagner |
| **WP R** – MIB & radiation | FLUKA, machine-induced background | Sacha Medaer |

<div class="contacts">
<a href="https://lhcb-simulation.web.cern.ch/" title="lhcb-simulation.web.cern.ch"><img src="assets/icon-web.png" alt="">Simulation Project website</a>
<a href="https://mattermost.web.cern.ch/lhcb/channels/simulation" title="Mattermost: ~simulation"><img src="assets/icon-mattermost.png" alt="">Mattermost channel</a>
<a href="mailto:lhcb-sim-coordination@cern.ch" title="Email the simulation coordinators"><svg viewBox="0 0 24 24"><rect x="2.5" y="5" width="19" height="14" rx="2"/><path d="M3 6.5l9 6.5 9-6.5"/></svg>lhcb-sim-coordination@cern.ch</a>
<span title="Indico: General Simulation meetings"><svg viewBox="0 0 24 24"><rect x="3" y="4.5" width="18" height="16" rx="2"/><path d="M3 9.5h18M8 2.5v4M16 2.5v4"/></svg>Meetings: General Tue 16:30 · SimDev Wed 13:00</span>
</div>

<!--
TODO: link the meetings to the Indico category (and add an Indico logo as assets/icon-indico.png if wanted).
-->

---

## The coordination team

![h:450](assets/project-team.png)

<span class="credit">From <a href="https://indico.cern.ch/event/1725947/contributions/7359699/" title="E. De Lucia, Indico">E. De Lucia's slides</a></span>

---

<!-- _class: dense -->

## Your best friends: MC liaisons

<div class="cols-60">
<div>

| Physics WG | Liaisons |
|---|---|
| **QEE** | Pablo Menendez, Saba Faghih |
| **B&Q** | Alex Doheny, Shuang Zheng |
| **Charm** | Luca Balzani, Irene Celestino |
| **RD** | Juan Jose Juan Castella, Alex Chen Hu |
| **B2CC/BnoC** | Ritwik Rajesh Mangrulkar, Diego Mendoza Granada |
| **B2OC** | Dhruvanshu Mahesh Parmar, Yiyang Ding |
| **SL** | Marco Colonna, Alice Moro |
| **IFT** | Jianqiao Wang, Zhengchen Lian, Clara Landesa Gomez, Xiaoyue Yin |
| **RTA** | Paloma Laguarta Gonzalez |

</div>
<div>

- Two per physics WG, usually PhD students — **your first contact**
- Help you set up and review MC requests, and know who to ping when something goes wrong
- ~2-year mandate, change around March: <a href="https://twiki.cern.ch/twiki/bin/viewauth/LHCbPhysics/LHCbWGLiaisons" title="TWiki: LHCb WG liaisons">current list</a>

<div class="contacts">
<a href="https://mattermost.web.cern.ch/lhcb/channels/mc-liaisons" title="Mattermost: ~mc-liaisons"><img src="assets/icon-mattermost.png" alt="">~mc-liaisons</a>
</div>

</div>
</div>

---

<!-- _class: dense -->

## Shifts: a good way in

<div class="shifts">
<div class="card">

### DQ & Simulation (DQS)
- One-week **remote**, **junior** shift — ideal first LHCb shift
- Checks new **releases** and productions **in test phase**
- Shorter learning curve, new LHCbPR app
- Reports at every Simulation meeting

<div class="contacts">
<a href="https://lhcb-dqcs-docs.web.cern.ch/lhcb-dqcs-docs/index.html" title="DQS shift documentation"><img src="assets/icon-doc.png" alt="">Documentation</a>
<a href="https://lbshiftdb.cern.ch/" title="LHCb Shift DB"><img src="assets/icon-web.png" alt="">Shift DB</a>
</div>

</div>
<div class="card">

### MC Production Chief
- Mon–Fri; prepares **new types of productions** and special one-off requests
- **No prerequisites**: first-week training plus expert support
- Crucial during LS3 — sign up!

<div class="contacts">
<a href="https://lhcb-simulation.web.cern.ch/mcchief/production_chief/" title="MC Production Chief instructions"><img src="assets/icon-doc.png" alt="">Instructions</a>
<a href="https://mattermost.web.cern.ch/lhcb/channels/lhcb-mc-production-chief-support-channel" title="Mattermost: MC production chief support"><img src="assets/icon-mattermost.png" alt="">Support channel</a>
</div>

</div>
<div>

![w:210](assets/dqs-poster.png)

</div>
</div>


---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 1 · Inside the simulation

---

## Gauss, Gaussino and Gauss-on-Gaussino

<div class="cols-60">
<div>

- **Gauss** — LHCb's simulation application (Gaudi-based)
- **Gaussino** — the experiment-independent core: generator interfaces, Geant4, multithreading
- **Gauss-on-Gaussino** — LHCb-specific layer on top → **Sim11**
- Three major versions in use at once: **Sim09** (retiring), **Sim10** (production), **Sim11** (validation)

</div>
<div>

![w:480](assets/sim-versions.png)

</div>
</div>

<!--
Goal of WP F: Gaussino fully independent of LHCb software, usable by other experiments.
Sim11 = Gauss v62r0, Gaussino v3r0, Geant4 11.4.1 — just released.
-->

---

<!-- _class: dense -->

## One event's path: where the choices are made

| Stage | Software | Modelling choices | If it is wrong… |
|---|---|---|---|
| Generation | Pythia8, EPOS, … | tune, PDFs, colour reconnection | multiplicity, $p_T$ spectra |
| Decay | EvtGen + DecFile | decay model, form factors, gen-level cuts | Dalitz / angular shapes |
| Transport | Geant4 in Gauss | geometry, material, physics list, cuts | resolution, efficiency, showers |
| Conditions | DDDB / SIMCOND | alignment, masked channels, beam | local inefficiencies |
| Digitisation | Boole | noise, spillover, readout maps | hit counts, occupancy |
| Fast sim | ReDecay, point library, … | what is *not* simulated in detail | correlations, calo/PID response |

---

## Detector description

- Two geometry back-ends: **DetDesc** (Run 1–3) and **DD4hep** (Run 3 and beyond)
- Geometry + conditions are **versioned tags** — the tag in your sample is the detector you simulated
- **Run 3 geometry versioning** with a version-comparison tool (Detector!612) — same scheme for Run 5
- **DD4hep virtual tags**: one branch per year instead of one per conditions change

<div class="box">

A wrong or outdated tag looks exactly like "the MC is wrong" — check which tags your sample used.

</div>

---

## Physics in Geant4

<div class="cols-60">
<div>

- **Physics list**: which models handle EM and hadronic interactions
- **Production cuts**: below them, secondaries are not produced — CPU vs accuracy
- **Birks' law**: light quenching in scintillators (calorimeters, SciFi); now step-energy based in Sim11
- **Optical photons** in the RICH: the most expensive and most delicate part
- **G4HepEM**: compact EM physics, ~**30% faster** at full-simulation quality (Sim11)

</div>
<div>

![w:440](assets/g4hepem-scaling.png)

</div>
</div>

---

<!-- _class: dense -->

## Fast simulation: approximations with limits

| Option | What it skips | Watch out for |
|---|---|---|
| **ReDecay** | re-uses the underlying event, re-decays the signal | correlations between signal and rest of event |
| **Tracker-only** | RICH optical photons, CALO and MUON | **no realistic PID / calo information** |
| **CALO point library** | detailed calo showers → library (+ ML for hadrons) | calo-based variables |
| **SplitSim** | rest of event unless the γ converts | only for converted-photon analyses |
| **Particle gun** | the whole collision | no realistic event environment |
| **CaloML** (in development) | Geant4 showers → generative model | still being validated |

<span class="small">Some of these are on by default for recent samples — check what your sample actually used.</span>

<!--
TODO: double-check current defaults (Starterkit: tracker-only default for 2024/25 samples without e/γ;
LHCb Week: PC decided point library default for analyses without e/γ in final state).
-->

---

## How a fix reaches your sample

1. Problem spotted — by validation, a shifter, or **an analyst**
2. Merge request to Gauss / Boole / Detector / conditions
3. **Weekly release coordination** meeting decides which release it goes into
4. New simulation version, e.g. **Sim10i** or **Sim11 (Gauss v62r0)**
5. New productions — your old sample does **not** change

<div class="box">

Samples are frozen snapshots. Know which simulation version and tags yours were made with.

</div>

---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 2 · Where mismodelling comes from

---

<!-- _class: dense -->

## The usual suspects

| Source | Real example | What you see |
|---|---|---|
| **Generator tune** | default Pythia8 tune still from Run 1 data | nTracks, nPVs, $p_T$, $\eta$ off |
| **Geometry & material** | material budget, new shielding (LS3 MuonShield) | resolution, conversions, scattering |
| **Conditions** | muon masking, VELO M23, UT conditions, SciFi readout map | local inefficiencies |
| **Detector response** | muon low-energy background, FlatSpillover | hit multiplicities, occupancy |
| **Geant4 physics** | cuts, Birks' law, hadronic models | shower shapes, calo/PID response |
| **Fast-sim approximation** | tracker-only, point library | missing or approximate sub-detector response |

---

## Generator: multiplicity is everywhere

- Default **Pythia8 tune still derived from Run 1 data** (2018 tune; further work in 2024)
- Wrong multiplicity → wrong **occupancy** → affects tracking, vertexing and especially **PID**
- New **tuning campaign** with Physics Coordination:
  - central repository for LHCb tunes
  - tuning requests through the normal MC-request workflow (`stage0.yaml`)
  - RIVET plugins from the physics WGs

<div class="box">

This is why "reweight in nTracks / nPVs" is so common in analyses.

</div>

---

## Conditions and detector response

![w:1000](assets/muon-spillover.png)

- Run 3 muon system: new **low-energy background** and **FlatSpillover v3** parametrisation
- Hit multiplicities per station shift visibly when the response model changes

<!--
TODO: check legend before presenting — which histogram is old model / new model / data.
-->

---

## One fix, start to finish: Sim10i muon masking

- **Problem**: muon-chamber masking in the simulation conditions did not match reality
- **Fix**: one base fix (!341), then cherry-picked to every block (!357–!364)
- **Scope**: all 11 periods of 2024 re-tagged — Blocks 1–8, pp-ref, PbPb — plus all 2025 blocks
- **Side effect**: new DDDB tags (correct muon position) → needs **Boole v48r0**

<div class="box">

One "small" conditions bug → dozens of MRs and new tags. And only **new** samples get it.

</div>

---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 3 · Validation: how we catch it

---

## Layers of validation

1. **CI and nightlies** — does it build and run, did anything change?
2. **LHCbPR physics tests** — fixed reference observables, compared release to release
3. **Dedicated studies** — material scans, EM validation, fast vs full sim
4. **Production tests** — every MC request runs test jobs in CI before submission
5. **DQS shifters** — check new releases and productions every week
6. **Physics WGs** — data/MC comparisons in real analyses ← **you**

<span class="small">The last layer is the one that sees the real data. Most subtle mismodelling is found there.</span>

---

## LHCbPR: comparing releases

<div class="cols-60">
<div>

- Standard physics tests run for each release
- New UI: compare many results at once, shareable selections
- New back-end: S3 storage, grid jobs with **O(10k–100k)** events
- EM validation tests ported to Sim11

</div>
<div>

![w:460](assets/lhcbpr.png)

</div>
</div>

---

## Material scan: is the detector where we think?

![w:820](assets/material-scan-maps.png)

- Particle gun records **$X_0$** and **$\lambda_I$** on scoring planes → per-plane and cumulative maps
- Catches local material effects that bias physics; compares DetDesc vs DD4hep (Gauss!1203, Gaussino!229)

---

## Validating fast simulation and new releases

- **Point library**: now on by default for analyses without electrons or photons in the final state
  → validated against full simulation, **volunteers from the WGs welcome**
- **CaloML**: generative calorimeter models, aiming for production readiness this winter
- **Sim10 → Sim11**: Geant4 10 → 11, DetDesc → DD4hep, test productions with both
- **Generator tuning**: comparisons to LHCb data through RIVET

---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 4 · Impact on analysis: PID

---

## Why PID is hard to simulate

- **RICH**: Cherenkov angle and photon yield depend on refractive index, mirror alignment, photodetector efficiency
  - e.g. RICH refractive-index (CKVRNDX) bug fix in Sim11
- **Occupancy**: PID degrades with event multiplicity → inherits the generator mismodelling
- **MUON and CALO**: masking, spillover, shower modelling, fast-sim approximations
- **Tracker-only samples**: no realistic PID response at all

<div class="box">

PID combines almost every source of mismodelling from Part 2.

</div>

---

## What analysts do about it

- **Don't take PID efficiencies from MC** — measure them on data calibration samples (**PIDCalib2**)
- **Resample or correct** MC PID variables from calibration data (**PIDGen / PIDCorr**)
- **noPID samples** (Run 3): PID cuts disabled in HLT2 / Sprucing, for PID-unbiased studies
- **Reweight** in kinematics and multiplicity before applying calibrations
- Propagate what remains into **systematic uncertainties**

<span class="small">Same logic for tracking efficiency, trigger efficiency, …: correct with data where you can, assign a systematic where you can't.</span>

<!--
TODO: ask PID experts for one public PIDCalib2 or data/MC PID plot.
-->

---

<!-- _class: section -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# 5 · How you can help

---

## The feedback loop needs you

- **Found a mismodelling?** Tell your **MC liaison** and bring it to the Tuesday Simulation meeting
- **Take a DQS shift** — junior role, remote, best way to see how the experiment runs
- **Validate fast simulation** on your own samples
- **Contribute**: generator tunes, RIVET plugins, validation tests, documentation
- Simulation Project website · Mattermost · `lhcb-sim-coordination@cern.ch`

---

## Take-home messages

1. **Every MC sample is a model** — generator, geometry, conditions, Geant4 physics, digitisation, fast sim
2. **Know what your sample is**: simulation version, tags, fast-sim options
3. **Correct with data** where you can (PID, tracking, multiplicity) and assign systematics for the rest
4. **Report what you find** — analysts are the last and most powerful validation layer

<p class="center" style="margin-top:1.5em"><strong>Thank you! Questions?</strong></p>
