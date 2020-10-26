# Scaling out Elasticsearch

This project supports a single-node Elasticsearch cluster by default. Following the instructions in this page, you will be able to scale out that cluster by adding extra nodes.

![ES multi replicas](https://www.elastic.co/guide/en/elasticsearch/guide/master/images/elas_4404.png)

*image source: [Elasticsearch: The Definitive Guide » Replica Shards](https://www.elastic.co/guide/en/elasticsearch/guide/master/replica-shards.html)*

## Prerequisites

### Increase `vm.max_map_count`

One must increase the `vm.max_map_count` kernel setting on all Docker hosts running Elasticsearch in order to pass the [bootstrap checks](https://www.elastic.co/guide/en/elasticsearch/reference/current/bootstrap-checks.html) triggered by the production mode. To do this, follow the recommended instructions from the Elastic documentation: [Install Elasticsearch with Docker](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-cli-run-prod-mode).

## Configuration

### Compose mode

Using Docker Compose, the cluster will automatically bootstrap by discovering the other nodes running on the same machine. Simply proceed to the next steps. For more information, see [Bootstrapping a cluster » Auto-bootstrapping in development mode](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-bootstrap-cluster.html#_auto_bootstrapping_in_development_mode).

> FIXME: does not work because all instances listen on the same port (9200)

### Swarm mode

Both the `discovery.seed_hosts` and `cluster.initial_master_nodes` settings are necessary to bootstrap a cluster. It is possible to leverage the Docker internal DNS together with unicast Zen discovery mechanism in order to discover current cluster nodes. For that, simply set the `discovery.seed_hosts` Elasticsearch setting to the name of your Elasticsearch task, either in the `elasticsearch.yml` configuration file or via an environment variable.

For more information, see [Important discovery and cluster formation settings](https://www.elastic.co/guide/en/elasticsearch/reference/current/discovery-settings.html).

Example (Swarm mode):
```yml
# docker-stack.yml

  elasticsearch:
    environment:
      # Force publishing on the 'elk' overlay.
      network.publish_host: _eth0_
      # Set a predictable node name.
      node.name: elk_elasticsearch.{{.Task.Slot}}
      # Disable single-node discovery.
      discovery.type: ''
      # Use internal Docker round-robin DNS for unicast discovery.
      discovery.seed_hosts: tasks.elasticsearch
      # Define initial masters, assuming a cluster size of at least 3.
      cluster.initial_master_nodes: elk_elasticsearch.1,elk_elasticsearch.2,elk_elasticsearch.3
```

## Port mapping

The default docker-compose file uses static host port mapping for the `elasticsearch` service. This prevents scaling services because a single port can be mapped only once on the host. Instead, you have to either disable port mapping completely, or let Docker map container ports to random host ports in order to prevent clashes.

Example:
```yml
# docker-compose.yml

  elasticsearch:
    ports:
        # map to random host ports instead of static ports, eg. 32000:9200
      - '9200'
      - '9300'
```

## Data persistence

In the default configuration, multiple Elasticsearch nodes are not allowed to share the same data volume. This limitation can be removed by setting the `node.max_local_storage_nodes` setting to the number of Elasticsearch nodes in the cluster.

Example:
```yml
# docker-compose.yml

  elasticsearch:
    environment:
      node.max_local_storage_nodes: '3'
```

## Scaling out

Start the ELK stack with multiple `elasticsearch` replicas:

```console
$ docker-compose up -d --scale elasticsearch=3
Creating docker-elk_elasticsearch_1 ... done
Creating docker-elk_elasticsearch_2 ... done
Creating docker-elk_elasticsearch_3 ... done
Creating docker-elk_kibana_1        ... done
Creating docker-elk_logstash_1      ... done
```

The cluster should bootstrap:
```console
$ docker logs docker-elk_elasticsearch_2
...
{"type": "server", "timestamp": "2019-11-07T23:43:28,818Z", "level": "INFO", "component": "o.e.c.s.ClusterApplierService", "cluster.name": "docker-cluster", "node.name": "elk_elasticsearch.2", "message": "master node changed {previous [], current [{elk_elasticsearch.1}{iaojnf4mQZyuhmGRzEdjaw}{uY0WaM9_SkOTGfawR2T2uQ}{10.0.3.9}{10.0.3.9:9300}{dilm}{ml.machine_memory=18334330880, ml.max_open_jobs=20, xpack.installed=true}]}, added {{elk_elasticsearch.1}{iaojnf4mQZyuhmGRzEdjaw}{uY0WaM9_SkOTGfawR2T2uQ}{10.0.3.9}{10.0.3.9:9300}{dilm}{ml.machine_memory=18334330880, ml.max_open_jobs=20, xpack.installed=true},{elk_elasticsearch.3}{IxmnhJE6S8qpX41co-iwhQ}{pKqmFTC_TqiqMsF3fLCGmw}{10.0.3.8}{10.0.3.8:9300}{dilm}{ml.machine_memory=18334330880, ml.max_open_jobs=20, xpack.installed=true},}, term: 2, version: 1, reason: ApplyCommitRequest{term=2, version=1, sourceNode={elk_elasticsearch.1}{iaojnf4mQZyuhmGRzEdjaw}{uY0WaM9_SkOTGfawR2T2uQ}{10.0.3.9}{10.0.3.9:9300}{dilm}{ml.machine_memory=18334330880, ml.max_open_jobs=20, xpack.installed=true}}" }
```

All nodes will show up in Kibana's Monitoring app:

![ES cluster Kibana](https://user-images.githubusercontent.com/3299086/68428338-44e3bd80-01ac-11ea-987c-e0daf103b328.png)