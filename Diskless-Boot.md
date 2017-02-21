#Prerequisites
1. PXE
2. NFS or distributed filesystem

Use --installroot to install packages to the shared system.

    yum groups -y install "Minimal Install" --releasever=7 --installroot=/var/lib/tftpboot/centos7/root/