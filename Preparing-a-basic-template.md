Main doc: https://docs.okd.io/3.11/install/host_preparation.html

***
I'm using VMware vCenter as my IaaS, so we would need a template to provision our VMs with it:
- 16GiB HDD for OS
- 16Gib HDD for docker volume
- 4 GiB RAM
- 4 vCPU
- One network card with access to the private network (10.1.1.1/24), of course 10.1.1.1 should be set as the gateway.

and CentOS 7 Latest release minimal installation.
- LVM autoconfig
- No NTP configuration