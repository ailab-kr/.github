<p align="center">
  <img src="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/banner.png" alt="ailab-kr. Train, run and verify AI on a PC you own. Magma, Hexa and WISDOM form a triangle with Memo at its center." width="100%">
</p>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/ailab-kr/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="#core-projects">Projects</a> · <a href="#applied-domains-and-2027-roadmap">2027 roadmap</a>
</p>

<p align="center">
  <a href="https://github.com/ggml-org/llama.cpp/pull/33544"><img alt="llama.cpp: merged pull request #33544" src="https://img.shields.io/badge/llama.cpp-merged%20%2333544-2ea44f"></a>
  <a href="https://github.com/unslothai/unsloth/pull/23149"><img alt="Unsloth: merged pull request #23149" src="https://img.shields.io/badge/Unsloth-merged%20%2323149-2ea44f"></a>
  <a href="https://github.com/unslothai/unsloth-zoo/pull/3378"><img alt="Unsloth Zoo: merged pull request #3378" src="https://img.shields.io/badge/Unsloth%20Zoo-merged%20%233378-2ea44f"></a>
  <a href="https://github.com/llvm/llvm-project/pull/246644"><img alt="LLVM: merged pull request #246644" src="https://img.shields.io/badge/LLVM-merged%20%23246644-2ea44f"></a>
</p>

**AI Lab is a Korean research institute that makes open AI models useful on PCs people can own.**

We work with one or two 16 GB consumer GPUs, data that stays on the machine, and results that can be reproduced. Four projects form a single loop: train a model, run it, test it independently, and record what happened, including what failed.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/loop-en-dark.svg">
    <img src="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/loop-en-light.svg" alt="An open model is trained by Magma, run by Hexa and verified by WISDOM. What passes goes to real work. Every result is recorded in Memo, which feeds the next hypothesis back to Magma." width="100%">
  </picture>
</p>

## Core projects

| Project | What it does | Availability |
|---|---|---|
| [**Hexa**](https://github.com/ailab-kr/hexa) | Local inference engine for NVIDIA Blackwell GPUs, with a focus on accurate Korean output. A fork of [Basalt](https://github.com/jesdga95/basalt). | Open source, MIT |
| [**Magma**](https://github.com/ailab-kr/magma-overview) | Trains mixture-of-experts models on 16 GB GPUs. Built on [Unsloth](https://github.com/unslothai/unsloth). | Design and results public, code private |
| [**WISDOM**](https://github.com/ailab-kr/wisdom-overview) | Tests models and products independently, then decides what to adopt, limit or stop. | Method public, test items private |
| [**Memo**](https://github.com/ailab-kr/memo-overview) | Links every prediction to its run, outcome and lesson in Git. | Format and statistics public, records private |

## What we have measured

| Result | Conditions |
|---|---|
| **Hexa** generated 251 tokens/s and delivered 148 visible tokens/s in Korean chat | One RTX 5070 Ti 16 GB, Qwen4-35B-A3B, 44 short chats · [method and per-request data](https://github.com/ailab-kr/hexa/tree/main/docs/qwen4-ko-evidence) |
| **Magma** trained 2.63× faster than a deterministic Unsloth control and produced byte-identical adapters | Two RTX 5070 Ti 16 GB, same model, data and 3,734 updates · [conditions and a second baseline](https://github.com/ailab-kr/magma-overview#results) |
| **Memo** holds 941 predictions, 913 runs and 100 incidents | 20 November to 30 December 2026 · [what the counts mean](https://github.com/ailab-kr/memo-overview#the-record-so-far) |

**Still open:** teaching a model new work without eroding what it already knows. We have not solved this, and it is the main research question for 2027.

## How we work

1. **Predict first.** We write down the expected result, and what would change our decision, before the run.
2. **Count losses separately from gains.** Newly solved tasks never hide tasks that used to work.
3. **Compare with the plain model.** Beating our own previous version is not enough.
4. **Keep the failures.** A corrected conclusion stays linked to the one it replaced.

## Contributions to open source

Merged work by team member [@unamedkr](https://github.com/unamedkr):

| Project | Contribution |
|---|---|
| [llama.cpp #33544](https://github.com/ggml-org/llama.cpp/pull/33544) | SYCL: support non-contiguous inputs in an outer-product operation |
| [Unsloth #23149](https://github.com/unslothai/unsloth/pull/23149) | Correct how LoRA targets are matched in mixture-of-experts models |
| [Unsloth Zoo #3378](https://github.com/unslothai/unsloth-zoo/pull/3378) | Plan disk offloading against actual host memory use |
| [LLVM #246644](https://github.com/llvm/llvm-project/pull/246644) | Set the calling convention of CUDA/HIP kernels correctly for SPIR-V |

## More open research

| Project | What it does | Status |
|---|---|---|
| [**Scanning**](https://github.com/ailab-kr/scanning) | Teaches a model where information lives, so it can fetch the source and cite it | Research preview |
| [**OpenGPU**](https://github.com/ailab-kr/opengpu) | Runs unmodified CUDA C++ source on other chips and measures how well it works | Research |
| [**R2D2OS**](https://github.com/ailab-kr/r2d2os) | Runs Linux, Python and LeRobot in a browser tab to control a robot arm, with nothing to install · [try it](https://ailab-kr.github.io/r2d2os/) | Prototype, [moves a real arm](https://github.com/ailab-kr/r2d2os#on-a-real-arm) |
| [**aiboot**](https://github.com/ailab-kr/aiboot) | Boots a PC from a USB stick straight into one local LLM server | Research, tested in virtual machines |
| **ZERO H** [RED](https://github.com/ailab-kr/zeroh-red) · [BLUE](https://github.com/ailab-kr/zeroh-blue) | Evaluates and defends AI agents | Pre-release |

## Applied domains and 2027 roadmap

| Domain | Work | Status |
|---|---|---|
| **2D CAD drawings and field notes** | Reading handwritten inspection notes and turning them into drawings and quantity tables | R&D in progress |
| **Security of AI agents** | ZERO H RED and BLUE: attack evaluation and defense | Public pre-release |
| **Office documents** | Checking figures, rules and exceptions across several files | R&D in progress |

In 2027 we plan to build compact models for these domains, measure what each model keeps as well as what it gains, and extend our training checks from two GPUs to larger systems.

## Partners

We work closely with **QuantumAI Inc.** ((주)퀀텀아이), a separate company that builds the QuantumAI desktop app. QuantumAI Inc. uses Hexa and WISDOM in the app and brings problems from real work back to the lab.

**[H3Lab](https://h3lab.kr/)** supports our research with AI PCs. H3Lab offers AI PCs, local AI integration and services that bring AI into everyday business work.

**Core training recipes and full experiment logs are maintained in private repositories and shared exclusively with consortium and enterprise partners under a separate agreement.** To start a conversation, open an issue in the project you are interested in.
