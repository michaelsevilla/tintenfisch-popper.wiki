```bash
sudo sed -i "s/#   StrictHostKeyChecking ask/StrictHostKeyChecking no/g" /etc/ssh/ssh_config 
sudo mkfs.ext4 /dev/sdb; sudo mkdir /mnt/disk; sudo mount /dev/sdb /mnt/disk/
sudo chown -R msevilla:cephfs-PG0 /tmp/*
sudo chown msevilla:cephfs-PG0 /mnt/disk; cd /mnt/disk
mv /tmp/paulocto-popper/ .
git config --global user.email "mikesevilla3@gmail.com"; git config --global user.name "Michael Sevilla"; git config --global core.editor vim
cd paulocto-popper/pipelines/baseline-rados/
ifconfig | grep -B2 "10\.1\.1"
vim vars.yml 
vim hosts 
```

```bash
sudo mkfs.ext4 /dev/sdb; sudo mkdir /etc/ceph; sudo mount /dev/sdb /etc/ceph
scp setup.sh node-5:/tmp/setup.sh
ssh node-5 /tmp/setup.sh
/tmp/setup.sh <username> <password>
```