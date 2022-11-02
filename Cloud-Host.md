## DIY Custom Image
### Qemu
https://software.opensuse.org/package/qemu
- [openSUSE-Tumbleweed](https://download.opensuse.org/tumbleweed/appliances/openSUSE-Tumbleweed-JeOS.x86_64-kvm-and-xen.qcow2)
- [openSUSE-leap 15.4](https://download.opensuse.org/distribution/leap/15.4/appliances/openSUSE-Leap-15.4-JeOS.x86_64-kvm-and-xen.qcow2)

#### Setup on OCI 
OpenSUSE has no default unprivileged user like `opc`. And`root` user has no default password
1. We need to go OCI **Console connection** section of Compute to go through the setup wizard (keyboard, timezone, specify root password)
    - Otherwise, direct ssh in will prompt `System is booting up. Unprivileged users are not permitted to log in yet. Please come back later. For technical details, see pam_nologin(8).`

2. Associate public key with user `root` to `~/.ssh/authorized_keys`
   - Run `curl https://raw.githubusercontent.com/davidkhala/linux-utils/main/ssh.sh | bash -s authorize-key <your public key content>` in OCI Console connection on cloud shell
   - Otherwise, we cannot ssh into the system directly due to OCI Compute bootstrapper cannot process this case. 

Test coverage: Tumbleweed, MicroOS


