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