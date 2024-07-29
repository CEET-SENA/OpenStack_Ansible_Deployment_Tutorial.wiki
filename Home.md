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

Si utilizas Ubuntu o Debian

```shell
# Ubuntu / Debian
apt-get update
apt-get dist-upgrade
reboot
```
Si utilizas CentOS / Rocky Linux
```shell
dnf upgrade
dnf install git-core
systemctl stop firewalld
systemctl mask firewalld
reboot
```
# 2. Bootstrap Ansible con los roles requeridos

# 3. Bootstrap la configuración All-In-One (AIO)

# 4. Correr los playbooks

