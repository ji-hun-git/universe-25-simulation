# Universe 25 simulation

![Calhoun's Universe 25 pen in 3D, simulated over 1,600 days: the mouse colony grows from eight mice to about 2,500, crowds into the centre of the pen and dies out. The strip below plots the population against Calhoun's census.](docs/media/universe25.webp)

<sub>One run (seed 7001), day 0 to day 1,600. [The full video, 720p (MP4)](docs/media/universe25.mp4).</sub>

An agent-based simulation of **Universe 25**, John B. Calhoun's "mouse utopia" experiment
(1968–1973).
- **The experiment.** Eight mice were given unlimited food, water and nest boxes. Their colony
  grew to 2,200, stopped raising young and died out. Calhoun called that kind of collapse a
  **behavioral sink**.
- **The model.** Every mouse is simulated, in a model of Calhoun's own pen: it eats, drinks,
  nests, courts, fights, nurses and grows stressed.
- **How it runs.** The colony is fitted to his published record and runs in Python on an
  ordinary computer.

## What was Universe 25?

**The setup.** In 1968, at the US National Institute of Mental Health, Calhoun put four pairs
of BALB/c mice into a pen 101 inches square.
- Its 256 nest boxes could shelter 3,840 mice.
- Its food hoppers could feed 9,500, and its water 6,144.
- Nothing ever ran out.

**The rise and fall.**
- The population doubled every 55 days, then every 145, and levelled off near 2,200 by day 560.
- Mothers abandoned and attacked their young. After about day 600 no young survived, although
  conceptions went on to about day 920.
- Calhoun described males that ate, slept and groomed but never fought or mated. He called them
  "the beautiful ones".
- The colony never recovered.

**The record.** His paper *Death Squared* (1973) gives the numbers this model is fitted to.

## Run it

```bash
git clone https://github.com/ji-hun-git/universe-25-simulation
cd universe-25-simulation
pip install -e .
universe25 run --seed 7001 --out runs/first --plot
```

The last command simulates the 1,600 days in about a minute on one CPU core. It then prints the
run beside Calhoun's record, and saves the numbers, the daily population and a plot. From
Python:

```python
import universe25 as u25

r = u25.run("universe25", seed=7001)
print(r.table())        # the run beside Calhoun's record
r.population            # mice alive at the end of each day
r.plot("population.png")
```

[The user guide](docs/USER_GUIDE.md) covers the rest: the colonies, changing parameters,
many seeds, every mouse's state, and the 3D viewer. [examples/](examples/) has four short
scripts.

## How close is it to Calhoun's record?

These are medians of 48 runs on seeds never used to fit the model.

| | Calhoun | model |
|---|---:|---:|
| population on day 315 | 620 | 699 |
| peak population | 2,200 | 2,490 |
| population on day 960 | 1,650 | 1,320 |
| last surviving birth | day 600 | day 698 |
| last conception | day 920 | day 1,096 |
| population on day 1,588 | 27 | 24 |
| never fought or mated, day 800 (the "beautiful ones") | 53 % | 0 % |
| withdrawn, day 560 | 32 % | 10 % |

- **The numbers:** 11 of the record's 14 population and timeline numbers fall inside the model's
  5–95 % range.
- **The arc:** 46 of the 48 runs rise, stop raising young and collapse as the colony did.
- **The behaviour does not match:** few withdrawn mice and no "beautiful ones".

So the model reproduces how many mice there were, not how they behaved. Three refits and five
revisions of a behavioural mechanism tried to close that gap; all are documented, none passed
(dated in the private lab log). Run `universe25 check --seeds 9112-9159` to reproduce the 48-run check.

## Watch it

![The simulated pen on day 560, the colony's peak: over 2,000 albino mice drawn at real scale, crowded at the centre and in the nest boxes along the walls.](docs/media/universe25_day560.jpg)

`universe25-app` opens the viewer in your browser. It has:
- the pen from above or in 3D, with every mouse drawn at its real size and weight;
- live runs and recordings;
- one mouse followed through its life;
- a dashboard of population, roles, births, deaths and stress against Calhoun's census.

## What it is not

- **Fitted, not predicted.** The parameters were tuned to the record. Holding on unseen seeds
  shows the fit is robust to chance, not that the model explains Universe 25.
- **One colony, one account.** The record is a single colony, described mostly by Calhoun. Other
  rodent colonies levelled off or recovered (`docs/PRIOR_WORK.md`).
- **The collapse is built in.** Young raised in a broken colony never recover, as Calhoun
  reported. That is an assumption here, not a finding.
- **Not a model of people.** Universe 25 is often quoted about human cities and societies.
  Nothing here supports that.

## The research inside

The simulator was built for one question: **does play emerge in learning agents given
abundance rather than scarcity?**
- The agents have drives and no play reward.
- Play is scored only after the fact, with Burghardt's criteria.
- Nine preregistered hypotheses (H-d to H-l) have been tested so far. None gives evidence of
  play either way (figure below, panel d).

The rest of this page is the research record. [A nine-page booklet](docs/booklet/universe25_booklet.pdf)
introduces it for readers outside the field.

![Universe 25, simulated. a: the reference colony on its fullest day in 3D. b: population against Calhoun's census on 48 seeds. c: where the colony crowds, and who withdraws. d: the play-emergence tests so far.](docs/figures/hero.png)

<sub>The figure is remade by `scripts/hero_figure.py`. What each panel shows, and what it does
not claim: [docs/FIGURES.md](docs/FIGURES.md).</sub>

## Citing

GitHub's "Cite this repository" button gives the reference (`CITATION.cff`). Please cite
Calhoun (1973) for the experiment as well:
Calhoun, J. B. Death squared: the explosive growth and demise of a mouse population.
*Proceedings of the Royal Society of Medicine* 66, 80–88 (1973).

## Research status

| part | state |
|---|---|
| **Substrate** (phase 1) | Need-driven mice in Calhoun's 101 × 101 in pen: 16 cells, 256 nest boxes, food and water, and a playground of balls, tunnels and ramps. |
| **Calibration** (phase 2) | Frozen at phase 2m. On the 48 seeds of the Tier 1 predictive check, 11 of the record's 15 values fall inside the 90 % prediction interval. The misses are adults on day 315, N on day 736 and the doubling times of phases B and C: the colony starts late and then grows too fast. Adults are counted as Calhoun counted them, 131 days or older; the check as first run counted them from sexual maturity and had 12 of 15 (restated 2026-11-19). The collapse emerges from the mechanisms; its irreversibility is a model assumption fitted to one colony. |
| **Replica v2** | Calhoun's own pen layout: triangular cells, tunnels and box levels. It ended on 2026-11-13. The final replica has 10 of 20 pen targets inside and the arc in 45 of 48 fresh-seed runs, but the arc comes late and the behavioural categories never appear. The frozen 2m colony stays the reference. |
| **Record fit** (U-1, U-3, U-4) | Calhoun's pen fitted to the record's 14 population and timeline numbers alone (`docs/RECORD_FIT.md`). It failed its preregistered validation on 2026-11-19: the chosen member has 8 of 14 inside on 48 fresh seeds (12 needed) and the arc in 28 of 48 runs (43 needed). U-1 had counted adults from sexual maturity; Calhoun's adults are 131 days or older. Refitted with his count (U-3, `docs/RECORD_FIT_2.md`), the rule chose the same member and failed again: 9 of 14, and the arc in 28 of 48. On the same seeds the final replica has 11 of 14 and the arc in 46, and it stays the app's Universe 25. A third fit chose among all 68 members already run, by the bar's own measure on 48 training seeds (U-4, `docs/RECORD_FIT_3.md`); none came near the bar, and every candidate's last conception came late. A model change, the deprived generation (U-5, `docs/DEPRIVED_GENERATION.md`, off by default), gives the record's withdrawn share and a slower decline, but reproduction then ends later, not earlier; its revision 1 reaches N@960 = 1,652 but not the end of reproduction. The frozen colony, whose breakdown is colony-wide, is the one model that ends reproduction on time. Revision 2 makes rejection colony-wide: it fires on day 430 (record about 437), but the categories overshoot, and young in boxes without a nursing-role mother escape and keep the colony breeding. Revision 3 closes that hole, and the last conception comes near the record (969). But young survive almost as long, so the phase without surviving young never forms. Revision 4 adds the frozen colony's colony-wide breakdown stress: the last surviving birth comes forward (922 → 866) and the peak falls to 2,311, but the phase without surviving young is still 70 days (150 needed). Revision 5 also takes the frozen colony's erosion threshold: the peak becomes the record's (2,190) and the withdrawn share comes into range, but young survive to about day 900, because the thinning colony's stress falls below that threshold. The line stopped there (2026-11-25); the deprived generation stays in the code, off by default, as a partial account. |
| **Viewer** (phase 3) | Plan and 3D views, recordings and live runs, and a dashboard (`viewer/`; section "Viewer" below). |
| **Play emergence** (phase 4) | Learned and evolved agents, with no play reward and detectors used only for evaluation. H-d to H-l have been read, and none gives evidence of play either way (hero figure, panel d). The scarcity line stopped on 2026-11-16. |

The lab's working notes (full state, dated results and the preregistered hypotheses) are kept in a
private log and are not part of this repository. Citations such as "NOTES 2026-11-19" or "PLAN §15"
refer to dated entries in that log; the design and results that matter for the code are in `docs/`.

## How close is the reference colony to the original?

Close in numbers, simplified in form. The reference model keeps Calhoun's sizes and capacities
but not his layout, and its population curve matches the record because it was fitted to it.

| | Calhoun's pen | reference model | replica v2 |
|---|---|---|---|
| pen | 101 × 101 in, walls 54 in | the same size; walls only bound it | the same |
| 16 cells | triangles from the wall to the centre | a 4 × 4 grid of squares | triangles |
| 256 nest boxes | four levels up mesh tunnels | points on the floor | four levels, as labels; no climbing |
| food and water | a hopper (25 at a time) and a water platform per cell | a point per cell, unlimited | hoppers and platforms with their capacities |
| playground | none | balls, tunnels and ramps in the centre | none |
| space | three dimensions; mice climb | a plane | a plane |
| events | founder males lost early; food moved out of the boxes near day 160; about 150 mice removed after day 1,000 | none of these | the food move |

Why the match is weaker than it looks:
- **Fitted, not predicted.**
  - The parameters were tuned to the record's landmarks on other seeds.
  - The 48-seed check (11 of 15 inside) shows that the fit holds across chance. It does not
    show that the model predicts Universe 25.
  - Of 56 parameters the landmarks pin down about 8 directions, so many settings fit as well
    (Morris screen).
- **Closer to the original fits worse.** These are medians on 12 training seeds.
  - With the playground off, as in Calhoun's pen, the same biology has 889 mice on day 315
    (record 620) and peaks on day 482 (record 560).
  - In Calhoun's own layout it runs about 190 days early: 1,821 mice on day 315 and the peak on
    day 372.
- **The behaviour does not match.**
  - Refitted in Calhoun's layout, the final replica rises and collapses in 45 of 48 fresh-seed
    runs, but only 10 of its 20 targets fall inside.

    | target | record | replica |
    |---|---:|---:|
    | animals that never fought or mated, day 800 | 53 % | 0 % |
    | withdrawn, day 560 | 32 % | 11 % |
    | brood groups | 14 | 28 |
    | male share, day 315 | 0.40 | 0.49 |
    | last surviving young | day 600 | day 687 |

  - The reference colony was never fitted to these. Its withdrawn share is 52 % at its peak;
    the definitions differ from Calhoun's.
- **The collapse is built in.** Young raised in a broken colony never recover, as in Universe
  25. Other rodent colonies recovered when thinned or moved (`docs/PRIOR_WORK.md`).

So the reference colony is a simplified colony fitted to Calhoun's population curve. It is a
substrate for the play experiments, not evidence about why Universe 25 collapsed.

Sources, in NOTES:
- 2026-11-09: Tier 1 and the Morris screen;
- 2026-11-11: replica M1;
- 2026-11-13: the end of replica v2;
- 2026-11-17: the hero figure.

## Why

The closest models of Universe 25 reproduce the population curve's shape. They use hand-set phases (RatUtopia, Mantzaris 2025), a curve fit (Roman 2025) or parameter sweeps (Gwizdałła & Duś 2026; Carucci et al. 2026), and none instruments play. DeepMind Gathering shows aggression under scarcity / peace under abundance, but agents cannot play. This repo builds the environment substrate for asking whether **play-like behavior emerges under abundance** and can be scored with Burghardt’s criteria / a provisional PlayScore (unvalidated).

## Earlier Universe 25 research

`docs/PRIOR_WORK.md` summarises it, with references. In short:
- **One colony.** Calhoun's collapse to near-extinction was seen once, and no independent study
  has repeated it.
- **Recovery elsewhere.** The nearest attempts levelled off or recovered:
  - Kessler 1966: crowded mice stabilised, and re-paired mice bred again;
  - Petrusewicz 1957 and 1963: moving or thinning a confined population restarted growth;
  - Terman 1968 and 1973: deermice recovered once removed;
  - Hammock 1971: the one thinned group recovered in part.

  Only Marsden's transfers, from Universe 25 itself, support irreversibility. Here it is a
  model assumption (NOTES "Phase 2m").
- **A brake, not an end.** Rodent studies support a density brake on breeding (Christian,
  Southwick, Lloyd & Christian).
- **People.** In human studies, household crowding mattered and area density barely did. The
  outcome was withdrawal more often than violence (Galle et al. 1972, Freedman 1975, Regoeczi
  2008; crowded rhesus monkeys, Judge & de Waal 1993).
- **History.** Historians trace how the "behavioral sink" outran Calhoun's own later programme
  (Ramsden & Adams 2009; *Rat City* and *Dr. Calhoun's Mousery*, both 2024).

## Stack

| Layer | Choice | Why |
|---|---|---|
| Language | Python 3.11+ | Lab standard; uv/pip friendly |
| Agent store | Structure-of-arrays (NumPy host; Warp/Torch device select) | Scales to thousands of mice; Warp confirmed on RTX 5080 sm_120 |
| Config | pydantic + YAML | Typed, hydra-free (shared env has no hydra) |
| Metrics | Parquet (pyarrow, zstd) | Columnar, WebGPU-streamable snapshots alongside |
| RNG | `numpy.random.Generator` seeded | Deterministic CPU trajectories |

## Quick start (research engine)

```powershell
# from repo root; uses a Python with numpy/pydantic/pyyaml/pyarrow
$env:PYTHONPATH = "$PWD\src"
python main.py --seed 7000 --out _output\smoke --config configs\smoke.yaml --days 30
python tests\run_tests.py
python scripts\calibrate.py --metrics _output\smoke\metrics.parquet --out _output\smoke\calibration.json --run-json _output\smoke\run.json
```

## Viewer

A local colony viewer (phase 3, TASKS P2-1 / P2-2) has these parts:
- **Pen view:** the pen from above (cells, nest boxes, food and water, the playground and its
  objects, every mouse).
- **3D view:** the same frames in 3D, with every mouse at real scale (below).
- **Control panel:** recordings, live runs, layers, colours and roles.
- **Transport:** with Calhoun's phases on the timeline.
- **Inspector:** follows one mouse.
- **Dashboard:** population against Calhoun's census, roles, births and deaths, stress,
  playground share, and cell density over time.

It has light ("paper") and dark themes.

```powershell
$env:PYTHONPATH = "$PWD\src"
# the reference colony: a frame a day for 1,600 days, every tick in four one-day windows
python scripts\viewer_record.py --name ref_7000 --fine 150:1,450:1,750:1,1100:1
# the phase-4 substrate with ball physics: every free-time sub-step in two one-day windows
python scripts\viewer_record.py --name substrate_7000 --days 420 --free-substeps 12 --ball-physics --fine 300:1,400:1
# the replica v2 pen (Calhoun layout), for the 3D view
python scripts\viewer_record.py --name replica_7000 --config configs\replica_v2.yaml --days 900 --fine 150:1,300:1,450:1
# serve it on 127.0.0.1 only, then open http://127.0.0.1:8765/
python scripts\viewer_serve.py
```

- **Recording** plays a `.u25` file from `_output/viewer/`, or one dropped on the window.
- **Live run** steps the simulator on this machine and streams frames as they are made. You
  choose:
  - preset: reference, scarce, or replica v2 pen;
  - seed and days;
  - backend: NumPy, or Warp on the GPU;
  - playground, sub-steps K and ball physics;
  - one frame per day, tick or sub-step.
- **Capture only reads the simulator.** A recorded or live run is the run `main.py` makes from
  the same config and seed (`tests/test_viewer.py`).
- **The Warp path is not the calibrated colony**: its mortality and cell kernels are not at
  parity with NumPy.
- **3D view** (View: 3D, or `?view=3d` in the address): the pen in three.js, loaded from
  cdn.jsdelivr.net on first use.
  - Every mouse is drawn at real scale as a procedural albino mouse (the founders were
    BALB/c), sized by age and facing the direction of its last move. Feet and tail move only
    with the drawn displacement.
  - The simulator is planar, so heights are drawn. A mouse at its own box is drawn in it, at
    the box's level in the Calhoun layout. In that layout a mouse at a hopper or a water
    platform is drawn on it.
  - The Calhoun layout uses the record's sizes where it gives them; NOTES (2026-11-17) lists
    what the drawing chooses.
  - Camera: drag to orbit, right-drag to pan, wheel to zoom. Presets: Overview, Top and Floor;
    a double-click returns to the overview. The walls on the camera's side are drawn in
    outline.
- Phases A–D are Calhoun's, shaded on the record's days. V and G are unvalidated and eval-only.
- Keys:
  - Space: run or pause
  - ← / →: previous or next frame
  - Home / End: start or latest frame
  - `[` / `]`: slower or faster
  - F: follow the selected mouse
  - Esc: clear the selection
- **Save image** (View section) writes the current view as a PNG to `_output/figures/`.
  `?rec=ref_7000&shot=hero` renders panel a of the hero figure; `docs/FIGURES.md` has the
  steps.
- The charts load uPlot and the 3D view loads three.js from cdn.jsdelivr.net; the fonts come
  from Google Fonts. Without them the plan view still runs, and the charts and the 3D view say
  what is missing.

## App

The viewer and its live runs as one program, for people without the research setup (TASKS U-2).

```powershell
pip install -e .        # once, in the repo
universe25-app          # or: python -m universe25.app
```

- It serves the viewer on 127.0.0.1 only and opens the browser on the live-run panel.
- The first preset is **Universe 25: Calhoun's pen**. Pick a seed, press Start run, and the
  colony is simulated on this machine and streams to the viewer, at 20 days a second by
  default.
  - It is the final replica of replica v2. The record fit (`docs/RECORD_FIT.md`, TASKS U-1)
    and its refit with Calhoun's adults (`docs/RECORD_FIT_2.md`, U-3) failed their validations
    on 2026-11-19, so it stays.
  - Under the preset, the page says how close it comes to the record and what it misses.
- The reference colony, the unfitted Calhoun pen and the scarce arm are still there.
- From the repo, recordings and runs go to `_output/`.
- **A Windows program that needs no Python**: `scripts/build_app.py` builds it with PyInstaller
  in a separate build venv (the script says how).
  - It ships a sample recording and keeps recordings and runs in `%LOCALAPPDATA%\Universe25`.
  - It runs the NumPy path only.
  - It is not built: it was to be built only if the record fit passed.
- The 3D view and the charts still load three.js and uPlot from cdn.jsdelivr.net.

## World

- Pen: **101 × 101 inches**, **16 cells**, **256 nests**, food + water per cell (Calhoun design capacity 3840).
- **Playground** (configurable AABB, default center): balls, tunnels, ramps. Toggle `--playground on|off`.

## Mouse biology

Every animal also carries a body weight and a coat genotype (`src/universe25/agents/body.py`).
- **Weight.**
  - The growth curve per sex is fitted to the Jackson Laboratory
    [BALB/cJ body-weight chart](https://www.jax.org/jax-mice-and-services/strain-data-sheet-pages/body-weight-chart-000651)
    (stock 000651), within 0.6 g, from an assumed birth weight of 1.3 g.
  - Condition (energy, hunger, stress), pregnancy (about half again by term), lactation and a
    late-life decline move the weight. These terms are assumptions, set in the `body` section
    of the config.
- **Coat colour.**
  - Three loci with Mendelian inheritance: agouti (A/a), brown (Tyrp1, B/b) and albino (Tyr,
    C/c).
  - Calhoun's founders were BALB/c, A/A b/b c/c (coat loci
    [Tyr^c, Tyrp1^b](https://taconic.com/mouse-model/balbc-nude)), so every mouse is albino, as
    in the record.
  - Two variants give coloured colonies: `coat.founders: cb6_cross` (BALB/c females × C57BL/6
    males, a/a B/B C/C) and `wild_type`.
- **The calibrated colony is unchanged.**
  - Weight and coat have their own random stream and write no agent field, so the frozen colony
    and its golden hashes are bit-identical (`tests/test_body.py`).
  - `body.weight_effects: true` lets weight act on fights (the heavier wins more often), on
    conception and litter size (thin females breed less), and on survival (emaciation). It is
    uncalibrated.
- **In the 3D view** each mouse is drawn at its weight, with:
  - girth from its condition;
  - a belly in pregnancy;
  - its coat colour;
  - bite wounds;
  - bare patches under stress (not on the withdrawn, whom Calhoun described as sleek).
- **Recordings and live runs** take `--coat` and `--weight-effects` (viewer_record) or the
  matching controls in the live-run panel.

## Calibration targets (Calhoun 1973, Death Squared)

| Landmark | Target | Definition used |
|---|---|---|
| First litters | ~day 104 (contested: Calhoun 1971 and his figures give 50–65; see `docs/RESEARCH_DIGEST.md`) | first day with a birth |
| N at day 315 | ~620 | |
| Peak | ~2200 at ~day 560 | `peak_day` = day of the 31-day running-mean maximum of N (the census maximum, plateau-robust; the first day at ≥ 97 % of max marks the start of the plateau and is reported as `peak_day_97pct`) |
| Last surviving young | ~day 600 | cessation of surviving births: last birth day on which the 30-day rate of births that reach weaning is still ≥ 5 % of its maximum (the strict latest-weaned-pup day is also reported; it is set by single lucky survivors) |
| Decline | thereafter | slow: N = 2056 at day 736, 122 at day ~1444, 27 at day 1588 (N@1444 and N@1588 reported from 1600-day runs; old-age deaths follow a per-individual lifespan, 780 ± 150 d; both counts were taken after ≈ 150 mice had been removed after day 1000, so a run without removal sits above them). Reported-only record points: 1871 at 811, ≈ 1650 at 960, 100 at 1471, doubling times 55 d (phase B) / 145 d (phase C) |

Also reported (not in the canonical mean error): N@736 = 2056, 150 adults (+470 immatures) at
day 315, last conception ≈ day 920 (measured as the rate-based cessation of conceptions, like
surviving births; the strict last-conception day is reported alongside). Calhoun's adults are 131
days or older, his age categories' adults; the frozen calibration's loss counted adults from
sexual maturity, and the predictive check now counts them as Calhoun did (NOTES 2026-11-19).

Collapse is **emergent**: density → stress → neglect / litter abandonment / breeding suppression,
plus a developmental `competence` trait that young lose under crowding — or anywhere in the
colony once its social organisation has broken down — and keep for life
(Calhoun's "beautiful ones"; Marsden 1972 showed the deficit persisted after transfer), an
irreversible post-weaning loss of maternal capacity under sustained stress (Calhoun's phase C/D
mothers that attacked and expelled their young while conceptions went on) and its male
counterpart, a loss of courtship capacity that ends conceptions (phase D). A social-breakdown
stress boost builds up with the weaned-population density (a ramp up to a threshold: the
behavioural sink), nursing is a relaxation toward satiety per nest box that crowding disturbs (a
reversible, density-graded loss of nursing effectiveness: Calhoun's phase-C infant mortality), and
starvation is lethal within days. Conception is a once-per-day process and agents hold each
decision for 1/6 day, so results do not depend on the tick resolution. No parameter names a
collapse day.
`calibration.json` reports honest error; the current fit and its misses are summarised in "How close is the reference colony to the original?" above.

Calibration (CMA-ES) runs from the repo-local `.venv` (has optuna; the shared lab venv does not):

```powershell
.venv\Scripts\python.exe scripts\calibrate_optuna.py --seed 7000 --trials 224 --popsize 14 --workers 14 --sigma0 0.1 --days 1200 --x0 configs\calibrated_calhoun.yaml --out _output\calib_cma
```

## Metrics (per log window)

Population, role counts, playground occupancy, free-choice preference **V**, action entropy, provisional PlayScore parts **F, V, D, S, G** (labelled `*_unvalidated`).

PlayScore (gan formalization, **not validated**): `G · (1−|F|) · V · D · S`. Agents never optimize it.

## Repo layout

```
configs/          default.yaml, smoke.yaml
src/universe25/   sim, world, agents (state, policy hook), metrics, io
tests/            geometry, determinism, conservation, biology guards + Warp parity (__main__ runner)
scripts/          calibrate.py, calibrate_optuna.py, benchmark_backends.py, viewer_*.py,
                  hero_figure.py
viewer/           colony viewer (static HTML / JS; scripts/viewer_serve.py serves it)
_output/          runs (gitignored)
docs/             TASKS.md, PHASE4_DESIGN.md (learning agents, detectors), RESEARCH_DIGEST.md (record + literature), NVIDIA_STACK.md,
                  PRIOR_WORK.md (earlier Universe 25 research), FIGURES.md (figure registry)
docs/figures/     hero.png and hero.json, phase4_ledger.yaml (panel d), src/ (the renders of panel a)
docs/booklet/     universe25_booklet.pdf, printed from docs/booklet.html by scripts/booklet.py
```

## References

- Calhoun JB (1973). Death Squared. *Proc R Soc Med*. [PMC1644264](https://pmc.ncbi.nlm.nih.gov/articles/PMC1644264/)
- Calhoun JB (1971). Space and the Strategy of Life. In Esser (ed.), *Behavior and Environment*, 329–387 — first surviving litters at 50 d; five-universe series
- Marsden HM (1972). Crowding and Animal Behavior. In Wohlwill & Carson (eds.) — censuses 1871 @ 811, ≈ 1650 @ 960; transfer experiments
- Kessler A (1966). Rockefeller PhD thesis — crowded mouse populations stabilised and resumed reproduction when re-paired (the non-replication)
- Keramati M & Gutkin B (2014). Homeostatic reinforcement learning. *eLife* 3:e04811 — the drive-reduction reward used in phase 4
- Burghardt GM (2005). *The Genesis of Animal Play*; Burghardt (2014) *Anim Behav Cogn* 1(2):90–98 — the five criteria, surplus resource theory
- Full list with URLs: `docs/RESEARCH_DIGEST.md` part E
- RatUtopia (Mantzaris 2025) — [mantzaris/RatUtopia](https://github.com/mantzaris/RatUtopia), [arXiv:2508.08587](https://arxiv.org/abs/2508.08587)
- Mouse utopia model (Gwizdałła & Duś 2026, *Entropy* 28(2):169) — [PMC12939635](https://pmc.ncbi.nlm.nih.gov/articles/PMC12939635/); the repository [tomgwizd/Mouse-utopia-model](https://github.com/tomgwizd/Mouse-utopia-model) holds data, not code
- Earlier Universe 25 research in full (Calhoun's programme, follow-ups, human crowding, histories, models): `docs/PRIOR_WORK.md`
- Leibo et al. 2017. Multi-agent Cooperation and the Emergence of (natural) Selection. [arXiv:1702.03037](https://arxiv.org/abs/1702.03037) (Gathering)
- Auerbach, Kanarek & Burghardt 2015. To play or not to play? [doi:10.1177/1059712315611188](https://doi.org/10.1177/1059712315611188)
- Learning to Play — [arXiv:1802.07442](https://arxiv.org/abs/1802.07442)
- Smallville — [arXiv:2304.03442](https://arxiv.org/abs/2304.03442)
- Project Sid — [arXiv:2411.00114](https://arxiv.org/abs/2411.00114)
- Melting Pot — [google-deepmind/meltingpot](https://github.com/google-deepmind/meltingpot)
- Neural MMO — [neuralmmo.github.io](https://neuralmmo.github.io/)

## License

MIT (`LICENSE`). Not affiliated with Calhoun’s estate or NIMH.


## NVIDIA stack

Warp is the core. See [docs/NVIDIA_STACK.md](docs/NVIDIA_STACK.md).

```powershell
python scripts\probe_nvidia.py
# Nsight (when using --backend warp --device cuda):
# nsys profile -o _output/nsys/u25 python main.py --seed 7000 --out _output\nsys_run --backend warp --device cuda --days 5
```

Integrated: Warp, PyTorch CUDA NVTX hooks, CUDA Graph scaffolding, Newton stub, USD (`pxr`) pen export.  
Planned: Warp tick kernels + CUDA Graph capture, Newton rigid playground, Isaac Lab / Gymnasium vec env, Omniverse live session.


## Related repositories

- [Detector validation summary](docs/DETECTOR_VALIDATION_SUMMARY.md): how the Burghardt-criterion detectors are validated on synthetic classes.
- [ethical-research](https://github.com/ji-hun-git/ethical-research): a research-integrity skill with benchmarks and stored jury votes.
- [ai-agent-building-kit](https://github.com/ji-hun-git/ai-agent-building-kit): agent harnesses with release gates and a stored benchmark.

## Security and changelog

- Contributor guide: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security reporting and local-viewer scope: [SECURITY.md](SECURITY.md)
- Release and commit history: [CHANGELOG.md](CHANGELOG.md)
