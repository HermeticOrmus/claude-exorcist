## Summary

One paragraph: what changed and why (root cause or new capability).

## Type of Change

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature / residue category / subagent improvement
- [ ] Documentation only
- [ ] Refactor (no functional change)
- [ ] Breaking change (update version + migration notes)

## Domain Checklist (Exorcist-specific)

- [ ] New detection patterns or Ahrimanic/Kardec interpretations are backed by a real run on a Claude-built project and documented in `references/ahriman-kardec-training.md` or examples.
- [ ] JSON contracts, tier logic, or burn/verify flow changes preserve the "surgical + verify-or-revert + 3-strike" invariant.
- [ ] Subagent prompts still force "JSON array only" + consult the training reference.
- [ ] No new theater, disclaimers, or ideological framing was introduced in this PR (the tool must remain free of the residue it removes).
- [ ] Updated `SKILL.md`, `USAGE.md`, templates, or examples as needed.
- [ ] Tested the change by running an exorcism (or `--reveal-only`) on a target project.

## Testing Notes

- How the change was verified (specific project + command + outcome).
- Any new verify edge cases or covenant behaviors.
- Manual approval flow tested?

## References

- Related issues / prior exorcism runs
- Links to Anthropic critique, Steiner/Kardec source, or internal residue examples
- `references/ahriman-kardec-training.md` updates if the diagnostic lens changed
