# Higher-category reuse for BS17 v-descent

This note records implementation candidates for the [roadmap](README.md); it does not
change its targets or add a dependency. The source is [Jordan and Longpre’s
quantum-topology release](https://github.com/formal-math-library/quantum-topology/tree/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf),
from the [Anthropic collaboration](https://www.anthropic.com/research/tools-for-a-golden-library).

## What can be reused

| Roadmap target | Checked source | Reuse boundary |
| --- | --- | --- |
| §§1.2, 1.4, 2.1–2.6: ordinary descent of bundles, lines, and Witt bundles | [FiberedCategory.Stack](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/CategoryTheory/FiberedCategory/Stack.lean) defines ordinary descent data and Cartesian cubes. | Keep the existing Mathlib/Tau Ceti pseudofunctor and descent-data APIs. The source does not supply perfect schemes, Witt thickenings, or v-covers, and a change of higher-category model does not help this layer. |
| §§4.3, 4.6: homotopy limits and Čech totalizations | [CatInfty](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/InfinityCat/CatInfty.lean), [MappingSpace](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/AlgebraicTopology/Quasicategory/MappingSpace.lean), [Limit](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/AlgebraicTopology/Quasicategory/Limit.lean), and [BeckChevalleyDescent](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/InfinityCat/BeckChevalleyDescent.lean) build on quasi-categories. [The proved Beck–Chevalley criterion](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/InfinityCat/BeckChevalleyDescent/Proofs.lean) gives a totalization comparison under adjointability and preservation of the relevant split (co)limits, with equivalence under conservativity. | Best porting target for the categorical part. Still supply the actual h-Čech diagram and verify the hypotheses. An abstract criterion does not prove the h-sheaf assertion or that inverting p commutes with the Witt totalization. |
| §§4.3, 4.5: derived categories and the bundle stratum | [DerivedCategory.Proofs](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/InfinityCat/DerivedCategory/Proofs.lean) proves localization at quasi-isomorphisms, stability, and a t-structure with the expected heart for a Grothendieck abelian category. [DerivedQCohTensor](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/DerivedGeometry/DerivedQCohTensor.lean) gives related symmetric monoidal pullback interfaces. | Reuse the generic localization and heart result as a model once transported to Tau Ceti’s `D_qc`. Compare the chosen enhancement and pullback with the scheme-level supplier; the heart theorem does not identify Tor-amplitude `[0,0]` objects on the Witt sites or establish v-hyperdescent. |
| §4.4: descendability over Noetherian rings | [BarrBeckLurie.Proofs](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/InfinityCat/BarrBeckLurie/Proofs.lean) supplies abstract monadicity; [FlatDescent.Proofs](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/DerivedGeometry/FlatDescent/Proofs.lean) gives symmetric monoidal module descent in its faithfully flat setting over a characteristic-zero field. | Use the abstract proof as a template, not the flat descent theorem as a substitute. The latter has stronger and different hypotheses and does not discharge the DVR criterion or descent for arbitrary descendable maps. |

The release also contains [complete Segal spaces](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/HigherCat/CompleteSegalSpace.lean)
and a [levelwise homotopy-limit construction](https://github.com/formal-math-library/quantum-topology/blob/4934c65b02a1a91fbdcd7ddc4a69bfd1e335ccbf/library/Canon/HigherCat/LevelwiseHolim.lean) for
multiple simplicial directions. They are useful prior art, but are not interchangeable with
the quasi-category construction above. No comparison preserving the required
symmetric monoidal structure and limits has been verified here. Do not port both models
for this roadmap.

## Import and validation boundary

The release pins Lean/Mathlib 4.33.1; [Tau Ceti’s Lean pin](https://github.com/TauCetiProject/TauCeti/blob/main/lean-toolchain)
is 4.38.0-rc2 at review. The inspected modules use the release’s `Canon` import graph.
No unchanged import into Tau Ceti was verified. The suggested first port is the
quasi-category totalization comparison, not an import of the whole release. Track the
generic implementation under [EnhancedDerivedSheaves](../EnhancedDerivedSheaves/README.md)
rather than duplicating it here.

A port is ready to use when its minimal dependency slice builds against Tau Ceti’s pins,
the selected `Proofs` declaration (not the statement stub) passes an axiom check, and the
comparison computes on the constant Čech diagram of an identity cover. For the first
scheme-level use, check compatibility with restriction to affines; for the bundle
comparison, also show that the mapping spaces on the degree-zero stratum are discrete.
Keep the release’s Apache-2.0 notices for any future code reuse. No external code is
copied or imported by this note.
