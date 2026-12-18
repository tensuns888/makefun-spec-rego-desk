[![make.fun · desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218) [![rank](https://make.fun/badge/desk-spec-rego-20261218/tensuns888/makefun-spec-rego-desk/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218) [![reward](https://make.fun/badge/desk-spec-rego-20261218/tensuns888/makefun-spec-rego-desk/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)

# makefun-spec-rego-desk

Entry repository for the make.fun desk campaign **spec-rego**
(Rego in JavaScript desk round, $250, ends 2026-12-25 20:00 CST).

`DESK.json` holds exactly
`{"schema":"makefun/desk-entry/v1","campaign":"spec-rego"}`.
Per the brief, beside it this entry holds only this README and a root
licence file. Leaf work itself is submitted on the desk / as pull
requests against the campaign repository, one leaf per submission.

## Leaf work prepared locally (status stated plainly)

Five leaves were implemented locally, each on its own branch of a
local clone of the campaign repository, each touching only that
leaf's own file, and checked against the repository's public
examples:

| Leaf | Local branch | Public examples | Status |
|---|---|---|---|
| L026-array-compr | `leaf/L026-array-compr` | 24/24 pass (4 skipped: needs unlanded leaves) | Wave 2 posted 2026-12-15; this leaf was landed/credited to another contributor first. Our branch is kept for the record, not claimed. |
| L027-set-compr | `leaf/L027-set-compr` | 9/9 pass (1 skipped) | Wave 2; landed by another contributor first. Not claimed. |
| L028-object-compr | `leaf/L028-object-compr` | 6/6 pass (3 skipped) | Landed by another contributor first. Not claimed. |
| L049-sets | `leaf/L049-sets` | 12/12 pass | Wave 3 cases were **not posted** as of the last check; this leaf is not yet an eligible/credited unit. Held ready to submit if/when its wave posts. |
| L051-object-remove-filter | `leaf/L051-object-remove-filter` | 41/41 pass | Wave 3 cases were **not posted** as of the last check; not yet an eligible/credited unit. Held ready. |

Regression evidence from the same local runs: examples
L013+L014+L015 gave pass=345 fail=34 on every leaf branch, identical
to the unmodified base (the 34 failures pre-exist on the base and
need unlanded ref-heads capability); the repository unit tests
test/L011+L012+L013 passed 27/27.

No leaf above is claimed as credited. L049/L051 will only be
submitted through the desk once their wave's hidden cases are
posted, per campaign rules.
