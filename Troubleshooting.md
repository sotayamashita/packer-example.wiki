**1\. Error mount: unknown filesystem type 'vboxsf' when `vagrant up`**

```
default: /vagrant => /path/to/foo.box
Failed to mount folders in Linux guest. This is usually because
the "vboxsf" file system is not available. Please verify that
the guest additions are properly installed in the guest and
can work properly. The command attempted was:

mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant

The error output from the last command was:

mount: unknown filesystem type 'vboxsf'
```

↓

Donwload a `VBoxGuestAdditions_*.iso` of your virtualbox version from http://download.virtualbox.org/virtualbox/

```bash
vagrant@vagrant-ubuntu-trusty:~$ cd /tmp
# Download VBoxGuestAdditions_*.iso
vagrant@vagrant-ubuntu-trusty:/tmp$ wget http://download.virtualbox.org/virtualbox/<VERSION>/VBoxGuestAdditions_<VERSION>.iso
vagrant@vagrant-ubuntu-trusty:/tmp$ ls -l
total 56976
-rw-rw-r-- 1 vagrant vagrant 58343424 Nov 21 14:01 VBoxGuestAdditions_<VERSION>.iso
vagrant@vagrant-ubuntu-trusty:/tmp$
# mount image
vagrant@vagrant-ubuntu-trusty:/tmp$ sudo mount -t iso9660 /tmp/VBoxGuestAdditions_4.3.20.iso /mnt
mount: block device /tmp/VBoxGuestAdditions_4.3.20.iso is write-protected, mounting read-only
vagrant@vagrant-ubuntu-trusty:/tmp$
vagrant@vagrant-ubuntu-trusty:/tmp$ cd /mnt/
# Run VBoxLinuxAdditions.run
vagrant@vagrant-ubuntu-trusty:/mnt$ sudo ./VBoxLinuxAdditions.run
# Check there is vboxadd
vagrant@vagrant-ubuntu-trusty:/mnt$ ls /etc/init.d/
vagrant@vagrant-ubuntu-trusty:/$ sudo umount /mnt
```

Please see http://zow.hatenablog.com/entry/20150116/1421336024 . _Note: it is written in Japanese._


**2\. Error downloading: checksums didn't match expected when `packer build`**

```
==> virtualbox-iso: Downloading or copying ISO
    virtualbox-iso: Downloading or copying: http://ftp.riken.jp/Linux/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1503-01.iso
    virtualbox-iso: Error downloading: checksums didn't match expected: d07ab3e615c66a8b2e9a50f4852e6a76
==> virtualbox-iso: ISO download failed.
Build 'virtualbox-iso' errored: ISO download failed.
```

↓

Run:

```bash
$ md5 CentOS-7-x86_64-Minimal-1503-01.iso
MD5 (CentOS-7-x86_64-Minimal-1503-01.iso) = d07ab3e615c66a8b2e9a50f4852e6a77
```

**3\. Error starting VM: VBoxManage error when `vagrant up`**

```
$ packer build --only=virtualbox-iso template.json
virtualbox-iso output will be in this color.

==> virtualbox-iso: Downloading or copying Guest additions
    virtualbox-iso: Downloading or copying: file:///Applications/VirtualBox.app/Contents/MacOS/VBoxGuestAdditions.iso
==> virtualbox-iso: Downloading or copying ISO
    virtualbox-iso: Downloading or copying: http://ftp.riken.jp/Linux/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1503-01.iso
==> virtualbox-iso: Starting HTTP server on port 8265
==> virtualbox-iso: Creating virtual machine...
==> virtualbox-iso: Creating hard drive...
==> virtualbox-iso: Creating forwarded port mapping for SSH (host port 3435)
==> virtualbox-iso: Executing custom VBoxManage commands...
    virtualbox-iso: Executing: modifyvm box --memory 2048
    virtualbox-iso: Executing: modifyvm box --cpus 2
==> virtualbox-iso: Starting the virtual machine...
==> virtualbox-iso: Error starting VM: VBoxManage error:
==> virtualbox-iso: Unregistering and deleting virtual machine...
==> virtualbox-iso: Deleting output directory...
Build 'virtualbox-iso' errored: Error starting VM: VBoxManage error:

==> Some builds didn't complete successfully and had errors:
--> virtualbox-iso: Error starting VM: VBoxManage error:

==> Builds finished but no artifacts were created.
```

↓

You may not be installed kernel driver in Virtual box in Mac. You should uninstall virtual box and reinstall it again.
