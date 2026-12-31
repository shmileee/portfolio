---
number: 4
links:
  - study: rebuilding-the-network-as-one-policy
    label: the network
  - study: environments-you-can-create-and-destroy-with-one-command
    label: environments
---

We rebuilt the **network** in two steps. I replaced about 15 copies of the same Terraform module with explicit resources. Later, we defined the network segments in a single Cloud WAN policy. Then we made it possible to create or destroy **entire environments** with one command.
