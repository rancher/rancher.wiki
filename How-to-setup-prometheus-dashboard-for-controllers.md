## Description
These instruction are for setting up monitoring along with a dashboard that display metrics about norman controllers running on the cluster. The metrics shown are the following:
__note:__ handler-key means the handler ran for an object with an ID equal to key
* Total handler-key pair failures
* Handler-key pair failure frequency
* Total handler executions
* Handler execution frequency
* Controller execution total


## Setup
1. Add `CATTLE_PROMETHEUS_METRICS` with value `true` to rancher's environments variables. This can be done during installation or added to the rancher deployments.

2. Create an API key and copy the value.

3. Store API key in a secret in the cattle-system namespace.

4. Create a service monitor similar to the following:
## Description
These instruction are for setting up monitoring along with a dashboard that display metrics about norman controllers running on the cluster. The metrics shown are the following:
__note:__ handler-key means the handler ran for an object with an ID equal to key
* Total handler-key pair failures
* Handler-key pair failure frequency
* Total handler executions
* Handler execution frequency
* Controller execution total


## Setup
1. Add `CATTLE_PROMETHEUS_METRICS` with value `true` to rancher's environments variables. This can be done during installation or added to the rancher deployments.

2. Create an API key and copy the value.

3. Store API key in a secret in the cattle-system namespace.

4. Create a service monitor similar to the following:
```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  labels:
    app: rancher
    release: rancher
  name: rancher
  namespace: cattle-system
spec:
  endpoints:
  - bearerTokenSecret:
      key: token
      name: <secret name from step 3>
    port: http
    tlsConfig:
      caFile: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      insecureSkipVerify: true
      serverName: rancher
  jobLabel: rancher
  namespaceSelector:
    matchNames:
    - cattle-system
  selector:
    matchLabels:
      app: rancher
      chart: <this should match the rancher service's chart label's value>
      release: rancher
```



5. Navigate to the local cluster and enable monitoring.

6. Go to prometheus and login. Default login credentials can be found here: https://rancher.com/docs/rancher/v2.5/en/monitoring-alerting/guides/customize-grafana/

7. Hover of `+` in the sidebar and then select `import`.

8. Copy and paste JSON from here: https://raw.githubusercontent.com/git-ival/rancher2-scaling/master/control-plane/modules/aws-k3s/files/controllers-dashboard.json

9. Navigate to the Rancher Internal Controllers Dashboard. The graphs should start to populate. The top two may not populate right away.


5. Navigate to the local cluster and enable monitoring.

6. Go to prometheus and login. Default login credentials can be found here: https://rancher.com/docs/rancher/v2.5/en/monitoring-alerting/guides/customize-grafana/

7. Hover of `+` in the sidebar and then select `import`.

8. Copy and paste JSON from here: https://raw.githubusercontent.com/git-ival/rancher2-scaling/master/control-plane/modules/aws-k3s/files/controllers-dashboard.json

9. Navigate to the Rancher Internal Controllers Dashboard. The graphs should start to populate. The top two may not populate right away.