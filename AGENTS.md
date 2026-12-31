# AGENTS.md

ampacity is conductor ampacity and wire-sizing reference data, published as
language-neutral JSON in the `ampacity` npm package. It holds data, not
calculation code, and has no dependencies:

- `data/`: one file per standard (`e11.json` for ABYC E-11, `nec.json`,
  `uscg-33cfr183.json`), each recording its sources under `provenance`.
- `fixtures/`: spot-check cases an implementation should reproduce exactly.
- `test/`: parses the JSON, checks the promised keys, and checks data against
  fixtures.

```shell
npm test   # Node 20 or newer; no install or build step
```

A changed number carries its citation (table, edition, link if published) in
the pull request body, and a corrected value gets a fixture. The keys are a
cross-language contract. See [CONTRIBUTING.md](CONTRIBUTING.md) for what
belongs here.

CI also calls shared workflows from
[mark-brannan/.github](https://github.com/mark-brannan/.github). A pull request
is titled `type(area): summary`, which release-please reads from the squash
commit.
