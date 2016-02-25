- marathon: **mantl-marathon**
  - Dependencies
    - marathon-consul.cfg
    - nginx-proxy.yml
    - collectd.yml
    - jobs.yml
    - distributive.yml

    - key: zk
      value: "{{ marathon_zk_connect }}"
    - key: ssl_keystore_password
      value: "{{ marathon_keystore_password }}"
    - key: http_port
      value: 18080
    - key: event_subscriber
      value: http_callback
    - key: hostname
      value: "{{ inventory_hostname }}.node.{{ consul_dns_domain }}"
    - key: artifact_store
      value: "file:///etc/marathon/store"
