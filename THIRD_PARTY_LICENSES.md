# Third-party provenance and licensing scope

The MIT grant in this repository covers original project contributions. It
does not assert ownership of, or grant new rights in, upstream mathematics or
software. Exact source notices are preserved.

| Dependency/material | Pinned source | Recorded status |
| --- | --- | --- |
| Lean 4.36.0 | `leanprover/lean4`, `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9` | External compiler and kernel; not bundled. |
| Mathlib | `leanprover-community/mathlib4`, `fc4f59e577feb1a4956671bc04ac18aaaf8cd842` | External library; not bundled. Its own license applies. |
| ZFC/forcing foundation | `xccElephant/zfc-forcing-lean`, `40dd04bfb167739d3a1ee3e49848596340edcdcb` | Repository Apache-2.0 notice retained in `dependencies/UPSTREAM_ZFC_FORCING_LICENSE.txt`. |
| Canonical modal logic | `ccc6324/A-formalization-of-classical-propositional-modal-logic-with-respect-to-canonical-models-in-lean4`, `d54b3d99791d3fd8f2d9834aecbd6528baf2d35e` | No license file found at the pinned revision. Source and full dependency proof export are not redistributed. |

Several local files adapt material from Chucheng Xiang's forcing foundation.
Their headers identify those origins and the changes. This includes
`ArbitraryCohen`, `ArbitraryCohenReals`, `CohenStrictExtension`,
`ConstructibleGCH`, `GCHCardinality`, `InternalOrdinalOrderType`,
`ForcingProduct`, `ForcingProductSymmetry`, `ForcingSubsetNames`,
`TransitiveInclusion` and `LevyCollapseBase`. The applicable upstream notices
remain in the source. The foundation's repository license is Apache-2.0;
some individual upstream headers, including the Cohen source, state MIT.
That discrepancy is recorded rather than silently replaced by this project's
license. The MIT permission text for those attributed upstream headers is
provided in `dependencies/UPSTREAM_MIT_NOTICE.txt`.

The external modal dependency supplies proved Lindenbaum and truth lemmas.
It is not an original result of this project. A public repository without a
license file is not assumed to grant redistribution or relicensing permission.
The published compatibility recipe contains byte-independent character offsets
and 213 inserted characters needed by the port; it does not include upstream
source files, deleted lines or patch context. It is applied only to a checkout
obtained separately by the reader and checks exact before/after source hashes.

The complete proof export generated during verification contains transitive
upstream definitions and proof terms. It is therefore withheld from the public
repository while redistribution permission for that material is unspecified.
Its SHA256, declaration/axiom inventory and successful kernel log remain public.
The build scripts generate an export locally from the reader's dependencies.

Combined source files retain the copyright headers of the source bodies they
contain. Generated concatenation does not turn adapted upstream material into
an exclusively MIT-licensed work.
