

<h2 align="center">Paranoidgrinch</h2>

<p align="center">
  Game systems and scientific software. I write RogueDeck Core, a deterministic engine for roguelike deckbuilders,
  and Bureaucrats &amp; Broomsticks, the game built on it. At CologneAMS I write the software that runs and models a
  laser-assisted accelerator mass spectrometry experiment.
</p>

<p align="center"><a href="https://moonvineforge.com">moonvineforge.com</a> · <a href="https://moonvine-forge.itch.io/bnb-alpha">Bureaucrats &amp; Broomsticks on itch.io</a></p>

<p align="center"><a href="https://committers.top/germany"><img src="https://user-badge.committers.top/germany/Paranoidgrinch.svg" height="20" alt="committers.top ranking Germany"></a></p>

<p align="center">
  <img src="./images/roguedeck-core.jpg" width="100%" alt="RogueDeck Core: a card rule taken apart into When, If, Who, How much and What">
</p>

## Games

### [RogueDeck Core](https://github.com/Paranoidgrinch/RogueDeck-Core)

A deterministic C#/.NET engine for roguelike deckbuilders, independent of any game UI. Every mechanic is put
together from the same five questions (when, if, who, how much, what), so a new effect never needs a change to
the central resolver. The same seed and the same decisions always produce the same run, so runs can be
snapshotted, hashed, replayed and tested.

- Combat: effects, triggers, targeting, statuses, resources, modifier and interceptor pipelines
- Runs: characters, decks, relics, encounters, events, shops, generated multi-act maps, meta progression
- Tooling: scenario DSL, a bot that plays and replays whole runs, about 2,700 tests in CI

[RogueDeck Studio](https://studio.moonvineforge.com), an early browser editor for the engine, is still online but
no longer follows the current engine.

### Bureaucrats & Broomsticks

<p align="center">
  <img src="./images/bnb-banner.png" width="100%" alt="Bureaucrats &amp; Broomsticks: the title on yellowed paper beside the card back">
</p>

A satirical fantasy roguelike deckbuilder in which magic has been taken over by administration, and you are
applying for it anyway. A run leads through five acts, from the queues of the Old City Offices through the
Endless Archives, the Green Docket and the Licensing Labyrinth up to the Divine Ledger, on maps drawn anew each
time. Enemies show what they are about to do, elites guard the way, and gods wait at the end of it.

<p align="center">
  <img src="./images/bnb-applicants.jpg" width="100%" alt="The five playable characters with one card each: Insubordination, Quick as Lightning, Horseshoe over the Door, Final Demand and Black Sky">
</p>

<table>
  <tr>
    <td width="38%" valign="top">
      <img src="./images/bnb-act3-map.webp" width="100%" alt="The whole map of Act III, The Green Docket, with 57 rooms on winding forest paths">
    </td>
    <td valign="top">
      <img src="./images/bnb-fight-hedge-witch.jpg" width="100%" alt="A first fight with the Hedge Witch, her cooking pot under her portrait and five cards in hand">
      <img src="./images/bnb-fight-bureaucrat.jpg" width="100%" alt="A first fight with the Bureaucrat, today's and tomorrow's forms beside his portrait">
      <p>Left: Act III as one run laid it out, 57 rooms from the top of the sheet to the boss at its foot.
      Right: first fights with the Hedge Witch, who cooks cards into brews in her pot, and the Bureaucrat, who
      plays to the boxes of the day's form.</p>
    </td>
  </tr>
</table>

The game is in closed alpha for Windows and Linux on [itch.io](https://moonvine-forge.itch.io/bnb-alpha). The
page asks for a password; write to contact (at) moonvineforge.com to get it. More about the game, with its cards
to try out, at [moonvineforge.com](https://moonvineforge.com).

The game is split across four repositories:

| Repository | Content |
| --- | --- |
| [RogueDeck-Core](https://github.com/Paranoidgrinch/RogueDeck-Core) | combat and run engine, bot, replay |
| [bnb-content](https://github.com/Paranoidgrinch/bnb-content) | the game content, converted and validated into `game.roguedeck.json` |
| [bnb-godot](https://github.com/Paranoidgrinch/bnb-godot) | Godot 4 (.NET) frontend |
| [bnb-runs](https://github.com/Paranoidgrinch/bnb-runs) | recorded playtest runs (seed and decisions), replayable step by step |

The first version was a [Python terminal prototype](https://github.com/Paranoidgrinch/bureaucrats-and-broomsticks-v2)
with hardcoded mechanics. Its limits are the reason RogueDeck exists.

## Science

My research at CologneAMS is on laser-assisted accelerator mass spectrometry. For ²⁶Al AMS I investigate
selective photodetachment of the interfering MgO⁻ while transmitting AlO⁻, using a helium-filled RFQ ion
cooler and a 532 nm continuous-wave laser. The difficulty is suppressing the molecular isobar without losing
the ions the measurement needs.

I model collision-induced losses and ion transport in the RFQ, simulate electrostatic ion optics in SIMION,
evaluate ion–laser overlap and beamline transmission, and write the control and analysis software for the
experiment.

### [OpenEA Benchmark](https://github.com/Paranoidgrinch/openea-benchmark)

Photodetachment depends on the electron affinity of the anion, and for most diatomic molecules it has never
been measured. OpenEA computes the adiabatic electron affinity EA₀ of a diatomic molecule from its two element
symbols, without manual choices or reference data.

It finds the competing electronic states of neutral and anion, computes CCSD(T) potential curves, extrapolates
to the complete-basis-set limit, and adds core-valence, relativistic, spin–orbit, post-CCSD(T), multireference
and zero-point corrections where the diagnostics require them. The result is an interval derived from the
computed sensitivities, `UNBOUND`, or `UNRESOLVED` with the reason.

| | OH | CN | NO | O₂ | ClO | AlO | C₂ | N₂ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenEA (eV) | 1.828 | 3.861 | 0.022 | 0.444 | 2.279 | 2.613 | 3.286 | unbound |
| Experiment (eV) | 1.828 | 3.862 | 0.026 | 0.448 | 2.276 | 2.60 | 3.269 | unbound |

Built on PySCF, CCpy and OpenMolcas. Transition-metal and heavy-element molecules are the next validation
step. The predecessor, [DiatomicEA](https://github.com/Paranoidgrinch/diatomic-ea), estimates EAs from a fixed
DFT ensemble; it is fast but limited by DFT.

### [FLAVIA](https://github.com/Paranoidgrinch/FLAVIA-alpha-1.1-Fully-integrated-Laser-Anion-Variables-for-AMS-)

The control system of the beamline I work on. One PyQt5 application controls the ion source, ion optics,
analyzing magnet, RFQ ion cooler, Faraday cups, current measurement, vacuum and the legacy Tandetron
controls over MQTT (Beckhoff PLC), TCP/IP and serial links. It records 1D and 2D beam scans and saves and
restores complete machine configurations.

### [Gaussian Beamline Designer](https://github.com/Paranoidgrinch/Gaussian-Beamline-Designer)

A PyQt5 application for paraxial laser-beam design. It propagates elliptical Gaussian beams separately in x
and y through lenses, mirrors, apertures and beam tubes using ABCD matrices, with JSON projects and CSV/PNG
export. Version 1.0.0 is released.

### Smaller lab tools

| Project | Purpose |
| --- | --- |
| [SIRIUS](https://github.com/Paranoidgrinch/SIRIUS), [mcsirius](https://github.com/Paranoidgrinch/mcsirius) | automated beam tuning on top of FLAVIA (whole beamline / source to Cup 1) |
| [VerdiV18](https://github.com/Paranoidgrinch/VerdiV18) | remote control and monitoring of the 532 nm CW laser |
| [LC-Circuit-flashing](https://github.com/Paranoidgrinch/LC-Circuit-flashing) | LC matching of the RFQ via Raspberry Pi |
| [Beckhoff-CX7080-MQTT](https://github.com/Paranoidgrinch/Beckhoff-CX7080-MQTT) | TwinCAT PLC programs that expose the ion-cooler power supplies over MQTT |

## Tools

| Area | |
| --- | --- |
| Game systems | C#, .NET 10, Godot 4, Blazor WebAssembly, GitHub Actions |
| Scientific computing | Python, PySCF, CCpy, OpenMolcas, NumPy, SIMION, Lua, PyQt5 |
| Instrumentation | TwinCAT 3, IEC 61131-3, LabVIEW, MQTT, Raspberry Pi, serial, TCP/IP |
