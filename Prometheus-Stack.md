# Monitoring Kubernetes Cluster

To monitor the status of the kubernetes cluster, kube-prometheus aka Prometheus operator can be deployed in the cluster for monitoring. Kube-prometheus contains the prometheus stack, including Grafana for visualization of the metrics and Alertmanager for sending out the notification.

_An Operator is an application-specific controller that extends the Kubernetes API to create, configure, and manage instances of complex stateful applications on behalf of a Kubernetes user. It builds upon the basic Kubernetes resource and controller concepts but includes domain or application-specific knowledge to automate common tasks. Quoted from Core OS_

_The Prometheus Operator for Kubernetes provides easy monitoring definitions for Kubernetes services and deployment and management of Prometheus instances._

_Once installed, the Prometheus Operator provides the following features:_

_Create/Destroy: Easily launch a Prometheus instance for your Kubernetes namespace, a specific application or team easily using the Operator._

_Simple Configuration: Configure the fundamentals of Prometheus like versions, persistence, retention policies, and replicas from a native Kubernetes resource._

_Target Services via Labels: Automatically generate monitoring target configurations based on familiar Kubernetes label queries; no need to learn a Prometheus specific configuration language._

_Read up on this [blog post](https://coreos.com/blog/the-prometheus-operator.html) for more information._

Git clone the kube-prometheus repository and deploy the manifests folder. Once deployed, the Prometheus stack will start to monitor the kubernetes cluster. Each application in Prometheus stack has its own GUI. In this instance, Ingress Controller will be used to direct to each Prometheus stack's applications GUI. 

## Customise Kube-Prometheus

With kube-prometheus, it comes with pre-configured configurations, such as Prometheus alert rules, Grafana dashboard etc. There are 2 methods to customise kube-prometheus manifest file. The first method is to edit the existing manifest files and the next method is to generate whole new manifest files by following this [link](https://github.com/coreos/kube-prometheus#customizing-kube-prometheus). In this section, it will illustrate the latter method, which generating new manifest files.

The content of project kube-prometheus is created with a set of jsonnet files. The following needs to be installed to customise kube-prometheus:

* Golang
* [Jsonnet-bundler](https://github.com/jsonnet-bundler/jsonnet-bundler#install)
* jsonnet
* gojsontoyaml

To install Golang, enter apt-get install golang. Once installed, create a directory with this command mkdir ~/go. 
In Debian platform, copy and paste these lines to ~/.profile to [set the GOPATH](https://github.com/golang/go/wiki/SettingGOPATH).
```
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

Next, to install jsonnet-bundler, jsonnet and gojsontoyaml.
```
go get github.com/jsonnet-bundler/jsonnet-bundler/cmd/jb
go get github.com/google/go-jsonnet/cmd/jsonnet
go get github.com/brancz/gojsontoyaml
```

Refer to [here](https://github.com/jsonnet-bundler/jsonnet-bundler#install) for jb installation.

Once the 2 packages are installed, following this instruction [here](https://github.com/coreos/kube-prometheus#installing).

Download or copy [example.jsonnet](https://github.com/coreos/kube-prometheus/blob/master/example.jsonnet) to start customising kube-prometheus. Next download the [script](https://github.com/coreos/kube-prometheus/blob/master/build.sh) to build the kube-prometheus manifests files with the customised example.jsonnet.

To run the script on a Debian platform, enter `bash ./build.sh example.jsonnet`. The script will now build the new kube-prometheus manifest files with the customised setting.

The following lines were added to example.jsonnet to monitor FreeBSD platform for high CPU usage, high memory usage and disk capacity. These lines will be added to prometheus-rules.yaml and it will trigger when the expr condition is met. **Note:** Customise the 'for' variable to your own requirement. 'for' variable is the amount of time for a persistent alert in a pending state to change to firing state.

```
prometheusAlerts+:: {
  groups+: [
   {
     name: 'external-node',
     rules: [
       {
         alert: 'InstanceDown',
         annotations: {
           message: '{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 3 minutes.',
         },
         expr: 'up == 0',
         'for': '3m',
         labels: {
           severity: 'warning',
         },
       },
       {
         alert: 'CPUThresholdExceeded',
         annotations: {
           message: 'This device CPU usage has exceeded the thresold of 90% with a value of {{ $value }} for 3 minutes.',
         },
         expr: '100 - (avg by (instance) (irate(node_cpu_seconds_total{job="firewall-node-exporter",mode="idle"}[5m])) * 100) > 90',
         'for': '3m',
         labels: {
           severity: 'warning',
         },
       },
       {
         alert: 'MemoryUsageWarning',
         annotations: {
           message: 'This device Memory usage has exceeded the thresold of 80% with a value of {{ $value }} for 5 minutes.',
         },
         expr: '((node_memory_size_bytes - (node_memory_free_bytes + node_memory_cache_bytes + node_memory_buffer_bytes) ) / node_memory_size_bytes) * 100  > 80',
         'for': '5m',
         labels: {
           severity: 'warning',
         },
       },
        {
          alert: 'DiskSpaceWarning',
          annotations: {
            message: 'This device Disk usage has exceeded the thresold of 75% with a value of {{ $value }}.',
          },
          expr: '100 -  ((node_filesystem_free_bytes  * 100 / node_filesystem_size_bytes))  > 75',
          'for': '60m',
          labels: {
            severity: 'warning',
          },
        },
     ],
   },
  ],
},
```

To add a Grafana json file to add in a new dashboard, add the following lines. Note: Json file needs to be in the same directory as example.jsonnet.
```
grafanaDashboards+:: {
 'dashboard-example.json': (import 'dashboard-example.json'),
},
```

## Creating New Alerting Rule on Prometheus
In this section, it will illustrate on how to create new alerting rules on existing `prometheus-rules.yaml` file from kube-promentheus manifest.

The existing kube-prometheus's Prometheus alerting rules does not include rules for an external source. Prometheus will monitor the specified alerting rules and trigger the alert if the condition of the rule is met. The alert will then be fired to Alertmanager, which will then send out a notification to the user.

The existing rules from kube-prometheus can be found in `prometheus-rules.yaml` under the manifests folder. Simply add on additional alerting rules in the yaml file under `spec > group`
The following alerting rules were added to `prometheus-rules.yaml` to trigger alerts for external nodes outside of the kubernetes cluster.

```yaml
- alert: InstanceDown
  expr: up == 0
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "Instance {{ $labels.instance }} down"
    message: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 1 minutes."
- alert: CPUThresholdExceeded
  expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{job="firewall-node-exporter",mode="idle"}[5m])) * 100) > 90
  for: 3m
  labels:
    severity: warning
  annotations:
    summary: "Instance {{ $labels.instance }} CPU usage is dangerously high"
    message: "This device's CPU usage has exceeded the thresold of 90% with a value of {{ $value }} for 3 minutes."
- alert: MemoryUsageWarning
  expr:  ((node_memory_size_bytes - (node_memory_free_bytes + node_memory_cache_bytes + node_memory_buffer_bytes) ) / node_memory_size_bytes) * 100  > 80
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Instance {{ $labels.instance }} Memory usage is high"
    message: "This device's Memory usage has exceeded the thresold of 80% with a value of {{ $value }} for 5 minutes."
- alert: DiskSpaceWarning
  expr:  100 -  ((node_filesystem_free_bytes  * 100 / node_filesystem_size_bytes))  > 75
  for: 60m
  labels:
    severity: warning
  annotations:
    summary: "Instance {{ $labels.instance }} Disk usage is high"
    message: "This device's Disk usage has exceeded the thresold of 75% with a value of {{ $value }}."
```
Note: The alerting rule for MemoryUsageWarning has a different expr as the metrics exposed are from FreeBSD, which is the OS for OPNsense. FreeBSD is a Unix-like Platform. Thus, the naming of the metrics is slightly different compared to Linux platform. A typical expr for high memory usage on a Linux platform is `(((node_memory_MemTotal - node_memory_MemFree - node_memory_Cached) / (node_memory_MemTotal) * 100))`

## Integrating Prometheus Stack with Slack
We can also integrate Slack with Prometheus stack, which enables Alertmanager to send alerts to your Slack channel. Firstly, set up your Slack and create a channel for your alerts, in this case, `#alerts` will be used.

Next, click on your Slack and go to Administration, and Manage App. Search for Incoming WebHooks. Incoming WebHooks app is required for external sources to post a message on your Slack. Add configuration and choose the channel you want to post to, in this case, the channel is '#alerts'. Once you selected the channel, click Add Incoming WebHooks integration. A Webhook URL will be generated, **copy down this URL** as it will be used in Alertmanager configuration. Example of the URL:`https://hooks.slack.com/services/<token>`

Alertmanager configuration can be found in `alertmanager-secret.yaml` file. Example of the `alertmanager-secret.yaml` extracted from the kube-prometheus the repository is shown below.
```yaml
apiVersion: v1
data:
  alertmanager.yaml: Imdsb2JhbCI6IAogICJyZXNvbHZlX3RpbWVvdXQiOiAiNW0iCiJyZWNlaXZlcnMiOiAKLSAibmFtZSI6ICJudWxsIgoicm91dGUiOiAKICAiZ3JvdXBfYnkiOiAKICAtICJqb2IiCiAgImdyb3VwX2ludGVydmFsIjogIjVtIgogICJncm91cF93YWl0IjogIjMwcyIKICAicmVjZWl2ZXIiOiAibnVsbCIKICAicmVwZWF0X2ludGVydmFsIjogIjEyaCIKICAicm91dGVzIjogCiAgLSAibWF0Y2giOiAKICAgICAgImFsZXJ0bmFtZSI6ICJEZWFkTWFuc1N3aXRjaCIKICAgICJyZWNlaXZlciI6ICJudWxsIg==
kind: Secret
...
```

The long encoded texts you see above is the Alertmanager configuration. Let's decode and have a look at the configuration.
```bash
echo 'Imdsb2JhbCI6IAogICJyZXNvbHZlX3RpbWVvdXQiOiAiNW0iCiJyZWNlaXZlcnMiOiAKLSAibmFtZSI6ICJudWxsIgoicm91dGUiOiAKICAiZ3JvdXBfYnkiOiAKICAtICJqb2IiCiAgImdyb3VwX2ludGVydmFsIjogIjVtIgogICJncm91cF93YWl0IjogIjMwcyIKICAicmVjZWl2ZXIiOiAibnVsbCIKICAicmVwZWF0X2ludGVydmFsIjogIjEyaCIKICAicm91dGVzIjogCiAgLSAibWF0Y2giOiAKICAgICAgImFsZXJ0bmFtZSI6ICJEZWFkTWFuc1N3aXRjaCIKICAgICJyZWNlaXZlciI6ICJudWxsIg==' | base64 --decode
```
Output after decode:
```yaml

"global":
  "resolve_timeout": "5m"
"receivers":
- "name": "null"
"route":
  "group_by":
  - "job"
  "group_interval": "5m"
  "group_wait": "30s"
  "receiver": "null"
  "repeat_interval": "12h"
  "routes":
  - "match":
      "alertname": "DeadMansSwitch"
    "receiver": "null"
```

Now lets create a configuration for integrating with Slack. Download the `alertmanager.yaml` file. Place your Webhook URL in the `alertmanager.yaml` as indicated.

Once the `alertmanager.yaml` is ready, make sure you delete the `alertanager-secret.yaml` from the manifests folder from the kube-prometheus repository as you would like to use your own Alertmanager configuration. Make sure the namespaces monitoring is created as well.

Note: Do these steps before you create your Prometheus stack. The Alertmanager secret needs to be available first before the deployment.

Now run the following command to create the Alertmanager secret with the `alertmanager.yaml` that you just created.
```
kubectl create secret generic alertmanager-main -n monitoring --from-file=alertmanager.yaml --type=Opaque -oyaml --dry-run > alertmanager-secret.yaml
```

Check and make sure the secret is running, thereafter, continue with the steps to deploy the Prometheus stack. Open up the alertmanger web interface, go to Status and you should now see your configuration in the Config section.

## Monitoring Prometheus
Apart from the approach mentioned above, there is another approach to monitor Prometheus. Prometheus has an alert named `Watchdog`, formally known as `DeadMensSwitch`. This is an alert that is always firing from Prometheus to Alertmanager, and Alertmanager should continuously send to a receiver. This alert ensures the alerting pipeline is functional. Thus, we can take advantage of this alert to monitoring Prometheus.

In this instance, [healthchecks.io](https://healthchecks.io), a free external monitoring tool will be used. Set up an account and create a check in healthchecs.io. There are 2 methods to keep the check up, the first method is by making HTTP requests to the given URL, another method is by sending email to the given email address. Let's utilise the formal method and configure Alertmanager to do an HTTP request to the given URL via webhook.

This can be done by configuring the Alertmanager configuration file or `alertmanager.yaml` as shown below.
```yaml

route:
...
  group_wait: "30s"
  group_interval: "5m"
  repeat_interval: "12h"
  receiver: "general"
  routes:
  - match:
      alertname: "Watchdog"
    repeat_interval: 1m
    receiver: "healthcheck"
receivers:
  - name: "healthcheck"
    webhook_configs:
      - url: 'https://hc-ping.com/<given-url-from-healthchecks.io>'
  - name: "general"
```
Match is used to identify the alert named `Watchdog` from Prometheus and send via a receiver named `healthcheck`. The `repeat_interval` under match is to specify how long before the sending the alert again. However, do note that the global `group_interval` will still in effect. Which means even with a repeat_interval: 1m, the next repeat alert of Watchdog will still send base on `group_interval`, in this case, is 5 minutes.

Once the configuration is done, head over to healthchecks.io and check if the check status is up. Additional, integration such as Slack, OpsGenie can be added on the checks. It will notify you if the check is down, and with this, you can know if Prometheus is up and running.

Reference available [here](https://jpweber.io/blog/taking-advantage-of-deadmans-switch-in-prometheus/).

## Monitoring NGINX Ingress Controller
Monitoring the Ingress controller allows users to view the status such as the amount of request going in/out of the controller. This section will also cover how to add additional namespaces to kube-prometheus.
In NGINX ingress controller deployment file, there is an option to expose Prometheus metrics.
```yaml

annotations:
  prometheus.io/port: "10254"
  prometheus.io/scrape: "true"
```

with the options show above, the NGINX ingress controller will expose Prometheus metrics. Additional, add another port to expose the containerPort of ingress controller.
```yaml

- name: metrics
  containerPort: 10254
```

Next, create additional service to expose the port **10254** to external.
```yaml

apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: ingress-nginx-metrics
    app.kubernetes.io/part-of: ingress-nginx-metrics
  name: ingress-nginx-metrics
  namespace: ingress-nginx
spec:
  ports:
  - name: metrics
    port: 10254
    targetPort: metrics
  selector:
    app.kubernetes.io/name: ingress-nginx
    app.kubernetes.io/part-of: ingress-nginx
```

In order for Prometheus to scrape the metrics from ingress controller, a serviceMonitor object is required. Note: the selector matchLabels need to match with the newly created service object selector labels.
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  labels:
    app.kubernetes.io/name: ingress-nginx
    app.kubernetes.io/part-of: ingress-nginx
  name: ingress-nginx
  namespace: monitoring
spec:
  endpoints:
  - interval: 15s
    port: metrics
  namespaceSelector:
    matchNames:
    - ingress-nginx
  selector:
    matchLabels:
      app.kubernetes.io/name: ingress-nginx-metrics
      app.kubernetes.io/part-of: ingress-nginx-metrics
```

With kube-prometheus, it is also required to add in the namespace for the ingress controller to allow Prometheus to scrape from ingress controller metrics.

Navigate to kube-prometheus manifests files and look for `prometheus-roleSpecificNamespaces.yaml` and `prometheus-roleBindingSpecificNamespaces.yaml`. In this instance, the namespace where ingress controller is deployed is in ingress-nginx

Add in the following to `prometheus-roleSpecificNamespaces.yaml`.
```yaml

- apiVersion: rbac.authorization.k8s.io/v1
  kind: Role
  metadata:
    name: prometheus-k8s
    namespace: ingress-nginx
  rules:
  - apiGroups:
    - ""
    resources:
    - services
    - endpoints
    - pods
    verbs:
    - get
    - list
    - watch
```

Add in the following to `prometheus-roleBindingSpecificNamespaces.yaml`.
```yaml
  - apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: prometheus-k8s
      namespace: ingress-nginx
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: Role
      name: prometheus-k8s
    subjects:
    - kind: ServiceAccount
      name: prometheus-k8s
      namespace: monitoring
```

If all the above are done correctly, Prometheus will now be able to scrape the metrics from ingress controller and appear under Targets or Service Discovery in Prometheus GUI. An ingress controller Grafana dashboard can be found [here](https://github.com/kubernetes/ingress-nginx/blob/master/deploy/grafana/dashboards/nginx.json).

## Monitoring External Source
In this section, it will illustrate how to configure kube-prometheus to monitoring external targets, outside of the Kubernetes cluster. In this example, kube-prometheus will be scraping metrics from firewall VMs, which is running on FreeBSD, and also physical servers that run on Debian.

The OPNsense VMs are outside of the kubernetes cluster. Thus, to allow monitoring on the OPNsense VMs, some configurations have to be done. OPNsense has a plugins feature and node exporter is available for installation on the machine.

To install node exporter plugins on `OPNsense`, access the web interface and log in as root user.
The plugins option can be found under `System > Firmware > Plugins`. Search for `os-node-exporter` and install it. Once installed, reboot the machine.

To install node exporter on the physical server, which is running Debian OS, follow the instruction [here](https://prometheus.io/docs/guides/node-exporter/). Check using this command, curl http://localhost:9100/metrics to see if node exporter is working

Node exporter will now be available on the web interface under `Services`. Look for `Prometheus Exporter` and enable it. The Listen Address was set to the LAN IP address of the respective firewall LAN IP address, which is `10.0.1.6` and `10.0.1.7`. By default, the Listen Address is `0.0.0.0(all interfaces)`.

Once the Prometheus Exporter is enabled, node exporter will start to export the host machine metrics. To verify that node exporter is working, access any machine within the LAN network and type curl http://ip.add.re.ss:9100/metrics. In this case, to verify the node exporter is working on the OPNsense VMs, simply enter curl http://10.0.1.6:9100/metrics for firewall 1 and curl http://10.0.1.7:9100/metrics for firewall 2.

An example of the output of the command is as shown below:
```
# HELP go_gc_duration_seconds A summary of the GC invocation durations.
# TYPE go_gc_duration_seconds summary
go_gc_duration_seconds{quantile="0"} 6.5231e-05
go_gc_duration_seconds{quantile="0.25"} 6.5231e-05
go_gc_duration_seconds{quantile="0.5"} 8.886e-05
...
```

The metrics of the OPNsense VMs is now ready to be scraped. In order for prometheus-operator to scrape from the OPNsense VMs, additional configuration is required. The instruction is available on the prometheus-operator [Github Page](https://github.com/coreos/prometheus-operator/blob/master/Documentation/additional-scrape-config.md).

Create a yaml file and name it as `prometheus-additional.yaml`. The following configuration was used to scrape the metrics from our OPNsense VMs.
```yaml

- job_name: "firewall-node-exporter"
  static_configs:
          - targets: ["10.0.1.6:9100", "10.0.1.7:9100"]
            labels:
               namespace: "monitoring"
               service: "node-exporter"
```

Targets refer to the IP address and port of the machine that Prometheus will scrape the metrics from. Additional labels can be added in as well.

Next, create a secret with the `prometheus-additional.yaml` with the following command.

Note: namespace is set as monitoring because prometheus-operator is deployed under namespace `monitoring`.
```
kubectl create secret generic additional-scrape-configs --from-file=prometheus-additional.yaml --dry-run -oyaml --namespace=monitoring > additional-scrape-configs.yaml
```

`prometheus-additional.yaml` will be base64 encoded and input into a secret config file `additional-scrape-configs.yaml`
As shown below is the `additional-scrape-configs.yaml` created by the `prometheus-additional.yaml`.
```yaml
  apiVersion: v1
  data:
    prometheus-additional.yaml: LSBqb2JfbmFtZTogImZpcmV3YWxsLW5vZGUtZXhwb3J0ZXIiCiAgc3RhdGljX2NvbmZpZ3M6CiAgICAgICAgICAtIHRhcmdldHM6IFsiMTAuMC4xLjY6OTEwMCIsICIxMC4wLjEuNzo5MTAwIl0KICAgICAgICAgICAgbGFiZWxzOgogICAgICAgICAgICAgICBuYW1lc3BhY2U6ICJtb25pdG9yaW5nIgogICAgICAgICAgICAgICBzZXJ2aWNlOiAibm9kZS1leHBvcnRlciIK
  kind: Secret
  metadata:
    creationTimestamp: null
    name: additional-scrape-configs
    namespace: monitoring
```

To check if the encoded text is the same as the `prometheus-additional.yaml`, the following command can be used to verify.
```bash
  echo "encoded text" | base64 --decode
```

Lastly, edit the `prometheus-prometheus.yaml` under the manifests folder of prometheus-operator folder and add in the following to the `spec` section.
```yaml

  additionalScrapeConfigs:
    name: additional-scrape-configs
    key: prometheus-additional.yaml
```

Now deploy prometheus manifests folder and access the prometheus web interface. On the web interface, navigate to `Status > Targets`. `firewall-node-exporter`, the job_name for scraping from OPNsense VMs should be shown.

