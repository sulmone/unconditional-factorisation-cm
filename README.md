# Unconditional Complete Integer Factorisation at the Coppersmith Coefficient ($C_m = 1.901883612\dots$)

Lean `v4.36.0` (`module`-system) formalization of `OneNorm.completeFactorisation` proving unconditional complete integer factorisation for every binary integer $N \ge 2$ in expected randomized bit time
$$
\mathbb{E}[T_N] \le \exp\!\left((C_m + \varepsilon)(\log N)^{1/3}(\log\log N)^{2/3}\right),
\qquad
C_m = \left(\frac{92 + 26\sqrt{13}}{27}\right)^{1/3} = 1.9018836118648394\dots
$$
by a single finite probabilistic multitape Turing machine, discharging both the Riemann Hypothesis and primitive Dirichlet GRH via Lean `v4.36.0` `module`-ported `grh-compact-436`.

- **Paper:** [hexagon:2612.03591v2](https://hexagonmath.org/abs/2612.03591)
- **Release `6.0.0` Archive:** [sulmone/ai-research tag `6.0.0`](https://github.com/sulmone/ai-research/releases/tag/6.0.0)
- **Comparator Target:** `OneNorm.completeFactorisation` in [Solution.lean](Solution.lean) against standalone Mathlib-only [Challenge.lean](Challenge.lean) (`202` lines, `7,426` bytes; configured in [comparator.json](comparator.json)).

## Verification Summary (Cold Lean `v4.36.0` `module` Rebuild)

All modules were compiled from source inside air-gapped Linux namespaces (`bwrap --unshare-all --clearenv`) using Lean `v4.36.0` (`611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`) and Mathlib `v4.36.0` (`fc4f59e577feb1a4956671bc04ac18aaaf8cd842`):

| Check | Result |
|---|---|
| `grh-compact-436` (`module` port) | `794 / 794` (`100%`), `leanchecker Main` exit `0`, `leanchecker GrhBridge436` exit `0`, strictly `[propext, Classical.choice, Quot.sound]` |
| `cm-palomar/src` (`module` port) | `1,999 / 1,999` (`100%`, `0` failed, `0` blocked) |
| Top-level modules (`Challenge`, `UnconditionalChallenge`, `UnconditionalBridgeAdapter`, `FinalComposition`, `Solution`) | `5 / 5` (`100%`, `-DwarningAsError=true` on proof/bridge modules) |
| `leanchecker FinalComposition` / `leanchecker Solution` | Exit `0` (`3.0s`) / Exit `0` (`3.3s`) |
| Exact Palomar judgment replay (`leanexport` + cold-read 32 GB cgroup v2 `lake comparator` + pinned `con-ron v4.37.0-rc2`) | `leanexport` (`9.439 GB`, `379,464` decls, bit-identical across clean 125-module cone rebuild), **cold-read (`FADV_DONTNEED`) 32 GB cgroup v2 `lake comparator` (`MemoryHigh=32.03 GB`, `MemoryMax=33.04 GB`, `Swap=0`) -> `Your solution is okay!`** (`5,072s`, max `anon=21.60 GB`, `file=7.44 GB` cushion left, `max=0`, `oom=0`, `oom_kill=0`), **`con-ron --verified` -> `accepted 379464 declarations`** (`182–184s`, `7.20 GiB`) |
| `PalomarShapeAudit.lean` (`Challenge` vs `Solution`) | Exit `0`, strict `ConstantInfo` equality (`shape_matches: true`), `solution_axioms: ["propext", "Classical.choice", "Quot.sound"]` |
| `ReleaseAudit.lean` (full private-level axiom scan) | `20,247` modules (`.private`), `1,170,210` constants, `231,520` project theorem roots (`project_theorems_three_axioms_only: true`, `0` violations), `apache_arcs_only: true`, strictly `["propext", "Classical.choice", "Quot.sound"]` |
| Palomar source preflight (`cm-palomar` + `grh-compact-436`) | `2,800 / 2,800` `.lean` files have `module` headers, max `5,823` lines ($\le 10{,}000$), `0` symlinks, `0` `sorry` outside `Challenge.lean` |

## Dependencies

Pinned in [lakefile.toml](lakefile.toml) and [lake-manifest.json](lake-manifest.json):
1. **Mathlib 4** (`v4.36.0`, `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`)
2. **GRH** (`grh-compact-436` Lean `4.36.0` `module` port, Apache-2.0)
3. **OneNormFactorisation** (library-only Apache-2.0 + MIT base derived from Adam Brown's `CompleteFactorisation20261216@1579061e78f399910ec944f75ad725a1e97ef60c`, incorporating MIT kernel-replay fixes in `DZ436/P0127.lean` & `DZ436/P0379.lean` from `a8955ed640`, a private-proof kernel-replay fix in `DZ436/P0305.lean`, and Apache-2.0 `arcs-apache/ArcsBoundApache.lean` replacing AGPL `ArcsBound.lean`)

Note: `src/ArcsBoundApache.lean` is archived verbatim for provenance alongside `OneNormFactorisation`'s `ProofArcsBoundApache` and is omitted from `CmSrc.roots` in `lakefile.toml` to avoid duplicate module ownership.

## License

Dual-licensed `Apache-2.0 AND MIT`:
- [Challenge.lean](Challenge.lean) and adapted interface declarations in [Solution.lean](Solution.lean): MIT (Copyright (c) 2026 Adam Brown; see [LICENSE-MIT](LICENSE-MIT) and [NOTICE](NOTICE)).
- All unconditional closure proofs and supporting modules: Apache-2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
