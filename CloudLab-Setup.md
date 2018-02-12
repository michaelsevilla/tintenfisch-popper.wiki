Deploy Cloudlab nodes using the [CephFS Profile](https://www.cloudlab.us/p/314a08f4-0523-11e8-b222-90e2ba22fee4).  These nodes automatically install Docker on bootup, using this [install](https://github.com/michaelsevilla/paulocto-popper/blob/master/pipelines/baseline-rados/docker/cloudlab/install.sh) script. After the nodes finish booting (i.e. their status on the CloudLab GUI read as `READY`), push your SSH keys:



Push keys when they finish deploying. Log into the head node and do some last-minute configurations:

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