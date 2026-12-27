<p align="center">
  <a href="https://dau.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/dau-dev/.github/raw/main/profile/lockup-on-shadow.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://github.com/dau-dev/.github/raw/main/profile/lockup-on-lit.svg" />
      <img width="280" src="https://github.com/dau-dev/.github/raw/main/profile/lockup-on-lit.svg" alt="dau" />
    </picture>
  </a>
</p>
<p align="center">
  <code>Data. Accelerated.</code>
  <br />
  <code>by <a href="https://1kbgz.com">1kbgz</a>.</code>
</p>

<p align="center">
  <a href="https://dau.dev"><b>dau.dev</b></a> ·
  <a href="https://github.com/dau-dev/dau-core">Core IP</a> ·
  <a href="https://github.com/dau-dev/dau-driver">Driver</a> ·
  <a href="https://github.com/dau-dev/dau-scheduler">Scheduler</a> ·
  <a href="https://github.com/dau-dev/dau-build">Build tools</a> ·
  <a href="https://github.com/dau-dev/dau-sim">Simulation</a> ·
  <a href="https://github.com/dau-dev/dau-polars">Polars engine</a> ·
  <a href="https://github.com/dau-dev/dau-boards">Boards</a> ·
  <a href="https://github.com/dau-dev/dau-timeseries">Time series</a> ·
  <a href="https://github.com/dau-dev/dau-crypt">Cryptography</a> ·
  <a href="https://github.com/dau-dev/dau-optimizer">Optimizer</a> ·
  <a href="https://github.com/dau-dev/dau-ml">Machine learning</a>
</p>

---

[**dau**](https://dau.dev) is a framework for building and running calculations
on an FPGA accelerator composed of expression-backed hardware tiles.
It takes a lazy Polars query, offloads whatever it can to the FPGA,
and runs the rest on the CPU.
It can also design a slate of hardware tiles based on the query itself, so you
can build custom hardware specific to your operation.

```text
Polars lazy plan
    → capture and type the operation graph
    → compile the supported parts onto tiles from the catalog
    → compare the required design with what the device holds
    → run now | build a configuration for the workload | run on the CPU and report why
```

Data crosses PCIe as fixed-width streams derived from Arrow. A capability contract describes what
the configuration on the device can run. One declarative build spec drives simulation, synthesis,
packaging, flashing and smoke testing for a design.

### Design principles

- **Selective offload.** Accelerate the operations that gain from streaming hardware, and keep an
  explicit CPU fallback for everything else.
- **Tiles and cores.** A tile is an operation to which a Polars expression maps. Each tile is built
  from cores, the reusable hardware blocks for operators, storage and routing.
- **A configuration per workload.** Observed plans and measurements choose what goes into the next
  device configuration. No single bitstream is expected to cover every workload.
- **Artifacts first.** Package generated HDL, constraints, bitstreams, reports and capability
  metadata as typed, traceable artifacts.
- **Validate in simulation, then on silicon.** Test golden semantics and composed workflows in
  simulation before measuring the same contracts on an FPGA.

### Developer projects

- [**dau-build**](https://github.com/dau-dev/dau-build): declarative FPGA build specs, generated
  SystemVerilog, artifact bundles, Vivado and yosys handoff, and task orchestration.
- [**dau-sim**](https://github.com/dau-dev/dau-sim): cycle-accurate simulation for Amaranth,
  SystemVerilog and hand-constructed hardware IR.
- [**dau-utils**](https://github.com/dau-dev/dau-utils): host utilities for FPGA bench machines.
- [**artlink**](https://github.com/dau-dev/artlink): domain-neutral artifact manifests, validation
  templates, composition and registry discovery.

### Platform components

These make up the accelerator itself.

- [**dau-core**](https://github.com/dau-dev/dau-core): the HDL cores and their golden models, the
  tile catalog, capability contracts and stream protocols.
- [**dau-scheduler**](https://github.com/dau-dev/dau-scheduler): work splitting between host and
  device, and measured profiles for deciding.
- [**dau-driver**](https://github.com/dau-dev/dau-driver): device discovery, register access, DMA,
  codecs and execution helpers.
- [**dau-boards**](https://github.com/dau-dev/dau-boards): the board registry. Each board is one
  Hydra yaml file with its part, pins, memory tiers, PCIe personality and placeable budget. It has
  three boards today: dpv1 (RHS Research NiteFury II), dpv2 (ALINX AX7325B) and dpv3 (Silicom
  fb4CGg3). A new board is a new file.
- **dau**: end-user Python API, and the designs and board definitions the other packages build.
- [**dau-polars**](https://github.com/dau-dev/dau-polars): the Polars engine. `collect(engine=...)`
  captures the plan, compiles it onto tiles, splits the work between host and device, and falls back
  to the CPU.

### Workload packages

Software for specific kinds of work, each with reference models the hardware is checked against.

- [**dau-timeseries**](https://github.com/dau-dev/dau-timeseries): as-of joins, time bars and
  rolling windows.
- [**dau-crypt**](https://github.com/dau-dev/dau-crypt): SHA-256, HMAC-SHA256, Keccak-256 and
  SHA3-256 over columns, as cores and as host-side Polars expressions.
- [**dau-optimizer**](https://github.com/dau-dev/dau-optimizer): batched small convex solves, with QP
  problem families, reference solvers and integer models of the fixed-iteration methods a card
  runs.
- [**dau-ml**](https://github.com/dau-dev/dau-ml): scoring trained models inside a query: tree
  ensembles and linear models.

### Documentation and releases

| Package | Documentation | PyPI |
| --- | --- | --- |
| dau-core | [dau-dev.github.io/dau-core](https://dau-dev.github.io/dau-core/) | [dau-core](https://pypi.org/project/dau-core/) |
| dau-build | [dau-dev.github.io/dau-build](https://dau-dev.github.io/dau-build/) | [dau-build](https://pypi.org/project/dau-build/) |
| dau-driver | [dau-dev.github.io/dau-driver](https://dau-dev.github.io/dau-driver/) | [dau-driver](https://pypi.org/project/dau-driver/) |
| dau-scheduler | [dau-dev.github.io/dau-scheduler](https://dau-dev.github.io/dau-scheduler/) | [dau-scheduler](https://pypi.org/project/dau-scheduler/) |
| dau-sim | [dau-dev.github.io/dau-sim](https://dau-dev.github.io/dau-sim/) | [dau-sim](https://pypi.org/project/dau-sim/) |
| dau-timeseries | [dau-dev.github.io/dau-timeseries](https://dau-dev.github.io/dau-timeseries/) | [dau-timeseries](https://pypi.org/project/dau-timeseries/) |
| dau-crypt | [dau-dev.github.io/dau-crypt](https://dau-dev.github.io/dau-crypt/) | [dau-crypt](https://pypi.org/project/dau-crypt/) |
| dau-boards | [dau-dev.github.io/dau-boards](https://dau-dev.github.io/dau-boards/) | |

Public `dau` projects are released under the Apache 2.0 License unless a repository states
otherwise.
