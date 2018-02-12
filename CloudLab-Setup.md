Deploy Cloudlab nodes using the [CephFS Profile](https://www.cloudlab.us/p/314a08f4-0523-11e8-b222-90e2ba22fee4).  These nodes automatically install Docker on bootup, using our [install](https://github.com/michaelsevilla/paulocto-popper/blob/master/pipelines/baseline-rados/docker/cloudlab/install.sh) script. After the nodes finish booting (i.e. their status on the CloudLab GUI read as `READY`), push your SSH keys using our `pushkeys.sh` convenience script:

```bash
wget https://raw.githubusercontent.com/michaelsevilla/paulocto-popper/master/pipelines/baseline-rados/docker/cloudlab/pushkeys.sh
chmod 750 pushkeys.sh
CLOUDLAB_NODES="<NODE0 IP>.cloudlab.us <NODE1 IP>.cloudlab.us ..." ./pushkeys.sh
```

Log into the head node and do some last-minute configurations:

```bash
ssh <NODE0 IP>
git config --global user.email "mikesevilla3@gmail.com";
git config --global user.name "Michael Sevilla";
git config --global core.editor vim;
```

Get the code and prepare to baseline cluster:

```
git clone --recursive https://github.com/michaelsevilla/paulocto-popper.git
```

This takes a while because we pull submodules and infrastructure code for other experiments. Once that's done, we can baseline our cluster. We need to change `monitor_interface` to the current NIC. Right now it is set to `eth1`, so change it if the ifconfig reports the 10Gbit network is on a different interface:

```
cd paulocto-popper/pipelines/baseline-rados/
# change "monitor_interface" in the variables file to correct ethernet port
ifconfig | grep -B2 "10\.1\.1" | grep eth | awk '{print $1}'
# edit the variable configuration file (if necessary) 
vim vars.yml 
```

Now we can start running the experiment:

```bash
./run.sh
```

## Space Issues

```bash
sudo mkfs.ext4 /dev/sdb; sudo mkdir /mnt/disk; sudo mount /dev/sdb /mnt/disk/
sudo chown -R msevilla:cephfs-PG0 /tmp/*
sudo chown msevilla:cephfs-PG0 /mnt/disk; cd /mnt/disk
mv /tmp/paulocto-popper/ .
```

## For bigger clusters

```bash
for i in `seq 0 5`; do ssh node-$i "sudo hostname node-$i"; done
```