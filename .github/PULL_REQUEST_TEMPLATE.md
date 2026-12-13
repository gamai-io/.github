## What this changes

<!-- One or two sentences. If it fixes a reported issue, link it. -->

## Evidence

<!--
The rule for this org: a claim about behaviour comes with something a stranger can re-run.
Paste the command and its output, or a test that fails before and passes after. "Tested locally" is not evidence.
-->

```
# command
# output
```

## Does this change what the product promises?

- [ ] No — internal, docs, or a fix that keeps documented behaviour
- [ ] Yes — and the docs that state the promise are updated in this PR (`docs/data-and-trust.md`,
      `spec/GAMAB-1.md`, README, or CHANGELOG)

## Checks

- [ ] Tests pass (`python3 -m unittest discover -s tests`)
- [ ] If this touches hashing, signatures, money, or closing: a second implementation or a fixed test vector
      covers it
- [ ] No secrets, keys, or personal data in the diff
