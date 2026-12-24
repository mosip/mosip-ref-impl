# helm

Charts for the two deployable services. `values.yaml` `additionalResources.javaOpts` → `JDK_JAVA_OPTIONS` (not in Dockerfile). Lint: `.github/workflows/chart-lint-publish.yml`. Booking chart is `prereg-service` in mosip/pre-registration.

```
helm/
├── regproc-external/   registration-processor-external-stage            8095  /registrationprocessor/v1/external
└── regproc-eis/        registration-processor-external-integration-service  8201  /registrationprocessor/v1/eis
    each: Chart.yaml  values.yaml  README.md  .helmignore  .gitignore
          templates/ _helpers.tpl deployment.yaml service.yaml service-account.yaml
                     clusterrolebinding.yaml servicemonitor.yaml virtualservice.yaml extra-list.yaml NOTES.txt
```
