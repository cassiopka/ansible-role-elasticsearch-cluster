# Ansible Role: Elasticsearch Cluster

An Ansible role that installs and configures an Elasticsearch cluster.

## Requirements

This role requires root access to install packages and configure the system. It is designed to work on Debian and RHEL based systems (AstraLinux and REDos are also supported).
 
## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
# The version of Elasticsearch to install
elasticsearch_version: 7.16.3

# The name of the Elasticsearch cluster
elasticsearch_cluster_name: "es-cluster"

# JVM heap size. It's recommended to set Xms and Xmx to the same value.
elasticsearch_jvm_heap_size: "1g"

# Path to directory where to store the data
elasticsearch_data_path: /var/lib/elasticsearch

# Path to log files
elasticsearch_log_path: /var/log/elasticsearch

# A list of plugins to install. Each item should be a dictionary with 'name' and 'url'.
elastic_plugins:
  - { name: "analysis-morphology", url: "https://github.com/nickyat/elasticsearch-analysis-morphology/releases/download/7.16.3/elasticsearch-analysis-morphology-7.16.3.zip" }

# A list of extra seed hosts to add to the discovery configuration.
# This is useful for nodes that are not managed by this Ansible inventory.
elasticsearch_extra_seed_hosts: []
```

## Dependencies

None.

## Example Playbook

```yaml
- hosts: elasticsearch_servers
  roles:
    - role: elasticsearch_cluster
```

## License

MIT