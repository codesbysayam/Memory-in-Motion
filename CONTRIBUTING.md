# Contributing to Memory in Motion

Memory in Motion is an educational, deterministic laboratory for exploring recurrent associative memory, interference, and bounded-state trade-offs. Contributions should make the experiments easier to inspect and the scientific claims easier to verify.

## Development setup

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Validation

```bash
npm run lint
npm run build
```

The lint script performs TypeScript type-checking. The build script creates the production Vite bundle. Report exact outcomes; do not describe an unexecuted check as passing.

## Scientific and implementation standards

- Keep experiment inputs, parameters, and outputs deterministic where the experiment claims determinism.
- Label pedagogical simplifications explicitly; do not imply that a toy simulation reproduces production-scale model behaviour.
- Preserve mathematical definitions and distinguish measured outputs from explanatory interpretation.
- Make state updates and matrix differences inspectable when they are part of an experiment.
- Avoid hard-coded result curves that imitate computed experimental output.
- Include boundary cases such as empty state, repeated writes, distractors, and parameter extremes.
- Keep BDH, BDH-CQ, recurrent associative memory, and conventional state-space models conceptually distinct.

## Pull request checklist

- [ ] Identify the learning objective or scientific question affected.
- [ ] Explain the mathematical or interaction change.
- [ ] Include reproducible steps and expected observations.
- [ ] Add tests or deterministic fixtures for changed calculations.
- [ ] Check narrow screens and keyboard interaction for changed UI.
- [ ] Run type-checking and production build.
- [ ] Update references and limitations when claims change.

## Research integrity

Cite external papers and datasets close to the claims they support. Do not claim benchmark results, model scale, or empirical validation unless the repository contains reproducible evidence. Keep generated fixtures and illustrative values clearly identified.
