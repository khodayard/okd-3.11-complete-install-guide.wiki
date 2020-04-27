If installation failed and you wanted to retry you may need to wipe GlusterFS devices (/dev/sdc) in glr## and glf## nodes.

Wiping method mentioned in openshift-ansible playbooks (‍‍‍`ansible-playbook -i /etc/ansible/hosts-with-gluster -e "openshift_storage_glusterfs_wipe=true" playbooks/openshift-glusterfs/uninstall.yml`) **did not** work for me. So I have created two little Ansible playbooks to wipe devices and another one to reboot them:

```
[root@dns01 ~]# cat gl-undo.yaml 
---
  - name: Clear Gluster Disks and reboot their hosts
    hosts: glusterfs_registry, glusterfs
    tasks:
      - name: Wipe LVM VG
        shell: vgs | grep vg_ | awk '{print $1}' | xargs vgremove -f
      - name: Wipe LVM PV
        shell: pvremove /dev/sdc
      - name: DD
        shell: dd if=/dev/zero of=/dev/sdc bs=512 count=11
#        shell: dd if=/dev/zero of=/dev/sdc bs=4024000 count=1000000 conv=notrunc
#        shell: wipefs -af /dev/sdc
      - name: reboot
        reboot:
          msg: "Reboot initiated by Ansible"
          connect_timeout: 5
          reboot_timeout: 600
          pre_reboot_delay: 0
          post_reboot_delay: 30
          test_command: whoami
[root@dns01 ~]# 
[root@dns01 ~]# cat gl-reb.yaml 
---
  - name: Reboot all Gluster hosts
    hosts: glusterfs_registry, glusterfs
    tasks:
      - name: reboot
        reboot:
          msg: "Reboot initiated by Ansible"
          connect_timeout: 5
          reboot_timeout: 600
          pre_reboot_delay: 0
          post_reboot_delay: 30
          test_command: whoami
[root@dns01 ~]# 
```

I had to run both files to make sure that next install will not fail because of "already configured" or "mounted device" or such errors. dd of only first 512 bites did not work, and reboot seemed necessary, I didn't dive deep in it, but please share the reason with me if you find out.

More information [here](https://docs.okd.io/3.11/install_config/persistent_storage/persistent_storage_glusterfs.html).