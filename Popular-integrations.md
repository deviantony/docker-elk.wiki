# Extending the stack with third-party integrations

This page describes how to install and configure some popular plugins for the Elastic Stack.

---

#### Contents

* [SENTINL](#sentinl)

---

## SENTINL

[Sentinl](https://github.com/sirensolutions/sentinl) is and alerting & reporting app for Kibana.

### Installation

ℹ️ **[SENTINL releases](https://github.com/sirensolutions/sentinl/releases)**

Add the following instruction to the Kibana Dockerfile:

```dockerfile
RUN kibana-plugin install https://github.com/sirensolutions/sentinl/releases/download/tag-{release}/sentinl-{release}.zip
```

### Configuration

An example Kibana configuration for SENTINL is available in the SENTINL documentation: [Config Example](http://sentinl.readthedocs.io/en/latest/Config-Example/#kibana-config-for-sentinl-v5).

#### With SearchGuard

An extra security configuration is required to use docker-elk together with SENTINL and Search Guard. An example is available in the Search Guard documentation: [Using Search Guard with SENTINL](https://docs.search-guard.com/latest/search-guard-sentinl#configuring-search-guard-for-sentinl).

Authentication can be configured following the instructions from the SENTINL documentation: [Authentication](http://sentinl.readthedocs.io/en/latest/Authentication/).