# .github

Do not glob. Never read `keys/`.

```
.github/
├── AGENTS.md
├── workflows/
│   ├── push-trigger.yml           # kattu@master-java21
│   ├── chart-lint-publish.yml     # helm/** → kattu chart-lint-publish
│   └── use-pr-linker.yml
└── keys/                          # GPG — never read/edit/commit
```

`push-trigger.yml`: Maven at aggregator (`kernel/`, `registration-processor/`). Docker = child paths. OSSRH skip `master`+PR. Regproc Docker artifact `registration-processor`. Charts: `helm/regproc-external`, `helm/regproc-eis`. Booking service and its Helm chart are moved to mosip/pre-registration (`pre-registration-service`, `helm/prereg-service`).
