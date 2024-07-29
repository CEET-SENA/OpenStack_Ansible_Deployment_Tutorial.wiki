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
# Acceder a las contrasenas almacenadas
```shell
grep admin_pass /etc/openstack_deploy/user_secrets.yml
heat_stack_domain_admin_password: <redacted>
keystone_auth_admin_password: <redacted>
radosgw_admin_password: <redacted>
```
