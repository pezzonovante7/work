# Building LLMs from Scratch: Karpathy + MAX/Mojo Learning & Contribution Path

**Goal**: Learn to build Large Language Models from scratch while gaining deep understanding of both high-level architecture (via Karpathy) and low-level, high-performance implementation (via Modular’s MAX + Mojo stack).  
**Target Hardware**: Apple Silicon (M5 Air) for optimal local development and hardware utilization.  
**Outcome**: Strong conceptual foundation + ability to write optimized custom kernels + meaningful contributions to the open-source ecosystem.

---

## Why This Path?

- **Karpathy’s approach** gives unmatched intuition by implementing every component yourself.
- **MAX + Mojo** lets you take that understanding into a modern, high-performance stack designed for AI, with excellent potential for superior hardware utilization on Apple Silicon compared to PyTorch + MPS.
- Combining both creates a powerful learning loop: **Understand → Implement at high level → Optimize at low level → Contribute**.

---

## Phase 1: Master Fundamentals with Karpathy (PyTorch)

**Objective**: Build complete understanding of transformer architecture and training dynamics.

### Resources
- **Primary Video**: [Let’s build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) by Andrej Karpathy.
- **Step-by-step Repository**: [karpathy/build-nanogpt](https://github.com/karpathy/build-nanogpt) (recommended — clean commit history).
- Alternative: [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT).

### Key Components to Implement
1. Character-level tokenization
2. Token + positional embeddings
3. Causal multi-head self-attention (from scratch)
4. Transformer block (LayerNorm, MLP, residuals)
5. Full GPT-style model
6. Training loop + generation/inference
7. (Optional) Add optimizations for later comparison

**Milestone**: Successfully train a small model on Shakespeare or TinyStories and generate coherent text.

**Duration**: 1–2 weeks

---

## Phase 2: Build an LLM from Scratch with MAX

**Objective**: Apply the same concepts inside Modular’s modern MAX framework.

### Primary Resource
- **Official Guided Course**: [Build an LLM from scratch with MAX](https://llm.modular.com/)

This resource is explicitly designed as a spiritual successor to Karpathy-style learning but using MAX graphs and APIs. It starts with GPT-2 style components and explains each part.

### Actions
- Re-implement the architecture from Phase 1 using MAX.
- Compare code structure, abstractions, and performance characteristics between PyTorch and MAX versions.
- Experiment with MAX’s built-in quantization and inference capabilities.

**Milestone**: Working transformer model defined and runnable via MAX.

---

## Phase 3: Low-Level GPU Mastery with Mojo (Hardware Utilization Focus)

**Objective**: Learn to write custom high-performance kernels that can outperform generic framework backends on Apple Silicon.

### Resources
- **Mojo GPU Puzzles**: [https://puzzles.modular.com/](https://puzzles.modular.com/)
- Video tutorials: Search “Mojo GPU Puzzles Tutorial” on YouTube (Modular channel).
- Examples in the Modular repository: `examples/mojo/gpu-functions/`

### Recommended Focus Areas for LLMs
- Map, reduce, and parallel patterns
- Tiled matrix multiplication (core of all LLMs)
- Fused attention operations
- Memory access patterns optimized for unified memory

**Why this matters**:
PyTorch MPS provides good but not maximal utilization. Custom Mojo kernels compiled directly to Metal give you fine-grained control over tiling, fusion, and memory layout — key to better hardware utilization on M-series chips.

**Milestone**: Complete most Apple Silicon-compatible puzzles and implement at least one custom matmul or attention-related kernel.

---

## Phase 4: End-to-End Implementation in Mojo + MAX

**Objective**: Combine everything into a cohesive from-scratch project optimized for Apple Silicon.

### Recommended Project Structure

Create a public repository (e.g., `mojo-gpt-from-scratch` or `nanoMojo`).

Suggested layers:

1. **Core Layers in Mojo**
   - Custom `Linear`
   - Multi-head attention (with optional fused kernel)
   - LayerNorm, GELU, etc.
   - Residual connections

2. **Model Assembly**
   - Build full transformer using MAX graphs + your custom ops

3. **Apple Silicon Optimizations**
   - Unified memory aware data layouts
   - Metal-specific tiling strategies
   - Quantization support

4. **Training & Inference**
   - Basic training loop (where supported)
   - Efficient inference path using MAX

5. **Benchmarking**
   - Compare against PyTorch MPS and MLX on your M5 Air

**Stretch Goal**: Contribute one or more optimized kernels back to the Modular ecosystem.

---

## Phase 5: Contribution & Community Engagement

### High-Impact Contribution Areas (2026)

- Apple Silicon / Metal GPU kernel improvements in `github.com/modular/modular`
- Enhancements or new lessons for the LLM-from-scratch book at llm.modular.com
- Educational examples and documentation
- Performance research and benchmarks on Apple Silicon

### How to Contribute

1. Read the contribution guidelines:
   - `CONTRIBUTING.md` in the modular repository
   - MAX AI kernels contributing guide
2. Start small (documentation, bug fixes, puzzle improvements).
3. Discuss ideas on **forum.modular.com** before larger PRs.
4. Open issues or pull requests on [github.com/modular/modular](https://github.com/modular/modular).

### Learning in Public (Recommended)

Document your journey:
- Write short threads or posts about key learnings.
- Share progress on your from-scratch Mojo implementation.
- This builds visibility and helps others while strengthening your own understanding.

---

## Suggested Timeline (Flexible)

| Phase | Focus | Duration | Key Deliverable |
|-------|-------|----------|-----------------|
| 1     | Karpathy nanoGPT (PyTorch) | 1–2 weeks | Working small GPT model |
| 2     | MAX LLM from Scratch | 1 week | MAX-based transformer |
| 3     | Mojo GPU Puzzles + Custom Kernels | 2 weeks | Completed puzzles + 1–2 custom kernels |
| 4     | End-to-End Mojo/MAX LLM | 3–4 weeks | Public repo with optimized implementation |
| 5     | Contribution & Sharing | Ongoing | PRs + public documentation |

---

## Additional Tips for M5 Air Development

- Use the latest Mojo + MAX nightlies for best Apple Silicon GPU support.
- Profile GPU usage and memory bandwidth to measure real hardware utilization improvements.
- Leverage unified memory explicitly in your Mojo kernels.
- Start with smaller models while the full MAX LLM inference path on Apple GPU continues to mature.
- Consider hybrid approaches (MAX graphs + custom Mojo kernels) as a practical sweet spot.

---

## Resources Summary

| Category              | Resource | Link |
|-----------------------|----------|------|
| Karpathy Fundamentals | Build GPT from scratch | YouTube + build-nanogpt repo |
| MAX LLM from Scratch  | Official guided lessons | https://llm.modular.com/ |
| Low-level GPU         | Mojo GPU Puzzles | https://puzzles.modular.com/ |
| Language & Framework  | Mojo Docs + MAX Docs | https://docs.modular.com/ |
| Contribution          | Modular GitHub + Forum | github.com/modular/modular + forum.modular.com |

---

**Next Step Recommendation**:

Start with **Phase 1** this week. Once you have a working Karpathy-style implementation, move to the MAX LLM book. The transition will feel natural and powerful.

This roadmap positions you to not only understand LLMs deeply but also contribute to cutting-edge performance engineering on Apple Silicon using Mojo and MAX.

---

*Document created: May 2026*  
*Intended for personal learning + open-source contribution*