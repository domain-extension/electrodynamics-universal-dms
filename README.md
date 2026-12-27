# electrodynamics-universal-dms

A Domain Methodology Module for **Electrodynamics**, for use with the [Universal Learning Skill](https://github.com/Benovax/universal-learning-skill). It carries teaching, problem-solving, checking, and review methodology only. It contains no textbook content, page or figure locators, or learner data. Study material is supplied separately in the chat.

Contract: `learning-module/1`. Built with DMS (Domain Methodology Synthesis) from a standard intermediate undergraduate textbook and the author's earlier electrodynamics skill, then rewritten as book-independent methodology.

## Files

The module is flat. Start from `Manifest.md`, which lists every file and when to load it.

- `Methodology-Core.md`, plus the shards `Methodology-Statics.md`, `Methodology-Dynamics.md`, `Methodology-RadiationRelativity.md`
- `Extension-Tutor.md`, `Extension-Quiz.md`, `Extension-Problem.md`, `Extension-ProblemSolve.md`, `Extension-Review.md`
- `Capability-VisualSchema.json`
- `Capability-Elegance.md`, `Capability-Elegance-Cases.md` (used only when `/config:elegance:on`)

## Use

Add one row to the registry (`MODULES.md`) of the General Skill:

```
| Electrodynamics | https://github.com/domain-extension/electrodynamics-universal-dms |
```

## Quality statement

The module was checked by its builder against the module contract (file names, Manifest, extension points), for book-independence, and by a dry run through the five modes. It was not independently reviewed and has not been tested in a live chat.
