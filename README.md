nrpe_minikube
=============

Define some minikube specific nagios checks by NRPE

Requirements
------------

RedHat

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

- *nrpe_user*: set by the role itself
- *minikube_user*: user that can run minikube commands, set it as e.g. host_var


Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    ---
    - name: Test
      hosts: localhost
      remote_user: root
      roles:
        # GitHub checkout
        - ansible-role_nrpe_minikube
        # Ansible Galaxy
        #- arikkert.nrpe_minikube

License
-------

BSD

Author Information
------------------

   ARK-ICT
   Andre Rikkert de Koe - ICT
