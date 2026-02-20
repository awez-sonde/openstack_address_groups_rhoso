# RHOSO / Neutron Address Groups Demo (NSX IPSet Equivalent)

## Goal
Demonstrate how **Neutron Address Groups** can be used as an **NSX IPSet-like** construct in Red Hat OpenStack Services on OpenShift (RHOSO), by restricting **SSH (TCP/22)** access using a **Security Group rule** that references an **Address Group**.

---

## Lab Setup
Three instances (all on the same Neutron network):

```
sh-5.1$ openstack server list
+--------------------------------------+---------------------------+--------+----------------------+--------+--------+
| ID                                   | Name                      | Status | Networks             | Image  | Flavor |
+--------------------------------------+---------------------------+--------+----------------------+--------+--------+
| 2f769a71-b09d-46c6-91e0-173064595844 | vm-bgp-test-2             | ACTIVE | private=172.16.0.136 | cirros | tiny   |
| cccb20c8-965d-4082-815a-0ed69846559d | test-serbver-non-bgp-node | ACTIVE | private=172.16.0.115 | cirros | tiny   |
| 68115f04-3a27-436e-b6ab-5a2829f3ee38 | test-server               | ACTIVE | private=172.16.0.188 | cirros | tiny   |
+--------------------------------------+---------------------------+--------+----------------------+--------+--------+
```


All VMs currently use the `basic` security group.


```
sh-5.1$ openstack server show test-serbver-non-bgp-node | grep -i security
| security_groups                     | name='basic'                                                                                                                                                                                        |
sh-5.1$ openstack server show vm-bgp-test-2  | grep -i security
| security_groups                     | name='basic'                                                                                                                                                                                        |
sh-5.1$ openstack server show test-server   | grep -i security
| security_groups                     | name='basic'                                                                                                                                                                                        |
```

The `basic` security group does not have port 22 enabled

```
sh-5.1$ openstack security group show basic 
+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field           | Value                                                                                                                                                                                                                                                                                                  |
+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| created_at      | 2025-11-08T17:43:35Z                                                                                                                                                                                                                                                                                   |
| description     | basic                                                                                                                                                                                                                                                                                                  |
| id              | d2328f1a-cea5-42de-b8ca-0097e299d1f3                                                                                                                                                                                                                                                                   |
| name            | basic                                                                                                                                                                                                                                                                                                  |
| project_id      | dfdb36ff891c4c9b8a4b7605dede413d                                                                                                                                                                                                                                                                       |
| revision_number | 10                                                                                                                                                                                                                                                                                                     |
| rules           | created_at='2025-11-08T17:43:54Z', direction='ingress', ethertype='IPv4', id='780be442-8ca4-40e9-854a-0f6c82247b21', normalized_cidr='0.0.0.0/0', protocol='icmp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='14', updated_at='2025-11-08T17:43:54Z'                                              |
|                 | created_at='2025-11-15T13:39:53Z', direction='ingress', ethertype='IPv4', id='a64a5558-0782-4071-8a10-b45f5ac13675', normalized_cidr='0.0.0.0/0', port_range_max='8080', port_range_min='8080', protocol='tcp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='59', updated_at='2025-11-15T13:39:53Z' |
|                 | created_at='2025-11-08T17:43:59Z', direction='ingress', ethertype='IPv4', id='e7e8cb76-ae55-40f2-ad9d-2e0423aeff6e', normalized_cidr='0.0.0.0/0', port_range_max='53', port_range_min='53', protocol='udp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='15', updated_at='2025-11-08T17:43:59Z'     |
|                 | created_at='2025-11-08T17:43:35Z', direction='egress', ethertype='IPv6', id='ee88d89a-d1c7-45d5-bdad-d348c1202493', standard_attr_id='12', updated_at='2025-11-08T17:43:35Z'                                                                                                                           |
|                 | created_at='2025-11-08T17:43:35Z', direction='egress', ethertype='IPv4', id='fc0fa6d5-7604-447a-aac9-1df05d152e11', standard_attr_id='11', updated_at='2025-11-08T17:43:35Z'                                                                                                                           |
| shared          | False                                                                                                                                                                                                                                                                                                  |
| stateful        | True                                                                                                                                                                                                                                                                                                   |
| tags            | []                                                                                                                                                                                                                                                                                                     |
| updated_at      | 2026-02-20T11:21:38Z                                                                                                                                                                                                                                                                                   |
+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

---

## Test 

We will 

- Create address group in security group basic calledd 'allowed-ssh' such that only two vms can reach each other on port 22
- Add two VM's IP to it
    - test-server-non-bgp-node (172.16.0.115) 
    - vm test-server  (172.16.0.188) 

So the expected outcome is:

test-server ↔ test-serbver-non-bgp-node SSH should work (both IPs are in the address group)  
vm-bgp-test-2 → test-server/test-serbver-non-bgp-node   SSH should fail (vm-3 IP is not in the address group)

---

## Pre Validation

Currently the basic security group does not have port 22 enabled as mentioned earlier so lets try to ssh from normal compute nodes to these VM's.It should not work as port 22 has not been enabled.

```
[root@rhoso-compute-bgp ~]# nc 172.16.0.115 22
^C

[root@rhoso-compute-bgp ~]# nc -v 172.16.0.115 22
Ncat: Version 7.92 ( https://nmap.org/ncat )
Ncat: TIMEOUT.

[root@rhoso-compute-bgp ~]# nc -v 172.16.0.188 22
Ncat: Version 7.92 ( https://nmap.org/ncat )
Ncat: TIMEOUT.
[root@rhoso-compute-bgp ~]# 


```


## Step 1

Lets create an address group called `allowed-ssh` and add the required ips in it

```
sh-5.1$ openstack address group create allowed-ssh --description "Allowed SSH peers"                                                                                        
+-------------+--------------------------------------+
| Field       | Value                                |                                                                                                                      
+-------------+--------------------------------------+
| addresses   | []                                   |                                                                                                                      
| description | Allowed SSH peers                    |                                                                                                                      
| id          | c6fe2f37-8fa4-43b3-b76c-8e3b40b9b805 |
| name        | allowed-ssh                          |
| project_id  | dfdb36ff891c4c9b8a4b7605dede413d     |
+-------------+--------------------------------------+
```

```
sh-5.1$ openstack address group set allowed-ssh --address 172.16.0.115/32 --address 172.16.0.188/32
sh-5.1$ openstack address group show allowed-ssh
+-------------+----------------------------------------+
| Field       | Value                                  |
+-------------+----------------------------------------+
| addresses   | ['172.16.0.115/32', '172.16.0.188/32'] |
| description | Allowed SSH peers                      |
| id          | c6fe2f37-8fa4-43b3-b76c-8e3b40b9b805   |
| name        | allowed-ssh                            |
| project_id  | dfdb36ff891c4c9b8a4b7605dede413d       |
+-------------+----------------------------------------+
sh-5.1$ 
```


## Step 2 

Add the address group in the security group `basic` as a rule

```
sh-5.1$ openstack security group rule create basic \
    --protocol tcp --dst-port 22 \
    --remote-address-group allowed-ssh

+-------------------------+--------------------------------------+
| Field                   | Value                                |
+-------------------------+--------------------------------------+
| created_at              | 2026-02-20T11:33:36Z                 |
| description             |                                      |
| direction               | ingress                              |
| ether_type              | IPv4                                 |
| id                      | 56f76e35-1e9f-4692-b555-629a1aa3e3f3 |
| name                    | None                                 |
| normalized_cidr         | None                                 |
| port_range_max          | 22                                   |
| port_range_min          | 22                                   |
| project_id              | dfdb36ff891c4c9b8a4b7605dede413d     |
| protocol                | tcp                                  |
| remote_address_group_id | c6fe2f37-8fa4-43b3-b76c-8e3b40b9b805 |
| remote_group_id         | None                                 |
| remote_ip_prefix        | None                                 |
| revision_number         | 0                                    |
| security_group_id       | d2328f1a-cea5-42de-b8ca-0097e299d1f3 |
| tags                    | []                                   |
| updated_at              | 2026-02-20T11:33:36Z                 |
+-------------------------+--------------------------------------+

sh-5.1$ openstack security group show basic 
+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Field           | Value                                                                                                                                                                                                                                                                                                   |
+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| created_at      | 2025-11-08T17:43:35Z                                                                                                                                                                                                                                                                                    |
| description     | basic                                                                                                                                                                                                                                                                                                   |
| id              | d2328f1a-cea5-42de-b8ca-0097e299d1f3                                                                                                                                                                                                                                                                    |
| name            | basic                                                                                                                                                                                                                                                                                                   |
| project_id      | dfdb36ff891c4c9b8a4b7605dede413d                                                                                                                                                                                                                                                                        |
| revision_number | 11                                                                                                                                                                                                                                                                                                      |
| rules           | created_at='2026-02-20T11:33:36Z', direction='ingress', ethertype='IPv4', id='56f76e35-1e9f-4692-b555-629a1aa3e3f3', port_range_max='22', port_range_min='22', protocol='tcp', remote_address_group_id='c6fe2f37-8fa4-43b3-b76c-8e3b40b9b805', standard_attr_id='91', updated_at='2026-02-20T11:33:36Z' |
|                 | created_at='2025-11-08T17:43:54Z', direction='ingress', ethertype='IPv4', id='780be442-8ca4-40e9-854a-0f6c82247b21', normalized_cidr='0.0.0.0/0', protocol='icmp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='14', updated_at='2025-11-08T17:43:54Z'                                               |
|                 | created_at='2025-11-15T13:39:53Z', direction='ingress', ethertype='IPv4', id='a64a5558-0782-4071-8a10-b45f5ac13675', normalized_cidr='0.0.0.0/0', port_range_max='8080', port_range_min='8080', protocol='tcp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='59', updated_at='2025-11-15T13:39:53Z'  |
|                 | created_at='2025-11-08T17:43:59Z', direction='ingress', ethertype='IPv4', id='e7e8cb76-ae55-40f2-ad9d-2e0423aeff6e', normalized_cidr='0.0.0.0/0', port_range_max='53', port_range_min='53', protocol='udp', remote_ip_prefix='0.0.0.0/0', standard_attr_id='15', updated_at='2025-11-08T17:43:59Z'      |
|                 | created_at='2025-11-08T17:43:35Z', direction='egress', ethertype='IPv6', id='ee88d89a-d1c7-45d5-bdad-d348c1202493', standard_attr_id='12', updated_at='2025-11-08T17:43:35Z'                                                                                                                            |
|                 | created_at='2025-11-08T17:43:35Z', direction='egress', ethertype='IPv4', id='fc0fa6d5-7604-447a-aac9-1df05d152e11', standard_attr_id='11', updated_at='2025-11-08T17:43:35Z'                                                                                                                            |
| shared          | False                                                                                                                                                                                                                                                                                                   |
| stateful        | True                                                                                                                                                                                                                                                                                                    |
| tags            | []                                                                                                                                                                                                                                                                                                      |
| updated_at      | 2026-02-20T11:33:36Z                                                                                                                                                                                                                                                                                    |
+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

```

## Validation

Let see first if the Vm's are even reachable from the Compute node

```

```

Let see first if VM `test-serbver-non-bgp-node` wth Ip `172.16.0.115` is able to reach IP `172.16.0.188` for `test-server`

```
[root@rhoso-compute-bgp ~]# ssh cirros@172.16.0.115
cirros@172.16.0.115's password: 
$ 
$ nc -v 172.16.0.188 22
172.16.0.188 (172.16.0.188:22) open
SSH-2.0-dropbear_2020.81

BL(sYWPK%curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp521,ecdh-sha2-nistp384,ecdh-sha2-nistp256,diffie-hellman-group14-sha256,diffie-hellman-group14-sha1,kexguess2@matt.ucc.asn.au4ssh-ed25519,ecdsa-sha2-nistp256,rsa-sha2-256,ssh-rsa3chacha20-poly1305@openssh.com,aes128-ctr,aes256-ctr3chacha20-poly1305@openssh.com,aes128-ctr,aes256-ctrhmac-sha1,hmac-sha2-256hmac-sha1,hmac-sha2-256nonenonnl


```

Lets see if the other VM `vm-bgp-test-2 ` with IP `172.16.0.136` which is not a part of the address group is reachable from the same VM

```

[root@rhoso-compute-bgp ~]# ssh cirros@172.16.0.115
cirros@172.16.0.115's password: 
$ 
$ nc -vz 172.16.0.188 22
172.16.0.188 (172.16.0.188:22) open
$ nc -vz 172.16.0.136 22
172.16.0.136 (172.16.0.136:22) open
$ nc -vz 172.16.0.115 22
172.16.0.115 (172.16.0.115:22) open

```

Everything is reachable ! WHY ? 

Checking this with Engineering team




