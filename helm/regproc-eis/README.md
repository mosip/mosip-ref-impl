# Registration Processor External Integration Service

Helm chart for [registration-processor-external-integration-service](../../registration-processor/registration-processor-external-integration-service) (country EIS stub REST, **8201**, path `/registrationprocessor/v1/eis`).

## Install

```console
kubectl create namespace regproc
helm repo add mosip https://mosip.github.io/mosip-helm
helm -n regproc install regproc-eis mosip/regproc-eis
```

Image: `mosipdev/registration-processor-external-integration-service:release-1.4.x`. JVM flags: `additionalResources.javaOpts` → `JDK_JAVA_OPTIONS`. Config comes from config-server (`extraEnvVarsCM`).
