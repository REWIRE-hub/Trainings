---
title: Guix
description: Reproducible software environments, from a laptop to a supercomputer.
type: Tools
page_id: guix
---

## What it is and when it is useful

[GNU Guix](https://guix.gnu.org) is a package manager and software deployment tool. It describes a computational environment exactly, down to every dependency, so that the same environment can be rebuilt later or on another machine.

Guix is useful when:

- you want others (or your future self) to rerun your analysis with exactly the same software;
- you work on an HPC cluster and need software that is not installed system-wide;
- you need container images that can be rebuilt from source.

## How it works

You list the software you need, and Guix gives you an isolated environment with exactly that software. A *manifest* file records the packages, and a *channels* file records the exact Guix revision. Together, the two files are enough to recreate the environment.

A minimal example:

```bash
# Run a script in an environment with Python and NumPy
guix shell python python-numpy -- python3 analysis.py

# Record the packages and the exact Guix revision
guix shell python python-numpy --export-manifest > manifest.scm
guix describe --format=channels > channels.scm

# Later, or on another machine: recreate the same environment
guix time-machine --channels=channels.scm -- shell --manifest=manifest.scm -- python3 analysis.py
```

Add `manifest.scm` and `channels.scm` to your project repository next to your code.

## How to get started

1. **Check whether Guix is already available.** Run `guix --version`. Some HPC centres already provide Guix; if yours does not, ask your system administrators.
2. **Install Guix on your own machine** if needed. On Debian and Ubuntu, run `sudo apt install guix`. For other Linux distributions, use the installation script described in the [Guix manual](https://guix.gnu.org/manual/en/html_node/Installation.html). Guix runs on Linux; on macOS or Windows, use a Linux virtual machine or WSL.
3. **Update Guix** with `guix pull`. This fetches the latest package definitions.
4. **Find the packages you need** with `guix search`, for example `guix search numpy`.
5. **Try an environment** with `guix shell`, for example `guix shell python python-numpy -- python3`.
6. **Record the environment in your project:** create `manifest.scm` and `channels.scm` as in the example above, and commit both files with your code.

## Further resources

- [Reproducible Research](https://guix.gnu.org/cookbook/en/html_node/Reproducible-Research.html): the Guix cookbook chapter on using Guix for reproducible research
- [Reproducible Research II MOOC](https://learninglab.gitlabpages.inria.fr/mooc-rr/mooc-rr2-ressources/): an online course on computational reproducibility, including Guix
- [Guix HPC tutorials](https://numpex-pc5.gitlabpages.inria.fr/tutorials/): webinars and trainings by the Exa-DI project, including an introduction to Guix and deploying Guix-built containers on supercomputers
- [Getting started with Guix in Adastra](https://hpc.guix.info/static/doc/adastra-training-2026/getting-started-with-guix-in-adastra.html): a Guix introduction on an HPC system where Guix is already set up
- [Installing Guix on a cluster](https://guix.gnu.org/cookbook/en/html_node/Installing-Guix-on-a-Cluster.html): for system administrators who want to offer Guix on all cluster nodes
- [Supporting conference artifact evaluation](https://hpc.guix.info/blog/2024/07/supporting-academic-conference-artifact-evaluation/): how Guix was used for artifact evaluation at SuperComputing 2024
- [Guix publications](https://guix.gnu.org/en/publications/): use cases, for example [reproducible HPC deployments for geological repository assessment](https://link.springer.com/article/10.1007/s12665-025-12501-z) and [reproducible containers in materials science](https://doi.org/10.48550/arXiv.2512.13826)
