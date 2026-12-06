# Singular mixed-derivative operator — computational companion

Version 1.0.0 (prepared 6 December 2026)

Companion to Atsuo Sadahiro, *Generalized Kernel Quotients and Sharp Local Regularity for a Singular Mixed-Derivative Operator*, Hexagon preprint [2612.00500v1](https://hexagonmath.org/2612.00500v1), published 5 December 2026 (CC BY 4.0).

## Reproduce the checks

Tested with Python 3.13.5 and SymPy 1.14.0.

```sh
python -m pip install -r requirements.txt
python run_checks.py
```

Expected: 233 finite symbolic/algebraic checks pass and the five reference result files match. These include repeated-root and distinct-root energy identities, Fourier factors, quadrant coordinate identities, axis-output reflection bookkeeping, and negative controls. Some checks intentionally overlap across suites. The suite does not establish the infinite-dimensional analytic results.

## Scope and provenance

Mathematical sections of S01–S05 development scripts were extracted from the final manuscript development archive and adapted to run without private inputs. Archive, author, draft, and submission metadata checks are excluded. The source archive itself is not redistributed. `PROVENANCE.json` records source hashes, local final manuscript hashes, and the public record. The Hexagon source listing displays a matching prefix of the local TeX SHA-256; the complete downloaded public source ZIP was not byte-compared. See the public preprint for analytic proofs and assumptions. This software is not formal proof verification or independent peer review; comprehensive historical priority is not established. Generative AI was extensively used in mathematical development, manuscript drafting and computational checks.

Software license: MIT. The preprint itself is separately licensed CC BY 4.0 on Hexagon.

## Citation

Cite the linked preprint and this companion version. See `CITATION.cff`.
