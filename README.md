# The Modal Logic of Strict Forcing

The public release accompanying Giorgio Venturi's paper *The Modal Logic of Strict Forcing*.

## Download the paper and complete formalization

- [Complete modular source release](strict-forcing-lean-release.zip): all 238 production Lean modules, 28 retained support files, exact checked combined source, certificate/log evidence, dependency pins, licensing notices and portable build/replay scripts.
- [All production Lean code in one reading file](ALL_LEAN_CODE.md).
- [Paper PDF](strict_forcing_independence_complete.pdf).
- [Paper LaTeX source](strict_forcing_independence_complete.tex).
- [SHA256 checksums](SHA256SUMS).

**The modular sources, scripts and verification directories are inside the ZIP.** Extract it first; references below to `scripts/`, `verification/`, `dependencies/` and `docs/` refer to directories in the unpacked `strict-forcing-lean/` archive, not directories shown at this repository's top level.

## Verified result and scope

The main result and its actual forcing construction passed Lean compilation, axiom audit and an independent default-kernel replay: exact KD4.2 at constructible worlds, the global intersection, and the independence fragment. The final proof supplies the actual history and labelling constructions.

The formal model scope is externally well-founded, set-sized ZFC models. Actual generic-extension semantics uses countable models. Uniform forcing-relation statements extend to arbitrary externally well-founded set-sized models by elementary-submodel transfer. The class of worlds has an explicit nonemptiness witness.

The proof uses direct intermediate-ZFC-model classification and generic/name-evaluation codes for stage classes. It does not formalize a literal relative L[A] hierarchy. The revised paper uses the directly verified route; the retained certificate's `whole_paper_verified: false` describes the original manuscript mismatch and is not silently changed. Prose-to-formal correspondence remains an explicitly documented mathematical judgment.

## Counts

| Material | Modules | Physical source lines |
| --- | ---: | ---: |
| All production sources | 238 | 33,925 |
| Main theorem's local dependency closure | 230 | 33,149 |
| Additional production results | 8 | 776 |
| Retained supporting files | 28 | 2,946 |

These counts include imports, definitions, comments and blank lines; they are not counts of novel proof steps or exclusively AI-written code. Upstream libraries and duplicated combined sources are excluded. There are 1,738 explicit theorem/lemma declarations. The final audit covered 4,895 logical declarations, including generated ones, and the kernel replay accepted 18,680 declarations in the full dependency export. The only exported axioms were `propext`, `Classical.choice` and `Quot.sound`, with no `sorryAx` or additional axiom.

## Reproduction

After extracting the ZIP, read its README and the dependency pins. Restore the losslessly compressed exact evidence with:

```sh
python3 scripts/unpack.py
python3 scripts/replay.py --sources-only
```

The archive provides a portable source build/export/replay script and exact external revisions. Its dependency/source validation and compilation plan were tested. It has not yet been used for an additional full fresh rebuild; the certificate records the successful development run. A source-integrity check alone is not a kernel replay.

The full dependency proof export is not publicly distributed because it contains proof terms from an upstream modal library whose pinned repository has no license file. Its hash, declaration inventory and successful kernel log are public. The scripts generate and check the export locally after the reader obtains the pinned external dependencies. The upstream source itself is not bundled. See [third-party notices](THIRD_PARTY_LICENSES.md).

## Attribution

The research problem, central ideas, proof strategy and definitions specific to the paper are due to **Giorgio Venturi**. **OpenAI ChatGPT/Codex** performed substantial proof work and much of the Lean formalization, including development of proof details, repair of failed obligations and implementation/testing of definitions and lemmas. Lean's kernel, rather than the model's judgment, checked the accepted proof terms. No claim is made that the author manually reviewed every code line. Existing foundations retain their own credits.

Original project contributions are MIT-licensed, subject to the explicit third-party exceptions. See [LICENSE](LICENSE), [PROVENANCE](PROVENANCE.md) and [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES.md).
