After you have a local Kubernetes cluster up and running with Docker Desktop, and installed necessary [utilities](https://github.com/chauvm/techcare_onboarding/wiki/Kubernetes) to interact with Kubernetes, you can install Elasticsearch using Helm.

* Install an Elasticsearch cluster: https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-elasticsearch.html
* Install Kibana to interact with the Elasticsearch cluster via UI console: https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-kibana.html

Now you can start creating an index via curl similar to this guide (skip their start_local step because we already set up Elasticsearch in previous steps): https://www.elastic.co/guide/en/elasticsearch/reference/8.17/getting-started.html#getting-started-index-creation.