<div align="center">
  <a href="https://nodus-compute.ai?utm_source=github&utm_medium=org-profile&utm_campaign=header">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nodus-compute/media/main/nodus-compute/logo-animated-dark.png">
      <img src="https://raw.githubusercontent.com/nodus-compute/media/main/nodus-compute/logo-animated.png" alt="nodus-compute" width="560">
    </picture>
  </a>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nodus-compute/media/main/nodus-compute/tagline-dark.svg">
    <img src="https://raw.githubusercontent.com/nodus-compute/media/main/nodus-compute/tagline.svg" width="600" height="48" alt="Virtualization software for accelerator fleets">
  </picture>
</div>

---

Nodus Compute is virtualization software for accelerator fleets. Run more work on the same fleet: as traffic changes, the agent swarm gives busy jobs more compute and routes work to underused chips within your latency and reliability targets.

- **[open-vgpu](https://github.com/nodus-compute/open-vgpu)**: the open virtualization primitive. It partitions chips and multiplexes workloads, virtualizing all 24 CUDA allocation APIs with ~0.08% launch overhead and no CUDA headers.
- **[nodus-helix](https://github.com/nodus-compute/nodus-helix)**: the kernel DSL with compile-time proven contracts. Python syntax and accelerator-target performance, with every contract discharged by the solver at build time.
- **[NodusFS](https://github.com/nodus-compute/NodusFS)**: the filesystem designed for agent swarms. Shared immutable layers, copy-on-write session views, RAM-first tiering, and a receipt for every operation.
- **[nodus-loom](https://github.com/pvarshh/nodus-loom)**: the tape-trust transport suite. It is the reference implementation of t3s, built for the post-quantum internet with one-time pad tape and no key-derivation function on the data path.

[Website](https://nodus-compute.ai?utm_source=github&utm_medium=org-profile&utm_campaign=website) · [Console](https://console.nodus-compute.ai?utm_source=github&utm_medium=org-profile&utm_campaign=console) · [Market](https://market.nodus-compute.ai?utm_source=github&utm_medium=org-profile&utm_campaign=market) · [Research](https://research.nodus-compute.ai?utm_source=github&utm_medium=org-profile&utm_campaign=research)
