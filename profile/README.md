<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-dark-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-light-static.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-dark.svg">
  <img src="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-light.svg" alt="Fluxions Labs. Where computation flows." width="520">
</picture>

<br>

Open research and engineering in AI and efficient computing. We build systems from the ground up to understand how they work.

## Projects

**[gpux](https://github.com/fluxions-labs/gpux)** · Python · Beta<br>
Run a Python script on a free Colab or Kaggle GPU with one command.

**[fastBLAS](https://github.com/fluxions-labs/fastBLAS)** · C++, WGSL · Experimental<br>
Matrix multiplication for Apple silicon, optimized one step at a time. It has 13 CPU kernels; GPU work has just begun.

**[fluxions](https://github.com/fluxions-labs/fluxions/tree/main)** · C++ · Experimental<br>
A neural-network library inspired by DyNet. Tensors and parameters work today; automatic differentiation is planned.

**[gkcc](https://github.com/fluxions-labs/gkcc)** · Python · Experimental<br>
A compiler for tensor computations. It builds and prints graphs today; optimization and C++ generation are planned.

## Start here

With macOS or Linux, Python 3.10+ and [pipx](https://pipx.pypa.io):

```sh
pipx install gpux-cli && gpux setup
gpux train.py
```

<br>

[Handbook](https://github.com/fluxions-labs/handbook) · [Contributing](https://github.com/fluxions-labs/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/fluxions-labs/.github/blob/main/SECURITY.md)
