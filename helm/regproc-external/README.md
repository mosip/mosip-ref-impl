# Registration Processor External Stage

Helm chart for [registration-processor-external-stage](../../registration-processor/registration-processor-external-stage) (Vert.x stage, HTTP **8095**, health `/registrationprocessor/v1/external/actuator/health`).

## Install

```console
kubectl create namespace regproc
helm repo add mosip https://mosip.github.io/mosip-helm
helm -n regproc install regproc-external mosip/regproc-external
```

Image: `mosipdev/registration-processor-external-stage:release-1.4.x`. JVM flags: `additionalResources.javaOpts` → `JDK_JAVA_OPTIONS`. Config comes from config-server (`extraEnvVarsCM`).
