```
sudo dpkg-reconfigure cloud-init 
sudo apt purge cloud-init 
sudo rm -fr /etc/cloud/ /var/lib/cloud/ 
sudo systemctl show -p WantedBy network-online.target 
sudo systemctl disable open-iscsi.service
sudo systemctl disable iscsid.service

```