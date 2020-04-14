We will install a Minimal CentOS latest release 64bit with:

***
Pre and During install info:
- 16 GiB HDD
- 4 GiB RAM
- 2 vCPU Cores
- 2 Network cards:
  - One in Public with 172.17.7.34
  - One in Private with 10.1.1.1
- NTP enabled during install to sync with Internet
- Hostname set during install
- LVM autoconfig

***
After installation:
- Install "X Window System" yum group
- Install these packages with yum
  - telnet git httpd-tools wget git net-tools bind-utils yum-utils iptables-services bridge-utils bash-completion kexec-tools sos psacct ansible origin-clients.x86_64 java-1.8.0-openjdk-headless.x86_64 https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm firefox.x86_64 chrony bind tcpdump
- Configure chrony like this:
`> [root@dns01 ~]# cat /etc/chrony.conf | grep -v ^#| grep -v ^$
server 0.centos.pool.ntp.org iburst
server 1.centos.pool.ntp.org iburst
server 2.centos.pool.ntp.org iburst
server 3.centos.pool.ntp.org iburst
driftfile /var/lib/chrony/drift
makestep 1.0 3
rtcsync
allow 10.1.1.0/24
logdir /var/log/chrony
[root@dns01 ~]# 
> `