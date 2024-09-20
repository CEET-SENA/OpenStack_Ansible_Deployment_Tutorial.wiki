<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="http://www.openairinterface.org/">
         <img src="https://github.com/CEET-SENA/spectrumanalyzer/assets/172843591/c4225b60-514d-483d-aec1-66559bcf4329" alt="" border=3 height=50 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "5">Tutorial de instalacion de OpenStack-Ansible en Ubuntu 22.04 Server</font></b>
    </td>
  </tr>
</table>

# Author
**Luis Felipe Ariza Vesga** (larizav@sena.edu.co)
# Descripción
Este tutorial indica los pasos a seguir para instalar OpenStack_Ansible sobre Ubuntu 22.04 Server. Recordemos que la version 2024.2 solo es compatible con Debian 12 (bookworm), Ubuntu 22.04 (Jammy Jellyfish), CentOS 9 Stream, y sus derivaciones de CentOS Stream/RHEL tales como Rocky Linux.
Los pasos son tomados de la pagina de OpenStack en el enlace https://docs.openstack.org/openstack-ansible/latest/user/aio/quickstart.html y esta compuesto por los siguiente pasos:


# 1. Preparar el host

```shell
# Ubuntu / Debian
apt-get update
apt-get dist-upgrade
reboot
```
# 1. Crearbridge el la interfaz de red con acceso a internet, en este caso enp8s0f0

```shell
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: yes
      routes:
        - to: 0.0.0.0/0
          via: 10.57.166.248
          metric: 0
    enp8s0f0:
      dhcp4: no
  bridges:
    br-provider:
      interfaces: [enp8s0f0]
      addresses: [192.168.23.109/24]
      gateway4: 192.168.23.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
      dhcp4: no
      dhcp6: no
      routes:
        - to: 0.0.0.0/0
          via: 192.168.23.1
          metric: 0


```
# 2. Bootstrap Ansible con los roles requeridos

```shell
# Clonar el repositorio de openstack-ansible
git clone https://opendev.org/openstack/openstack-ansible \
    /opt/openstack-ansible
cd /opt/openstack-ansible
```
```shell
# Buscar la ultima version estable
git checkout master
git describe --abbrev=0 --tags
```
# 3. Bootstrap la configuración All-In-One (AIO)

```shell
# Correr el bootstrap ansible
scripts/bootstrap-ansible.sh
```

# 4. Correr los playbooks
```shell
cd /opt/openstack-ansible/playbooks
openstack-ansible setup-hosts.yml
PLAY RECAP *************************************************************************************************************************************************************************************************
aio1                       : ok=227  changed=97   unreachable=0    failed=0    skipped=119  rescued=0    ignored=0   
aio1-cinder-api-container-861a966d : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-galera-container-2e752cdb : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-glance-container-10dc7c54 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-horizon-container-ae5d031e : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-keystone-container-14e843d4 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-memcached-container-a932c3a2 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-neutron-ovn-northd-container-86e18389 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-neutron-server-container-b61d84fe : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-nova-api-container-8667cd08 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-placement-container-9b411a4d : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-rabbit-mq-container-d977b0a1 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-repo-container-91b94d85 : ok=102  changed=54   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
aio1-utility-container-71859c47 : ok=105  changed=55   unreachable=0    failed=0    skipped=35   rescued=0    ignored=0   
localhost                  : ok=33   changed=20   unreachable=0    failed=0    skipped=12   rescued=0    ignored=0   



EXIT NOTICE [Playbook execution success] **************************************

openstack-ansible setup-infrastructure.yml

PLAY RECAP *************************************************************************************************************************************************************************************************
aio1                       : ok=75   changed=40   unreachable=0    failed=0    skipped=51   rescued=0    ignored=0   
aio1-galera-container-2e752cdb : ok=75   changed=38   unreachable=0    failed=0    skipped=23   rescued=0    ignored=0   
aio1-memcached-container-a932c3a2 : ok=18   changed=12   unreachable=0    failed=0    skipped=3    rescued=0    ignored=0   
aio1-rabbit-mq-container-d977b0a1 : ok=65   changed=36   unreachable=0    failed=0    skipped=23   rescued=0    ignored=0   
aio1-repo-container-91b94d85 : ok=66   changed=36   unreachable=0    failed=0    skipped=40   rescued=0    ignored=0   
aio1-utility-container-71859c47 : ok=59   changed=30   unreachable=0    failed=0    skipped=22   rescued=0    ignored=0   



EXIT NOTICE [Playbook execution success] **************************************

openstack-ansible setup-openstack.yml
PLAY RECAP *************************************************************************************************************************************************************************************************
aio1                       : ok=337  changed=156  unreachable=0    failed=0    skipped=234  rescued=0    ignored=0   
aio1-cinder-api-container-861a966d : ok=148  changed=70   unreachable=0    failed=0    skipped=85   rescued=0    ignored=0   
aio1-glance-container-10dc7c54 : ok=103  changed=47   unreachable=0    failed=0    skipped=63   rescued=0    ignored=0   
aio1-horizon-container-ae5d031e : ok=72   changed=35   unreachable=0    failed=0    skipped=24   rescued=0    ignored=0   
aio1-keystone-container-14e843d4 : ok=170  changed=81   unreachable=0    failed=0    skipped=78   rescued=0    ignored=0   
aio1-neutron-ovn-northd-container-86e18389 : ok=57   changed=28   unreachable=0    failed=0    skipped=89   rescued=0    ignored=0   
aio1-neutron-server-container-b61d84fe : ok=111  changed=52   unreachable=0    failed=0    skipped=70   rescued=0    ignored=0   
aio1-nova-api-container-8667cd08 : ok=174  changed=77   unreachable=0    failed=0    skipped=78   rescued=0    ignored=0   
aio1-placement-container-9b411a4d : ok=94   changed=43   unreachable=0    failed=0    skipped=36   rescued=0    ignored=0   
aio1-utility-container-71859c47 : ok=121  changed=44   unreachable=0    failed=0    skipped=91   rescued=0    ignored=0   
localhost                  : ok=0    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   



EXIT NOTICE [Playbook execution success] **************************************

```
# 5. Acceder a las contrasenas almacenadas
```shell
grep admin_pass /etc/openstack_deploy/user_secrets.yml
heat_stack_domain_admin_password: <redacted>
keystone_auth_admin_password: <redacted>
radosgw_admin_password: <redacted>
```
# 6. Interactuar con Keystone usando las credenciales obtenidas anteriormente

```shell
# Escribir en el navegador preferido la ip
http://192.168.0.4
```

![Screenshot from 2024-07-29 20-55-17](https://github.com/user-attachments/assets/35d67b32-a046-41ea-bfb7-097cad051d79)
![Screenshot from 2024-07-29 20-55-36](https://github.com/user-attachments/assets/88db23e7-b1c7-4765-ab00-899409e7f0b8)

# 7. Verificar la nube OpenStack-Ansible
```shell
# Pasos para verificar la operacion de OpenStack API y su consola de administrador.
root@aio1:/home/lfarizav# lxc-attach -n `lxc-ls -1 | grep utility | head -n 1`
root@aio1-utility-container-71859c47:/# . ~/openrc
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
| 45db5f1a-093d-4d80-8136-072e0e51d033 | nova-conductor | aio1-nova-api-container-8667cd08 | internal | enabled | up    | 2024-07-29T20:38:09.000000 |
| c698425f-5f7c-4624-95a0-7e81f2bc86d1 | nova-scheduler | aio1-nova-api-container-8667cd08 | internal | enabled | up    | 2024-07-29T20:38:07.000000 |
| e399bbc1-be47-4b29-b36a-7c959863d45a | nova-compute   | aio1                             | nova     | enabled | up    | 2024-07-29T20:38:12.000000 |
+--------------------------------------+----------------+----------------------------------+----------+---------+-------+----------------------------+
root@aio1-utility-container-71859c47:/#  openstack network agent list
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
| ID                                   | Agent Type                   | Host | Availability Zone | Alive | State | Binary                     |
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
| 091c3927-5e9a-4dfd-9b6c-85c36da0d28c | OVN Controller Gateway agent | aio1 | nova              | :-)   | UP    | ovn-controller             |
| f9385027-3344-5bca-b875-952ec4ea9d68 | OVN Metadata agent           | aio1 | nova              | XXX   | UP    | neutron-ovn-metadata-agent |
+--------------------------------------+------------------------------+------+-------------------+-------+-------+----------------------------+
root@aio1-utility-container-71859c47:/# openstack volume service list
+------------------+------------------------------------+------+---------+-------+----------------------------+
| Binary           | Host                               | Zone | Status  | State | Updated At                 |
+------------------+------------------------------------+------+---------+-------+----------------------------+
| cinder-scheduler | aio1-cinder-api-container-861a966d | nova | enabled | up    | 2024-07-29T20:38:30.000000 |
| cinder-volume    | aio1@lvm                           | nova | enabled | up    | 2024-07-29T20:38:35.000000 |
+------------------+------------------------------------+------+---------+-------+----------------------------+
root@aio1-utility-container-71859c47:/# openstack image list
+--------------------------------------+--------------------+--------+
| ID                                   | Name               | Status |
+--------------------------------------+--------------------+--------+
| 809c24a4-5383-4266-b0ee-46cfd087969e | cirros 0.5         | active |
| b04fc836-4503-4df8-97ce-8840af2ba882 | cirros 0.6         | active |
| 91e377f9-7573-4b47-b900-8b9d25f2d70c | ubuntu server 2204 | queued |
+--------------------------------------+--------------------+--------+
root@aio1-utility-container-71859c47:/# 
```
# Instrucciones cuando se reinicia la nube openstack-ansible

```shell
root@aio1:/home/lfarizav# cd /opt/openstack-ansible/playbooks
root@aio1:/opt/openstack-ansible/playbooks# openstack-ansible -e galera_ignore_cluster_state=true galera-install.yml

PLAY RECAP *************************************************************************************************************************************************************************************************
aio1                       : ok=5    changed=0    unreachable=0    failed=0    skipped=4    rescued=0    ignored=0   
aio1-galera-container-2e752cdb : ok=67   changed=2    unreachable=0    failed=0    skipped=31   rescued=0    ignored=0   


EXIT NOTICE [Playbook execution success] **************************************
===============================================================================

```
# Creacion de flavors adicionales
```shell
lfarizav@aio1:~$ sudo su
root@aio1:/home/lfarizav# lxc-attach -n `lxc-ls -1 | grep utility | head -n 1`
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
root@aio1-utility-container-71859c47:/# openstack flavor create  Tiny --id 3     --ram 512 --disk 1 --vcpus 1
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 1     |
| id                         | 3     |
| name                       | Tiny  |
| os-flavor-access:is_public | True  |
| properties                 |       |
| ram                        | 512   |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 1     |
+----------------------------+-------+
root@aio1-utility-container-71859c47:/# openstack flavor create Xlarge --id 7  --ram 16384 --disk 160 --vcpus 8
+----------------------------+--------+
| Field                      | Value  |
+----------------------------+--------+
| OS-FLV-DISABLED:disabled   | False  |
| OS-FLV-EXT-DATA:ephemeral  | 0      |
| description                | None   |
| disk                       | 160    |
| id                         | 7      |
| name                       | Xlarge |
| os-flavor-access:is_public | True   |
| properties                 |        |
| ram                        | 16384  |
| rxtx_factor                | 1.0    |
| swap                       | 0      |
| vcpus                      | 8      |
+----------------------------+--------+
root@aio1-utility-container-71859c47:/# openstack flavor create Large --id 6  --ram 8192 --disk 80 --vcpus 4
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 80    |
| id                         | 6     |
| name                       | Large |
| os-flavor-access:is_public | True  |
| properties                 |       |
| ram                        | 8192  |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 4     |
+----------------------------+-------+
root@aio1-utility-container-71859c47:/#  openstack flavor create Medium --id 5  --ram 4096 --disk 40 --vcpus 2
+----------------------------+--------+
| Field                      | Value  |
+----------------------------+--------+
| OS-FLV-DISABLED:disabled   | False  |
| OS-FLV-EXT-DATA:ephemeral  | 0      |
| description                | None   |
| disk                       | 40     |
| id                         | 5      |
| name                       | Medium |
| os-flavor-access:is_public | True   |
| properties                 |        |
| ram                        | 4096   |
| rxtx_factor                | 1.0    |
| swap                       | 0      |
| vcpus                      | 2      |
+----------------------------+--------+
root@aio1-utility-container-71859c47:/#  openstack flavor create Small --id 4   --ram 2048 --disk 20 --vcpus 1
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 20    |
| id                         | 4     |
| name                       | Small |
| os-flavor-access:is_public | True  |
| properlfarizav@aio1:~$ sudo su
root@aio1:/home/lfarizav# lxc-attach -n `lxc-ls -1 | grep utility | head -n 1`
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
root@aio1-utility-container-71859c47:/# openstack flavor create  Tiny --id 3     --ram 512 --disk 1 --vcpus 1
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 1     |
| id                         | 3     |
| name                       | Tiny  |
| os-flavor-access:is_public | True  |
| properties                 |       |
| ram                        | 512   |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 1     |
+----------------------------+-------+
root@aio1-utility-container-71859c47:/# openstack flavor create Xlarge --id 7  --ram 16384 --disk 160 --vcpus 8
+----------------------------+--------+
| Field                      | Value  |
+----------------------------+--------+
| OS-FLV-DISABLED:disabled   | False  |
| OS-FLV-EXT-DATA:ephemeral  | 0      |
| description                | None   |
| disk                       | 160    |
| id                         | 7      |
| name                       | Xlarge |
| os-flavor-access:is_public | True   |
| properties                 |        |
| ram                        | 16384  |
| rxtx_factor                | 1.0    |
| swap                       | 0      |
| vcpus                      | 8      |
+----------------------------+--------+
root@aio1-utility-container-71859c47:/# openstack flavor create Large --id 6  --ram 8192 --disk 80 --vcpus 4
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 80    |
| id                         | 6     |
| name                       | Large |
| os-flavor-access:is_public | True  |
| properties                 |       |
| ram                        | 8192  |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 4     |
+----------------------------+-------+
root@aio1-utility-container-71859c47:/#  openstack flavor create Medium --id 5  --ram 4096 --disk 40 --vcpus 2
+----------------------------+--------+
| Field                      | Value  |
+----------------------------+--------+
| OS-FLV-DISABLED:disabled   | False  |
| OS-FLV-EXT-DATA:ephemeral  | 0      |
| description                | None   |
| disk                       | 40     |
| id                         | 5      |
| name                       | Medium |
| os-flavor-access:is_public | True   |
| properties                 |        |
| ram                        | 4096   |
| rxtx_factor                | 1.0    |
| swap                       | 0      |
| vcpus                      | 2      |
+----------------------------+--------+
root@aio1-utility-container-71859c47:/#  openstack flavor create Small --id 4   --ram 2048 --disk 20 --vcpus 1
+----------------------------+-------+
| Field                      | Value |
+----------------------------+-------+
| OS-FLV-DISABLED:disabled   | False |
| OS-FLV-EXT-DATA:ephemeral  | 0     |
| description                | None  |
| disk                       | 20    |
| id                         | 4     |
| name                       | Small |
| os-flavor-access:is_public | True  |
| properties                 |       |
| ram                        | 2048  |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 1     |
+----------------------------+-------+ties                 |       |
| ram                        | 2048  |
| rxtx_factor                | 1.0   |
| swap                       | 0     |
| vcpus                      | 1     |
+----------------------------+-------+
```
#Crear una instancia con un volumen bootable
```shell
root@aio1-utility-container-677f5c55:/# openstack server create --image Ubuntu_24.04_server   --nic net-id=f51c117f-8a6d-4757-a3d6-bcbd49867967   --flavor 7 server
+--------------------------------------+------------------------------------------------------------+
| Field                                | Value                                                      |
+--------------------------------------+------------------------------------------------------------+
| OS-DCF:diskConfig                    | MANUAL                                                     |
| OS-EXT-AZ:availability_zone          |                                                            |
| OS-EXT-SRV-ATTR:host                 | None                                                       |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | None                                                       |
| OS-EXT-SRV-ATTR:instance_name        |                                                            |
| OS-EXT-STS:power_state               | NOSTATE                                                    |
| OS-EXT-STS:task_state                | scheduling                                                 |
| OS-EXT-STS:vm_state                  | building                                                   |
| OS-SRV-USG:launched_at               | None                                                       |
| OS-SRV-USG:terminated_at             | None                                                       |
| accessIPv4                           |                                                            |
| accessIPv6                           |                                                            |
| addresses                            |                                                            |
| adminPass                            | JDGgrY2VvTxq                                               |
| config_drive                         |                                                            |
| created                              | 2024-08-15T02:21:57Z                                       |
| flavor                               | Xlarge (7)                                                 |
| hostId                               |                                                            |
| id                                   | d8226b7a-15ed-44fe-9537-3d2394ff7e3d                       |
| image                                | Ubuntu_24.04_server (e98c750f-05bb-4f7e-a1d4-49bc61a5c514) |
| key_name                             | None                                                       |
| name                                 | server                                                     |
| os-extended-volumes:volumes_attached | []                                                         |
| progress                             | 0                                                          |
| project_id                           | 03ba6df76733434aa11ca7583ec1bfed                           |
| properties                           |                                                            |
| security_groups                      | name='default'                                             |
| status                               | BUILD                                                      |
| updated                              | 2024-08-15T02:21:57Z                                       |
| user_id                              | ca059c109c06430db7a7bbafd96b74cb                           |
+--------------------------------------+------------------------------------------------------------+
root@aio1-utility-container-677f5c55:/# openstack volume create \
  --size 160 \
  --bootable volume
+---------------------+--------------------------------------+
| Field               | Value                                |
+---------------------+--------------------------------------+
| attachments         | []                                   |
| availability_zone   | nova                                 |
| bootable            | false                                |
| consistencygroup_id | None                                 |
| created_at          | 2024-08-15T02:23:21.277165           |
| description         | None                                 |
| encrypted           | False                                |
| id                  | 8896d59e-0be4-4e92-b885-ed5200864a8b |
| migration_status    | None                                 |
| multiattach         | False                                |
| name                | volume                               |
| properties          |                                      |
| replication_status  | None                                 |
| size                | 160                                  |
| snapshot_id         | None                                 |
| source_volid        | None                                 |
| status              | creating                             |
| type                | __DEFAULT__                          |
| updated_at          | None                                 |
| user_id             | ca059c109c06430db7a7bbafd96b74cb     |
+---------------------+--------------------------------------+
root@aio1-utility-container-677f5c55:/# openstack server add volume
  server \
  volume \
  --device /dev/vda
usage: openstack server add volume [-h] [-f {json,shell,table,value,yaml}] [-c COLUMN] [--noindent] [--prefix PREFIX]
                                   [--max-width <integer>] [--fit-width] [--print-empty] [--device <device>] [--tag <tag>]
                                   [--enable-delete-on-termination | --disable-delete-on-termination]
                                   <server> <volume>
openstack server add volume: error: the following arguments are required: <server>, <volume>
bash: server: command not found
root@aio1-utility-container-677f5c55:/# openstack server add volume server volume --device /dev/vda
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| ID                    | 8896d59e-0be4-4e92-b885-ed5200864a8b |
| Server ID             | d8226b7a-15ed-44fe-9537-3d2394ff7e3d |
| Volume ID             | 8896d59e-0be4-4e92-b885-ed5200864a8b |
| Device                | /dev/vdb                             |
| Tag                   | None                                 |
| Delete On Termination | False                                |
+-----------------------+--------------------------------------+
root@aio1-utility-container-677f5c55:/# 
```
# Eliminar la instancia donde se instalo ubuntu y crear una nueva imagen a partir del volumen creado
```shell
root@aio1-utility-container-677f5c55:/# openstack server delete server
root@aio1-utility-container-677f5c55:/# openstack volume list
+--------------------------------------+--------+----------------+------+-------------+
| ID                                   | Name   | Status         | Size | Attached to |
+--------------------------------------+--------+----------------+------+-------------+
| 8896d59e-0be4-4e92-b885-ed5200864a8b | volume | available      |  160 |             |
| 320dd4d9-1892-4003-9687-bac28516b64d |        | error_deleting |   40 |             |
| ad9e53b1-5833-4446-b8f3-7b35949a6924 |        | error_deleting |   40 |             |
+--------------------------------------+--------+----------------+------+-------------+
root@aio1-utility-container-677f5c55:/# openstack image create --volume volume ubuntuserver24.04
+---------------------+--------------------------------------+
| Field               | Value                                |
+---------------------+--------------------------------------+
| container_format    | bare                                 |
| disk_format         | raw                                  |
| display_description | None                                 |
| id                  | 8896d59e-0be4-4e92-b885-ed5200864a8b |
| image_id            | e30a0690-1024-4c24-b9db-3b9481cc1482 |
| image_name          | ubuntuserver24.04                    |
| protected           | False                                |
| size                | 160                                  |
| status              | uploading                            |
| updated_at          | 2024-08-15T02:42:10.000000           |
| visibility          | shared                               |
| volume_type         | __DEFAULT__                          |
+---------------------+--------------------------------------+
root@aio1-utility-container-677f5c55:/# openstack image list
+--------------------------------------+---------------------------+--------+
| ID                                   | Name                      | Status |
+--------------------------------------+---------------------------+--------+
| a812e55a-a470-42e3-9bf4-20c42d1677af | Ubuntu server 24.04 Qcow2 | active |
| e98c750f-05bb-4f7e-a1d4-49bc61a5c514 | Ubuntu_24.04_server       | active |
| e114fe59-bf70-4fa3-86cd-7fbfcbeb551a | Uuntu desktop 22.04       | active |
| 8fc762be-2f28-4663-a759-2894a87108e8 | cirros 0.5                | active |
| 920c3a50-0cd9-4e35-b5bc-e94a1696433b | cirros 0.6                | active |
| ac36dc1a-7dd8-40b3-b5c0-0bf48e046f6f | ubuntu 2204               | active |
| f140dcc6-4eb6-4253-8cc5-d94f98550864 | ubuntu 24.04              | active |
| 799dfb9d-a659-4d61-84c2-06856c32889c | ubuntu 24.04 desktop      | active |
| f8b0786f-33e7-4147-91ad-4909d3109ccd | ubuntu 24.04 server       | active |
| e30a0690-1024-4c24-b9db-3b9481cc1482 | ubuntuserver24.04         | saving |
+--------------------------------------+---------------------------+--------+
root@aio1-utility-container-677f5c55:/# openstack image list
+--------------------------------------+---------------------------+--------+
| ID                                   | Name                      | Status |
+--------------------------------------+---------------------------+--------+
| a812e55a-a470-42e3-9bf4-20c42d1677af | Ubuntu server 24.04 Qcow2 | active |
| e98c750f-05bb-4f7e-a1d4-49bc61a5c514 | Ubuntu_24.04_server       | active |
| e114fe59-bf70-4fa3-86cd-7fbfcbeb551a | Uuntu desktop 22.04       | active |
| 8fc762be-2f28-4663-a759-2894a87108e8 | cirros 0.5                | active |
| 920c3a50-0cd9-4e35-b5bc-e94a1696433b | cirros 0.6                | active |
| ac36dc1a-7dd8-40b3-b5c0-0bf48e046f6f | ubuntu 2204               | active |
| f140dcc6-4eb6-4253-8cc5-d94f98550864 | ubuntu 24.04              | active |
| 799dfb9d-a659-4d61-84c2-06856c32889c | ubuntu 24.04 desktop      | active |
| f8b0786f-33e7-4147-91ad-4909d3109ccd | ubuntu 24.04 server       | active |
| e30a0690-1024-4c24-b9db-3b9481cc1482 | ubuntuserver24.04         | saving |
+--------------------------------------+---------------------------+--------+
root@aio1-utility-container-677f5c55:/# 

```
# Create a VM a partir de una volume
```shell
 openstack server create --flavor 2 --volume VOLUME_ID myInstanceFromVolume
```
