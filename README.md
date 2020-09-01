KYPO Sandbox Forward to MAN
=========

This role provides forwarding to MAN.

## Authors

Name          | Email          
------------- | ------------
Pavel Šeda    |   441048@mail.muni.cz

Example Playbook
----------------
```
- hosts:
      - routers
      - hosts
  become: true
  roles:
    - role: kypo-sandbox-logging-forward
      kslf_sandbox_name: "{{ kypo_global_sandbox_name }}" # Change this to the name of your training. Can contain only alphanumerical characters.
      kslf_priv_drop_to_syslog: true
      kslf_man_ip: "{{ hostvars['man'].man_ip_address }}"
      kslf_pool_id: "{{ kypo_global_pool_id }}"
      kslf_sandbox_id: "{{ kypo_global_sandbox_allocation_unit_id }}"

```


License
-------

MIT
