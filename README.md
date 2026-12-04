# Mosquitto Helm Chart

Deploys the [Eclipse Mosquitto](https://mosquitto.org) MQTT broker from its [official image](https://hub.docker.com/_/eclipse-mosquitto), with password login and the built-in status page on port 9883.

```sh
helm repo add mosquitto https://tonylea.github.io/helm-chart-mosquitto
helm install mosquitto mosquitto/mosquitto --set existingSecret=mosquitto-users
```

## Logins

`existingSecret` names a Secret that already exists in the release's namespace.
Each key is a username and its value is the plain-text password:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mosquitto-users
stringData:
  alice: correct-horse
  bob: battery-staple
```

Changing a password needs a pod restart.

## Values

| Value | Default |
| --- | --- |
| `image.tag` | `2.1.4-alpine` |
| `existingSecret` | none; required |
| `persistence.size` | `1Gi` |
| `persistence.storageClass` | empty; the cluster default |
| `service.type` | `ClusterIP` |
| `httpRoute.enabled` | `false` |
| `httpRoute.parentRefs` | `[]`; required when enabled |
| `httpRoute.hostnames` | `[]` |
| `resources` | `{}` |
