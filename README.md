# Maximal supergravity in five dimensions: non-zero vacuum energy only for five gauge algebras

**Arhan Canli** (Quantavane). Preprint, version 1.0, December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed. The proof is computer-assisted.

Maximal supergravity in five space-time dimensions has 42 scalar fields and a global symmetry E6(6). A part of this symmetry can be gauged. This creates a potential V for the scalar fields. All such theories with an action are described by an embedding tensor in the 351 of E6(6) that satisfies a set of quadratic equations. There are infinitely many of them.

**Theorem.** If the potential of such a theory has a critical point with V ≠ 0, then the gauge algebra is so(6), so(5,1), so(4,2), so(3,3) or su(3,1). In every other gauging V = 0 at every critical point.

"Critical point" means stationary in all 42 scalar fields. "With an action" excludes gaugings of the trombone symmetry. Without this hypothesis the statement is false: there is a maximal theory without an action, with a gauge group that contains ISO(5), that has supersymmetric anti-de Sitter vacua ([arXiv:2411.16837](https://arxiv.org/abs/2411.16837), [arXiv:2509.12391](https://arxiv.org/abs/2509.12391)).

## The five algebras: critical points with V ≠ 0 that we know from the literature
| Gauge algebra | V < 0 (anti-de Sitter) | V > 0 (de Sitter) |
|---|---|---|
| so(6) | the maximally supersymmetric point; 32 points in a numerical search ([arXiv:2003.03979](https://arxiv.org/abs/2003.03979)) | none |
| so(3,3) | none | one with SO(3) × SO(3), unstable (Günaydin, Romans, Warner 1986) |
| su(3,1) | none | a one-parameter family with SU(2), unstable ([arXiv:2101.04149](https://arxiv.org/abs/2101.04149)) |
| so(5,1), so(4,2) | none | none |

"None" means: none known to us. It is not proved that there is none.

## The idea
- The linear constraint on the embedding tensor can be written in one line, and it makes the Killing form of the gauge algebra proportional to the trace form of the 27. Together with the fact that E6 has no quartic Casimir operator this leaves only sl(4) and its real forms among the semisimple algebras. These are the five algebras of the theorem.
- If a duality generator rescales the embedding tensor, then V = 0 at every critical point. For D = 4 this is an observation of Dall'Agata and Inverso ([arXiv:1112.3345](https://arxiv.org/abs/1112.3345)).
- For solvable gauge algebras the potential is a sum of squares that decreases along one direction.
- All other gauge algebras contain an sl(2) from one of nine classes. For each class a program solves the quadratic equations completely, with exact rational arithmetic, and finds a rescaling generator or the algebra sl(4) in every branch that has solutions.

## What was known, and what is new
- The five theories are those of Günaydin, Romans and Warner (1985, 1986); the one with SO(6) is also due to Pernici, Pilch and van Nieuwenhuizen (1985). We could read only the abstracts of the papers of Günaydin, Romans and Warner.
- Andrianopoli, Cordaro, Fré and Gualtieri state without a derivation that group theory allows only the groups SO(p,q) and their contractions ([hep-th/0012203](https://arxiv.org/abs/hep-th/0012203)); SU(3,1) is missing there. De Wit, Samtleben and Trigiante list all gauge groups inside SL(2) × SL(6) ([hep-th/0412173](https://arxiv.org/abs/hep-th/0412173)). So the semisimple part of the theorem will not surprise experts.
- Dall'Agata, Inverso and Partipilo ([arXiv:2101.04149](https://arxiv.org/abs/2101.04149)) classify vacua with a given residual symmetry for all gaugings at once. We use the same spaces of SU(2)-invariant tensors, but for an sl(2) inside the gauge algebra and without an assumption on the symmetry of the vacuum.
- We have not found the theorem in the literature. The search (INSPIRE, arXiv, DataCite, until 24 December 2026) was by keywords, titles, abstracts and lists of citations.

## What is not proved
- That each of the five algebras has a critical point with V ≠ 0. For so(5,1) and so(4,2) none is known to us.
- A list of all critical points of the five potentials.
- That every critical point with V > 0 is unstable. Those known to us are.
- Anything for D = 4. There the statement in this form is false.
- Anything about quantum corrections, less supersymmetry, or string theory in general.

## Programs
Details are in `programs/README.txt`. The workflow runs all of them.

| Program | What it does |
|---|---|
| `foundations.py` | the linear identity for all 351 basis tensors, the sl(4) tensor and its rigidity |
| `potential.py` | the coefficient in the potential |
| `solvable.py` | the facts used for solvable gauge algebras |
| `sl2_classes.py` | the list of the nine classes |
| `classes_complete.py` | the complete solution of the quadratic equations for each class |
| `second_solver.py` | separate code and another basis: all solution families for the nine classes, tested at random points (a test, not a part of the proof) |
| `controls.py` | changed inputs that have to be rejected, among them two mistakes of earlier versions of the programs |

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proof, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
