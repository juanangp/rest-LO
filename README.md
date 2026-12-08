# rest-LO

Personal simulations of LiquidO with REST: this is not the official repository of the LiquidO collaboration.

Simulations of LiquidO (opaque scintillator crossed by wavelength-shifting fibres read by SiPMs) with
[rest-for-physics-toolkit](https://github.com/rest-for-physics-toolkit/rest-framework), the new version of
REST-for-Physics. It replaces the legacy simulations of
[juanangp/losimulations](https://github.com/juanangp/losimulations) (`liquidO.rml`, `liquidO.sh`,
`macros/Geant4ToSignal.C`): YAML configurations with `parameters` instead of environment variables, the
fibres in the Geant4 geometry, and the macro that converted the simulated events into tracks replaced by a
chain of processes (`TRestFibreReadout` and the light processes of the detector library: scintillation and
light collection). There are no experimental data yet: only simulations.

| File | Content |
|---|---|
| `geometry/` | The chamber (a cube of `chamberSize`, from z = 0, filled with the scintillator `material`) in its copper cover; the fibres (`fibreVolume`, polystyrene of 1 mm diameter) are placed inside the chamber by the entity `fibres`, the placements of the readout (`readouts/`). |
| `readouts/LiquidO.yaml`, `LiquidO.dec` | Fibre readout and its decoding; `readouts/LiquidO.root` and the placements of the fibres `readouts/LiquidO_Readout_fibres.xml` are generated from them by `readouts/generate.sh` (committed). |
| `simulations/liquidO.yaml` | restG4 simulation; parameter `generator` (Gammas, SolarAxions5MeV, SNAxions, CRY, chosen with a `select` block as the `if` of `liquidO.rml`), `material`, `chamberSize`, `coverSize`, `nEvents` and those of the generators (`energy`, `model`, `exposure`). |
| `simulations/physicsLists.yaml` | The physics lists, included by the restG4 configurations. |
| `simulations/distributions/SNGammas.root` | Energy of the gammas of the supernova axions (generator SNAxions). |
| `analysis/Geant4ToTracks.yaml` | restManager chain: quenching, scintillation, capture of the light by the fibres (parameter `capture`: `formula`, a Gaussian light ball of 10 mm, or `optics`, the response of restG4Optics), SiPMs, electronics, hits and tracks. |
| `geometry/FibreCell.gdml`, `simulations/FibreOptics.yaml` | Optical capture by a fibre with restG4Optics: a Y11 fibre (PMMA cladding) among its neighbours of the readout lattice in a cube of the scintillator, the response `fibre` of `simulations/optics/FibreOptics.root` (committed). |

The materials (v1.1, with the optical properties used by restG4Optics) are those of
[rest-common-materials](https://github.com/rest-for-physics-toolkit/rest-common-materials), read by URL
(downloaded once and cached in `$REST_HOME/.rest/download`). The fibre readout is `readouts/LiquidO.root`
(readout `LiquidO_Readout`: fibres along Y and along X of pitch 20 mm in alternated layers 10 mm apart, in a
box of 1500 mm, dummy identity decoding), with the placements of its fibres in the geometry
(`readouts/LiquidO_Readout_fibres.xml`), both committed and generated from `readouts/LiquidO.yaml` and
`LiquidO.dec` by `rest-LO/readouts/generate.sh 2>&1 | tee readouts.log` (again after a change of them).
Another chamber size needs another readout (`chamberSize` and the readout must have the same size).

## Chain

The commands below are launched from the directory of the outputs, e.g. the parent of this repository (the
geometry and the distributions are relative to the YAML, the outputs to the launch directory). The `.root`
and `.log` files are not committed (`.gitignore`), except the distributions.

```bash
# 1. A simulation
restG4 rest-LO/simulations/liquidO.yaml --set generator=Gammas --set energy=10 --set nEvents=100 \
    2>&1 | tee sim.log

# 2. From the simulated events to tracks
restManager --c rest-LO/analysis/Geant4ToTracks.yaml --i Run<number>_restG4_Gammas_10MeV_1500mm_<user>.root \
    2>&1 | tee tracks.log
```

To change the parameters of the light, edit `analysis/Geant4ToTracks.yaml`: `lightYield` and the
`scintillation` time profile (per particle) of the liquid, the `wls` response of the fibres (`Y11`:
attenuation and speed along them, re-emission time, `endReflectivity` of the mirrored end not read) and, in `lightCollection`, `captureProbability` (the
capture by a fibre, a formula of the distance to it in mm, or `"file.root:graph"` from an optical simulation
of Geant4) and the `quantumEfficiency` of the SiPMs, and in `photosensor` the response of the SiPMs:
`timeJitter` and `gainSpread`, and commented, to be measured, dark counts, crosstalk, afterpulses and the
saturation of the cells. `lightCollection` gives each photoelectron its time, `photosensor` a hit per
avalanche with its time and charge, and `hitsToSignal` collects them in the channels. The LiquidO fibres
are read at both ends or at one end with the other one reflective; the readout reads them at one end
(`readoutEnd`): half of the light captured goes directly to the read end and half is reflected at the
other end (with `readoutEnd: "both"` that half goes to the channel of the other end). Only the tracks and the analysis tree are stored
(`outputEventStorage: false` of the pipeline; `true` also stores the photoelectrons, the signals and the raw
signals, slower and larger), and `maxDistance` (30 mm, 3 sigma of the light ball; 60 mm with `capture=optics`, whose tail is longer) limits the fibres that
capture the light of a deposit, most of the processing time. The fibres must not intersect: the two
families are 10 mm apart in Z.

### Optical capture by the fibres

The capture of the light by a fibre versus the distance to it can be computed with the optical physics of
Geant4 (restG4Optics, of the restG4 package) instead of the Gaussian light ball: a wavelength-shifting fibre
(Y11 core, PMMA cladding, `fibreDiameter`) in a cube of the scintillator (`geometry/FibreCell.gdml`), among the
neighbouring fibres of the readout lattice (the parallel fibres of its family, 20 mm apart in the layer and
between layers, and the crossing fibres of the layers 10 mm away), which take their share of the light: the
capture of each fibre is then applied independently in the pipeline. The optical properties are those of
rest-common-materials (refractive indices, absorption and scattering lengths, emission and WLS spectra:
placeholders to be measured, mainly the scattering of the opaque scintillator). The response
is the probability that a photon produced at a distance r from the fibre leaves it by one of its ends, the
`captureProbability` of `lightCollection`; the transport along the fibre is still the `wls` response of Y11.
The response is computed once and committed (`simulations/optics/FibreOptics.root`, the default
`opticsResponse` of `Geant4ToTracks.yaml`), and the pipeline stores the curve used (`responses` of the
process); `restG4Optics` computes it again after a change of the cell or of the optical properties:

```bash
restG4Optics rest-LO/simulations/FibreOptics.yaml --set overwrite=true --threads 8 2>&1 | tee fibreOptics.log
restManager --c rest-LO/analysis/Geant4ToTracks.yaml --i Run<number>_restG4_<tag>_<user>.root \
    --set capture=optics 2>&1 | tee tracks.log
```

The scale of the light (`quantumEfficiency`, `lightYield`) is to be tuned again with data: the formula kept
the 0.4 photoelectrons per keV of the legacy macro.

### Cosmic rays with CRY

The generator `CRY` simulates the showers of CRY, generated by restG4 during the simulation (restG4 built with
CRY): each event is a shower with all its particles, with their times. The showers start on a horizontal
square of 3 m (`subBoxLength`) centred above the chamber, at y = 800 mm, and go down along -Y. The options of
CRY are in the section `cry` of `liquidO.yaml` (class `TRestGeant4CRY`; the generator only places the
square): the particles returned, the site (`latitude`, `altitude`, `date`), `subBoxLength` and
`maxExposureTime`. The simulation stops at `nEvents` or when CRY has simulated the time `exposure`:

```bash
restG4 rest-LO/simulations/liquidO.yaml --set generator=CRY --set nEvents=100000 2>&1 | tee sim.log
restG4 rest-LO/simulations/liquidO.yaml --set generator=CRY --set nEvents=0 --set exposure="1 h" \
    2>&1 | tee sim.log                                                    # only the exposure stops it
```

The output stores the exposure simulated (`TRestGeant4Metadata::GetCRYExposureTime`, us), to normalize to a
rate.

Only some particles: `particles` of the section `cry` lists those returned by CRY, of `muons`, `neutrons`,
`protons`, `gammas`, `electrons` (electrons and positrons), `pions` and `kaons` (all by default). The showers
keep only those particles, and the exposure is the same (the time simulated by CRY does not depend on the
particles kept), so the rates of each kind can be compared. E.g.

```yaml
    particles: ["muons"]                  # only the muons
    particles: ["neutrons"]               # only the neutrons
    particles: ["gammas", "electrons"]    # the electromagnetic component
    particles: ["muons", "neutrons"]      # muons and neutrons
```

## Differences with the legacy simulations

- The cover and the chamber are centred at the same point (legacy: the chamber 0.05 mm higher).
- The cosmic rays are the showers of CRY (generator `CRY`), instead of single muons (`CosmicMuons`) or
  neutrons (`CosmicNeutrons`) from analytic distributions shot from the sphere of the whole world.
- The fibres are dead material in Geant4: the energy deposited in them gives no light.
- The quenching follows Birks law (kB = 0.1 mm/MeV) instead of a factor 0.1 for the ions.
