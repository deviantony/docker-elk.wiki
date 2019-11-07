# Scaling out Elasticsearch

This project supports a single-node Elasticsearch cluster by default. Following the instructions in this page, you will be able to scale out that cluster by adding extra nodes.

![ES multi replicas](https://www.elastic.co/guide/en/elasticsearch/guide/master/images/elas_4404.png)

*image source: [Elasticsearch: The Definitive Guide » Replica Shards](https://www.elastic.co/guide/en/elasticsearch/guide/master/replica-shards.html)*

## Prerequisites

### Increase `vm.max_map_count`

One must increase the `vm.max_map_count` kernel setting on all Docker hosts running Elasticsearch in order to pass the [bootstrap checks](https://www.elastic.co/guide/en/elasticsearch/reference/current/bootstrap-checks.html) triggered by the production mode. To do this follow, the recommended instructions from the Elastic documentation: [Install Elasticsearch with Docker](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-cli-run-prod-mode)

### Enable Zen discovery

Use the [`zen`](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-hosts-providers.html) discovery plugin instead of `single-node`, the default in the included [Elasticsearch configuration file](https://github.com/deviantony/docker-elk/blob/master/elasticsearch/config/elasticsearch.yml#L11). This can be changed either in the `elasticsearch.yml ` configuration file or via an environment variable.

It is possible to leverage the Docker internal DNS together with unicast Zen discovery mechanism in order to discover current cluster nodes. For that, simply set the `discovery.seed_hosts` Elasticsearch setting to the name of your Elasticsearch task, either in the `elasticsearch.yml ` configuration file or via an environment variable as above.

Full example (Swarm mode):
```yml
# docker-stack.yml

  elasticsearch:
    environment:
      # set a predictable node name
      node.name: elk_elasticsearch.{{.Task.Slot}}
      # use 'zen' discovery plugin (default if unset)
      discovery.type: zen
      # use internal Docker round-robin DNS for unicast discovery
      discovery.seed_hosts: tasks.elasticsearch
      # define initial masters, assuming a cluster size of at least 3
      cluster.initial_master_nodes: elk_elasticsearch.1,elk_elasticsearch.2,elk_elasticsearch.3
```

Both the `discovery.seed_hosts` and `cluster.initial_master_nodes` settings are necessary to bootstrap a cluster. For more information, see [Important discovery and cluster formation settings](https://www.elastic.co/guide/en/elasticsearch/reference/current/discovery-settings.html).

## Port mapping

The default docker-compose file uses static host port mapping for the `elasticsearch` service. This prevents service outscaling because a single port can be mapped only once on the host. Instead, you have to either disable port mapping completely, or let Docker map container ports to random host ports in order to prevent clashes.

Example:
```yml
# docker-compose.yml

  elasticsearch:
    ports:
        # map to random host ports instead of static ports, eg. 32000:9200
      - "9200"
      - "9300"
```

## Scaling out

Once the ELK stack is fully started, scale out the `elasticsearch` service:

```
❯ docker-compose scale elasticsearch=3
Creating and starting elk_elasticsearch_2 ... done
Creating and starting elk_elasticsearch_3 ... done
```

Your extra nodes should automatically join the current master:
```
❯ docker logs elk_elasticsearch_2 
...
[2017-03-14T15:51:08,123][INFO ][o.e.c.s.ClusterService   ] [hDXuwLj]
  detected_master {IFnVp82}{IFnVp82CT--XfrPcrU-ndg}{xBfP-4jNTx2FXVLPlMzLLw}{172.18.0.2}{172.18.0.2:9300},
  added {{8pF4rmm}{8pF4rmmoR4uk3pNTQuQ9qQ}{k__zZfnPTQa3-GMFD7_oAw}{172.18.0.6}{172.18.0.6:9300},{IFnVp82}{IFnVp82CT--XfrPcrU-ndg}{xBfP-4jNTx2FXVLPlMzLLw}{172.18.0.2}{172.18.0.2:9300},},
  reason: zen-disco-receive(from master [master {IFnVp82}{IFnVp82CT--XfrPcrU-ndg}{xBfP-4jNTx2FXVLPlMzLLw}{172.18.0.2}{172.18.0.2:9300} committed version [39]])
```

All nodes will show up in Kibana's Monitoring app:

![ES cluster Kibana](https://user-images.githubusercontent.com/3299086/68428338-44e3bd80-01ac-11ea-987c-e0daf103b328.png)