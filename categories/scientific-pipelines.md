# Scientific Pipelines

Use this category for Jev gates experimental steps, triages hypotheses, or validates scientific results.

## Submission format

```md
- [Name](URL) - Industry: one-sentence description of the Jev use case.
```

## Entries

- [Jev4SLR](https://github.com/esyriani/Jev4SLR) `{type: cli}` - Literature screening: screens a paper title and abstract with TypeSafe Jev (`typesafe/jev-1.14` via OpenRouter) as a `Noul` or a `Choice` over INCLUDE, EXCLUDE, MAYBE_INCLUDE and MAYBE_EXCLUDE, keeps the human reference label local, and defaults the decision threshold to 0.5.
