KYPO Sandbox Forward to MAN
=========

This role provides forwarding to MAN.

Example Playbook
----------------
```
- hosts:
      - routers
      - hosts
  become: true
  roles:
    - role: kypo-sandbox-logging-forward
      clc_sandbox_name: "{{ kypo_global_sandbox_name }}" # Change this to the name of your training. Can contain only alphanumerical characters.
      clc_priv_drop_to_syslog: true
      clc_man_ip: "{{ hostvars['man'].man_ip_address}}"
      clc_pool_id: "{{ kypo_global_pool_id }}"
      clc_sandbox_id: "{{kypo_global_sandbox_allocation_unit_id}}"

```


License
-------

MIT
