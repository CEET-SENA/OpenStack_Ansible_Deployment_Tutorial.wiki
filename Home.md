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
openstack-ansible setup-infrastructure.yml
openstack-ansible setup-openstack.yml
```

