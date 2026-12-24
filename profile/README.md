<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-dark.svg">
  <img src="https://raw.githubusercontent.com/fluxions-labs/.github/main/profile/assets/header-light.svg" alt="Fluxions Labs. Where computation flows." width="100%">
</picture>

Fluxions Labs is an independent research and engineering initiative. We build AI and computing systems from the ground up, in the open, to understand how they work and how to make them efficient.

## Projects

| Project | What it is | Language | Status |
| --- | --- | --- | --- |
| [gpux](https://github.com/fluxions-labs/gpux) | Runs a Python script on a free Colab or Kaggle GPU with one command | Python | Beta |
| [fastBLAS](https://github.com/fluxions-labs/fastBLAS) | Matrix multiplication, optimized one step at a time on CPU and GPU | C++, WGSL | Experimental |
| [fluxions](https://github.com/fluxions-labs/fluxions/tree/main) | Neural-network library inspired by DyNet's computation graphs | C++ | Experimental |
| [gkcc](https://github.com/fluxions-labs/gkcc) | Graph-based compiler for tensor computations | Python | Experimental |

### What works today

- **gpux** runs single scripts, queues and side-by-side comparisons, then brings logs and output files back to your computer. Its automated tests use stand-ins for Colab and Kaggle, not the live services.
- **fastBLAS** has 13 CPU kernels, from a naive triple loop to packed NEON, OpenMP and Strassen versions, each checked for correctness. On the GPU, only the naive kernel is implemented. It targets Apple silicon Macs.
- **fluxions** has tensors, shapes, parameter storage and a memory pool. Computation graphs, automatic differentiation and optimizers are planned.
- **gkcc** builds graphs from matrix multiply, add and ReLU, and prints them as a readable intermediate representation. Optimization passes and C++ code generation are planned.

**Beta** means mostly complete and still being validated. **Experimental** means an early prototype whose interfaces can change at any time.

## Try something

gpux is the easiest place to start. It needs macOS or Linux, Python 3.10+ and [pipx](https://pipx.pypa.io):

```sh
pipx install gpux-cli && gpux setup
gpux train.py
```

## How we work

- Results come with the code and commands needed to reproduce them.
- Documentation separates what works from what is planned.
- Simple designs come first. Complexity has to earn its place.

The [handbook](https://github.com/fluxions-labs/handbook) covers our engineering, research and repository standards.

## Get involved

Bug reports, corrections and pull requests are welcome. Start with the [contributing guide](https://github.com/fluxions-labs/.github/blob/main/CONTRIBUTING.md), and report vulnerabilities through the [security policy](https://github.com/fluxions-labs/.github/blob/main/SECURITY.md).
