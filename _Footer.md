root@aio1:/home/lfarizav/Downloads# cd /opt/openstack-ansible/
root@aio1:/opt/openstack-ansible# lxc-attach -n `lxc-ls -1 | grep utility | head -n 1`
root@aio1-utility-container-71859c47:/# . ~/openrc
root@aio1-utility-container-71859c47:/# openstack user list --domain default
+----------------------------------+-----------+
| ID                               | Name      |
+----------------------------------+-----------+
| 880fb663194e4c1a920640326ecaddc6 | admin     |
| b69088e22867400eba9936656e0573af | placement |
| 53e6f93cad0b4f33a8ed7241c2cd84ac | glance    |
| a307cae2f1c2432ab90faa32a27b319d | cinder    |
| df5f74bc756c4eb8b0339491a96892c2 | nova      |
| fb78830373ad461599d2ef4a3138975f | neutron   |
+----------------------------------+-----------+
root@aio1-utility-container-71859c47:/# openstack endpoint list
+----------------------------------+-----------+--------------+--------------+---------+-----------+---------------------------------------------+
| ID                               | Region    | Service Name | Service Type | Enabled | Interface | URL                                         |
+----------------------------------+-----------+--------------+--------------+---------+-----------+---------------------------------------------+
| 036cb9a2e19f4cb184c2a7aaa4d76a67 | RegionOne | neutron      | network      | True    | internal  | http://172.29.236.101:9696                  |
| 192ba69f412542c9a0b5447b45db9f39 | RegionOne | glance       | image        | True    | admin     | http://172.29.236.101:9292                  |
| 2dc85e31bc5f4cf19b43f27791ac1d9d | RegionOne | nova         | compute      | True    | internal  | http://172.29.236.101:8774/v2.1             |
| 305c7d64ce664678afa4321b3a121b6e | RegionOne | neutron      | network      | True    | public    | https://192.168.0.4:9696                    |
| 467757d2a92b43a2be584595f8b34b00 | RegionOne | keystone     | identity     | True    | public    | https://192.168.0.4:5000                    |
| 4de058ddc2f94037b41cb9a69f03e0eb | RegionOne | cinderv3     | volumev3     | True    | public    | https://192.168.0.4:8776/v3/%(tenant_id)s   |
| 5b6bc11832ed4a4fbfd3bc1f8dcaa92b | RegionOne | placement    | placement    | True    | internal  | http://172.29.236.101:8780                  |
| 643a038ebea7428cbc17a3fa06cc822a | RegionOne | glance       | image        | True    | internal  | http://172.29.236.101:9292                  |
| 975daf6b673c4e13b698cc2137982331 | RegionOne | cinderv3     | volumev3     | True    | internal  | http://172.29.236.101:8776/v3/%(tenant_id)s |
| a3e7bb49c53c4ca9b08c0bce94b68c98 | RegionOne | placement    | placement    | True    | public    | https://192.168.0.4:8780                    |
| ac7e5b868fa84baa9a0e88ffc8c8aa06 | RegionOne | nova         | compute      | True    | public    | https://192.168.0.4:8774/v2.1               |
| b62e0cf2ecd9414cb3b009386e20e67e | RegionOne | cinderv3     | volumev3     | True    | admin     | http://172.29.236.101:8776/v3/%(tenant_id)s |
| bca24a259aa94f469341fb67edf7dff7 | RegionOne | nova         | compute      | True    | admin     | http://172.29.236.101:8774/v2.1             |
| c31f81890479471d84b16614ee7a02fe | RegionOne | placement    | placement    | True    | admin     | http://172.29.236.101:8780                  |
| d10c3363c0194a16a2f516f0eda0850e | RegionOne | neutron      | network      | True    | admin     | http://172.29.236.101:9696                  |
| d83f94c2b696493a85f7c278f7b7f77e | RegionOne | keystone     | identity     | True    | admin     | http://172.29.236.101:5000                  |
| f72b77aba80b412c8d03af8699c03d05 | RegionOne | glance       | image        | True    | public    | https://192.168.0.4:9292                    |
| f8982801954c4637ac005a0405bb8e1d | RegionOne | keystone     | identity     | True    | internal  | http://172.29.236.101:5000                  |
+----------------------------------+-----------+--------------+--------------+---------+-----------+---------------------------------------------+
root@aio1-utility-container-71859c47:/# openstack compute service list
+--------------------------------------+----------------+----------------------------------+----------+---------+-------+----------------------------+
| ID                                   | Binary         | Host                             | Zone     | Status  | State | Updated At                 |
+--------------------------------------+----------------+----------------------------------+----------+---------+-------+----------------------------+
| 45db5f1a-093d-4d80-8136-072e0e51d033 | nova-conductor | aio1-nova-api-container-8667cd08 | internal | enabled | up    | 2024-07-29T21:15:39.000000 |
| c698425f-5f7c-4624-95a0-7e81f2bc86d1 | nova-scheduler | aio1-nova-api-container-8667cd08 | internal | enabled | up    | 2024-07-29T21:15:37.000000 |
| e399bbc1-be47-4b29-b36a-7c959863d45a | nova-compute   | aio1                             | nova     | enabled | up    | 2024-07-29T21:15:42.000000 |
+--------------------------------------+----------------+----------------------------------+----------+---------+-------+----------------------------+
root@aio1-utility-container-71859c47:/# openstack network agent list
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
| ID                                   | Agent Type                   | Host | Availability Zone | Alive | State | Binary                     |
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
| 091c3927-5e9a-4dfd-9b6c-85c36da0d28c | OVN Controller Gateway agent | aio1 | nova              | :-)   | UP    | ovn-controller             |
| f9385027-3344-5bca-b875-952ec4ea9d68 | OVN Metadata agent           | aio1 | nova              | :-)   | UP    | neutron-ovn-metadata-agent |
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
root@aio1-utility-container-71859c47:/# openstack volume service list
+------------------+------------------------------------+------+---------+-------+----------------------------+
| Binary           | Host                               | Zone | Status  | State | Updated At                 |
+------------------+------------------------------------+------+---------+-------+----------------------------+
| cinder-scheduler | aio1-cinder-api-container-861a966d | nova | enabled | up    | 2024-07-29T21:16:01.000000 |
| cinder-volume    | aio1@lvm                           | nova | enabled | up    | 2024-07-29T21:15:56.000000 |
+------------------+------------------------------------+------+---------+-------+----------------------------+
root@aio1-utility-container-71859c47:/# openstack image list
+--------------------------------------+---------------------------+--------+
| ID                                   | Name                      | Status |
+--------------------------------------+---------------------------+--------+
| 809c24a4-5383-4266-b0ee-46cfd087969e | cirros 0.5                | active |
| b04fc836-4503-4df8-97ce-8840af2ba882 | cirros 0.6                | active |
| 38e70fa5-72f5-431a-bd7d-be5efbaa508f | ubuntu2204desktopamd53    | active |
| 9aac5d57-d116-4122-b759-012903b250c5 | ubuntu2204liveserveramd65 | active |
| 906a1fe8-9d58-4ea0-af32-fbbc793e312d | ubuntu2404desktopamd64    | active |
| 08fe06b2-c6e6-468f-99e0-8fc2a674ae6b | ubuntu2404liveserveramd64 | active |
+--------------------------------------+---------------------------+--------+
root@aio1-utility-container-71859c47:/# hatop -s /var/run/haproxy.stat
bash: hatop: command not found
root@aio1-utility-container-71859c47:/# ^[[200~openstack flavor list~^C
root@aio1-utility-container-71859c47:/# openstack flavor list
+-----+----------+-----+------+-----------+-------+-----------+
| ID  | Name     | RAM | Disk | Ephemeral | VCPUs | Is Public |
+-----+----------+-----+------+-----------+-------+-----------+
| 201 | tempest1 | 256 |    1 |         0 |     1 | True      |
| 202 | tempest2 | 512 |    1 |         0 |     1 | True      |
+-----+----------+-----+------+-----------+-------+-----------+
root@aio1-utility-container-71859c47:/# openstack flavor list
+-----+----------+-----+------+-----------+-------+-----------+
| ID  | Name     | RAM | Disk | Ephemeral | VCPUs | Is Public |
+-----+----------+-----+------+-----------+-------+-----------+
| 201 | tempest1 | 256 |    1 |         0 |     1 | True      |
| 202 | tempest2 | 512 |    1 |         0 |     1 | True      |
+-----+----------+-----+------+-----------+-------+-----------+
root@aio1-utility-container-71859c47:/# openstack floating ip list
