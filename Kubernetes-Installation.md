# Kubernetes Cluster Setup

***
Reference: https://phoenixnap.com/kb/how-to-install-kubernetes-on-centos
***

### Configure Kubernetes Repository
Kubernetes packages are not available from official CentOS 7 repositories. This step needs to be performed on the Master Node, and each Worker Node you plan on utilizing for your container setup. Enter the following command to retrieve the Kubernetes repositories.
```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```
For the deployment name use "es-manual" or simply "elasticsearch".

The name may be chosen freely, b### Create Elasticsearch deployment
Create the deployment with the following command
```
kubectl create deployment <elasticsearch deployment name> --image elasticsearch:7.8.0
```
For the deployment name use "es-manual" or simply "elasticsearch".

The name may be chosen freely, but should be the same as used in the configuration file for Logstash ("logstash_config_map.yaml") for the output.elasticsearch.hosts value.

### Verify deployment
Check if the deployment was created successfully.
```
kubectl get deploymeut should be the same as used in the configuration file for Logstash ("logstash_config_map.yaml") for the output.elasticsearch.hosts value.

### Verify deployment
Check if the deployment was created successfully.
```
kubectl get deployments
```

Check if the pods are running.
```
kubectl get pods
```

### Troubleshooting
If the pod crashes edit the deployment and add the discovery type field as shown below.
```
kubectl edit deployment <elasticsearch deployment name>
```
```
      containers:
      - env:
        - name: discovery.type
          value: single-node
        image: elasticsearch:7.8.0
        imagePullPolicy: IfNotPresent
        name: elasticsearch
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      ...

```
### Expose Elasticsearch internally
Expose the deployment by creating an internal service.
```
kubectl expose deployment <elasticsearch deployment name> --port 9200
```

The redis cluster is accessible at "_elasticsearch_deployment name_.default.svc.cluster.local:9200"

# Kibana Deployment

### Create Kibana deployment
Create the deployment with the following command
```
kubectl create deployment <kibana deployment name> --image kibana:7.8.0
```
For the deployment name use "kib-manual" or simply "kibana".

### Discovery of ElasticSearch 
Like with the Elasticsearch instance, our Kibana instance isn’t going to work straight away. The reason for this is that it doesn’t know where the Elasticsearch instance is running. By default, it will be trying to connect using the URL http://elasticsearch:9200. 

We set the elastic search URL as an environment variable.
```
kubectl set env deployments/<kibana deployment name> ELASTICSEARCH_HOSTS=http://<elasticsearch deployment name>.default.svc.cluster.local:9200
```
### Expose Kibana internally
Expose the deployment as internal service.
```
kubectl expose deployment <kibana deployment name> --port 5601
```

***
**Note**: the name of the kibana deployment is also used in the Ingress configuration, see [[Kubernetes AWS Ingress installation|Kubernetes-AWS-Ingress-installation]].
***

### Kibana and index patterns
The first time after deployment when Kibana is opened it may ask to define at least one index pattern. Defining a pattern consists of two steps

1. define a pattern
2. define a time filter

In the first step a simple '\*' will do as a pattern. In the second step '@timestamp' can be selected as a filter.

The patterns and time filters defined can be viewed by selecting _Stack Management_ in the hamburger menu, followed by _Index Patterns_.

# Logstash Deployment

### Create Logstash deployment
Before creating the logstash deployment first apply the configuration map
```
kubectl apply -f logstash_config_map.yaml
```

For the Logstash deployment the name of the deployment may be chosen freely. Typically the name is set to "log-manual" or simply "logstash". If set to a value other than the default one the name should be modified at several places in the deployment file "logstash_deployment.yaml".

Create the logstash deployment with the following command
```
kubectl apply –f logstash_deployment.yaml
```

Check if the pod "_logstash deployment name_-xxxxx" is running.
```
kubectl get pods
```

Check the logs of the logstash pod.
```
kubectl logs deployment/<logstash deployment name>
```

***
**Note**: You may notice errors stating there are “No Available Connections” to the Elasticsearch instance endpoint with the URL http://elasticsearch:9200/. This comes from some default configuration within the Docker Image, but does not affect our pipeline, so can be ignored in this case.
***

