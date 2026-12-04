<div align="center">

<img src="images/odd_tech_light.svg" alt="Open Data Detector" width="520" />

# The Open Data Detector

**A realistic, open, HL-LHC–style detector for the next generation of reconstruction algorithms.**

[![License](https://img.shields.io/badge/license-MPL--2.0-blue.svg)](https://github.com/OpenDataDetector/OpenDataDetector/blob/main/LICENSE)
[![DD4hep](https://img.shields.io/badge/DD4hep-compatible-success)](https://dd4hep.web.cern.ch/dd4hep/)
[![ACTS](https://img.shields.io/badge/ACTS-integrated-orange)](https://acts-project.github.io)
[![Geant4](https://img.shields.io/badge/Geant4-ready-9cf)](https://geant4.web.cern.ch)

[**Quick start**](#-quick-start) ·
[**Layout**](#-detector-layout) ·
[**Datasets (ColliderML)**](#-colliderml--data-releases) ·
[**Cite**](#-citing-the-odd) ·
[**Logos**](#-branding)

</div>

---

## ✨ What is the ODD?

The **Open Data Detector (ODD)** is a fictitious, experiment-agnostic silicon-tracking-and-calorimetry detector designed to look and behave like a real HL-LHC apparatus — without belonging to any one collaboration.

It is the successor to the **TrackML** geometry, built to support modern R&D in:

- 🧭 **Track reconstruction** — Kalman filtering, CKF, GNNs, transformers
- 🔬 **Detector simulation** — full Geant4 with realistic passive material
- 🤖 **End-to-end ML** — particle flow, jet tagging, low-level event reconstruction
- 📐 **Algorithm benchmarking** — a stable, shared baseline across the community

The [ACTS full-chain tracking example](https://github.com/acts-project/acts/blob/main/Examples/Scripts/Python/full_chain_odd.py) and the [ColliderML benchmark dataset](https://opendatadetector.github.io/ColliderML/) both use the ODD.

---

## 🧱 Detector Layout

The ODD is organized as a **modular, staged DD4hep description** — load only what you need.

| Stage | Composition | Inspired by |
|---|---|---|
| 🟦 **Inner Tracker** | High-resolution pixels → "strixel" modules → 2D strip layers | ATLAS Phase-2 ITk |
| 🌀 **Solenoid** | 3 T central field, 0.5 T outer field | Central field between the ATLAS and CMS values |
| ⚡ **ECal** | 48 layers, tungsten absorber, 5.1 × 5.1 mm² silicon readout cells | FCC-ee detector proposals |
| 🔥 **HCal** | 36 layers, steel absorber, 30 × 30 mm² scintillator cells | CMS HGCal, CLD, AHCAL, SiD |
| 🧲 **Muon system** | Gas-tube chambers in the barrel and endcaps | LHC general-purpose detectors |

ColliderML Release 1 used the tracker and calorimeters and records timing information for tracker hits and calorimeter hit contributions. The muon system is part of the current detector geometry. [Release 1 detector description](https://arxiv.org/html/2512.15230v1#S3.SS2) · [Muon geometry](https://github.com/OpenDataDetector/OpenDataDetector/blob/main/xml/detectors/MuonSystem.xml)

### Subdetector files

```
xml/
├── OpenDataDetector.xml              # full detector (backward-compatible)
├── OpenDataDetectorDefs.xml          # global defs, materials, field constants, envelopes
├── OpenDataDetectorActsSupport.xml   # ACTS material binning
├── OpenDataDetectorTracker.xml       # beampipe + pixels + strips + solenoid
├── OpenDataDetectorField.xml         # solenoid magnetic field
├── OpenDataDetectorCalorimeter.xml   # ECal + HCal
└── OpenDataDetectorMuonSystem.xml    # muon stage
```

---

## 🚀 Quick Start

### Build

From the [detector repository](https://github.com/OpenDataDetector/OpenDataDetector), activate your DD4hep environment (version 1.27 or later, with ROOT). Geant4 is used for full simulation.

```shell
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="$PWD/odd-install"
cmake --build build
cmake --install build
source odd-install/bin/this_odd.sh
```

### Visualize the full detector

```shell
geoDisplay -input xml/OpenDataDetector.xml
```

### Compose subsystems on the fly

Tracker only:
```shell
geoDisplay -input xml/OpenDataDetectorDefs.xml \
           -input xml/OpenDataDetectorTracker.xml
```

Tracker + calorimeter:
```shell
geoDisplay -input xml/OpenDataDetectorDefs.xml \
           -input xml/OpenDataDetectorTracker.xml \
           -input xml/OpenDataDetectorCalorimeter.xml
```

Full staged geometry with the solenoid field:
```shell
geoDisplay -input xml/OpenDataDetectorDefs.xml \
           -input xml/OpenDataDetectorTracker.xml \
           -input xml/OpenDataDetectorCalorimeter.xml \
           -input xml/OpenDataDetectorMuonSystem.xml \
           -input xml/OpenDataDetectorField.xml
```

Or explore interactively with `geoPluginRun`:

```shell
geoPluginRun -input xml/OpenDataDetector.xml -interactive \
             -plugin DD4hep_GeometryDisplay -level 8
```

---

## 📊 ColliderML — Data Releases

ColliderML Release 1 uses the ODD to simulate proton–proton collisions at √s = 14 TeV. The [release paper](https://arxiv.org/abs/2512.15230) describes one million events across ten high-pileup channels (⟨μ⟩ = 200), plus samples without pileup and single-particle samples.

- 🧪 **Standard Model** — tt̄, Z→e⁺e⁻, Z→μ⁺μ⁻, di-Higgs, diphoton, multijet and gluon-fusion Higgs production
- 🧪 **Beyond the Standard Model** — supersymmetry, Z′ and Hidden Valley
- 🧰 **Generation** — MadGraph5_aMC@NLO for Standard Model hard scattering at LO or NLO depending on the process, Pythia 8 for BSM generation and parton showers
- 🧱 **Simulation and reconstruction** — Geant4 detector simulation, digitization and ACTS combinatorial Kalman filter tracking
- 📦 **Data access** — EDM4hep ROOT production output is converted to Parquet for the [public release on Hugging Face](https://huggingface.co/datasets/CERN/ColliderML-Release-1).

See the [ColliderML documentation](https://opendatadetector.github.io/ColliderML/) for download tools and tutorials.

---

## 🧩 Use with ACTS

The [ACTS Python full-chain example](https://github.com/acts-project/acts/blob/main/Examples/Scripts/Python/full_chain_odd.py) loads the ODD and its material map. Use the example shipped with your ACTS version for the matching Python API.

```python
import acts
from acts.examples.odd import getOpenDataDetector, getOpenDataDetectorDirectory

odd_dir = getOpenDataDetectorDirectory()
material_map = odd_dir / "data/odd-material-maps.root"
detector = getOpenDataDetector(
    odd_dir=odd_dir,
    materialDecorator=acts.IMaterialDecorator.fromFile(material_map),
)
tracking_geometry = detector.trackingGeometry()
```

The [detector repository](https://github.com/OpenDataDetector/OpenDataDetector/tree/main/config) provides configuration files for digitization (`odd-digi-smearing-config.json`) and seeding (`odd-seeding-config.json`).

---

## 🎨 Branding

Logo assets live under [`logos/`](https://github.com/OpenDataDetector/OpenDataDetector/tree/main/logos).

| Variant | Use case |
|---|---|
| <img src="https://raw.githubusercontent.com/OpenDataDetector/OpenDataDetector/main/logos/odd_tech_light.png" alt="ODD tech light" width="220" /> | **Tech / light** — high-contrast treatment for documentation, slides, and print |
| <img src="https://raw.githubusercontent.com/OpenDataDetector/OpenDataDetector/main/logos/odd_retro_80s.png" alt="ODD retro 80s" width="220" /> | **Retro / synthwave** — neon lockup for informal or campaign-style use |
| <img src="https://raw.githubusercontent.com/OpenDataDetector/OpenDataDetector/main/logos/odd_console_data.png" alt="ODD console data" width="220" /> | **Console / data** — terminal-style treatment for tooling, demos, and hacker-lab contexts |

---

## 📚 Citing the ODD

- **ODD geometry software** — Cite the version of OpenDataDetector used in your work. The [Zenodo software archive](https://doi.org/10.5281/zenodo.21398182) lists releases with version-specific DOIs.
- **ODD tracking system** — Paul Gessinger-Befurt, Andreas Salzburger and Joana Niermann, “The Open Data Detector Tracking System,” *Journal of Physics: Conference Series* **2438**, 012110 (2023). [DOI](https://doi.org/10.1088/1742-6596/2438/1/012110)
- **ACTS software** — Xiaocong Ai et al., “A Common Tracking Software Project,” *Computing and Software for Big Science* **6**, 8 (2022). [DOI](https://doi.org/10.1007/s41781-021-00078-8)
- **ColliderML dataset paper** — Doğa Elitez et al., “ColliderML: The First Release of an OpenDataDetector High-Luminosity Physics Benchmark Dataset” (2025). [arXiv:2512.15230](https://arxiv.org/abs/2512.15230)

---

## 🤝 Contributing & Community

The ODD lives at [**github.com/OpenDataDetector/OpenDataDetector**](https://github.com/OpenDataDetector/OpenDataDetector). Contributions, issues, and pull requests are very welcome — particularly:

- Subdetector refinements (muon system, timing layers)
- Material map improvements
- New benchmark scenarios for ColliderML releases

Report detector issues in the [GitHub issue tracker](https://github.com/OpenDataDetector/OpenDataDetector/issues).
