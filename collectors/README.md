# Acme's collectors

A collector refreshes one piece of evidence and returns two facts: where the
artefact now lives, and the day it was produced. Nothing else is written back
into this repository — not the CSV, not the PDF, not a copy of anything.

```sh
kilagen update evidence           # say what would change
kilagen update evidence --apply   # record the new dates, then: git diff
```

| Collector | What it is |
|---|---|
| `manual` | Shipped with the framework. Records that a person refreshed the evidence and stamps today's date. Used by most of the catalog, `account-inventory` among them. |
| `okta-access-review` | Shipped as a template, raising `NotImplementedError`. Named by `access-review` so the wiring is visible before the integration exists. |
| `quarter-end` | Acme's own, in `collectors/quarter-end.py`. Stamps evidence with the end of the last completed quarter rather than the day it was fetched. Used by `mfa-enrolment-report`, `log-source-coverage`, `security-committee-minutes` and `sast-gate`. |

Dropping a `collectors/<name>.py` here overrides the framework's collector of
the same name, which is the same two-layer rule the framework vocabularies use.
