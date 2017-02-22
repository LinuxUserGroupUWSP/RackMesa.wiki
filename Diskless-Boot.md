#Prerequisites
1. PXE
2. NFS or distributed filesystem

#Installation
Use --installroot to install packages to the shared system.

    yum groups -y install "Minimal Install" --releasever=7 --installroot=/var/lib/tftpboot/centos7/root/

Create a root password.

    python -c 'import crypt,getpass;
    print(crypt.crypt(getpass.getpass(),
    crypt.mksalt(crypt.METHOD_SHA512)))'

    vi /var/lib/tftpboot/centos7/root/etc/shadow
    root:<password>

Download the CentOS 7 kernel images.

    wget -P /var/lib/tftpboot/centos7/ \
    http://mirror.centos.org/centos/7/os/x86_64/images/pxeboot/vmlinuz \
    http://mirror.centos.org/centos/7/os/x86_64/images/pxeboot/initrd.img


    vi /var/lib/tftpboot/pxelinux.cfg/default

Add the CentOS 7 option to the menu.

    default centos7

    label centos7
        kernel centos7/vmlinuz
        append initrd=centos7/initrd.img root=nfs:<nfs-server>:/var/lib/tftpboot/centos7/root rw selinux=0 

Allow NFS connections.

    firewall-cmd --permanent --add-service=nfs
    firewall-cmd --permanent --add-service=mountd
    firewall-cmd --permanent --add-forward-port=port=2049:proto=tcp:toport=24009
    firewall-cmd --reload