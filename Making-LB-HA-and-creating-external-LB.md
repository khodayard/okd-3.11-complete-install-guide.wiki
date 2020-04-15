You may find some pages about setting up an external load balancer with high availability, which has a very complicated setup with a lot of config and concerns about WebSocket and all.

I've tried them all with no luck, lastly I've tried this method:

1. Install `openshift-ansible` with only one load balancer and let installer create and config that one and only load balancer itself.
2. When install is complete clone that VM and make it HA with a simple `keepalived` configuration.
3. Clone this setting with a minimal change in `keepalived` `virtual_router_id` for external load balancers and you're done~

You will have a full HA internal and external load balancer before your OKD cluster.

Of course you can create another HA `haproxy` cluster to handle your routings instead of DNS load balancing, it would be even more secure if you want to route traffic from Internet to your cluster. I skipped this step because if was not necessary in my case.

Here is `keepalived` config in all 4 VMs. Remember to install `keepalived` package ;)
Note `hostnames`:

```
[root@nlb01 ~]# cat /etc/keepalived/keepalived.conf
vrrp_script chk_haproxy {
  script "killall -0 haproxy" # check the haproxy process
  interval 2 # every 2 seconds
  weight 2 # add 2 points if OK
}

vrrp_instance VI_1 {
  interface ens192 # interface to monitor
  state MASTER # MASTER on haproxy1, BACKUP on haproxy2
  virtual_router_id 51
  priority 101 # 101 on haproxy1, 100 on haproxy2
  virtual_ipaddress {
    10.1.1.30 # virtual ip address 
  }
  track_script {
    chk_haproxy
  }
}
[root@nlb01 ~]# 


[root@nlb02 ~]# cat /etc/keepalived/keepalived.conf
vrrp_script chk_haproxy {
  script "killall -0 haproxy" # check the haproxy process
  interval 2 # every 2 seconds
  weight 2 # add 2 points if OK
}

vrrp_instance VI_1 {
  interface ens192 # interface to monitor
  state BACKUP # MASTER on haproxy1, BACKUP on haproxy2
  virtual_router_id 51
  priority 100 # 101 on haproxy1, 100 on haproxy2
  virtual_ipaddress {
    10.1.1.30 # virtual ip address 
  }
  track_script {
    chk_haproxy
  }
}
[root@nlb02 ~]# 


[root@xlb01 ~]# cat /etc/keepalived/keepalived.conf
vrrp_script chk_haproxy {
  script "killall -0 haproxy" # check the haproxy process
  interval 2 # every 2 seconds
  weight 2 # add 2 points if OK
}

vrrp_instance VI_1 {
  interface ens192 # interface to monitor
  state MASTER # MASTER on haproxy1, BACKUP on haproxy2
  virtual_router_id 52
  priority 101 # 101 on haproxy1, 100 on haproxy2
  virtual_ipaddress {
    10.1.1.35 # virtual ip address 
  }
  track_script {
    chk_haproxy
  }
}
[root@xlb01 ~]# 


[root@xlb02 ~]# cat /etc/keepalived/keepalived.conf
vrrp_script chk_haproxy {
  script "killall -0 haproxy" # check the haproxy process
  interval 2 # every 2 seconds
  weight 2 # add 2 points if OK
}

vrrp_instance VI_1 {
  interface ens192 # interface to monitor
  state BACKUP # MASTER on haproxy1, BACKUP on haproxy2
  virtual_router_id 52
  priority 100 # 101 on haproxy1, 100 on haproxy2
  virtual_ipaddress {
    10.1.1.35 # virtual ip address 
  }
  track_script {
    chk_haproxy
  }
}
[root@xlb02 ~]# 
```

I'll put a copy of `haproxy` config file here, just for the record, because installer will make this file for you on your first load balancer:

```bash
[root@nlb01 ~]# cat /etc/haproxy/haproxy.cfg
# Global settings
#---------------------------------------------------------------------
global
    maxconn     20000
    log         /dev/log local0 info
    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
#    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          300s
    timeout server          300s
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 20000

listen stats
    bind :9000
    mode http
    stats enable
    stats uri /

frontend  atomic-openshift-api
    bind *:8443
    default_backend atomic-openshift-api
    mode tcp
    option tcplog

backend atomic-openshift-api
    balance source
    mode tcp
    server      master0 10.1.1.21:8443 check
    server      master1 10.1.1.22:8443 check
    server      master2 10.1.1.23:8443 check
[root@nlb01 ~]# 
```