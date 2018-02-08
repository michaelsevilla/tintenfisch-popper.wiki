Deploy Cloudlab nodes using the [CephFS Profile](https://www.cloudlab.us/show-profile.php?uuid=d4b7a123-ad6d-11e7-9b1e-90e2ba22fee4) and push keys when they finish deploying. Log into the head node and do some last-minute configurations:

```bash
sudo sed -i "s/#   StrictHostKeyChecking ask/StrictHostKeyChecking no/g" /etc/ssh/ssh_config 
for i in `seq 0 5`; do ssh node-$i "sudo hostname node-$i"; done
sudo mkfs.ext4 /dev/sdb; sudo mkdir /mnt/disk; sudo mount /dev/sdb /mnt/disk/
sudo chown -R msevilla:cephfs-PG0 /tmp/*
sudo chown msevilla:cephfs-PG0 /mnt/disk; cd /mnt/disk
mv /tmp/paulocto-popper/ .
git config --global user.email "mikesevilla3@gmail.com"; git config --global user.name "Michael Sevilla"; git config --global core.editor vim
```

Sanity check the cluster and pull Docker containers for running CephFS:

```
cd paulocto-popper/pipelines/baseline-rados/
vim vars.yml 
vim hosts 
```

Sometimes on the client, you need to configure more storage:

```bash
scp setup.sh node-5:/tmp/setup.sh
ssh node-5
sudo mkfs.ext4 /dev/sdb; sudo mkdir /etc/ceph; sudo mount /dev/sdb /etc/ceph
/tmp/setup.sh <username> <password>
```