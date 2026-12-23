# .github

Do not glob. Never read `keys/`.

```
.github/
├── AGENTS.md
├── workflows/
│   ├── push-trigger.yml           # kattu@master-java21
│   └── use-pr-linker.yml
└── keys/                          # GPG — never read/edit/commit
```

`push-trigger.yml`: Maven at aggregator (`kernel/`, `registration-processor/`). Docker = child paths. OSSRH skip `master`+PR. Regproc Docker artifact `registration-processor`. Booking service and its Helm chart are moved to mosip/pre-registration (`pre-registration-service`, `helm/prereg-service`); no charts here.
